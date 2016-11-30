### Why Does Omniwallet automatically invert my Buy Offer into a Sell Offer?
The short answer is that the Omni Protocol only understands and supports Sell Offers.

Since most classical exchanges control all the assets/money you have with them, they can automatically fill any order type they support and you place. 

The Omni Protocol only has controls over the coins you grant it. When you create an order on the OmniDex, You are granting the Omni Protocol the ability to match your order against another user's order and exchange the specified number of tokens between you and the user you have matched with. Since you are granting the protocol this authority for a specific asset in your control, you are essentially selling that asset. 

Lets look at 2 examples: 

Example 1: 
 * Bob wants to Sell 10 Maidsafe at a price of 0.5 OMNI per Maidsafe.
  * Using the Sell MaidSafeCoin Exchange Form he enters this information and the form automatically computes the Total Amount of OMNI he Desires: 5 OMNI
 * When Bob Submits this Order to network Omniwallet creates the transactions and broadcasts the Order as: 
  * User: Bob, Selling: MaidSafeCoin, Selling Amount:10,  Desires: OMNI, Desired Amount: 5
 * This all operates as expected and the order goes out exactly as Bob input it. 
 * 10 Maidsafe are deducted from Bob's usable/available balance and placed in a reserved state on the protocol. 
  * Now, when the order is matched, the protocol can automatically move the reserved balance between the matched users

Example 2:
 * Jack sees Bob's Order in the Orderbook and wants to Buy it.
 * He creates a Buy order for 10 Maidsafe and at a price of 0.5 OMNI per Maidsafe.
  * The Buy order form automatically computes Jack's Total Cost as 5 OMNI
 * When Jack submits this offer Omniwallet automatically inverts it to conform with the Omni Protocol requirements. It becomes
  * User: Jack, Selling: OMNI, Selling Amount: 5, Desires: MaidSafeCoin, Desired Amount: 10
   * **Note:** In the inverted state the calculated price becomes 2 MaidSafe per OMNI
 * 5 OMNI are now deducted from Jack's usable/available balance and placed in a reserved state on the protocol.
 * After the Order is submitted to the network and confirms it will match against any active orders, in this case Bob's. 

So what happens? Once Jack's order is confirmed on the network, the Omni Protocol automatically matches it against Bob's Order. 
 * Bob Wants to Sell 10 MaidSafeCoin and Jack wants to buy 10 MaidSafeCoin
 * Jack is effectively selling 5 OMNI and Bob is effectively buying 5 OMNI
So the protocol matches both orders and since it has been granted authority to move the reserved balances it credits Jack 10 MaidSafeCoin and Bob gets credited 5 OMNI.