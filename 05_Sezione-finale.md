# Deploy
## Diagramma infrastrutturale

Il nostro sito si è attenuto alla struttura proposta in sede di lezione. Da un punto di vista della parte server side e la parte client side, riportiamo il seguente diagramma che rappresenta come client e infrastruttura server comunicano. 
Nel diagramma è visibile come il client  comunica con la Web App:
* Il client comunica con l'API scambiando informazioni in formato JSON. 
* Il client comunica con l'interfaccia grafica dell'applicazione inviando delle richieste standard per le API RESTful, tra queste riportiamo `GET`, `POST`, `PUT` e `DELETE`. L'interfaccia grafica risponde all'utente con una pagina HTML.

Da un punto di vista Server side, abbiamo che:
* la parte grafica dell'applicazione comunica direttamente con l'API, utilizzando un'interfaccia JSON e delle richieste HTTP
* il Web Service, corrispondente agli endpoint dell'API, implementa uno Stack tecnologico basato su Node JS, sfruttando librerie Express e Mongoose. L'API comunica infine con il Database Mongo DB utilizzando la libreria Mongoose.
* il database contenente tutte le informazioni del sistema comunica infine con il Web service

![Blank diagram(1)](https://user-images.githubusercontent.com/15068390/172180323-ecbea5f1-5e45-43f5-ad9f-3ce039c9188c.png)

## Diagramma dei componenti server
L'architettura Server che si è deciso di utilizzare non è dislocata su un uninco server. Le varie componenti della parte Server-Side del diagramma sopra sono dislocate su macchine distinte. Vediamo in particolare dal diagramma sotto che :
* la parte di API si trova assieme all'implementazione dell'interfaccia grafica, su una macchina offerta dalla piattaforma cloud di Heroku;
* il database MongoDB è memorizzato in cloud su una macchina fornita dal servizo di database cloud Atlas 
* la parte di Continuous integration e Continuous Deploy è eseguita in cloud su una macchina docker basata su Ubuntu offerta da GitHub. Questo permette di eseguire un deploy fittizio sulla macchina Ubuntu offerta da GitHub e dopo i test eseguire il deploy su Heroku.
  
![Blank diagram](https://user-images.githubusercontent.com/15068390/172180118-c474571a-78a0-4c14-9c69-5be87e607c97.png)

## CI/CD 
Per la realizzazione di questo progetto, a completamento della metodologia Agile e Scrum, e' stata utilizzata la pratica di CI/CD, ovvero _continuous integration_ e _continuous delivery_. La combinazione di queste pratiche permette forza la coesistenza tra sviluppo, testing e deployment, facendo si' che possa essere rilasciato un prodotto funzionale anche se solamente parziale. La combinazione tra CI e CD permette anche di avere un controllo piu' ampio del prodotto, collaborando all'individuazione di vulnerabilita' o bug che potrebbero mettere in crisi il sistema se scoperti tardivamente.

Per la realizzazione della parte di CI, **abbiamo utilizzato questa repository di GitHub con una corrispondente Github Action** in cui ogni componente ha collaborato attivamente. 

Per la fase di CD, si e' deciso di utilizzare _Heroku_, ovvero un Cloud Application Platform che permette a noi sviluppatori di creare, utilizzare e rendere disponibili applicazione web interamente su cloud. 

## Stack tecnologico utilizzato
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

# Versioning
Al fine di garantire un corretto versioneamento dell’API, è stata rilasciata nel primo Sprint una versione 1 del prodotto. Questo è stato possibile grazie alla possibilità di utilizzare delle etichette (Tag) su GitHub. Al termine di questo Sprint è invece stato rilasciato il prodotto finale sotto il Tag v2. Riportiamo il [link alle due Release effettuate](https://github.com/Lollixzc/ecological_footprint/releases).

# Conclusioni
Alla conclusione del secondo sprint e dell'intero progetto, possiamo dire di avere imparato a utilizzare la metodologia agile in collaborazione al metodo scrum e sono stati colti a pieno i punti di forza di tale combinazione. 
Di seguito alcune considerazioni sul progetto. 

Il progetto era stato pensato per ottenere, a partire da azioni quotidiane, un valore di riferimento di impatto ambientale per ogni singolo utente e rapportarlo con quello di conoscenti e quello di tutti gli utenti. Essendo il progetto improntato ad un ambito didattico, il calcolo effettivo dell'impronta ecologica non e' stato implementato utilizzando dati reali: per quanto riguarda l'impatto di un prodotto alimentare sono stati creati randomicamente dei numeri in un range da 1 a 20, per quanto riguarda invece trasporti e rifiuti - dal momento che sono rappresentati da una quantita' finita di valori da noi scelti - sono stati attribuiti valori di impatto sensati e coerenti con il senso comune. Nessuno di questi dati deriva da ricerche approfondite o dati reali. 
Questo progetto presuppone quindi di essere portato a compimento qualora di decidesse di integrare dati reali a quelli inseriti nell'applicazione: questa porzione di lavoro non e' stata portata avanti dal team per ragioni correlate alle tempistiche di consegna del progetto e di competenze nell'ambito.