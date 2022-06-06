### Goal
La definizione del Goal dello Sprint è una parte importante svolta grazie alla comunicazione tra il Product Owner e il team. Il corretto sviluppo della metodologia Agile di fatto si baserà su questo obiettivo fissato.

L'obiettivo principale di questo secondo sprint è aggiornare la nostra web-app in modo che sia possibile interagire con altri utenti, visualizzare statistiche e classifiche più avanzate.
Questo secondo sprint si pone come obiettivo l'implementazione delle user stories che non sono state implementate durante il primo. 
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
* il team ha discusso circa l'utilità della user story `select_language` e ha deciso di tralasciarla utilizzando invece un frontend interamente in lingua inglese.

##### Planning Poker
Effettuare delle stime è sempre molto critico in quanto ogni stima che ogni membro del team propone, potrebbe impattare qualcun altro. È quindi importante saper effettuare delle stime corrette e ben giustificate. Fornire un numero in story points per una stima è semplice, giustificarla è un po' più difficile. Per questo come per lo Sprint 1, la stima degli story points è avvenuta tramite la tecnica del planning poker. Ogni membro del gruppo, senza subire influenze da nessun altro, ha fornito una stima in story points. Al termine di questa fase, ogni membro del team ha mostrato la propria stima, fornendo della giustificazioni. Alla fine il team dopo un'attenta discussione eseguita su ogni user story, è giunto ad un compromesso: la stima in story points della user story. Durante questa fase il Product owner risponde alle domande del team, fornendo chiarimenti a tutti i dubbi sulle singole user stories. La metodologia Agile mira ad evitare di lasciare scoperti dubbi.

Riportiamo nella seguente tabella stime dei singoli membri del team, aggiornato allo Sprint 2. 
| Id | User Story           | Compromesso | Vittoria | Fabrizio | Laurence |
| -- | -------------------- | ----------- | -------- | -------- | -------- |
| 1  | impact\_calc         | 1           | 1        | 1        | 0.5      |
| 2  | private\_area\_login | 40          | 20       | 40       | 40       |
| 3  | logout               | 2           | 2        | 5        | 8        |
| 4  | food\_insertion      | 13          | 20       | 13       | 8        |
| 5  | find\_food\_item     | 8           | 8        | 20       | 8        |
| 6  | garbage\_insertion   | 13          | 20       | 13       | 8        |
| 7  | transport\_insertion | 5           | 13       | 5        | 8        |
| 8  | remove\_activity     | 5           | 5        | 5        | 2        |
| 9  | list\_activities     | 20          | 20       | 8        | 20       |
| 10 | anonymous\_stats     | 40          | 20       | 40       | 20       |
| 11 | new\_food\_insertion | 5           | 3        | 8        | 20       |
| 12 | follow\_user         | 13          | 13       | 20       | 40       |
| 13 | unfollow\_user       | 13          | 8        | 13       | 13       |
| 14 | user\_profile        | 20          | 20       | 8        | 13       |
| ~~15~~ | ~~select\_language~~     | ~~5~~           | ~~8~~        | ~~5~~        | ~~3~~        |
| 16 | global\_stats        | 8           | 13       | 3        | 13       |
| 17 | login\_ nf3          | 20          | 20       | 8        | 5        |
| 18 | followers\_stats     | 40          | 40       | 2        | 40       |
| 19 | tips                 | 3           | 8        | 2        | 13       |
| 20 | responsiveness\_nf1  | 100         | ?        | 100      | 100      |
| 21 | responsiveness\_nf2  | 40          | ?        | 40       | 40       |

