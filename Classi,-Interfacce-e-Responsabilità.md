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

### PowerEnhancementEffectù
Implementazione concreta dell'interfaccia Effect che definisce un potenziamento della statistica di attacco del giocatore.
Responsabilità:
1. Riceve ed incapsula tramite costruttore il valore numerico dell'incremento di potenza. 
2. Esecuzione dell'Effetto: Nel metodo applyEffect(Player player), legge la potenza attuale del giocatore e vi somma il valore del bonus
 

### Coordinates
Classe che incapsula la posizione di una casella o di un'entità all'interno del tabellone di gioco (GameBoard).
Responsabilità:
1. Definisce l’uguaglianza basata sulle coordinate, grazie all’override di equals







