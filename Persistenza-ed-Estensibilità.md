La persistenza viene garantita grazie ad Hibernate.
In particolare, ogni volta che si salva la partita attuale, hibernate viene utilizzato per salvare su un DB H2 tutti gli elementi “volatili” che si trovano sulla mappa, ovvero:
* Item
* NPC
* Player e relativo inventario

***

Queste tre sono le categorie di oggetti che potrebbero in qualche modo cambiare posizione o non esistere più sulla mappa (il player si può muovere, un item può essere raccolto/consumato, un NPC può essere sconfitto), di conseguenza sono le entità che vengono salvate sul DB.
Infatti per ragioni di ottimizzazione, la scelta migliore era quella di non salvare direttamente l’intera Gameboard, dato che tutti gli oggetti “fissi” (ad esempio i muri), vengono generati nuovamente grazie al metodo generateExistantMap().
