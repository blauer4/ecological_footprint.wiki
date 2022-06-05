### Goal
La definizione del Goal dello Sprint è una parte importante svolta grazie alla comunicazione tra il Product Owner e il team. Il corretto sviluppo della metodologia Agile di fatto si baserà su questo obiettivo fissato.

L'obiettivo principale di questo secondo sprint è aggiornare la nostra web-app in modo che sia possibile interagire con altri utenti e visualizzare delle statistiche e classifiche piu' avanzate.
Questo secondo sprint si pone come obiettivo l'implementazione delle user stories che non sono state implementante durante il primo. 
Le feature principali aggiunte in questa fase saranno:
* aggiunta e rimozione di "follow"
* gestione del profilo utente
* visualizzazione statistiche 
* visualizzare classifiche in base ai punteggi dell'impronta ecologica
* visione di tips per migliorare il proprio stile di vita

### Sprint planning
Come per lo sprint 1, lo sprint planning è stata la prima fase verso l'inizio del secondo sprint. Esso ci ha permesso di definire
* Il Goal dello sprint, ovvero quale deve essere il risultato al termine di questo sprint
* Lo Sprint backlog. In questa fase si è passati dal Product backlog generato nelle fasi precedenti allo Sprint backlog. 
* la stima della capacità del team in termini di ore e la conseguente stima della velocità: per questo sprint si è stimato che la velocity del team sia pari al 69% della capacità del team, dato derivante dal focus factor dello sprint 1 (vedi Stima della capacità e della velocity)
* l’orario e il luogo dei daily scrum meeting rimangono invariate rispetto al primo sprint.

Durante l’intero Sprint planning il team non ha subito influenze da parte di persone esterne.

Nello specifico durante lo Sprint planning sono stati trattati i seguenti argomenti:
* perchè questo Sprint è di valore? e qual'è l'importanza di questo Sprint?
La risposta a questa domanda è data dal Goal dello Sprint: il Product Owner con l'aiuto del team propone come il prodotto potrebbe aumentare il suo valore  grazie a questo Sprint. È importante sottolineare come tutto il team collabora per definire il Goal: esso darà una motivazione al valore di questo Sprint.
* cosa si può fare in questo Sprint?
Il team, attraverso la discussione con il Product Owner seleziona le user stories del Product Backlog da includere in questo Sprint. Questa parte può essere impegnativa, tuttavia più si procede con gli Sprint e più il Team conosce le proprie capacità, le proprie performance. 
* come si svolgerà il lavoro scelto?
Ogni user story presa dal Product Backlog viene suddivisa in task, al fine di pianificare al meglio il lavoro necessario per creare un increment che soddisfi la definition of done. Tutto ciò che sarà svolta nello sprint dovrà sottostare alla definition of Done

