Use cases & acceptances tests:
== Part 1 – System
1.1 - System initialization:
Actor: The System.
Pre–conditions: None.
Post-conditions: Existence of all the necessary entities according to the correctness
                                 limitations.
Main flow:
          1- Create a connection to the payment system.
          2- Create a connection to the suppliers.
          3- Initialize the store system.
          4- Create a system admin.
Alternative flow:
          1- Failed to create connection to payment/suppliers.
          2- Close the system.
Positive test: Initialize the system when all the connections to the external systems
                        are available.
Negative test: Initialize the system when at least one connection to the external
                          systems aren’t available.

1.2 – Change/Swap/Add external system support:
Actor: The system.
Pre-Conditions: None.
Post-Conditions: The interface workflow works as expected.
Main flow:
          1- Initialize an external support system.
          2- Change the system to another system.
          3- Send an appropriate request to the system.
          4- Get a confirmation.
Alternative flow:
          1- Initialize an external support system.
          2- Change the system to another system that isn’t available.
          3- Send an appropriate request to the system.
          4- Get an error.
Positive test: Change an external support system and checks for its availability.
Negative test: Change an external support system to unavailable support system.




1.3 – Payment
Actor: The system.
Pre-Conditions: The payment system is already initialized.
Post-Conditions: Transfer the payment request successfully to the payment service.          
                               and getting back an indication If the payment was successful/unsuccessful.
Main flow:
           1- Make a payment request.
           2- Send the request to the payment system.
           3- Get back a confirmation.
           4- show the confirmation to the user.
Alternative flow:
           1- Make a payment request.
           2- Send the request to the payment system.
           3- Get back an error.
           4- show the error to the user.
Positive test: Make a valid payment request and send it to the payment system.
Negative test: Make an invalid payment request and send it to the payment system.

1.4 – Supply
Actor: The system.
Pre-Conditions: The supply system is already initialized.
Post-Conditions: Transfer the supply request successfully to the supply service and
                               getting back an indication if the supply request was approved/declined.
Main flow:
          1- Make a request for supply.
          2- Send the request to the supply system.
          3- Get back confirmation.
          4- Show the confirmation to the user.
Alternative flow:
          1- Make a request for supply.
          2- Send the request to the supply system.
          3- Get an error from the supply system or get decline from the supplier.
Positive test: Make a valid supply request and send it to the supply system.
Negative test: Make an invalid supply request and send it to the supply system. 
Negative test: Make a valid supply request, send it to the supply system and get declined
                          from the supplier.






1.5 – Real-Time Notification
Actor: The system.
Pre-Conditions: User is logged in.
Post-Conditions: A notification is shown for the user.
Main flow:
          1. A user in connected to the system.
          2. An action related to the user happened.  
          3. An appropriate notification is generating.
          4. The notification is shown to the user.
Alternative flow:
          1. A user in connected to the system.
          2. An action related to the user happened.  
          3. An appropriate notification doesn't not generate. 
          4. The user it not notified.
Positive test: Connect a user to the system and make an action that requires the user to be
                         notified about it.
Negative test: Connect a user to the system and make an action that doesn’t requires the
                          user to be notified about it.

1.6 – Saved Notification
Actor: The system.
Pre-Conditions: User is registered to the system.
Post-Conditions: When a non-guest user entering to the system, an notify that was saved
                               for him will be shown to him.
Main flow:
          1- An action related to some non-guest user happened.  
          2- An appropriate notification is generate.
          3- The user is connecting to the system.
          4- The notification is shown to the user.
Alternative flow:
          1- An action related to some non-guest user happened.
          2- An appropriate notification doesn't generate.
          3- The user is connecting to the system.
          4- The notification isn't shown to the user.
Positive test: Make an action that requires the user to be notified about it without
                         the user being connected. Connect the user and checks if he got an
                         appropriate notification.
Negative test: Make an action that isn't requires the user to be notified about it
                          without the user being connected. Connect the user and check that
                          the user didn’t get any notification.




== Part 2 – Guest buyer:
2.1 Guest Login
Actor: User.
Pre-conditions: User not logged as guest user already.
Post-conditions: User is logged in as a guest.
Main flow:
          1- User enters a unique username.
          2- User is now logged in to the system as a guest.
Alternative flow:
         1- User enters username that is already in use.
         2- While username is not unique:
             2.1- User enters username again.
         3- User is now logged in to the system as a guest.
Positive test: The user tries to enter with a unique username.
Negative test: The user tries to enter with a username that already exist.

