### Occupant
Classe astratta che definisce il contratto base per qualsiasi entità o elemento posizionabile su una casella della mappa di gioco.
Viene estesa dalle classi concrete: Player, Obstacle, NPC e Collectible.
Responsabilità e attributi definiti:
1. ID, identificativo univoco necessario per la persistenza ORM
2. Nome testuale
3. Proprietà di solidità (isSolid): determina se l’entità può essere attraversata o meno dal giocatore
4. Posizione nella mappa (Coordinates): tiene traccia della posizione attuale dell’occupante sulla mappa di gioco

### Player
Estende la classe astratta Occupant rappresenta l’entità controllata dall’utente.
Responsabilità principali:
1. Gestione delle statistiche del giocatore (punti vita e punti attacco)
2. Gestione dell’inventario, rappresentato da una lista di oggetti di tipo Collectible

### Obstacle
Estende la classe astratta Occupant rappresenta un elemento dello scenario della mappa, statico (ad esempio un muro)
Responsabilità principali
1. Definisce gli elementi di confine o ostacoli nella mappa

### NPC
Estende la classe astratta Occupant e rappresenta un elemento dello scenario della mappa di gioco statico (ad esempio un muro)
Responsabilità:
1. Gestione delle statistiche di combattimento: mantiene la salute e la potenza di attacco 
2. Stato di ostilità (isHostile): indica se l’NPC è ostile o meno, determinando anche il tipo di interazione che il giocatore avrà con esso (combattimento o interazione pacifica). Se ostile, attiva la logica di combattimento tramite InteractionHandler
3. Gestione del dialogo, ovvero il messaggio che viene mostrato quando l’utente interagisce con l’NPC


### Collectible
Estende la classe astratta Occupant e rappresenta un oggetto che si trova sulla mappa, che può essere raccolto, inserito nel suo inventario e poter quindi utilizzare successivamente.
Responsabilità principali:
1. Rappresentazione dell'oggetto nell'ambiente e nell'inventario: Conserva le informazioni identificative dell'oggetto, inclusa una descrizione testuale usata dall'interfaccia grafica. 
2. Incapsulamento di un Effect: mantiene il riferimento all’effetto associato che verrà letto ed eseguito al momento dell’utilizzo
3. Invocazione dell'Effetto (use): Espone il metodo use(Player player) che applica l'effetto associato al giocatore passato come parametro.

### Effect
Interfaccia che definisce il contratto per l'applicazione di un qualsiasi effetto contenuto in un Collectible. 
Responsabilità:
1. Incapsula l'algoritmo di modifica dello stato del Player all'interno del metodo applyEffect(Player player).
Favorisce l'estensibilità, permettendo di introdurre nuove tipologie di consumabili (es. pozioni di cura, potenziamenti di attacco, scudi) creando semplicemente classi concrete che implementano l'interfaccia, senza dover modificare Player, Collectible o le classi di controllo.

### PowerEnhancementEffect
Implementazione concreta dell'interfaccia Effect che definisce un potenziamento della statistica di attacco del giocatore.
Responsabilità:
1. Riceve ed incapsula tramite costruttore il valore numerico dell'incremento di potenza. 
2. Esecuzione dell'Effetto: Nel metodo applyEffect(Player player), legge la potenza attuale del giocatore e vi somma il valore del bonus
 

### Coordinates
Classe che incapsula la posizione di una casella o di un'entità all'interno del tabellone di gioco (GameBoard).
Responsabilità:
1. Definisce l’uguaglianza basata sulle coordinate, grazie all’override di equals

### Direction 
Enumerazione che definisce le direzioni cardinali consentite per il movimento e l'orientamento delle entità all'interno del mondo di gioco bidimensionale.
Responsabilità Principali
1. Standardizzazione del Movimento: Fornisce un insieme limitato e sicuro di costanti (UP, DOWN, LEFT, RIGHT) utilizzate da MovementHandler e GameBoard per calcolare i traslamenti spaziali sulla griglia.

