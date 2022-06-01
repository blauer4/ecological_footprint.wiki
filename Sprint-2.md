### Goal
L'obiettivo principale di questo secondo è aggiornare la nostra web-app in mod che sia possibile interagire con altri utenti e visualizzare delle statistiche e classifiche piu' avanzate.
Questo secondo sprint si pone come obiettivo l'implementazione delle user stories che non sono state implementante durante il primo. In particolare la seconda versione dell'app presetera' delle feature social che permetteranno agli utenti di interagire con i conoscenti sapendo il loro username. 
Le feature principali aggiunte in questa fase saranno:
* aggiunta e rimozione di "follow"
* visualizzazione statistiche e classifiche in base ai punteggi dell'impronta ecologica
* visione di tips per migliorare il proprio stile di vita

### Sprint planning => QUESTO E' INVARIATO?
Come per lo sprint 1, lo sprint planning è stata la prima fase verso l'inizio del secondo sprint. Esso ci ha permesso di definire
* Il Goal dello sprint, ovvero quale deve essere il risultato al termine di questo sprint
* Lo Sprint backlog. In questa fase si è passati dal Product backlog generato nelle fasi precedenti allo Sprint backlog. 
* la stima della capacità del team in termini di ore e la conseguente stima della velocità: per questo sprint si è stimato che la velocity del team sia pari al 69% della capacità del team, dato derivante dal focus factor dello sprint 1 (vedi Stima della capacità e della velocity)
* l’orario e il luogo dei daily scrum meeting rimangono invariate rispetto al primo sprint.

Durante l’intero Sprint planning il team non ha subito influenze da parte di persone esterne.

##### Planning Poker
Come per lo sprint 1, la stima degli story points e' avvenuta tramite planning poker. Riportiamo il documento citato anche per lo sprint 1 aggiornato.
[Planning Poker Spreadsheet](https://docs.google.com/spreadsheets/d/1ZsagHvkEywKgXznf8OtSIWYqqPrmKsQrRjoeUyt-5_g/edit?usp=sharing)

##### Sprint Backlog
Riportiamo il link allo [Spreadsheet Google](https://docs.google.com/spreadsheets/d/1Pf8crqO318V_Xpf3Zlb7GLUxrjg5vzVw1Fmpyg304ME/edit?usp=sharing) contenente lo Sprint Backlog.
Come si evince dal burndown chart, il team ha deciso di rimanere sotto la linea dell’andamento ideale per cercare di avere agio nelle fasi finali dello sprint, per eventuali criticità e problemi. Nonostante cio', una user story, select_language, non e' stata portata a compimento. Questo deriva dal fatto che il team ha sottostimato la difficolta' di questa user story, la web-app e' stata compumque svoluppata in lingua inglese per sopperire al problema di compatibilita' linguistica.

##### Stima della capacità e della velocity
Riportiamo inoltre per completezza la stima della capacità e delle velocity del team per questo sprint. Si è stimata per questo sprint una capacità totale di 105 ore e una conseguente velocity pari al focus factor dello sprint 1, ovvero il 69.4% di 105 ore che corrispondono a 72 ore. 

| Stima della capacità del gruppo: | 105 ore |
|----------------------------------|---------|
| Stima della velocity del gruppo: | 72 ore  |

### Test cases
La fase di testing e' stata effettuata tramite una metodologia di black-box (utilizzando la libreria di supertest) e human testing. 
E' stato fondamentale che il membro del gruppo che ha sviluppato il codice non abbia effettutato esso stesso il testing sulla stessa feature: si presuppone quindi un "controllo incrociato" tra lo sviluppatore e il tester.
Di seguito si riporta la tabella contenente i test cases e gli esiti sia per il testing via codice che human testing, per entrambi gli sprint. 
[Test Cases](https://docs.google.com/spreadsheets/d/1DcSxefStWxsf6fhgjlK89tW7iqbTw079K_4_vfJeV1U/edit#gid=0)

#### Testing con supetest
I testing attraverso la libreria di supertest sono riportati all'interno della repository. Ogni unit test che e' stata eseguita ha dato l'esito atteso. Il testing ha portato alla luce delle vulnerabilita' e dei bug che durante la fase di develop erano state nascoste: i membri del team hanno sistemato di volta in volta il codice per la realizzazione di un prodotto funzionante. 
I test tramite questa libreria si sono concentrati sulle richieste alle API e il controllo del codice restituito da queste.
Al fine di produrre un numero sensato di test cases, ci si e' concentrati su boundary cases e classi di equivalenza: sostanzialemnte si definiscono insiemi di input che possono essere testati simultaneamente quando si suppone che il sistema gestisca la richiesta con lo stesso errore. 
Ad esempio, in fase di registrazione, nel momento in cui un campo risulta obbligatorio ma non compilato viene restutiuto un certo errore, ma lo stesso per ogni campo: da qui e' possibile realizzare una classe di equivalenza in cui ogni campo risulta vuoto.

#### Human testing
Il testing e' avvenuto anche tramite human testing: in particolare nei casi in cui si verifica l'aggiornamento in tempo reale di alcuni parametri visualizzati a livello di UI, i membri del team hanno verificato che accadesse immedesimandosi nell'utente.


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

