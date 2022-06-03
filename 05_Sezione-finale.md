### Deploy
#### Diagramma infrastrutturale

#### CI/CD 
Per la realizzazione di questo progetto, a completamento della metodologia Agile e Scrum, e' stata utilizzata la pratica di CI/CD, ovvero _contiuous integration_ e _continuous delivery_. La combinazione di queste pratiche permette forza la coesistenza tra sviluppo, testing e deployment, facendo si' che possa essere rilasciato un prodotto funzionale anche se solamente parziale. La combinazione tra CI e DC permette anche di avere un controllo piu' ampio del prodotto, collaborando all'individuazione di vulnerabilita' o bug che potrebbero mettere in crisi il sistema se scoperti tardivamente.

Per la realizzazione della parte di CI, **abbiamo utilizzato ????? una questa repository di GitHub con le corrispondenti Github Action** in cui ogni componente ha collabortao attivamente. 

Durante questo secondo sprint sono stati aggiunti i seguenti branch:
* `feature/follow_user`, qui e' stata implementata la ononima user story, lo scopo del branch e' di dare la possibilita' all'utemte di cercare tra gli utenti della web app conoscenti a partire dal nome utente ed eventualemnte aggiungerli agli amici
* `feature/follower_stats`, qui e' stata implementata la ononima user story, lo scopo del branch e' di visualizzare una classifica tra i conoscenti aggiunti ai propri amici in base ai valori di impatto ambientale inseriti
* `feature/input_sanitization`, qui e' stata implementata una feature non desctritta come user story: CIAO FABRI SE LEGGI COMPLETA TU :)  
* `feature/responsivness`, qui e' stata implementata i requisiti non funzionali rappresentati come user sories 20 e 21: lo scopo del branch e' di migliorare l'interfaccia UI in modo che possa essere veloce e responsiva anche per schermi di ridotte dimensioni, compresi gli schermi di dispositivi mobili. Questo aumenta la fuibilita' del prodotto.
* `feature/testing`, qui sono stati implementati i test case di user stories facenti parte sia del primo sprint che del secondo. 
* `feature/tips`, qui e' stata implementata la ononima user story, lo scopo del branch e' di far visualizzare all'utente consigli per migliorare il proprio stile di vita.
* `feature/unfollow_user`, qui e' stata implementata la ononima user story, lo scopo del branch e' di dare la possibilita' all'utemte di eliminate gli utenti presenti nella lista degli amici nel caso siano stati inseriti per errore
* `feature/user_profile`qui,  e' stata implementata la ononima user story, lo scopo del branch e' di dare all'utente la possibilita' di visualizzare in maniera facile ed immediata il proprio profilo - compresi gli amici - e di poterne modificare i contenuti.
* `feature/user_profile_UI`, qui e' stata implementata la ononima user story, insieme al branch descritto appena sopra:  lo scopo del branch e' di realizazre un'intrerfaccia congrua a quanto viene implementato nel branch `feature/user_profile` 

Per la fase di CD, si e' deciso di utilizzare _Heroku_, ovvero un Cloud Application Platform che permette a noi sviluppatori di creare, utilizzare e rendere disponibili applicazione web interamente su cloud. Si rimanda all README per il link di Heroku utilizzato per il deploy della nostra applicazione.

#### stack tecnologico utilizzato
WTF

### Conclusioni
Alla conclusione del secondo sprint e dell'intero progetto, possiamo dire di avere imparato a utilizzare la metodologia agile in collaborazione al metodo scrum e sono stati colti a pieno i punti di forza di tale combinazione. 
Di seguito alcune considerazioni sul progetto. 

Il progetto era stato pensato per ottenere, a partire da azioni quotidiane, un valore di riferimento di impatto ambientale per ogni singolo utente e rapportarlo con quello di conoscenti e quello di tutti gli utenti. Essendo il progetto improntato ad un ambito didattico, il calcolo effettivo dell'impronta ecologica non e' stato implementato utilizzando dati reali: per quanto riguarda l'impatto di un prodotto alimentare sono stati creati randomicamente dei numeri in un range da 1 a 20, per quanto riguarda invece trasporti e rifiuti - dal momento che sono rappresentati da una quantita' finita di valori da noi scelti - sono stati attribuiti valori di impatto sensati e coerenti con il senso comune. Nessuno di questi dati deriva da ricerche approfondite o dati reali. 
Questo progetto presuppone quindi di essere portato a compimento qualora di decidesse di integrare dati reali a quelli inseriti nell'applicazione: questa porzione di lavoro non e' stata portata avanti dal team per ragioni correlate alle tempistiche di consegna del progetto e di competenze nell'ambito.