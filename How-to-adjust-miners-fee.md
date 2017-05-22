Omniwallet uses dynamic fee calculations to determine a recommended miners fee for your address to use. 
This calculation is done any time you change the sending address or when sending Bitcoins you change the amount of Bitcoin you are sending and should automatically update the miners fee displayed for your transaction. 

## How does a transaction fee relate to my address
Every transaction has to have a miners fee in order for the network to relay it.  
This fee is calculated based off the size of a transaction. 
The size of a transaction is determined by a combination of the number of inputs and outputs the transaction uses. 
Every time a transaction is sent it consumes inputs and creates outputs. 

## How is the fee dynamically calculated
We use a few different sources to lookup recommended fee/Kb based on current network volume which are averaged together and then used to compute the recommended fee for your address to send a transaction at 
 _Normal, Fast and Faster_ speeds. 
* _Normal_ tx's should confirm in 1-3 hours
* _Fast_ tx's should confirm in 30-60 min
* _Faster_ tx's should confirm in under 30 min.
 
Note: Once a transaction has been broadcast the fee can not be changed.

## What is the mempool
Every transaction that is broadcast gets submitted to the blockchain memory pool. The memory pool (mempool) is a collection of unconfirmed transactions that are waiting on the network to be mined/confirm. Once a transaction is mined the network relays this to all connected peers and the transaction is removed from the unconfirmed mempool and becomes part of the blockchain. The unconfirmed mempool is constantly fluctuating in size. Generally, the more transactions in the mempool the higher the transaction cost needed to get a transaction confirmed sooner. During times of high use and congestion it is possible for a transaction to have a miners fee that is considered too low which, during times of low use would be considered high. [Click here to see what the mempool doing now](https://blockchain.info/charts/mempool-count?timespan=1week)

## How to adjust the transaction speed
When sending a transaction look for the pencil/edit icon next to the miners fee and click that to open the Miners Fee edit window. 
 * <a href="https://raw.githubusercontent.com/OmniLayer/omniwallet/master/www/assets/img/guides/fee/edit.png" target="_blank"><img src="https://raw.githubusercontent.com/OmniLayer/omniwallet/master/www/assets/img/guides/fee/edit.png" alt="edit" width="700" height="500"></a>

Simply choose the new transaction speed you wish to use and click Done to save the change.
 * ![Fee Chooser](https://raw.githubusercontent.com/OmniLayer/omniwallet/master/www/assets/img/guides/fee/choose.png)

## How to set a custom fee
Just like choosing between Normal, Fast and Faster, users have the option of selecting Custom and specifying their own fee. 

**NOTE:** While users can choose to set any fee they wish, choosing a very low fee can result in a tx that may take longer to confirm or possibly never get confirmed. 

## Why do I see the error: "Your 'From Address' does not have enough BTC to complete this transaction. Please send at least "xxx.yyyyyy" BTC to cover the estimated Total transaction cost."
Because every Omni Protocol transaction is, at it's base, a Bitcoin transaction, it is required to spend BTC to pay the applicable miners fee for transaction creation. This means your sending address needs to have enough BTC to create the transaction. If it doesn't, you will see this error message which will tell you approximately how much BTC you need to create the tx.
