### Deploy
#### Diagramma infrastrutturale
![structural_diagram](https://user-images.githubusercontent.com/56732985/171873413-67f4f863-d349-4115-b7ae-eaa0dfc94aac.png)
Il nostro sito si è attenuto alla struttura proposta in sede di lezione. Il framework di riferimento per lo sviluppo della UI è stato scelto in bootstrap per via delle semplicità ed immediatezza di utilizzo, ed anche perché le pagine create sono state create tutte staticamente, visto la modesta quantità di pagine prodotte. Inoltre bootstrap offre un supporto per la responsività "out of the box", facilitando il lavoro ai sviluppatori. 
Per quanto riguarda lo sviluppo del web-service si è utilizzato node.Js, come indicato a lezione, collegandolo ad un database mongoDB.
#### CI/CD 
Per la realizzazione di questo progetto, a completamento della metodologia Agile e Scrum, e' stata utilizzata la pratica di CI/CD, ovvero _contiuous integration_ e _continuous delivery_. La combinazione di queste pratiche permette forza la coesistenza tra sviluppo, testing e deployment, facendo si' che possa essere rilasciato un prodotto funzionale anche se solamente parziale. La combinazione tra CI e CD permette anche di avere un controllo piu' ampio del prodotto, collaborando all'individuazione di vulnerabilita' o bug che potrebbero mettere in crisi il sistema se scoperti tardivamente.

Per la realizzazione della parte di CI, **abbiamo utilizzato questa repository di GitHub con le corrispondenti Github Action** in cui ogni componente ha collaborato attivamente. 

Per la fase di CD, si e' deciso di utilizzare _Heroku_, ovvero un Cloud Application Platform che permette a noi sviluppatori di creare, utilizzare e rendere disponibili applicazione web interamente su cloud. Si rimanda paragrafo "Deployment e dettagli accesso" per il link di Heroku utilizzato per il deploy della nostra applicazione e per le informazioni per l'utilizzo.

#### Stack tecnologico utilizzato
Nell'applicazione si sono utilizzate le seguenti tecnologie:
- Backend:
  - **Node.JS** con i seguenti pacchetti utilizzati:
    - Mongoose: per comunicare con mongoDB tramite Node.JS in modo semplificato
    - ExpressJS: per fare routing delle api in modo semplice
    - Jest: per il testing dell'applicazione
    - Supertest: per il testing dell'applicazione
    - Cookie-parser: per la gestione dei cookie facilitata
    - Dotenv: per la configurazione delle variabili globali del web-service
    - Swagger-jsdoc: per la documentazione
    - Swagger-ui-express: per la grafica della documentazione swagger
    - Jsonwebtoken: per la gestione della autenticazione
  - **MongoDB** come database
  - **Heroku** come piattaforma di deploy finale
- Frontend:
  - **Bootstrap** v5.1.3 per una grafica semplificata

### Conclusioni
Alla conclusione del secondo sprint e dell'intero progetto, possiamo dire di avere imparato a utilizzare la metodologia agile in collaborazione al metodo scrum e sono stati colti a pieno i punti di forza di tale combinazione. 
Di seguito alcune considerazioni sul progetto. 

Il progetto era stato pensato per ottenere, a partire da azioni quotidiane, un valore di riferimento di impatto ambientale per ogni singolo utente e rapportarlo con quello di conoscenti e quello di tutti gli utenti. Essendo il progetto improntato ad un ambito didattico, il calcolo effettivo dell'impronta ecologica non e' stato implementato utilizzando dati reali: per quanto riguarda l'impatto di un prodotto alimentare sono stati creati randomicamente dei numeri in un range da 1 a 20, per quanto riguarda invece trasporti e rifiuti - dal momento che sono rappresentati da una quantita' finita di valori da noi scelti - sono stati attribuiti valori di impatto sensati e coerenti con il senso comune. Nessuno di questi dati deriva da ricerche approfondite o dati reali. 
Questo progetto presuppone quindi di essere portato a compimento qualora di decidesse di integrare dati reali a quelli inseriti nell'applicazione: questa porzione di lavoro non e' stata portata avanti dal team per ragioni correlate alle tempistiche di consegna del progetto e di competenze nell'ambito.