### Interfaccia MapGenerator
Interfaccia che definisce il contratto per la creazione e la ricostruzione del tabellone di gioco
Responsabilità:
1. Generazione Nuova Mappa (generateMap()): Crea ex novo una mappa di gioco completa per un nuovo livello
2. Ricostruzione Mappa Esistente (generateExistantMap()) fondamentale durante la fase di caricamento da database, consentendo al sistema di persistenza di ripristinare successivamente le entità dinamiche nelle loro posizioni salvate.

### DefaultMapGenerator
Implementa l'interfaccia MapGenerator e fornisce l'algoritmo di generazione predefinito per il primo livello di gioco su un tabellone a dimensione fissa 15x15.
Responsabilità Principali
1. Costruzione della Mappa Base (): Genera la struttura statica del livello creando i muri perimetrali (generatePerimeterWalls) e i muri interni di ostacolo (generateInternalWalls)
2. Inizializzazione delle Entità (generateEntities): Popola il tabellone iniziale istanziando il giocatore (Player), i nemici di partenza (NPC) e i consumabili raccoglibili (Collectible) posizionandoli a coordinate predefinite.
Questa classe è stata utilizzata soprattutto per testare funzionalità durante lo sviluppo

### LevelMapGenerator
Implementa l'interfaccia MapGenerator e si occupa della creazione e del popolamento dinamico del tabellone di gioco sulla base delle configurazioni specifiche di ciascun livello (LevelConfig). Permette quindi di rappresentare una mappa che si sviluppa su più livelli di gioco a differenza di DefaultMapGenerator
Responsabilità Principali
1. Generazione Dinamica basata su Configurazione: Utilizza le informazioni dentro un oggetto LevelConfig per costruire la mappa, piazzando ostacoli, nemici e oggetti raccoglibili in base al livello corrente (tramite l’override del metodo generateExistantMap())
2. Gestione del Player tra i Livelli: Mantiene il riferimento al Player esistente, aggiornandone le coordinate del punto di spawn definito per il livello attuale ed evitando così la creazione di nuove istanze del giocatore quando si passa al livello successivo
3. Supporto al Caricamento da Persistenza: Ricostruisce la sola struttura statica dei muri (Obstacle) del livello corrente per consentire il successivo ripristino degli oggetti dinamici (NPC, Collectible…) dal database.

### LevelConfig
Classe che contiene tutte le informazioni che possono essere necessarie al LevelMapGenerator per generare la mappa di gioco di un livello. In particolare contiene:
1. Numero del livello
2. coordinate di spawn del player nel livello
3. una Mappa con tutti i nemici da posizionare
4. una Mappa con tutti gli oggetti raccoglibili da posizionare
5. una Lista di coordinate in cui posizionare i muri
L’unica responsabilità di questa classe è proprio quella di incapsulare i dati necessari al LevelMapGenerator.

### LevelConfigFactory
Classe che gestisce la configurazione e la progressione dei livelli di gioco. Si occupa di costruire l’oggetto LevelConfig corrispondente al numero di livello richiesto
Responsabilità:
1. Costruisce e resituisce, tramite metodi appositi (createLevel1(), createLevel2(), createLevel3()), degli oggetti levelConfig. Ogni metodo restituisce un determinato LeveConfig necessario a costruire la mappa di un determinato livello di gioco.
2. Contiene il numero massimo di livelli designato per il gioco, e verifica se l’utente ha raggiunto l’ultimo livello o meno

### InteractionHandler
Classe responsabile della gestione centralizzata di tutte le interazioni che il giocatore può intraprendere con gli elementi circostanti della mappa. Nello specifico.
Responsabilità:
1. Gestione dell’interazione (handleInteraction()): se in prossimità del player si trova un’entità con cui è possibile interagire, gestisce l’interazione in base al tipo di entità. Se l’entità è ostile, delega la gestione del combattimento al CombatHandler
2. Gestisce la raccolta dei Collectible, verificando la capacità dell'inventario del giocatore, aggiungendo l'oggetto e liberando la corrispondente tile sulla griglia di gioco.