2.2 Guest disconnect
Actor: User.
Pre-conditions: User is logged in as a guest.
Post-conditions: User is logged out of the system.
Main flow:
          1- Guest logged out.
          2- Go back to start activity.
Alternative flow: None.
Positive test: The guest user tries to go back to the start activity.
Negative test: The user isn’t connected as a guest tries to go back to the start 
                          activity.

2.3 Member register
Actor: User.
Pre-conditions: User logged in as guest.
Post-conditions: The user is now a member but is still not logged in.
Parameters: Personal Information, Password.
Main flow:
           1- User enters personal information and password and try to register.
           2- Personal information and password get checked for correctness.
           3- New member user is created and saved.
Alternative flow:
           1- User enters incorrect personal information and password and try to register.
           2- The user get banned from the system.
           3- The user is notify that his personal information were incorrect.
Positive test: The user tries to register with its username and a new password.
Negative test: The user tries to register with an existing username.
2.4 Member Login
Actor: User.
Pre-conditions: User (who is a member) isn’t logged in as a member.
Post-conditions: The user is logged in.
Parameters: Username, Password.
Main flow:
          1- User enters username and password and login.
          2- The username and password get checked for correctness.
          3- Change user status to logged in as a member.
          4- Combine the current cart with the member cart.
Alternative flow:
          1- User enters username and password that does not match any registered member.
          2- The user get banned from the system.
          3- The user is notify that his username and password were incorrect.
Positive test: The user is registered to the system and tries to login with his username and
                         password.
Negative test: The user is not registered to the system and tries to login with some
                           username and password.

2.5. Get stores and product's information
Actor: User.
Pre-conditions: User is logged in.
Post-conditions: None.
Parameters: None.
Main flow:
          1. For all stores registered in the system:
              1.1. show all store information.
          2. For each product in a store:
              2.1. show all product information.
Alternative flow:
          1. There are no stores registered in the system, and the user doesn’t get the
               information.
           2. There are no products registered in a store, and the user doesn’t get the
               information
Positive test: The user asks for the information about all the stores.
Negative test: The user asks for the information about all the stores when there are.
                             no stores.






2.6 Search product
Actor: User.
Pre-conditions: User is logged in.
Post-conditions: None.
Parameters: Product name, Category, Key words, Price range, Product rating,
                         Store rating.
Main flow:
          1- For each product exists in the system's database:
              1.1. if a product matches the given parameters – display it and its information.
          2- else: skip to next product.
Alternative flow:
          1- All the products don't match the parameters.
          2- The user doesn't get any product.
Positive test: The user tries to search a product with a valid parameter of a product
                         that exists in the system.
Negative test: The user tries to search a product with invalid parameters – such that
                          there aren’t any product that matches those parameters.

2.7 Save product in cart
Actor: User.
Pre-conditions: User is logged in.
Post-conditions: Bag of the given user contains the desired product.
Parameters: Store information, Product information.
Main flow:
          1. The user request to add the product to his bag.
          2. If the user doesn't have bag for this product's store – create it.
          3. Add the product to the user's bag of this store.
Alternative flow:
          1. The user chooses to save an invalid product
          2. The product doesn't add to the user cart.
Positive test: The user tries to add a product that exists in some store's stock.
Negative test: The user tries to add a product that is out of stock in every store.

2.8.1 Get cart information
Actor: User.
Pre-conditions: User is logged in.
Post-conditions: None.
Main flow:
           1- User request to get information on his personal cart.
           2- Display all bags and products in the user’s cart.
Alternative flow:
           1. The user’s cart is empty, and the user doesn’t get any information.
Positive test: The user requests to see his cart while the cart is not empty.
Negative test: The user requests to see his cart while the cart is empty.
2.8.2 Edit cart
Actor: User.
Pre-conditions: User is logged in.
Post-conditions: The chosen product's fields are updated.
Main flow:
          1- User request to get information on his personal cart.
          2- Display all bags and products in the user’s cart.
          3- The user chooses a bag and an product that he wishes to edit.
          4- The user updates the relevant fields of the chosen product.
          5- The product's new updated information is saved to the database.
Alternative flow:
          1- The user’s cart is empty, and the user doesn’t edit anything.
Positive test: The user tries to remove an product from his cart.
Negative test: The user tries to change the quantity of an product in his cart to be
                           bigger than the stock's quantity.

