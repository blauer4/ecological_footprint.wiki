### Goal
L'obiettivo principale del primo sprint è ottenere una web-app di base che permetta di calcolare in modo basilare l'impatto giornaliero del singolo utente.
Questo secondo sprint si pone come obiettivo l'implementazione delle user stories che non sono state implementante durante il primo sprint. In particolare la seconda versione dell'app presetera' delle feature social che permetteranno agli utenti di interagire con i conoscenti sapendo il loro username. 
Le feature principali aggiunte in questa fase saranno:
* aggiunta e rimozione di "follow"
* rimozione dei "follower"
* visualizzazione statistiche e classifiche in base ai punteggi dell'impronta ecologica
* visione di popup dedicati ai tips per migliorare il proprio stile di vita

### Sprint planning => QUESTO E' INVARIATO?
Lo sprint planning è stata la prima fase verso l'inizio del secondo sprint. Esso ci ha permesso di definire
* Il Goal dello sprint, ovvero quale deve essere il risultato al termine di questo sprint
* Lo Sprint backlog. In questa fase si è passati dal Product backlog generato nelle fasi precedenti allo Sprint backlog. 
  * il Product owner impersonato da un membro del team ha descritto una user story alla volta
  * Il team al termine della descrizione del Product owner ha posto delle domande riguardanti le user story, al fine di rimuovere ogni briciolo di ambiguità.
  * Sfruttando la tecnica del Planning Poker ogni membro fornisce una stima in story points
  * Le stime vengono discusse dai membri del team, fornendo delle motivazioni valide che portano al consenso dell’intero team
  * Raggiunto il consenso si è proceduto ad analizzare le user stories successive.
* la stima della capacità del team in termini di ore e la conseguente stima della velocità: per questo sprint si è stimato che la velocity del team sia pari al 70% della capacità del team
  * la stima delle singole task è effettuata in termini di ore sfruttando le metodologia `Commitment-driven`
* l’orario e il luogo dei daily scrum meeting 

Durante l’intero Sprint planning il team non ha subito influenze da parte di persone esterne.

##### Planning Poker
Riportiamo nella seguente tabella le stime in story points per la colonna “Estimate” del Product Backlog. Tali stime sono state eseguite sfruttando la tecnica del Planning Poker, dove ogni membro ha messo sul tavolo una carta coperta contenente la propria idea di story points da assegnare ad ogni user stories. Dopo aver scoperto le carte per ogni user story i membri del gruppo hanno cercato di esporre uno alla volta le motivazioni dietro ad ogni stima, per poi giungere ad un compromesso comune. Il risultato dell’applicazione del Planning Poker è visibile nella seguente tabella.