##### Planning Poker
Come per lo sprint 1, la stima degli story points e' avvenuta tramite planning poker. Riportiamo il documento citato anche per lo sprint 1 aggiornato.
[Planning Poker Spreadsheet](https://docs.google.com/spreadsheets/d/1ZsagHvkEywKgXznf8OtSIWYqqPrmKsQrRjoeUyt-5_g/edit?usp=sharing)

##### Sprint Backlog
Riportiamo il link allo [Spreadsheet Google](https://docs.google.com/spreadsheets/d/1Pf8crqO318V_Xpf3Zlb7GLUxrjg5vzVw1Fmpyg304ME/edit?usp=sharing) contenente lo Sprint Backlog.
Come si evince dal burndown chart, anche per questo secondo il team ha deciso di rimanere sotto la linea dell’andamento ideale per cercare di avere agio nelle fasi finali dello sprint, per eventuali criticità e problemi. Nonostante cio', una user story, select_language, non e' stata portata a compimento. Questo deriva dal fatto che il team ha sottostimato la difficolta' di questa user story, la web-app e' stata compumque sviluppata in lingua inglese per sopperire al problema di compatibilita' linguistica.

##### Stima della capacità e della velocity
Riportiamo per completezza la stima della capacità e delle velocity del team per questo sprint. Si è stimata per questo sprint una capacità totale di 105 ore e una conseguente velocity pari al focus factor dello sprint 1, ovvero il 69.4% di 105 ore che corrispondono a 72 ore. 

| Stima della capacità del gruppo: | 105 ore |
|----------------------------------|---------|
| Stima della velocity del gruppo: | 72 ore  |

### Test cases
La fase di testing e' stata effettuata tramite una metodologia combinata tra, black-box, white box (utilizzando la libreria di supertest) e human testing. 
E' stato fondamentale che il membro del gruppo che ha sviluppato il codice non abbia effettutato esso stesso il testing sulla stessa feature: si presuppone quindi un "controllo incrociato" tra lo sviluppatore e il tester.
Di seguito si riporta la tabella contenente i test cases e gli esiti sia per il testing via codice che human testing, per entrambi gli sprint. 

[Test Cases](https://docs.google.com/spreadsheets/d/1DcSxefStWxsf6fhgjlK89tW7iqbTw079K_4_vfJeV1U/edit#gid=0)

#### Testing con supetest
I testing attraverso la libreria di supertest sono riportati all'interno della repository. Ogni unit test che e' stata eseguita ha dato l'esito atteso. Il testing ha portato alla luce delle vulnerabilita' e dei bug che durante la fase di develop erano state nascoste: i membri del team hanno sistemato di volta in volta il codice per la realizzazione di un prodotto funzionante. 
I test tramite questa libreria si sono concentrati sulle richieste alle API e il controllo del codice restituito da queste.
Al fine di produrre un numero sensato di test cases, ci si e' concentrati su boundary cases e classi di equivalenza: sostanzialemnte si definiscono insiemi di input che possono essere testati simultaneamente quando si suppone che il sistema gestisca la richiesta con lo stesso errore. 
Ad esempio, in fase di registrazione, nel momento in cui un campo risulta obbligatorio ma non compilato viene restutiuto un certo errore ed e' sempre lo stesso per ogni campo: da qui e' possibile realizzare una classe di equivalenza in cui ogni campo risulta vuoto.

#### Human testing
Il testing e' avvenuto anche tramite human testing: in particolare nei casi in cui si verifica l'aggiornamento in tempo reale di alcuni parametri visualizzati a livello di UI, i membri del team hanno verificato che accadesse immedesimandosi nell'utente.


### Sprint review
All’interno dello sprint review si è preso ed analizzato il software, tramite una prova delle funzionalità programmate. L’intento è quello di capire se il software fa quello che dovrebbe fare ed ha delle criticità che vanno successivamente adattate nel prossimo sprint. 
Nella revisione finale a luce della seconda release, si puo' affermare che sono state sviluppate quasi la totalita' delle user stories previste. L'unica user story che non e' stata soddisfatta e' quella che riguarda la scelta della lingua: come specificato sopra, il team ha sottostimato il tempo necessario per implementare questa feature e ha preferito implementare l'applicazione in lingua inglese. 
Anche in fase di develop, sono state modificate alcume API per un corretto e piu' facile sviluppo dell'applicazione:
* per l'utente sono stati aggiunti un campo intero per conservare mano a mano l'impatto totale dell'utente e una losta di id_utente che rappresenta la lista degli utenti "seguiti" dal soggetto.
... ALTRO??

Gli aspetti grfici che sono stati spostati dal primo al secondo sprint come la responsività sono stati portati a termine correttamente: la grafica e' stata adattata anche a schermi ridotti. Di fatto per tutto il processo ha seguito i vari punti del manifesto Agile.


### Product backlog refinement
Il product backlog è stato modificato utilizzando la metodologia dell' `Inspect & Adapt`. Si è ossservato infatti che l'importanza di alcune user stories andava definita diversamente.
Eccetto la user story riguardante la funzionalita' linguistica, tutte le user stories sono state portate a termine. Nonostante questa user story non fosse quella a priorita' minore, e' stata l'unica tralasciata a seguito di un'analisi della sua utilita' nel funzionamento dell'applicazione in conftonto alle altre. Se le user stories 20 e 21 (responsiveness) fossero state traslasciate, sarebbe talvolta stato impedito il corretto utilizzo dell'applicazione o comunque la facilita' di utilizzo. Sviluppando invece l'applicazione in lingua inglese si e' deciso di andare incontro all'utente medio evitando lo sviluppo di quest'ultima feature. 

Il product backlog aggiornato e' dispobibile al seguente link: [Product Backlog aggiornato nella Milestone #6](https://docs.google.com/spreadsheets/d/1N57MU4uEJr6PoL5IYy6poAwqbvZhe2RpSq7b3f1eMp8/edit?usp=sharing)

### Sprint retrospective
I meeting si sono rivelati importanti per il conseguimento della metodologia agile-scrum al fine di rilasciare la seconda e ultima release funzionale. Come per il primo sprint, la dislocazione logistica dei membri del gruppo, ha fatto sì che alcune volte due di noi si trovassero in presenza per lavorare sul progetto, mentre il terzo lavorasse da remoto. Nonostante ciò, grazie all’utilizzo di piattaforme per la comunicazione in tempo reale, ogni membro del gruppo ha lavorato spesso in parallelo con gli altri.

La divisione del numero delle user stories tra il primo e secondo sprint è stata dettata dalla disponibilità dei membri del gruppo: ognuno ha messo in evidenza i propri impegni personali in previsione dei periodi di sprint per riuscire a trovare un equilibrio che permetta la conclusione del progetto nei tempi previsti. Avendo ora concluso il secondo sprint, si nota che la divisione delle user stories e' stata sensata e per lo piu' corretta.

In generale, il gruppo ha lavorato bene seguendo i principi della metodologia agile, non abbiamo rilevato particolari criticità nel conseguimento del progetto: essendo un gruppo di studenti che ha precedentemente lavorato insieme per altri corsi universitari, si apprezza la coesione e l’equilibrio del gruppo, generalmente senza attriti tra i componenti.

