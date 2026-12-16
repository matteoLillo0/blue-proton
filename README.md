# Blue Proton Init.

Blue Proton Init. è un progetto sperimentale di monitoraggio del bestiame basato su visione artificiale. L'idea è che tutta l'elaborazione avvenga in locale, su una piccola scheda edge installata in stalla, senza dipendere dal cloud né da una connessione internet.

## Obiettivo

Il sistema osserva un ambiente con circa venti animali tramite una camera e ricava informazioni utili all'allevatore, come il numero di capi presenti e il tempo che trascorrono nelle diverse zone (per esempio vicino alla mangiatoia o in area di riposo). Nelle versioni successive sono previsti il riconoscimento del singolo animale e il monitoraggio di indicatori sullo stato di salute.

## Architettura

Il sistema è organizzato come una pipeline di moduli indipendenti, che comunicano tra loro solo tramite dati ben definiti:

```
Camera → Rilevamento → Tracking → Statistiche → JSON → Server → Dashboard
```

- **Acquisizione:** legge i frame da una camera USB.
- **Rilevamento:** un modello di object detection individua gli animali in ogni frame.
- **Tracking:** assegna un identificativo stabile a ogni animale tra frame consecutivi.
- **Statistiche:** calcola conteggi e tempi di permanenza per zona.
- **Scambio dati:** i risultati vengono scritti in un file JSON in modo atomico, così chi legge non incontra mai un file scritto a metà.
- **Server e dashboard:** un piccolo web server locale espone i dati a un'interfaccia web che si aggiorna in tempo reale.

Tenere i moduli separati permette di sviluppare e testare ciascuna parte in modo autonomo e di sostituire un componente (per esempio il modello di rilevamento) senza modificare il resto.

## Tecnologie

| Area | Tecnologie |
|---|---|
| Elaborazione sull'edge | C++17, OpenCV, TensorFlow Lite |
| Addestramento del modello | Python, PyTorch, Ultralytics YOLO |
| Server locale | Python (FastAPI o Flask) |
| Dashboard | HTML, CSS, JavaScript |
| Build | CMake |

## Struttura del repository

```
edge/        Elaborazione sul dispositivo (C++)
ml/          Addestramento ed esportazione del modello
server/      Web server locale
dashboard/   Interfaccia web
docs/        Documentazione e specifiche dei dati scambiati
```

## Stato

Il progetto è in fase iniziale di sviluppo. L'architettura e le interfacce tra i moduli sono definite, mentre l'implementazione dei singoli componenti e la validazione su hardware reale sono in corso.
