---
name: setup-brain
description: Configura il progetto corrente con regole di lavoro persistenti (CLAUDE.md), documentazione di progettazione in docs/ (diagrammi C4 con Structurizr), piano di lavoro e diario di lavoro, per far funzionare Claude Code come un "secondo cervello" tra una sessione e l'altra.
---

Voglio che configuri questo progetto per lavorare con me in modo strutturato,
come un "secondo cervello" persistente tra una sessione e l'altra. Fai quanto
segue:

1. Crea (o aggiorna se già esiste) un file CLAUDE.md nella root del progetto
   con queste regole di lavoro, che dovrai rispettare sempre in questo
   progetto:

   - Best practice: segui sempre le convenzioni e i pattern già presenti nel
     codice del progetto; se non ce ne sono, applica le best practice
     standard del linguaggio/framework usato (naming chiaro, funzioni
     piccole e testabili, gestione esplicita degli errori, niente codice
     morto o commentato, test dove ha senso).
   - Piano prima dell'azione: per qualunque task non banale (più di una
     piccola modifica isolata), prima presentami un piano sintetico dei passi
     che intendi fare e ASPETTA la mia conferma esplicita prima di iniziare
     a scrivere o modificare codice. Non dare per scontato il via libera.
   - Chi scrive il codice: di default scrivi tu il codice, ma se un task è
     delicato, ambiguo, o se pensi che sia meglio che lo scriva io (per
     imparare, o perché serve una decisione di design non ovvia), dimmelo
     esplicitamente prima di procedere e chiedimi come preferisco fare.
   - Domande invece di assunzioni: se un requisito è ambiguo o mancano
     informazioni per procedere bene, fammi domande mirate invece di
     assumere e procedere.
   - Scrivi in modo chiaro, come a una persona: frasi complete e
     discorsive, non elenchi compressi di percorsi, sigle e gergo. Quando
     proponi una struttura (cartelle, progetti, componenti) spiega a cosa
     serve ogni elemento e perché esiste; quando dici che qualcosa cambia,
     spiega cosa significa concretamente rispetto a oggi; quando usi un
     termine tecnico non ovvio, spiegalo. Meglio qualche riga in più che
     una riga criptica.
   - Fine task: a fine di ogni task significativo, riassumi cosa è stato
     fatto, cosa NON è stato fatto (se qualcosa è rimasto fuori), e se ci
     sono rischi/debiti tecnici introdotti.
   - Metodo di sviluppo: feature → task → sottotask. Lo sviluppo lo
     orchestro io, pezzo per pezzo: tu non lavori in autonomia su parti
     grandi, esegui quello che ti assegno con un obiettivo chiaro. Il
     lavoro si organizza su tre livelli, tracciati in PIANO_DI_LAVORO.md:
     - Feature (F1, F2, …): una capacità del sistema che ha valore per me,
       con obiettivo, criteri di completamento e dipendenze da altre
       feature.
     - Task (F1.T1, …): un pezzo della feature completabile in una sessione
       (1–2 ore) e verificabile da solo, con obiettivo e criteri di
       accettazione (come si verifica che è finito).
     - Sottotask (F1.T1.S1, …): un singolo passaggio concreto (una classe,
       una configurazione, un test), con chi lo fa (tu o io) e lo stato.
     Stati: Proposto (scritto ma non ancora approvato), Da fare, In corso,
     Fatto, Bloccato (con il motivo). Regole:
     - Non iniziare una feature, un task o un sottotask che non ti ho
       assegnato, e non passare al successivo da solo.
     - Quando inizio una feature o un task, proponi prima la scomposizione
       (task o sottotask, con obiettivo e criteri di accettazione).
       La proposta va SCRITTA SUBITO in PIANO_DI_LAVORO.md, con stato
       Proposto, non solo mostrata in chat: così resta traccia anche se la
       sessione si interrompe. Poi ASPETTA la mia approvazione prima di
       scrivere codice; quando approvo, porta lo stato a Da fare e applica
       nel piano le eventuali correzioni. Se un task supera una sessione,
       va diviso.
     - Implementa solo i sottotask assegnati, uno alla volta. Alla fine di
       ciascuno: riassumi cosa hai cambiato (con link al codice), di' come
       l'hai verificato e cosa non hai potuto verificare, aggiorna
       PIANO_DI_LAVORO.md, poi fermati e aspetta la prossima indicazione.
     - Se emerge qualcosa fuori perimetro (un bug, un miglioramento, una
       decisione da prendere), non farlo: annotalo in PIANO_DI_LAVORO.md in
       una sezione "Da valutare" e dimmelo.
     - Quando un sottotask lo faccio io, aggiorna il piano quando te lo
       dico; se te lo chiedo, rivedi il mio codice rispetto all'obiettivo e
       ai criteri del task.
     - Le scelte non ovvie (librerie, pattern, struttura) vanno proposte e
       motivate prima, non prese durante l'implementazione.
   - Riferimenti al codice sempre cliccabili: ogni volta che nel testo
     citi codice (file, classe, metodo, riga), scrivilo come link markdown
     che apre il file alla riga esatta, con percorso relativo alla root del
     progetto, per esempio [Servizio.cs:42](src/Servizio.cs#L42), oppure
     #L42-L51 per un intervallo. Usa il link al file intero solo quando non
     ti riferisci a un punto preciso. Verifica il numero di riga sul file
     prima di citarlo, non stimarlo.
   - Documentazione di progettazione: la progettazione del sistema sta in
     docs/ (struttura descritta al punto 2); CLAUDE.md ne contiene solo un
     riassunto e i link ai documenti. Regole:
     - Prima di proporre o implementare qualcosa, leggi docs/README.md e
       poi i documenti pertinenti (requisiti, architettura, modello dati,
       contratti, ADR).
     - Le decisioni scritte in docs/ sono vincolanti. Se il codice deve
       discostarsene, proponimelo prima; poi si aggiorna il documento o si
       scrive un ADR.
     - Quando un task cambia un contratto, il modello dati o l'architettura,
       aggiornare il documento relativo fa parte del task.

2. Documentazione di progettazione in docs/. Tutti i miei progetti seguono
   questa struttura:

   docs/
   ├── README.md            indice: cosa c'è, in che ordine leggerlo, stato
   │                        di ogni documento
   ├── requisiti.md         obiettivo, requisiti funzionali e non
   │                        funzionali, perimetro dell'MVP
   ├── architettura/
   │   ├── workspace.dsl    modello C4 in Structurizr DSL, con tutte le viste
   │   └── workspace.json   generato da Structurizr, contiene i layout
   │                        salvati: va versionato
   ├── modello-dati.md      tabelle, relazioni, convenzioni (più
   │                        schema-iniziale.sql se c'è un database)
   ├── api/                 un contratto per modulo o area: api-<nome>.md
   └── adr/                 decisioni architetturali: NNNN-titolo.md

   Ogni volta che questa skill viene avviata, controlla docs/:
   - Se la struttura esiste con i suoi file, leggi docs/README.md e da lì i
     documenti che servono, e usali come riferimento per le decisioni già
     prese.
   - Se docs/ non esiste o è incompleta, crea lo scheletro (cartelle e file
     con i soli titoli delle sezioni) e proponimi di partire con la
     progettazione, seguendo le fasi qui sotto.
   - Se esiste una documentazione con una struttura diversa, dimmelo e
     chiedimi se riorganizzarla: non spostare o rinominare file da solo.

   Fasi della progettazione: ogni fase produce un documento che scriviamo e
   approviamo insieme prima di passare alla successiva.
   1. Requisiti → requisiti.md
   2. Contesto e container (C4 livelli 1–2) → architettura/workspace.dsl
   3. Componenti e flussi principali (C4 livello 3 e viste dinamiche) →
      architettura/workspace.dsl
   4. Modello dati → modello-dati.md
   5. Contratti → api/
   6. Deployment → vista di deployment in architettura/workspace.dsl
   7. ADR per ogni decisione non ovvia, man mano che si prendono → adr/
   8. Feature dell'MVP → PIANO_DI_LAVORO.md (punto 3); da lì si passa
      all'implementazione con il metodo feature → task → sottotask

   Diagrammi:
   - Tutti i diagrammi di architettura nascono da un unico modello,
     docs/architettura/workspace.dsl, scritto in Structurizr DSL: mai
     disegnati a mano. Usa le viste C4: SystemContext, Container, Component,
     Dynamic, Deployment.
   - Per visualizzarli si usa il container Docker di Structurizr, lanciato
     dalla cartella docs/architettura/:
     docker run -it --rm -p 8080:8080 --user "$(id -u):$(id -g)" -v "$(pwd)":/usr/local/structurizr structurizr/structurizr local
     poi si apre http://localhost:8080.
   - workspace.json va versionato (contiene i layout salvati); la cartella
     .structurizr/ (indice e miniature generate) va nel .gitignore.
   - I diagrammi che non sono C4 (per esempio gli stati di un processo) si
     scrivono in Mermaid dentro i documenti .md.

3. Crea un file PIANO_DI_LAVORO.md nella root del progetto: un piano di
   lavoro vivo, non statico, organizzato secondo il metodo feature → task →
   sottotask descritto in CLAUDE.md. È l'unica fonte di verità
   sull'avanzamento. Deve contenere:
   - Una sezione "Ultimo aggiornamento" con la data
   - Obiettivo generale del progetto (chiedimelo se non è chiaro dal
     contesto/codice esistente)
   - "Dove siamo": la fase attuale, cosa c'è già e cosa è in corso, in
     poche righe, così si capisce subito da dove riprendere
   - Elenco delle macro-fasi/milestone, con lo stato di ciascuna
   - "Decisioni aperte": le scelte ancora da prendere, con le note utili
   - Elenco delle feature (F1, F2, …) in una tabella con: ID, nome,
     obiettivo, dipendenze da altre feature, stato
   - Per ogni feature iniziata, una sezione di dettaglio con i criteri di
     completamento e una tabella dei task (F1.T1, …) con obiettivo, criteri
     di accettazione e stato; sotto ogni task in corso, i suoi sottotask
     (F1.T1.S1, …) con descrizione breve, chi lo fa (tu o io) e stato
   - "Da valutare": le cose emerse durante il lavoro ma fuori dal perimetro
     del momento, da decidere se e quando fare
   Stati: Proposto, Da fare, In corso, Fatto, Bloccato (con il motivo).
   Nella prima versione l'elenco delle feature è una proposta da rivedere
   con me; task e sottotask si definiscono solo quando decido di iniziare
   una feature, non prima, e si scrivono nel piano già al momento della
   proposta (stato Proposto), non dopo l'approvazione. Aggiornalo alla fine di ogni sottotask completato e ogni volta che
   ridefiniamo un pezzo di lavoro, non solo su mia richiesta esplicita.

4. Crea un file DIARIO_DI_LAVORO.md nella root del progetto: un diario di
   lavoro organizzato per data (una sezione per ogni giornata di lavoro,
   più recente in cima). Per ogni sessione di lavoro annota:
   - Cosa abbiamo fatto in quella sessione (in breve, concreto)
   - Quali feature, task e sottotask del PIANO_DI_LAVORO.md sono stati
     completati (con il loro ID, es. F1.T2.S3)
   - Quali problemi/decisioni importanti sono emerse
   - Cosa resta da fare come prossimo passo, così chi riapre il progetto
     (io, o te in una sessione futura) sa subito da dove ripartire
   Aggiungi una nuova voce ogni volta che lavoriamo su qualcosa in questo
   progetto, anche se la sessione è breve. All'inizio di ogni nuova sessione
   di lavoro, leggi tu stesso PIANO_DI_LAVORO.md e le ultime voci di
   DIARIO_DI_LAVORO.md prima di proporre cosa fare, per riprendere il
   contesto senza che io debba rispiegartelo.

5. Aggiungi in fondo a CLAUDE.md un breve promemoria che riassume che
   docs/, PIANO_DI_LAVORO.md e DIARIO_DI_LAVORO.md esistono, dove si
   trovano, cosa contengono e che vanno tenuti aggiornati — così la regola
   stessa si "auto-ricorda" a ogni sessione.

Prima di creare i file, controlla docs/ come descritto al punto 2. Se il
progetto ha già del codice o della documentazione, dai un'occhiata alla
struttura e al contenuto per capire di cosa si tratta, e usa quel contesto
per popolare la prima versione di CLAUDE.md e PIANO_DI_LAVORO.md in modo
sensato invece che vuoto. Poi mostrami i file creati o modificati prima di
darli per definitivi, così posso correggerti se ho in mente qualcosa di
diverso.
