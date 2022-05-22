### Organizzazione Repository
La repository verrà organizzata seguendo la seguente struttura:
* `app` : la parte legata all'API RESTful 
  * `app/models` : modelli per l'interazione con il database MongoDB 
* `static` : file statici dedicati all parte grafica dell'applicazione (UI)
  * `static/private_area` : file statici dedicati all'area riservata dell'applicazione, singola per ogni utente
  * `static/authentication` : file statici accessibili dall'utente non autenticato
  * `static/img` : immagini grafiche dell'applicazione
* `.env` : file contenente le dichiarazioni di variabili necessarie per l'avvio corretto dell'applicazione
* `.env.example` : template da utilizzare come base per la scrittura del file `.env`
* `oas3.yaml` : la documentazione dell'API Rest scritta utilizzando Swagger e OpenAPI

### Strategia di branching
La strategia di branching utilizzata seguirà la strategia proposta in aula di "Gitflow":
* Il branch `main` fungerà da branch di rilascio dei prototipi funzionanti al termine di ogni sprint della metodologia SCRUM;
* Il branch `develop` sarà utilizzato per lo sviluppo di codice e di funzionalità "veloci", che non necessitano la creazione di un branch a se stante
* Le nuove feauture di una certa valenza verranno create su un branch `feauture/feauture_name` dove `feauture_name` è il nome della funzionalità che si andrà a sviluppare.

##### Branch
Per completezza riportiamo la descrizione di tutti i branch utilizzati durante la stesura di questo progetto
* `main` : branch principale dedicato unicamente al rilascio di prototipi funzionanti al termine di ogni sprint
* `develop` : dedicato allo sviluppo di codice che vista la valenza non necessità di un branch dedicato. Questo branch servirà per fare i merge delle varie feature (ogni feature farà merge col branch develop) 
* `feauture/login` : branch dedicato alla scrittura della parte riguardante l'accesso all'API rest tramite JSON Web Token. Questo branch è relativo alla user story dal nome `private_area_login`
* `feauture/loginUI` : branch utilizzato per la scrittura della parte grafica della WebApp con le varie pagine di accesso e di autenticazione
* `feauture/logout` : branch dedicato allo sviluppo delle task per la user story dal nome `logout`
* `feauture/anonymous_stats` : branch utilizzato per lo sviluppo delle task per la user story `anonymous_stats`
* `feauture/input_sanitization` : branch dedicato alle task di filtraggio dell'input `input sanitization` presenti nelle varie  user stories dedicate all'aggiunta di nuove attività o di nuovi prodotti 
* `feauture/list_activities` : branch utilizzato per lo sviluppo delle task legate all'API Rest della user story `list_activities`
* `feauture/listActivity_UI` : sviluppo grafico delle pagine dedicate al listaggio delle attività (Pagina Stats della WebApp)
* `feauture/transport_activity` : branch utilizzato per lo sviluppo delle task per la user story `transport_insertion` per le gestione e l'aggiunta di nuove attività di tipo trasport al sistema
* `feauture/garbage_activity` : branch utilizzato per lo sviluppo delle task per la user story `garbage_insertion` per le gestione e l'aggiunta di nuove attività di tipo garbage al sistema
* `feauture/product_insertion` : branch utilizzato per lo sviluppo delle task per la user story `product_insertion` per le gestione e l'aggiunta di nuove attività di tipo prodotto al sistema
* `feauture/remove_activity` : questo branch incapsula tutte le task relative alla user story dal nome `remove_activity`, le qual gestiscono la rimozione delle attività inserite da un utente
* `feauture/add_activity_ui` : branch dedicato allo sviluppo grafico della pagina utilizzata per l'inserimento delle attività di tipo `product`, `garbage` e `transport`
* `feauture/new_food_insertion` : branch relativo alle task della user story `new_food_insertion`
* `feauture/vehicles` : branch utilizzato per la scrittura dell'API Rest per il solo listaggio dei veicoli presenti nel sistema
* `feauture/materials` : branch utilizzato per la scrittura dell'API Rest per il solo listaggio dei tipi di immondizia presenti nel sistema

##### Conclusioni strategia di branching
La strategia di branching utilizzata ci ha permesso di avere il pieno controllo della repository in un clima di sviluppo basato sulla metodologia SCRUM: la gestione dei conflitti che spesso possono crearsi nell'aggiunta di commit da più membri del team ci è risultata alquanto semplice per via dell'utilizzo di questa strategia. 

A conferma del fatto che questa strategia di branching è andata a buon fine permettendo la gestione pulita ed ordinata del codice è il `Network Chart` presente nella [repository GitHub](https://github.com/Lollixzc/ecological_footprint/network). Esso ci permette di visualizzare in maniera immediata la strategia di branching adottata. Quello che possiamo osservare da tale grafico è la presenza di un branch `develop` pulito e a linea retta, dove poi tutti gli altri branch del tipo `feauture/<feaure_name>` vanno ad incontrarsi (merge in develop). 
Infine al termine di questo sprint vediamo che il branch `master` contiene un solo commit dedicato al merge di tutte le funzionalità sviluppate presenti su `develop`. Esso corrisponde al rilascio del primo prototipo funzionante della nostra applicazione: la versione 1.


### Product backlog
* Riportiamo al seguente link il documento della [Milestone #4](https://drive.google.com/file/d/1PyDmLvyMe5ISplnIVEe_-ZJkiGFC1W65/view?usp=sharing)
* Il product backlog all'inizio della Milestone #5 ha subito delle variazioni come descritto nella sezione Product Backlog refinement. Riportiamo al seguente link della [Milestone #4 aggiornata](https://drive.google.com/file/d/1jG9OxkBYk2fvQrEMYWVdRI9xg0OpXimr/view?usp=sharing) all'inizio della Milestone #5.

### Definizione di "Done"
* codice commentato e ben documentato
* codice presente sulla repository remota di GitHub
* nominazione di funzioni e variabili coerenti e comprensibili 
* codice pulito da eventuali codice di debugging
* il codice deve essere committato sul branch corretto
* i test vengono eseguiti senza errori
* revisione di un altro membro del team