##### Sprint Backlog
Riportiamo il link allo [Spreadsheet Google](https://docs.google.com/spreadsheets/d/1Pf8crqO318V_Xpf3Zlb7GLUxrjg5vzVw1Fmpyg304ME/edit?usp=sharing) contenente lo Sprint Backlog.
Come si evince dal burndown chart, anche per questo secondo il team ha deciso di rimanere sotto la linea dell’andamento ideale per cercare di avere agio nelle fasi finali dello sprint, per eventuali criticità e problemi. Nonostante ciò, una user story, select_language, non è stata portata a compimento. Questo deriva dal fatto che il team ha sovrastimato l'importanza di questa user story, la web-app è stata comunque sviluppata in lingua inglese per sopperire al problema di compatibilità linguistica.

##### Stima della capacità e della velocity
Riportiamo per completezza la stima della capacità e delle velocity del team per questo sprint. Si è stimata per questo sprint una capacità totale di 150 ore e una conseguente velocity pari al focus factor dello sprint 1, ovvero il 69.4% di 150 ore che corrispondono a 104 ore. 

| Stima della capacità del gruppo: | 150 ore |
|----------------------------------|---------|
| Stima della velocity del gruppo: | 104 ore |

### Test cases
La fase di testing è stata effettuata tramite una metodologia combinata tra, black-box, white box (utilizzando la libreria di supertest) e human testing. 
È stato fondamentale che il membro del gruppo che ha sviluppato il codice non abbia effettutato esso stesso il testing sulla stessa feature: si presuppone quindi un "controllo incrociato" tra lo sviluppatore e il tester.
Di seguito si riporta la tabella contenente i test cases e gli esiti sia per il testing via codice che human testing, per entrambi gli sprint. 

[Test Cases](https://docs.google.com/spreadsheets/d/1DcSxefStWxsf6fhgjlK89tW7iqbTw079K_4_vfJeV1U/edit#gid=0)

#### Testing con supertest
I testing attraverso la libreria di supertest sono riportati all'interno della repository. Ogni unit test che è stata eseguita ha dato l'esito atteso. Il testing ha portato alla luce delle vulnerabilità e dei bug che durante la fase di develop erano state nascoste: i membri del team hanno sistemato di volta in volta il codice per la realizzazione di un prodotto funzionante. 
I test tramite questa libreria si sono concentrati sulle richieste alle API e il controllo del codice restituito da queste.
Al fine di produrre un numero sensato di test cases, ci si è concentrati su boundary cases e classi di equivalenza: sostanzialmente si definiscono insiemi di input che possono essere testati simultaneamente quando si suppone che il sistema gestisca la richiesta con lo stesso errore. 
Ad esempio, in fase di registrazione, nel momento in cui un campo risulta obbligatorio ma non compilato viene restituito un certo errore ed è sempre lo stesso per ogni campo: da qui è possibile realizzare una classe di equivalenza in cui ogni campo risulta vuoto.

#### Human testing
Il testing è avvenuto anche tramite human testing: in particolare nei casi in cui si verifica l'aggiornamento in tempo reale di alcuni parametri visualizzati a livello di web service, i membri del team hanno verificato che accadesse immedesimandosi nell'utente. È stato importante passare attraverso una fase di Human testing al fine di migliorare la qualità e l'affidabilità del prodotto finale. Il computer testing, confrontato allo Human testing non riesce a considerate tutte le casistiche possibili di test da effettuare: proprio per questo è stato utilizzato nella fase di testing del nostro progetto.

### Sprint review
All’interno dello sprint review si è preso ed analizzato il software, tramite una prova delle funzionalità programmate. L’intento è quello di capire se il software fa quello che dovrebbe fare ed ha delle criticità che vanno successivamente adattate nel prossimo sprint. Lo Scrum Team mostra in questa fase il risultato del proprio lavoro agli stakeholder e discute l'avanzamento verso il Product Goal. In questa fase si passa in rassegna il lavoro portato al termine durante lo Sprint.

Nella revisione finale a luce della seconda release, si può affermare che sono state sviluppate quasi la totalità delle user stories previste. L'unica user story che non è stata soddisfatta è quella che riguarda la scelta della lingua: come specificato sopra, il team ha sovrastimato l'importanza di questa feature e ha preferito implementare l'applicazione in lingua inglese. 
Anche in fase di sviluppo, sono state modificate alcune API per un corretto e più facile sviluppo dell'applicazione:
* per l'utente sono stati aggiunti un campo intero per conservare mano a mano l'impatto totale dell'utente e una lista di id_utente che rappresenta la lista degli utenti "seguiti" dal soggetto.

Per garantire la compatibilità con la vecchia versione risultato del primo Sprint, sono stati mantenuti gli endpoint riguardanti la versione 1. Gli aspetti grafici che sono stati spostati dal primo al secondo sprint come la responsività sono stati portati a termine correttamente: la grafica è stata adattata anche a schermi ridotti. Di fatto per tutto il processo sono stati seguiti i vari punti del manifesto Agile.

È da notare che il goal dello sprint è stato raggiunto: la parte principale di creazione di un social network integrato nella Web App è stata completata, infatti con il termine di questo sprint l’utente può creare una sorta di interazione con altri membri della piattaforma. La gestione del profilo e la visualizzazione dei dati statistici sono state inoltre portate a termine, garantendo sempre la responsività del sistema. Col termine dello sprint e il rilascio della versione 2, possiamo dichiarare che il prodotto è completo di tutte le funzionalità che sono state specificate nel Goal dello Sprint.

### Product backlog refinement
Il product backlog è stato modificato utilizzando la metodologia dell' `Inspect & Adapt`. Si è osservato infatti che l'importanza di alcune user stories andava definita diversamente.
Eccetto la user story riguardante la funzionalità linguistica, tutte le user stories sono state portate a termine. Nonostante questa user story non fosse quella a priorità minore, è stata l'unica tralasciata a seguito di un'analisi della sua utilità nel funzionamento dell'applicazione in confronto alle altre. Se le user stories 20 e 21 (responsiveness) fossero state tralasciate, sarebbe talvolta stato impedito il corretto utilizzo dell'applicazione o comunque la facilità di utilizzo. Sviluppando invece l'applicazione in lingua inglese si è deciso di andare incontro all'utente medio evitando lo sviluppo di quest'ultima feature. 

Il product backlog aggiornato è disponibile al seguente link: [Product Backlog aggiornato nella Milestone #6](https://docs.google.com/spreadsheets/d/1N57MU4uEJr6PoL5IYy6poAwqbvZhe2RpSq7b3f1eMp8/edit?usp=sharing)

### Sprint retrospective
Lo Scrum Team in questa fase ispezione com'è andato lo Sprint relativamente agli individui, alle interazioni, ai processi, agli strumenti ed alla propria Definition of Done. Dai punti del Manifesto Agile riportiamo infatti l'importanza dei seguenti punti:
* individui ed interazioni, piuttosto che processi e strumenti
* software funzionante rispetto alla documentazione

I meeting si sono rivelati importanti per il conseguimento della metodologia agile-scrum al fine di rilasciare la seconda e ultima release funzionale. Come per il primo sprint, la dislocazione logistica dei membri del gruppo, ha fatto sì che alcune volte due di noi si trovassero in presenza per lavorare sul progetto, mentre il terzo lavorasse da remoto. Nonostante ciò, grazie all’utilizzo di piattaforme per la comunicazione in tempo reale, ogni membro del gruppo ha lavorato spesso in parallelo con gli altri.

La divisione del numero delle user stories tra il primo e secondo sprint è stata dettata dalla disponibilità dei membri del gruppo: ognuno ha messo in evidenza i propri impegni personali in previsione dei periodi di sprint per riuscire a trovare un equilibrio che permetta la conclusione del progetto nei tempi previsti. Avendo ora concluso il secondo sprint, si nota che la divisione delle user stories è stata sensata e per lo più corretta.

Nel passaggio dallo Sprint 1 allo Sprint 2, mostra come il team abbia migliorato le sue abilità:
* in termini di capacità di lavorare in gruppo e di collaborazione;
* in termini di tecnologie utilizzate per garantire la responsività;
* in termini di problem solving;
* in termini di efficienza nello sviluppo, meno ore di lavoro speso ad apprendere le tecnologie da adottare.

In generale, il gruppo ha lavorato bene seguendo i principi della metodologia Agile, non abbiamo rilevato particolari criticità nel conseguimento del progetto: essendo un gruppo di studenti che ha precedentemente lavorato insieme per altri corsi universitari, si apprezza la coesione e l’equilibrio del gruppo, generalmente senza attriti tra i componenti.

