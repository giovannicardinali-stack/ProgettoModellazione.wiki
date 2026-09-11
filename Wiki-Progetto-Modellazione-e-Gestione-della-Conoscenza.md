Il software è un gioco di ruolo (RPG) con grafica 2D sviluppato in Java con l’utilizzo di JavaFX per l’interfaccia grafica e di Hibernate/JPA per implementare la persistenza.

Le funzionalità principali sono:
* iniziare una nuova partita o caricarne una già esistente
* muoversi nella mappa di gioco tramite i tasti WASD
* Interazione e combattimento con NPC 
* Raccoglimento ed utilizzo di oggetti (power-up) per incrementare le statistiche.
* Progressione tra i livelli di gioco

Occupant
Classe astratta che definisce il contratto base per qualsiasi entità o elemento posizionabile su una casella della mappa di gioco.
Viene estesa dalle classi concrete: Player, Obstacle, NPC e Collectible.
Responsabilità e attributi definiti:
1. ID, identificativo univoco necessario per la persistenza ORM
2. Nome testuale
3. Proprietà di solidità (isSolid): determina se l’entità può essere attraversata o meno dal giocatore
4. Posizione nella mappa (Coordinates): tiene traccia della posizione attuale dell’occupante sulla mappa di gioco


