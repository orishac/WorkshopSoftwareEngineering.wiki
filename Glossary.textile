**Market**: Accesses the entire system and performs the operations of the system.
**User**: Any Person that uses the system. Can be buyer, seller, manager.
**Guest**: A user of the system who didn't log in.
**Member**: A user that is registered, and performed a successful logging-in.
**Store Founder**: A member that opened a store, can appoint another store owner.
**Store Owner**: A member that was assigned by the founder of the store to be an owner.
**Store Manager**: A member that was assigned by a store owner. Has permissions that the store
                            owner who assigned him gave him.
**System Manager**: A member that is responsible for all the other users and stores of the system.
                                Also, is responsible for external services such as product supply and debt
                                collection.
**Bag**: The collection of products chosen by a user, from a specific store. The bag wasn't paid for yet. 
**Cart**: All the bags of a user.
**Payment System**: An external system that is in charge of a user's payment.
**Delivery System**:An external system that is in charge of deliveries to users.
**Store Transaction**: Completed purchase of a user from a specific store. 
**User Transaction**: A collection of store transactions of a user in the same purchase.
**Transaction History**: All previous purchases of a user, or purchases from a store.
**Purchase policy**: Defines who is allowed to buy products in the store, what are the possible
                              purchase routes, And what the rules apply to them.
**Purchase type**: There are several options for purchasing products in the store. 
                            Different products can be sold in different types of purchase, as long as the
                            type of purchase is made possible by the purchase policy.
**Rule**: Defines who is eligible for a discount, and what types of discounts are available.
**Simple Discount**: Decrease in percentage of the price of a product, category, or store.
**Condition Discount**: Simple discount with a rule. Can also be a composition of simple discounts, or conditional discounts recursively.
