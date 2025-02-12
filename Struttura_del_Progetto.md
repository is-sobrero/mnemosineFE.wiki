# Struttura del Progetto

Il progetto **Mnemosine** è suddiviso in tre principali componenti:

1. **Frontend**: L'interfaccia utente utilizzata dagli operatori sanitari e dagli utenti finali per interagire con il sistema.
2. **Backend**: Il server che gestisce le richieste, elabora i dati e comunica con il database.
3. **Database**: Il sistema di archiviazione dei dati relativi ai test cognitivi, agli utenti e ai risultati.

## [Frontend](Frontend.md)

Il frontend è realizzato utilizzando **Angular con TypeScript** e segue un'architettura modulare per garantire manutenibilità e scalabilità. È suddiviso nelle seguenti sezioni:

- **Componenti**:
  - Strutturati secondo il paradigma **Smart/Dumb Components** per una chiara separazione delle responsabilità.
  - Implementano l'interfaccia grafica, basandosi su **Material Design** e componenti personalizzati.
- **Servizi (Services)**:
  - Gestiscono la comunicazione con il backend tramite **HttpClient**.
  - Forniscono logica di business e gestione dello stato tramite **RxJS**.
- **Moduli (Modules)**:
  - Suddivisione logica in moduli per una migliore organizzazione del codice.
  - Lazy loading per ottimizzare le performance.
- **Routing**:
  - Gestione della navigazione tra le pagine utilizzando **Angular Router**.
  - Implementazione di **Auth Guards** per la protezione delle sezioni riservate agli utenti autenticati.

## [Backend](Backend.md)

Il backend è realizzato con **Node.js** e **Express**, seguendo un'architettura RESTful. Le sue principali sezioni sono:

- **Controller**:
  - Gestiscono le richieste HTTP e la logica di elaborazione dei dati.
  - Implementano validazioni e sanitizzazione degli input.
- **Servizi (Services)**:
  - Strato intermedio tra i controller e il database.
  - Incapsulano la logica di business e il recupero dei dati.
- **Middleware**:
  - Gestisce autenticazione, autorizzazione e logging delle richieste.
  - Implementazione di **JWT (JSON Web Token)** per l'autenticazione degli utenti.
- **WebSocket** (opzionale):
  - Sezione dedicata per la gestione della comunicazione in tempo reale, se necessaria.

## [Database](Database.md)

Il database utilizzato è **MongoDB**, un database NoSQL che garantisce flessibilità nella gestione dei dati. È organizzato nelle seguenti collezioni:

- **Utenti**: Contiene le informazioni relative agli operatori sanitari e ai pazienti.
- **Test Cognitivi**: Archivia i test effettuati, le risposte e i risultati.
- **Storico Valutazioni**: Raccoglie i dati sull’andamento delle capacità cognitive nel tempo.

L'accesso ai dati è gestito tramite **Mongoose**, con modelli definiti per garantire coerenza e validazione.