### CombatHandler
Interfaccia che definisce il contratto per la gestione delle meccaniche di combattimento all'interno del gioco. Il suo scopo principale è disaccoppiare il sistema di interazione generale (InteractionHandler) dalla logica specifica di lotta, consentendo l'estendibilità del sistema secondo i principi SOLID.
Dichiara i metodi:
1. String combatInteraction(NPC enemy, Coordinates enemyCoordinates)
2. void setPlayer(Player player) 

### DefaultCombatHandler
Rappresenta l'implementazione concreta dell'interfaccia CombatHandler e incapsula la logica standard di combattimento e progressione del livello.
Responsabilità: 
1. Gestione del combattimento (combatInteraction()): contiene la logica di combattimento con un’entità ostile e applica il danno subito all’NPC (applyDamage()). Inoltre contiene la logica per la sconfitta dell’NPC (handleEnemyDefeat()).
2. Controllo della Condizione di Vittoria del Livello: Monitora la presenza di nemici ostili rimanenti sulla mappa per determinare se il livello è stato completato

### MovementHandler
La classe MovementHandler gestisce il sistema di movimento del giocatore sulla griglia di gioco e la rilevazione spaziale degli elementi circostanti con cui è possibile interagire. Responsabilità:
1. Gestisce il lo spostamento del player sulla gameboard, verifica che il player non esca dai limiti della mappa e che la cella in cui l’utente intende muovere il player sia libera (movePlayer(Direction direction))
2. Esplora le celle vicine (getAdjacentOccupantCoordinates()) in tutte le direzioni per individuare la presenza di occupanti (NPC o Collectible), fornendo le coordinate target all'handler delle interazioni.

### InputController
Classe che gestisce l'acquisizione degli input da tastiera, traducendo gli eventi fisici dell'utente in comandi eseguibili dal sistema di gioco. 
Responsabilità:
1. Mappatura dei Comandi: Associa tasti di movimento standard (frecce direzionali e tasti WASD), azioni di interazione (E, Spazio) e comandi di sistema (F5 per il salvataggio rapido) ai rispettivi metodi esposti dal GameController. 


### PersistenceManager
L'interfaccia PersistanceManager definisce il contratto per la gestione della persistenza dello stato di gioco, disaccoppiando la logica di business dai dettagli di memorizzazione su file o database.
Metodi:
1. void saveGame(IGameBoard gameboard): Salva lo stato corrente della plancia di gioco per consentire il ripristino della sessione.
2. IGameBoard loadGame(): Carica e restituisce una plancia di gioco precedentemente salvata, ripristinando lo stato di entità, giocatore e mappa.
3. void setMapGenerator(MapGenerator mapGenerator): Associa un generatore di mappe al gestore della persistenza, utile per la corretta ricostruzione o validazione della struttura ambientale durante il caricamento.

### HibernateUtil
La classe HibernateUtil è un componente di utilità responsabile della gestione centralizzata del ciclo di vita della connessione al database tramite il framework Hibernate.
Responsabilità:
1. Gestione delle Risorse: Offre un punto di accesso globale per il recupero delle sessioni di database e un meccanismo di chiusura pulita per rilasciare correttamente le risorse alla terminazione dell'applicazione.
Metodi:
* SessionFactory getSessionFactory(): Restituisce l'istanza globale della SessionFactory utilizzata dai gestori di persistenza per aprire le sessioni di transazione.
* void shutdown(): Chiude formalmente la SessionFactory, arrestando i servizi sottostanti e liberando le connessioni al database.

