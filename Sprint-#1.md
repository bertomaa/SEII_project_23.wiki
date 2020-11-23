[Backlog](https://docs.google.com/spreadsheets/d/144XcKJtVAqimjfUAFEYvb-b-hZcHryZa6040GKYGK9s/edit?usp=sharing)

## Obiettivi:
Questo primo Sprint si concentrerà prevalentemente sullo sviluppo del lato back-end di Easy Movies.

## Definition of "done":
Entro la fine di questo sprint vorremmo aver completato la definizione, implementazione e documentazione delle API che dovranno ritornare dati reali e pronti per il deploy. Inoltre è importante che tutte le API siano testate e che funzionino correttamente. Alla fine dello sprint ci sarà una fase di review interna al gruppo che sarà visibile all'inizio dello sprint #2.

## Organizzazione back end:
### Strategia di branching
* Feature branching
### Organizzazione del codice
* Abbiamo inserito tutto il codice relativo al back end nella cartella `EasyMovies-node_server` e useremo la stessa procedura per il front end in modo da poter inserire entrambi nella stessa repo.
* Nella cartella `EasyMovies-node_server` è presente la root del server node, al cui interno vi è la cartella `src` con il codice suddivisa in: 
  - `api`: gestione di primo livello delle richieste alle API
  - `libs`: metodi comuni utilizzati in più parti dell'applicazione
  - `tests`: funzioni di test