2.9 Purchase product – connected to use case 7.1
Actor: User, store-owner.
Pre-conditions: User is logged in ,Payment system is initialized.
post-conditions: cart is empty.
Parameters: Payment information.
Main flow:
          1- All the products that are in the user's cart are in stock.
          2- The user entered his personal payment information and sends the payment request.
          3- Send the user's payment information to the payment system.
          4- Receive feedback from the system whether the payment was successful or not.
               4.1- If payment was approved – remove the product from the user's cart.
               4.2- if payment was declined – notify the user.
          5- If current user logged as “Member” add purchase to member’s purchase history.
Alternative flow:
         1- product is not in stock – the user can't parches the product.
Positive test: The user tries to pay for his cart with valid and correct payment
                         information.
Negative test: The user tries to pay for his cart with invalid payment information.
Negative test: The user try to purchase without agree on the purchase type.







Part 3 – member:
3.1 – member logout
Actor: User.
Pre-condition: User is a member.
Post-condition: User is a guest.
Main flow:
              1- Changing user status from member to guest.
Alternative flow: None.
Positive test: User logged out.
Negative test: None.

3.2 – open a store
Actor: User.
Pre-condition: User is a member.
Post-condition: A new store is open, and the user is the store owner.
Main flow:
              1- User open the store with valid information.
              2- Create a new store.
              3- Make the user to a store founder of the new store.
Alternative flow: 
              1- User open the store with invalid information.
              2- The user get blocked, and doesn't add a new store.
Positive test:  User tries to open a new store with valid information.
Negative test: User tries to open a new store with valid information.













Part 4 - Actions of a store owner:
4.1.1 – Add product
Actors: store owner.
Pre-conditions: The new product does not exist in the store stock.
Post-conditions: The new product is now available at the store stock.
Main flow:
           1- The store owner chooses the "add new product" option to the store          stock.                  
              2- The store owner fills in the appropriate fields for the new product.
           3- The new product has been successfully added to the store stock. 
Alternative flow: 
           1- The store owner chooses the "add new product" option to the store
                stock.
             2- The store owner fills in the invalid fields for the new product.
          3- The store owner is denied and doesn't get approver to add the new
               product.
Positive test: The store owner adds new product with valid information.
Negative test: The store owner tries to add a new product with negative price.


4.1.2 – Remove product
Actors: store owner.
Pre-conditions: The product exists in the store stock.
Post-conditions: The product is not available anymore at the store stock.
Main flow: 
     1- The store owner choose the "Remove product" option.              
             2- The product was removed from the store stock.  
Alternative flow: - None
Positive test: The store owner removes a product from the store stock.
Negative test: The store owner tries to remove product unsuccessfully.


4.1.3 – Edit product
Actors: store owner.
Pre-conditions: The product exists in the store stock.
Post-conditions: Update product details.
Main flow: 
     1- The store owner choose the "Edit product" option.              
             2- The product field update with valid details.  
Alternative flow: 
1- The store owner chooses the "Edit product" option.                  
             2- The product field update with invalid details.  
Positive test: The store owner tries to update the product field with valid
                        information.
Negative test: The store owner tries to update the product fields with invalid
                          information (like update the price to negative number).

4.2.1 – Define types of discounts and purchase
Actors: Store owner.
Pre-conditions: The discount and the purchase does not exist.
Post-conditions: The new purchase and discount exist in the store.
Main flow: 
           1- The store owner defines new type of discount\purchase that can be
          available.     
              2- The new type discount\purchase is added to the store options of
     purchases.           
Alternative flow: 
          1- The store owner defines new type of purchase or discount that isn’t
         available.               
          2- The store owner gets denied and doesn't add the new type of
               discount/purchase. 
Positive test: The store owner tries to add a new legal type of purchase\discount
Negative test: The store owner tries to add an illegal type of purchase\discount.

4.2.2 – Edit types of discounts and purchase
Actors: Store owner.
Pre-conditions: The discount and the purchase does exist in the store.
Post-conditions: The type of purchase or discount is now updated.
Main flow: 
     1- The store owner chooses type of purchase or discount to update.              
             2- The store owner updates the relevant fields of the type or
     discount.           
Alternative flow: 
          1- The store owner chooses an invalid type of purchase or discount to
          update.        
          2- The store owner gets denied and doesn't edit the type of the
               discount/purchase.
Positive test: The store owner tries to edit legally a type of purchase or discount.
Negative test: The store owner tries to set illegal type of purchase or discount.

4.2.3 – Edit types of discounts and purchase
Actors: Store owner.
Pre-conditions: The discount and the purchase does exist in the store.
Post-conditions: The type of purchase or discount is now updated.
Main flow: 
          1- The store owner gets the types of purchase and discount that are
          available at the store.              
