## 1 - Timeline des logs au cours d'une simulation

D'après l'analyse du fonctionnement interne d'ATOM (cf. [[Atom Simulation Anatomy]]), voici un schéma permettant de résumer la timeline des logs d'ATOM au cours de la simulation avec une journée de type ouverture-journée-fermeture.

* Opening (période *fixe*)
    * Log des *Prices* si des prix peuvent être fixés
* Journée (période *continue*)
    * Log des *Ordres*
        * Si au cours du log d'un nouvel ordre deux ordres complémentaires match alors
            * Log du nouveau *Price*
            * Log *Agent* deux fois (pour chaque Agent acheteur/vendeur)
            * Si le nouvel ordre et/ou l'ancien sont complètement exécutés alors
                * Log *Exec* pour chaque ordre complètement exécuté
    * Fin du *Tick* et log de ce dernier avant de passer au *Tick* suivant et recommencer le log des ordres
        * Il y a un log de Tick pour chaque OrderBook de la simulation
* Closure (période *fixe*)
    * Log des *Prices* si des prix peuvent être fixés
* Fin de la journée et log du *Day* puis passer à la journée suivante s'il en reste
    * Il y a un log de Day pour chaque OrderBook de la simulation


## 2 - Anatomie des différents logs

### 2.1 - Order

* Order is an Abstract class and there is different types of Order
     - **General Order** : The abstract class that gives general structure
     - **CancelOrder** : Order to cancel another order
     - **IcebergOrder** : Large order in terms of quantity hidden in small parts (small orders). See http://www.investopedia.com/terms/i/icebergorder.asp
     - **LimitOrder** : Buy or sell at a specified price or better
     - **MarketOrder** : Buy or sell immediately at the best available current price
     - **UpdateOrder** : Allows to update the quantity of an existing order

* Semantic of Orders logs :
     - **General Order** : `"Order";obName;senderName;extId;type`
     - **CancelOrder** : `"Order";obName;senderName;extId;type;extIdToKill`
     - **IcebergOrder** : `"Order";obName;senderName;extId;type;dir;price;part;initQuty;valid`
     - **LimitOrder** : `"Order";obName;senderName;extId;type;dir;price;quty;valid`
     - **MarketOrder** : `"Order";obName;senderName;extId;type;dir;quty;valid`
     - **MarketOrder** : `"Order";obName;senderName;extId;type;extIdToUpdate`

* Log field explanation
     - **Order** : The log type (here 'Order')
     - **obName** : Order book name (=symbol)
     - **senderName** : The name of the Agent that send the order, "UNKNOWN" by default
     - **extId** : Order ID (used to cancel or updated it, for instance)
     - **extIdToKill** : ID of the order to kill for a CancelOrder
     - **extIdToUpdate** : ID of the order to update for an UpdateOrder
     - **type** : Order type (L=LimitOrder, C=CancelOrder, I=IcebergOrder, M=MarketOrder, U=UpdateOrder)
     - **dir** : Order direction (A=ASK (selling) and B=BUY (buying))
     - **part** : For IcebergOrder, the quantity of smaller orders to send to complete the all IcebergOrder
     - **initQuty** : For IcebergOrder, the initial quantity of the order
     - **quty** : Quantity to sell/buy
     - **valid** : Order validity

**"Order; obName; sender; extId; type; dir; price; quty; valid"**

* **Order** : Type de ligne courante, ici "Order"
* **obName** : Le nom de l'OrderBook, c'est à dire du symbole
* **sender** : Agent responsable de l'émission de l'ordre
* **extId** : Identifiant de l'ordre, utilisé par exemple pour supprimer ou mettre à jour un ordre
* **type** : nature de l'ordre(L=LimitOrder, C=CancelOrder, I=IcebergOrder, M=MarketOrder, U=UpdateOrder)
* **dir** : direction de l'ordre (A=ASK (selling) and B=BUY (buying))
* **quty** : quantité que l'agent choisit d'acheter/vendre
* **valid** : validité de l'ordre

### 2.2 - Exec

**"Exec; agentSenderName-orderExtId"**

* **Exec** : Type de ligne courante, ici "Exec"
* **agentSenderName**-orderExtId : nom de l'agent qui a envoyé l'ordre et id de l'ordre


### 2.3 - Agent

**"Agent; name; cash; obName; nbInvest; lastFixedPrice"**

* **Agent** : Type de ligne courante, ici "Agent"
* **name** : nom de l'Agent
* **cash** : le cash de l'agent
* **obName** : l'OrderBook qui vient d'être modifié (log Agent = match de deux ordres ask-bid)
* **nbInvest** : quantité de l'order book donné possédée par l'Agent
* **lastFixedPrice** : dernier prix fixé pour l'order book



### 2.4 - Price

**"Price; obName; price; executedQuty; dir; order1; order2; bestask; bestbid"**

* **Price** : Type de ligne courante, ici "Price"
* **obName** : l'OrderBook qui vient d'être modifié (log Price = match de deux ordres ask-bid)
* **price** : le prix généré par le match de deux ordres
* **executedQuty** : la quantité échangée
* **dir** : direction générée par le prix
* **order1** : identifiant de l'ordre générant le prix
* **order2** : identifiant de l'ordre qui match avec le premier ordre
* **bestask** : le meilleur prix actuel d'achat
* **bestbid** : le meilleur prix actuel de vente



### 2.5 - Tick

**"Tick; numTick; obName; bestask; bestbid; lastPrice"**

* **Tick** : Type de ligne courante, ici "Tick"
* **numTick** : le numéro du Tick actuel dans la période
* **obName** : le nom de l'order book
* **bestask** : meilleur prix d'achat pour l'order book donné
* **bestbid** : meilleur prix de vente pour l'order book donné
* **lastPrice** : dernier prix fixé pour l'order book donné


### 2.6 - Day

**"Day; NumDay; obName; FirstfixedPrice; LowestPrice; HighestPrice; lastFixedPrice; nbPricesFixed"**

* **Day** : Type de ligne courante, ici "Day"
* **NumDay** : le numéro du jour (0 pour le premier jour)
* **obName** : le nom de l'order book
* **FirstfixedPrice** : premier prix fixé
* **LowestPrice** : prix le plus bas de la journée
* **HighestPrice** : prix le plus haut de la journée
* **lastFixedPrice** : dernier prix fixé
* **nbPricesFixed** : nombre de prix fixés




