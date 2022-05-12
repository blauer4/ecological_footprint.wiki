### Organizzazione Repository
La repository verrà organizzata seguendo la seguente struttura:
* `app` conterrà la parte legata all'API RESTful che si vuole implementare
* `static` conterrà file statici dedicati all parte grafica dell'applicazione (UI)
...

### Strategia di branching
La strategia di branching utilizzata seguirà la strategia proposta in aula di "Gitflow":
* Il branch `main` fungerà da branch di rilascio dei prototipi funzionanti al termine di ogni sprint della metodologia SCRUM;
* Il branch `develop` sarà utilizzato per lo sviluppo di codice e di funzionalità "veloci", che non necessitano la creazione di un branch a se stante
* Le nuove feauture di una certa valenza verranno create su un branch `feauture/feauture_name` dove `feauture_name` è il nome della funzionalità che si andrà a sviluppare.

### Product backlog
Riportiamo al seguente link il documento della [Milestone #4](https://drive.google.com/file/d/1PyDmLvyMe5ISplnIVEe_-ZJkiGFC1W65/view?usp=sharing)

### Definizione di "Done"
* codice commentato e ben documentato
* codice presente sulla repository remota di GitHub
* nominazione di funzioni e variabili coerenti e comprensibili 
* codice pulito da eventuali codice di debugging
* il codice deve essere committato sul branch corretto
* test di accettazione eseguiti senza errori
* revisione di un altro membro del team