[Planning Poker Spreadsheet](https://docs.google.com/spreadsheets/d/1ZsagHvkEywKgXznf8OtSIWYqqPrmKsQrRjoeUyt-5_g/edit?usp=sharing)

##### Sprint Backlog
Riportiamo il link allo [Spreadsheet Google](https://www.youtube.com/watch?v=dQw4w9WgXcQ) contenente lo Sprint Backlog.
Come si evince dal burndown chart, il team ha deciso di rimanere sotto la linea dell’andamento ideale per cercare di avere agio nelle fasi finali dello sprint, per eventuali criticità e problemi.

##### Stima della capacità e della velocity
Riportiamo inoltre per completezza la stima della capacità e delle velocity del team per questo sprint. Si è stimata per questo sprint una capacità totale di 105 ore e una conseguente velocity pari al fosuc factor dello sprint 1, ovvero il 69.4% di 105 ore, ovvero 72 ore. 

| Stima della capacità del gruppo: | 105 ore |
|----------------------------------|---------|
| Stima della velocity del gruppo: | 72 ore  |

### Test cases
HUMAN TESTING
TESTING DI una feature fatta da un altro membro del team
Boundary cases analysis e classi di equivalenza
Si è deciso di utilizzare una tecnica del tipo black-box: in questo scenario non ci si concentra sul codice scritto (si cerca di “dimenticare” il funzionamento del programma in se’), bensì si prende il prodotto e si vanno a testare i casi limite in cui il prodotto non si comporta come ci si aspetta. La chiave di questa metodologia è testare tutti i possibili input in modo esaustivo, in particolare si definisce un numero finito di partizioni di equivalenza che possono andare a rappresentare la totalità degli input che si prendono in considerazione.

Si riporta di seguito il link al documento con i [Test cases](https://www.youtube.com/watch?v=dQw4w9WgXcQ).

### Sprint review
All’interno dello sprint review si è preso ed analizzato il software, tramite una prova delle funzionalità programmate. L’intento è quello di capire se il software fa quello che dovrebbe fare ed ha delle criticità che vanno successivamente adattate nel prossimo sprint. 
Nella revisione del software si è notato che alcune scelte potevano essere semplificate per avere un controllo più semplice dell’inserimento degli input. 
Si è scelto durante lo sprint di spostare alcune user stories per favorirne altre in modo da avere un prodotto utilizzabile per la fine del primo sprint. 
Ad esempio si è preferito evitare alcuni aspetti grafici come la responsività per il prossimo sprint, in modo da concentrarsi più sulle funzionalità del backend. La grafica è stata quindi pensata solo per uno schermo grande in questo sprint, per poi andare ad adattarla nello sprint finale. Di fatto per tutto il processo ha seguito i vari punti del manifesto Agile. In particolare vista l’ultima scelta di rimandare alcuni aspetti e funzionalità al prossimo sprint è stata dettata dalla stima della capacità e conseguente velocity del team, ma anche dal seguente punto del manifesto Agile: “Individuals and interactions over processes and tools”


### Product backlog refinement
Il product backlog è stato modificato utilizzando la metodologia dell' `Inspect & Adapt`. Si è ossservato infatti che l'importanza di alcune user stories andava definita diversamente.
Al fine di rispettare gli obiettivi che ci siamo dati per questo primo sprint, si è deciso di diminuire l'importanza di alcune user stories:
* quelle riguardanti l'_interazione tra gli utenti_. Questo permetterà di sviluppare una release di base di _Ecological Footprint_ che avrà come primo obiettivo il calcolo personale dell'impatto ambientale;
* l'_aspetto social_ della web app verrà implementata in un secondo momento;
* in linea con il Goal che ci siamo dati, anche l'importanza della _modifica del profilo_ è stata diminuita per dare più rilievo alle funzionalità di base che permettono il calcolo dell'impronta ecologica. 

Tali modifiche sono visualizzabili nel [Product Backlog aggiornato nella Milestone #6](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

### Sprint retrospective
I meeting si sono rivelati importanti per il conseguimento della metodologia agile-scrum al fine di rilasciare la prima release funzionale. La dislocazione logistica dei membri del gruppo, ha fatto sì che alcune volte due di noi si trovassero in presenza per lavorare sul progetto, mentre il terzo lavorasse da remoto. Nonostante ciò, grazie all’utilizzo di piattaforme per la comunicazione in tempo reale, ogni membro del gruppo ha lavorato sempre in parallelo con gli altri.

La divisione del numero delle user stories tra il primo e secondo sprint è stata dettata dalla disponibilità dei membri del gruppo: ognuno ha messo in evidenza i propri impegni personali in previsione dei periodi di sprint per riuscire a trovare un equilibrio che permetta la conclusione del progetto nei tempi previsti.

In generale, il gruppo ha lavorato bene seguendo i principi della metodologia agile, non abbiamo rilevato particolari criticità nel conseguimento del progetto: essendo un gruppo di studenti che ha precedentemente lavorato insieme per altri corsi universitari, si apprezza la coesione e l’equilibrio del gruppo, generalmente senza attriti tra i componenti.

