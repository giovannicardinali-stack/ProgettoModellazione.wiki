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
