**Correctness Responsibilities:**

1-  When the ManagerFacade receives a request for new User, it will check if a user with such a username already exists.

2- The system will be initialized with a hardcoded SystemManager (which will be a Subscriber).

3- Owner and Manager are classes that extend Subscriber, and therefore they must be Subscriber (They are type of Subscriber).

4- Before accessing the market system, a user must be logged in as either a "Guest" or a "Subscriber". The first action a user will be asked to do is the login action.

5- A Subscriber who opens the shop will forever be its owner (cannot be removed).

6- PurchasePolicy and DiscountPolicy details are association classes with the Store. These default details will be handled in the code.

7- User’s shopping cart is a collection of Bags, each bag has an association to a single shop. As use-case 2.7 describes, a new bag will be created if there is no bag for the specified shop.

8- User’s shopping cart will be a private field.

9- Whenever a product is initialized in the system, The ProductHandler class will check that the initial quantity of the product is a positive number. 
When a user will purchase a product, a similar check will be done about the amount of the product the user wishes to buy compared to the quantity of the item in the stock.

10-

> 10.1- The debt collection will use the external payments system and will be done only upon an approved Transaction and will specify the details and the sum of the transaction.

> 10.2- a Transaction will have a field that describes its current state - approved, declined, not paid yet. These states will be determined based on approval from the payment and supply system. 

> 10.3- Only if a Transaction is approved, the money paid for the Transaction will be transferred to the seller, and the transfer will be done by the external payment system.

11- The User has associations to ProxyExternalSystem (this connection is described in the System Architecture Diagram), which will be connected through the RealExternalSystem class to the external systems. All User's requests to an external system will be go through the ProxyExternalSystem.