### TileRenderer
Gestisce la componente visiva all'interno del layer grafico JavaFX. Si occupando della traduzione delle entità di gioco in elementi visivi renderizzati su schermo.
Permette di isolare completamente la logica di rendering e la gestione delle risorse grafiche dalla logica di business e dai modelli di dominio.
Responsabilità:
1. Crea e configura componenti JavaFX impostandone le dimensioni fisse in base alla dimensione della tile e applicando gli stili CSS necessari per il caricamento dello sfondo.
2. Seleziona l'asset grafico appropriato (resolveImagePath()) analizzando il tipo specifico di occupante (Player, NPC, Obstacle, Collectible) e poi recupera il file multimediale correlato (getResourcePath()).

### GamePersistenceManager
Implementa l'interfaccia PersistanceManager e gestisce l'intera logica di salvataggio e caricamento dello stato di gioco su database H2 tramite Hibernate, applicando rigorosamente i principi di Clean Code e di Singola Responsabilità (SRP). 
Responsabilità
1. Coordinamento della Persistenza: Gestisce l'apertura delle sessioni Hibernate, la gestione delle transazioni e la chiusura sicura delle risorse per garantire la coerenza dei dati salvati.
2. Sincronizzazione dello Stato del Giocatore: Si occupa di mappare il Player corrente sul database, preservandone l'ID univoco, aggiornando le coordinate spaziali e gestendo il corretto salvataggio e merging degli elementi presenti nel suo inventario.
3. Pulizia delle Entità Orfane Verifica lo stato corrente della mappa di gioco (IGameBoard) e rimuove dal database tutte le entità volatili (NPC, collezionabili) che sono state eliminate, sconfitte o raccolte durante la sessione di gioco.
4. Ripristino e Ricostruzione del Mondo di Gioco: Interroga il database al caricamento per estrarre lo stato persistito, individua i progressi del giocatore (es. il livello corrente) per aggiornare eventualmente il generatore di mappe, e ripopola la plancia posizionando dinamicamente gli elementi volatili nelle coordinate salvate.


