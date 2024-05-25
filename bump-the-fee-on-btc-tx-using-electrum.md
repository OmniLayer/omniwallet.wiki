### Before you start
* [Download and install Electrum](https://electrum.org/#download) on your computer.

### Step-by-step

* [Export your Omniwallet addresses private key](https://github.com/OmniLayer/omniwallet/wiki/How-do-I-Backup%5CExport-my-wallet-%5C-access-my-private-keys%3F)

* Open Electrum and create a new wallet

* Select 'Import Bitcoin addresses or private keys'
  * ![new_wallet](https://github.com/OmniLayer/omniwallet/assets/6587089/1bc04ddd-4a16-429f-bad8-579caedf8b69)

* Paste the private key for your address and click next
  * ![import](https://github.com/OmniLayer/omniwallet/assets/6587089/c1f936fb-18f0-411c-ab07-643313c2f534)

* Enter a password for the new wallet
  * ![encrypt](https://github.com/OmniLayer/omniwallet/assets/6587089/87f9b1cd-5274-4770-87e5-7ce2bbbbb4cc)

* Electrum will scan and then display your account transaction history.

* Right-click the stuck (unconfirmed) transaction and select Increase fee.
  * ![tx_history](https://github.com/OmniLayer/omniwallet/assets/6587089/f27ebe6c-2aed-422b-be08-9fdf4bd20427)

* Find the New Fee rate field, type in a higher fee rate (sat/byte) then click Ok.
  * You can use (https://mempool.space/) to find the optimal fee rate for your transaction.
  * ![bump](https://github.com/OmniLayer/omniwallet/assets/6587089/c04e7980-c0a6-42d1-9ef1-70803bb17150)
    * Note: You may need to Change the Method from 'Preserve Payment' to 'Decrease Payment'
 
* Click Sign to have Electrum sign the transaction.

* Then click Broadcast to complete the process
* You're done!