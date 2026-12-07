# VoLoRa — Studio di fattibilità: mappa interattiva

> Stato: **bozza di studio** (nessun codice implementato).
> Questo documento raccoglie l'idea, le ipotesi, l'architettura proposta e le
> domande aperte. Non descrive funzionalità esistenti di SVX Guardian.

## 1. Obiettivo

Visualizzare su **OpenStreetMap** le stazioni del sistema VoLoRa e il traffico
tra di esse, in tempo reale:

- **oggetti sulla mappa**: stazioni mobili, nodi, reflector;
- **ogni trasmissione** cambia il colore dell'oggetto che trasmette;
- viene tracciata la **tratta in linea retta** mittente → destinatario;
- se il traffico passa da un nodo (ripetizione), la tratta **passa dal nodo**
  (mittente → nodo → destinatario);
- se la tratta usa **internet** viene **segnalata** in modo inequivocabile;
- **due viste**: una ottimizzata per PC, una per dispositivi mobili;
- **nodi e reflector** concorrono a generare le tratte;
- **modalità offline**: se nodi e mobili non hanno internet, il telefono
  carica in anticipo la mappa della zona e ricostruisce la situazione da solo,
  con il proprio GPS e i tag trasmessi dai nodi.

## 2. Cosa c'è già (e cosa manca) in questo repository

SVX Guardian monitora **un** nodo SvxLink. Elementi riutilizzabili:

| Elemento esistente | Dove | Uso per la mappa |
|---|---|---|
| `NodeInfo.latitude / longitude / locator / qth` | `src/core/nodeinfo.py` | posizione statica del nodo |
| Eventi Reflector `Node joined/left`, `Talker start/stop on TG #n` | `src/services/reflector_events.py` | trasmissioni e talkgroup via internet |
| Nodi connessi al reflector | `ReflectorMonitor` | elenco stazioni raggiungibili via internet |
| Flask + `/api/state` con cache | `src/web/app.py` | base per le nuove API |
| Dashboard responsive + vista mobile | `docs/DASHBOARD.md` | stile e layout condivisi |

**Manca** (e va definito con il progetto VoLoRa, vedi §9):