Alternative flow: 
          1- The store owner doesn't get any discounts/purchase because there is
               none.
 Positive test: The user requests the purchase and discount policies, and the
                         policies exist. 
Negative test: The user requests the purchase and discount policies and the are
                          no policies.
4.2.4 – Define types of purchase and discount for product
Actors: Store owner.
Pre-conditions: The new type of purchase or discount doesn’t exist for the chosen product.
Post-conditions: The new type of purchase or discount exists for the chosen product.
Main flow: 
          1- The store owner chooses a product.   
          2- The store owner defines new type of purchase or discount for the chosen product. 
          3- The new type or discount is added to the chosen product.    
Alternative flow: 
           1- The store owner chooses a product.
           2- The store owner defines an invalid type of purchase or discount for the chosen
               product.
Positive test: The store owner tries to add new legal type of purchase or discount for some
                         product.
Negative test: The store owner tries to add an illegal type of purchase or discount for some
                           product.

4.2.5 – Edit types of purchase and discount for product
Actors: Store owner.
Pre-conditions: The type of purchase or discount exists for the chosen product.
Post-conditions: The new type of purchase or discount exists for the chosen
                               product.
Main flow: 
          1- The store owner chooses a product.  
          2- The store owner chooses type of purchase or discount to update for the
               chosen product.
          3- The store owner updates the relevant fields of the chosen type or
                discount.    
Alternative flow: 
           1- The store owner chooses a product.
                                2- The store owner chooses an invalid type of purchase
                discount to update for the chosen product.
           3- The store owner gets denied and doesn't edit the type of the
               discount/purchase.
Positive test: The store owner tries to edit the type of purchase or discount for a
                         product with a legal policy.
Negative test: The store owner tries to edit the type of purchase or discount for
                          a product with an illegal policy.









4.2.6 – Get types of purchase and discount for products
Actors: Store owner.
Pre-conditions: There are products in the store.
Post-conditions: - None.
Main flow: 
          1- The store owner chooses products that have restrictions.   
          2- The store owner gets all the types of purchase and discount that are
          available for the chosen products.    
          3- The store owner updates the relevant fields of the chosen type or
               discount.    
Alternative flow: 
          1- The store owner chooses products that don’t have restrictions.
                            2- The store owner doesn't get any information.
Positive test: The store owner requests the purchase and discount policy for the
                         products when the policies exist.
Negative test: The store owner requests the purchase and discount policy for the
                          products when there are no policies.


4.4– Appointment of a new store owner.
Actors: Store owner.
Pre-conditions: The chosen user is a member and is not already a store owner
                             of the same store as the actor.
Post-conditions: The chosen member is now also a store owner of the same
                              store as the actor.
Main flow: 
          1- The store owner chooses a member.   
          2- The store owner appoints the chosen member to be store owner. 
Alternative flow: 
          1- The store owner chooses a member that is already a store owner of
               the store.
          2- The store owner gets denied and doesn't add the member as a store
               owner to this store.
Positive test: The store owner tries to appoint a user that is not already a store
                        owner of the same store.
Negative test: The store owner tries to appoint a user that is already a store
                          owner of the same store.











4.6– Appointment of a new store manager.
Actors: Store owner.
Pre-conditions: The chosen user is a member and is not already a store
                             manager of the same store as the actor.
Post-conditions: the chosen member is now a store manager of the same store
                               as the actor.
Main flow: 
           1- The store owner chooses a member.       
           2- The store owner appoints the chosen member to be a beginner store
                manager.
Alternative flow: 
           1- The store owner chooses a member that is already a store manager of
                the same store.
           2- The store owner gets denied and doesn't add the member as a store
                manager to this store.
Positive test: The store owner tries to appoint a user that is not already a store
                         manager of the same store.
Negative test: The store owner tries to appoint a user that is already a store
                           manager of the same store.

4.7 – Define and update management options
Actors: Store owner.
Pre-conditions: The chosen store manager was appointed by the actor.
Post-conditions: The chosen manager's management options are updated.
Main flow: 
          1- The store owner chooses a store manager that he appoints.   
          2- The store owner adds and updates the management options of the
              chosen manager with valid options.
Alternative flow: 
          1- The store owner chooses a store manager that he appoints.
          2- The store owner adds and updates the management options of the
               chosen manager with invalid options.
Positive test: The store owner tries to add or update the chosen manager's
                         management options with legal ones.
