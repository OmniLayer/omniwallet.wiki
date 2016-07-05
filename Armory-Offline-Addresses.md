## Armory Version 
**Note:** The following feature will only work with **Armory Version 0.93.3 or greater**.
Earlier versions of Armory will not be able to recognize the unsigned transaction created below. 

## Adding an Armory Offline Address
To add an armory offline address you need to have the public key of your address.
To get it, you need to start Armory in Expert User mode.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/1.Lockboxes.png)

Click on the "Lockboxes" button on the Main UI and then click "Select Public Key".

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/2.Pubkey.png)

Select your address by clicking the address book button.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/3.AddressBook.png)

Check your address and click "Select Address button"

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/4.SelectAddress.png)

Copy your Public Key from the text box and bring it to your online machine.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/5.CopyPubkey.png)

Login to Omniwallet. In the My Addresses tab you can add an Armory Offline Address from the "Add special" dropdown.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/6.OmniImport.png)

Paste the Public key Hex into the text box and hit "Add address"

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/7.PastePubkey.png)

An icon is displayed to identify the offline address.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/8.OfflineIcon.png)

## Sending coins from an Armory offline address

When you select an offline address to send coins from, you will be presented with an unsigned armory transaction after confirming you want to send your funds. After verifying the data is correct click "Send Funds" to get the text for signing

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/9.ReviewSign.png)

You can now copy the text to a file or click save to download your transaction text to a file. Open that file on your Armory Offline Wallet in order to sign it.

When you have the Signed transaction, get it back to the Omniwallet "My Addresses" page, and select "Broadcast Transaction" from the options menu.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/10.OpenBroadcast.png)

On the modal presented paste your signed transaction text, and finally click "broadcast" to have your transaction sent to the network.

![](https://github.com/OmniLayer/omniwallet/blob/master/www/assets/img/guides/armoryoffline/11.PasteSigned.png)

If all the steps were taken correctly you will be presented with a success message, you can now check your transaction on the blockchain.