1. il formato dei pacchetti VoLoRa (cosa contiene l'intestazione);
2. la sorgente delle posizioni dei mobili;
3. un componente che **aggrega** gli eventi di più nodi (SVX Guardian oggi
   vede un solo nodo).

> Nel repository non compaiono riferimenti a VoLoRa: le ipotesi sul protocollo
> sono esplicitate come tali nelle sezioni seguenti.

## 3. Modello dati

Poche entità, tutte indipendenti dalla lingua (stesso principio di `NodeState`).

```text
Station
  id            identificativo univoco (nominativo o ID radio)
  kind          mobile | node | reflector
  name, tag     etichetta mostrata, tag del nodo (zona, canale…)
  lat, lon, ts  ultima posizione nota + istante + precisione
  fixed         true per nodi/reflector, false per mobili
  last_seen

Transmission                      (un evento "ha trasmesso")
  id, ts_start, ts_end
  src           Station.id del mittente
  dst           Station.id | talkgroup | broadcast
  hops[]        nodi attraversati, in ordine
  links[]       segmenti (a → b) con trasporto: "rf" | "internet"
  reported_by   chi ha osservato l'evento (nodo/reflector/mobile)
```

Regola per l'**internet flag**: un segmento è `internet` se i suoi estremi
sono collegati via IP (nodo ↔ reflector, nodo ↔ nodo via rete, gateway).
Un segmento è `rf` (LoRa) se è un salto radio diretto. Una tratta è
"che interessa internet" se contiene almeno un segmento `internet`.

## 4. Come si costruiscono le tratte

Due strategie, **combinabili**:

**A. Intestazione con lista dei salti (consigliata)**
Se il pacchetto VoLoRa porta `src`, `dst` e una lista di salti a cui ogni
nodo che ripete aggiunge il proprio ID, chiunque lo riceva ricostruisce
l'intera tratta da solo. È l'unica strategia che funziona **offline** in
modo affidabile ed è la più semplice.

**B. Fusione dei rapporti (fallback / arricchimento)**
Nodi e reflector inviano al collettore un breve rapporto per ogni evento
(`src`, `dst`, `ts`, `rx_from`, `transport`). Il collettore unisce i rapporti
con la stessa chiave (`src` + finestra temporale + numero di sequenza) in una
sola `Transmission` e deduce i salti.

Il **reflector** è la fonte più completa per la parte internet (vede tutti i
`Talker start/stop` per talkgroup); i **nodi** coprono la parte radio e la
posizione dei mobili sentiti. I nodi sono quindi "sensori" della mappa.

## 5. Architettura proposta

```text
  mobili ──LoRa──► nodi ──internet──► reflector
     │               │                    │
     │ (GPS, tag)    └─ rapporti ─────────┤
     │                                    ▼
     │                          Collettore mappa
     │                     (Station + Transmission)
     │                                    │
     │                     REST /api/volora/*  +  SSE
     │                                    │
     ▼                          ┌─────────┴─────────┐
 App mobile (PWA)           Vista PC           Vista mobile
 modalità offline        (Leaflet + OSM)      (Leaflet + OSM)
```

Scelte principali:

- **Collettore**: nuovo modulo (es. `src/services/volora_map.py`) che
  mantiene in memoria `Station` e le ultime `Transmission`, con TTL breve
  (le tratte spariscono dopo pochi secondi). Può girare sul reflector o su un
  nodo, ed esporre le API tramite l'app Flask esistente.
- **Tempo reale**: **Server-Sent Events** (`/api/volora/stream`) invece di
  polling: più leggero per il mobile, semplice con Flask, passa dietro
  Apache. WebSocket solo se serve il canale bidirezionale.
- **Endpoint**: `GET /api/volora/stations`, `GET /api/volora/recent`,
  `GET /api/volora/stream`; ingestione `POST /api/volora/report` (autenticata,
  per i rapporti dei nodi).
- **Frontend**: **Leaflet** + tile OSM; un solo nucleo JavaScript condiviso e
  due layout (§6). Nessun framework pesante.

## 6. Le due viste

| | Vista PC | Vista mobile |
|---|---|---|
| Layout | mappa a tutto schermo + pannello laterale | mappa a tutto schermo + *bottom sheet* |
| Contenuto | elenco stazioni, registro eventi, filtri (TG, tipo, solo internet), storico/replay | solo stato essenziale: stazione in TX, tratta corrente, legenda |
| Interazione | hover/click, tooltip ricchi | tocco, gesti, bersagli grandi |
| Risorse | animazioni complete | animazioni ridotte, meno aggiornamenti, risparmio batteria |
| Extra | esportazione, più tratte contemporanee | **PWA** installabile, GPS proprio, modalità offline |

Convenzioni grafiche (da validare con gli utenti):

- stazione a riposo: colore neutro per tipo (icona diversa per mobile / nodo /
  reflector);
- stazione in TX: colore acceso + alone pulsante, per la durata della
  trasmissione;
- tratta radio (`rf`): **linea continua**;
- tratta internet: **linea tratteggiata di colore diverso + icona globo**
  sul segmento, e voce "via internet" nella legenda e nel registro;
- il colore non deve essere l'unico segnale (accessibilità): usare anche
  tratteggio e icona.

Nota: una linea retta su mappa è una **rappresentazione logica** (non il
percorso radio reale); va dichiarato in legenda.

## 7. Modalità offline

Scenario: nodi e mobili senza internet (emergenza, zona senza copertura).

1. **Prima** (con internet): l'utente scarica sul telefono il **pacchetto
   mappa della zona** (es. regione/provincia) e lo scarica dall'app.
2. **Durante**: il telefono usa il **proprio GPS** per la propria posizione e
   ascolta via LoRa le trasmissioni/beacon:
   - i **nodi** emettono periodicamente un *beacon/tag* con ID, nome e
     posizione (pochi byte);
   - le trasmissioni portano `src`, `dst`, salti (strategia A);
   - il telefono posiziona sulla mappa chi ha sentito e traccia le tratte.
3. Il telefono **non vede ciò che non sente**: la mappa offline è la
   "vista locale", non quella globale. Va indicato nell'interfaccia
   ("ultimo avvistamento hh:mm").

Formato del pacchetto mappa:

- **raster** (MBTiles/PMTiles di tile OSM): semplice, grande;
- **vettoriale** (PMTiles + MapLibre): molto più piccolo e nitido, ma
  richiede MapLibre invece di Leaflet.

Raccomandazione: partire con **raster limitato per zona e livelli di zoom**
(Leaflet), valutare il vettoriale in una fase successiva. Le dimensioni
vanno misurate su una zona reale (dipendono molto da zoom e area).

**Attenzione alla licenza/politica dei tile**: la *Tile Usage Policy* di
OpenStreetMap **vieta il download massivo/prefetch** dai server
`tile.openstreetmap.org`. Per i pacchetti offline occorre generare i tile da
un estratto OSM (es. Geofabrik) con un proprio server/pipeline, oppure usare
un fornitore che lo consenta. Va sempre mostrata l'attribuzione
«© OpenStreetMap contributors».

Lato app: **Service Worker** + PWA per interfaccia e dati statici; archivio
tile locale (IndexedDB/OPFS o file PMTiles); l'app deve funzionare anche se
il browser blocca l'accesso al GPS in background (limiti iOS/Android: la
mappa è utile con schermo acceso).