Negative test: The store owner tries to add or update the chosen manager's
                          management options with illegal options (for example – he gives
                          him the option to remove a store owner). 









4.9 – Store closing
Actors: Store owner.
Pre-conditions: Existing store
Post-conditions: The products of an inactive store are not included in the results
                               of product search in the market and users who are not store
                               owners or managers administrators cannot get information
                               about a closed store.
Main flow: 
          1- The store owner choose the option of "close store".
          2- The store close successfully.
Alternative flow: 
          1- The store owner chooses the option of "close store".
          2- The store close unsuccessfully, there's no store to close.
Positive test: The store owner requests to close the store and make it
                         successfully.
Negative test: The store owner requests to close the store and make it
                          unsuccessfully.

4.11 – Obtain information about officials and permissions
Actors: Store owner.
Pre-conditions: - None.
Post-conditions: - None.
Main flow: 
          1- The store owner gets all the information about officials and what
               permission managers have in the store.
Alternative flow: - None.
Positive test: The store owner requests and gets all the information about
                        officials and what permission managers have in the store.
Negative test: - None.

4.13 – Obtain information about purchase history.
Actors: Store owner.
Pre-conditions: - None.
Post-conditions: - None.
Main flow: 
          1- The store owner gets all the information about the purchase history in
               the store.
Alternative flow: 
          1- The store owner doesn't get any purchase information.
Positive test: The store owner requests the information about the purchase
                         history from the store when purchases were made.
Negative test: The store owner requests the information about the purchase
                           history from the store when there no purchases were made.


Part 5 – store manager:
5.1 – actions according to permissions
Actor: Store manager.
Pre-condition: None.
Post-condition: None.
Main flow:
              1- The store manager choose an action which he has the permission to do.
              2- The store manager do that action.
Alternative flow:
              1- The store manager choose an action which he hasn't have the permission to do.
              2- The store manager gets denied and doesn't make the action.
Positive test: The store manager preforms an action he has the permission to do. 
Negative test: The store manager preforms an action he hasn't have the permission to do.



Part 6 – system manager:
6.4 – getting information on purchases history of stores and costumers
Actor:  System manager. 
Pre-condition: None.
Post-condition: None.
Main flow:
              1- The system manager choose stores and customers which he wants to see their
                   purchase history.          
              2- The system manager gets the purchase history of the store/customer.
Alternative flow:
              1- The system manager chooses stores and customers which he wants to see their
                   purchase history.  
              2- The system manager doesn't get any purchase information.
Positive test: The system manager chooses a store/customer who have purchase history.
Negative test: The system manager chooses a store/customer who doesn’t have purchase
                          history.







Part 7 – purchase and discounts:
7.1 – purchase
Actors: User, store owner, store manager.
Pre-condition: None.
Post-condition: The user pay the amount of the purchase or decline.
Main flow:
              1- The user choose a purchase option and go through the instruction of the option.
              2- The user get the final amount to pay. 
              3- the transaction details get transfer to the payment system.
              4- The payment system approves the transaction.
              5- The user gets the approval.
Alternative flow:
              1- The user chooses a purchase option and go through the instruction of the option.
              2- The user get the final amount to pay. 
              3- The transaction details get transfer to the payment system.
              4- The payment system disapproves the transaction.
              5- The user gets the disapproval.
Positive test: The user choose a purchase option, get the final amount, enters his payment
                         details, and the payment system approve his payment.
Negative test: The user choose a purchase option, get the final amount, enters his payment
                         details, and the payment system disapprove his payment.

7.2 – discount
Actor: Store owner.
Pre-condition: None.
Post-condition: The discount was added to the products\store.
Main flow:
              1- The store owner choose the discount details.
              2- The store owner add the discount to the products\store.
Alternative flow: None.
Positive test: The store owner choose the discount details, and the discount is added to the
                         products\store.
Negative test: None.








Part 8 – level service requirements:
8.1- consistency
Actor: The system.
Pre-condition: None.
Post-condition: All the correctness constrains are taking place.  
Main flow:
              1- An action in the system preformed.
              2- All the correctness constrains are taking place.
              3- The system can continue and perform the next action.
Alternative flow:
              1- An action in the system preformed.
              2- At least one of the correctness constrains doesn't taking place.
              3- The system gets blocked until all the correctness constrains will take place
Positive test: None.
Negative test: None.

8.2- privacy
Actor: The system.
Pre-condition: None.
Post-condition: None.
Main flow:
              1- All the unique identification are not exposed to the users and cannot be recover.
Alternative flow: None.
Positive test: None.
Negative test: None.

