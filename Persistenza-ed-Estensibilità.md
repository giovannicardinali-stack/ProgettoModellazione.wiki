I dati di gioco sono modellati a oggetti nel dominio e persistiti su database relazionale (H2) sfruttando le specifiche JPA e il framework Hibernate. Ogni entità principale è annotata (@Entity, @Table) per mappare direttamente le tabelle del database.
Tutti gli elementi che occupano una posizione sulla mappa derivano dalla classe astratta Occupant, la quale gestisce le proprietà comuni. Sotto di essa si dirama una gerarchia polimorfica
Player: Rappresenta il personaggio giocante, che detiene lo stato corrente (livello, forza, punti salute) e un inventario di oggetti collezionabili.
NPC: Gestisce i personaggi non giocabili presenti nel mondo di gioco.
Collectible: Rappresenta gli oggetti raccoglibili, che possono essere posseduti sulla mappa o inseriti nell'inventario.
Obstacle: Gestisce gli elementi strutturali e statici (come i muri).
In particolare, ogni volta che si salva la partita attuale, Hibernate viene utilizzato per salvare su un DB H2 tutti gli elementi “volatili” che si trovano sulla mappa, ovvero Player (con relativo inventario), NPC e Collectible
Queste tre sono le categorie di oggetti che potrebbero in qualche modo cambiare posizione o non esistere più sulla mappa (il player si può muovere, un item può essere raccolto/consumato, un NPC può essere sconfitto), di conseguenza sono le entità che vengono salvate sul DB.
Infatti per ragioni di ottimizzazione, la scelta migliore era quella di non salvare direttamente l’intera Gameboard, dato che tutti gli oggetti “fissi” (ad esempio i muri), vengono generati nuovamente grazie al metodo generateExistantMap().
Inoltre, esiste una relazione di tipo One-to-One (@OneToOne) tra l'oggetto Collectible e il suo effetto (Effect, es. PowerEnhancementEffect). Questo permette di organizzare i dati in modo modulare, dove un oggetto di gioco è associato a una strategia di modifica dello stato del giocatore senza duplicare logiche o tabelle rigide.




***

L'architettura del progetto è stata progettata applicando rigorosamente i principi SOLID, in particolare il principio Open/Closed (OCP) e il Dependency Inversion (DIP) per garantire che l'introduzione di nuove funzionalità avvenga senza la necessità di modificare il codice esistente.
1. L'utilizzo dell'interfaccia CombatHandler disaccoppia l'InteractionHandler dalla logica di scontro. Questo consente di introdurre nuove meccaniche di lotta (es. combattimento a turni, basato su dadi o su abilità speciali) semplicemente creando una nuova classe che implementa l'interfaccia, lasciando del tutto inalterati i controller e la gestione delle interazioni generali.
2. Grazie all'astrazione fornita da PersistanceManager, la logica di business è completamente indipendente dal meccanismo di memorizzazione sottostante. È possibile aggiungere nuove modalità di salvataggio (es. esportazione su file JSON, XML o l'uso di un ORM differente da Hibernate) creando una nuova classe concreta che implementa l'interfaccia, senza impattare i flussi di gioco.
3. La gerarchia basata sul polimorfismo per gli elementi di mappa (Player, NPC, Collectible, Obstacle) consente di aggiungere facilmente nuove tipologie di oggetti, nemici o ostacoli ambientali.
4. La separazione tra la struttura della mappa e le strategie di popolamento tramite l'interfaccia MapGenerator permette di introdurre nuovi generatori di livelli (es. algoritmi di generazione procedurale o labirinti casuali) senza alterare le logiche di movimento, rendering o interazione.
5. Tramite l’interfaccia Effect si possono aggiungere nuovi effetti concreti da combinare liberamente con qualsiasi Collectible (es. una pozione rossa, una pergamena o un amuleto), moltiplicando le combinazioni di gameplay configurabili. 