### GameView
Gestisce l'intera interfaccia grafica utente (GUI) dell'applicazione basandosi sul framework JavaFX, occupandosi della presentazione visiva dello stato di gioco, dei menu e dei componenti di controllo.
Responsabilità
1. Gestione della Navigazione e del Focus: Gestisce la transizione tra il menu principale (showMainMenu) e la schermata di gioco (showGameView), assicurando il corretto riposizionamento del focus sulla finestra per la ricezione degli input da tastiera.
Separazione della Vista (Model-View-Controller): Isola completamente gli elementi di presentazione grafica dai controller di logica e dai modelli di dominio
2. Gestione dei Componenti Visivi e Layout: Organizza l'interfaccia principale tramite un layout a griglia (GridPane per la mappa) e pannelli laterali (BorderPane e VBox per le statistiche del giocatore, l'inventario e la barra dei messaggi di log).
Rendering Dinamico della Mappa (updateMapView): Pulisce e ricostruisce la griglia visiva iterando sugli elementi della mappa (IGameBoard), delegando al TileRenderer la creazione delle singole tile grafiche basate sugli occupanti.
3. Aggiornamento dello Stato dell'Interfaccia (updateInventoryView, updatePlayerStatsUI): Sincronizza in tempo reale le statistiche del giocatore (salute e forza) e gli elementi dell'inventario (con pulsanti interattivi per l'utilizzo degli oggetti collezionabili).

### Game Controller
Rappresenta il controller principale dell'architettura MVC (Model-View-Controller) dell'applicazione. Funge da vero e proprio orchestratore centrale del sistema, mettendo in comunicazione la logica di dominio (IGameBoard, Player, gli Handler di movimento e interazione), il livello di persistenza (PersistanceManager) e l'interfaccia grafica JavaFX (GameView).
Responsabilità Principali
1. Coordinamento del Flusso di Gioco: Riceve gli input e gli eventi dal sistema (es. tentativi di interazione, movimento, utilizzo degli oggetti) e li smista ai rispettivi componenti di dominio (MovementHandler e InteractionHandler).
Gestione della Avanzamento dei Livelli (advanceToNextLevel, setupNextLevelEnvironment): Rileva il completamento di un livello (sconfitta di tutti i nemici), incrementa il livello corrente, configura le nuove coordinate di spawn e reinizializza il generatore di mappa (LevelMapGenerator) per la plancia di gioco.
2. Orchestratore della Persistenza (saveCurrentGame, loadGame): Gestisce il salvataggio automatico/manuale dello stato corrente e coordina il ripristino di una partita salvata (applyLoadedBoardState), riconfigurando la plancia, il giocatore e riallineando le coordinate degli handler.
Sincronizzazione della Vista (notifyViewChanges, notifyGameLoadedSuccessfully): Centralizza le chiamate di aggiornamento verso la GameView per riflettere in tempo reale le variazioni di salute, forza, mappa di gioco e composizione dell'inventario.
3. Gestione dell'Uso degli Oggetti (handleItemUse): Delega all'entità Player l'applicazione degli effetti degli oggetti collezionabili (Collectible) e notifica la vista per aggiornare l'interfaccia.

### Interfaccia IGameBoard 
Interfaccia che costituisce il contratto fondamentale per la rappresentazione e la gestione dello spazio di gioco. Definisce le operazioni necessarie per manipolare la griglia, posizionare le entità e tracciare lo stato generale del livello corrente.
Responsabilità Principali
1. Gestione Spaziale della Griglia: Mantiene la mappatura tra le coordinate (Coordinates) e le entità presenti (Occupant), fornendo metodi di interrogazione e modifica della mappa (addOccupant, removeOccupant, cellIsEmpty, getOccupantCoordinates).
2. Calcoli Spaziali e Confini: Espone la logica per la verifica dei limiti della griglia (isWithinBounds) e per il calcolo delle celle adiacenti lungo una direzione (getAdjacentCoordinates), fondamentale per il movimento e le interazioni.
3. Controllo dello Stato del Livello: Gestisce il tracciamento del livello corrente (getLevel, incrementLevel) e il conteggio dei nemici rimasti (countHostileNPC), parametro chiave per rilevare il completamento del piano.
4. Sincronizzazione e Ripristino: Offre metodi per lo svuotamento (clear) e il ripopolamento massivo della mappa (copyOccupantsFrom), utilizzati durante il cambio di livello o il caricamento di una partita salvata.

### GameBoard
Rappresenta l'implementazione concreta dell'interfaccia IGameBoard. Gestisce in memoria lo stato della griglia di gioco, il posizionamento spaziale delle entità e il tracciamento della progressione dei livelli.
Responsabilità Specifiche
1. Mappatura Spaziale delle Entità: Mantiene lo stato del mondo tramite una mappa HashMap<Coordinates, Occupant>, che permette l'accesso ottimizzato agli occupanti posizionati sulle varie celle.
2. Gestione Collisioni e Transitabilità (cellIsEmpty): Verifica se una cella è libera o attraversabile, distinguendo tra celle vuote e celle occupate da entità non solide (es. collezionabili o calpestabili).
3. Tracciamento dei Personaggi e dei Nemici: Utilizza le Java Stream API per estrarre l'istanza del Player (getPlayer) e contare gli NPC ancora ostili sulla plancia (countHostileNPC), parametro essenziale per decretare il completamento di un piano.
4. Geometria del Movimento e Confini (getAdjacentCoordinates, isWithinBounds): Calcola la coordinata di destinazione in base alla direzione ricevuta tramite espressioni switch e ne valida la correttezza rispetto alle dimensioni della mappa (mapSize).

### Main
La classe Main costituisce l'entry point dell'applicazione JavaFX. Il suo compito principale è inizializzare l'ambiente grafico, assemblare i componenti del sistema tramite iniezione manuale delle dipendenze e avviare il flusso di gioco. 