## 8. Privacy e sicurezza

- La posizione dei mobili è un dato personale: **opt-in**, con possibilità di
  ridurre la precisione (arrotondamento) o ritardarla.
- Per i radioamatori è prassi pubblicare QTH/locator dei nodi, **non** la
  posizione in tempo reale delle persone: separare i livelli di visibilità
  (pubblico / solo membri / solo offline locale).
- `POST /api/volora/report` richiede autenticazione (token per nodo) e
  limitazione di frequenza; la pagina pubblica è in sola lettura.
- Dati effimeri: tratte con TTL breve, storico opzionale e con retention
  dichiarata.

## 9. Domande aperte (servono per passare dallo studio al progetto)

1. **Pacchetto VoLoRa**: l'intestazione può contenere `src`, `dst`/TG, numero
   di sequenza e lista salti? Qual è la dimensione massima disponibile?
2. **Posizione dei mobili**: chi la invia (il mobile stesso in beacon, o i
   nodi che lo sentono)? Con che frequenza?
3. **Destinatario**: in VoLoRa si trasmette verso una stazione, un gruppo/TG
   o broadcast? Come si mostra una tratta "uno a molti"?
4. **Dove gira il collettore**: sul reflector, su un nodo o su un server
   dedicato? Il reflector è quello SvxReflector standard o è esteso?
5. **Nodi senza GPS**: la posizione è dichiarata a mano (come oggi in
   `node_info.json`)?
6. **Scala**: quante stazioni e quante trasmissioni contemporanee ci si
   aspetta? (condiziona clustering e animazioni)
7. **Visibilità pubblica** della mappa live: sì/no, con quale livello di
   dettaglio?

## 10. Piano a fasi

| Fase | Contenuto | Esito |
|---|---|---|
| 0 | Chiudere le domande del §9, definire il formato dei rapporti | specifica |
| 1 | PoC PC: mappa Leaflet + SSE, dati **simulati**, stazioni fisse da `NodeInfo` | demo in locale |
| 2 | Collettore: ingestione eventi Reflector (`Talker start/stop`) e rapporti dei nodi; tratte + flag internet | mappa live reale |
| 3 | Vista mobile + PWA, GPS del telefono | uso in campo |
| 4 | Modalità offline: beacon dei nodi, pacchetto mappa regionale, ricostruzione locale | funzionamento senza internet |
| 5 | Storico/replay, filtri, privacy avanzata, i18n delle nuove stringhe (6 lingue come il resto del progetto) | rilascio |

Rischi principali: dipendenza dal formato del pacchetto (§9.1), licenza dei
tile offline (§7), precisione/aggiornamento delle posizioni mobili, limiti di
GPS in background su smartphone.

## 11. Raccomandazione

Fare partire subito la **Fase 1 con dati simulati** per validare grafica e
interazione (colori, tratteggio internet, vista mobile) mentre si chiude la
specifica del pacchetto VoLoRa. L'**intestazione con lista dei salti** è la
scelta di protocollo che semplifica di più sia la mappa live sia quella
offline.
