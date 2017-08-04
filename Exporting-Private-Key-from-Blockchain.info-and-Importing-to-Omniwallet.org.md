# How to export your Private key from Blockchain.info so you can import it into Omniwallet.org. 
**This article has 3 sections - one for the new Blockchain.info wallets based of BIP39 seeds, one for classic wallet addresses imported into the new wallet and one for the classic old wallets.**


##For Blockchain.info's newer wallets based off a recovery phrase
_**Note:** Blockchain.info's new wallets make use of a bip39 recovery seed to generate **EVERY ADDRESS** and **PRIVATE KEY** in your Blockchain.info account. At this time it is not possible to extract only 1 address' private key so the only option is to make use of the recovery seed to gain access to the address that has your OmniTokens. Extreme care should be taken to perform the following steps on an airgapped/offline machine to preserve the possible integrity of your recovery seed. You may even want to consider this method a fallback/last resort and after completing the recovery actions discard all addresses/wallets/accounts and start a new Blockchain.info wallet._
**You have been warned**

1. If you have not already got your Blockchain.info recovery seed/phrase you will need to login to your Blockchain.info account and navigate to the 'Security Center' and then click on the 'Phrase Backup' Option under Level 1 (**Note:** Once you backup the recovery phrase you will not be able to access it again. Make sure you properly record this info)
1. If you have more than 1 wallet in your blockchain.info account you will need to determine which wallet contains the address you want to recover.
 1. In blockchain.info's wallet go to 'Settings-> Addresses'. You will see all your wallets listed by name. 
 1. If you only have 1 then your Account number for step 6 is 0. If you have more than 1 then use the 'Manage Address' button to display the addresses within each wallet until you find the wallet that contains the address you want to recover/import into Omniwallet. 
 1. Count down the list of wallets starting with 0 for the first/'My Bitcoin Wallet' and when you reach the wallet that has the address make note of its number. This will be the account number for step 6. 
1. Once you have your recovery phrase you will need access to the [Bip39 generator](https://github.com/dcpos/bip39)
 1. We recommend you download the 'bip39-standalone.html' file directly from github to thumbdrive
1. On your offline machine access/open/load the 'bip39-standalone.html' file
1. Enter your Blockchain.info recovery phrase/seed in the webpage next to 'BIP39 Mnemonic'
 1. Choose number of words = '12' (or set the number of words for how many were in your recovery phrase)
1. Scroll down to the 'Derivation Path' (leave BIP44 selected) and enter your account number from step 2 here. 
1. Leave all the rest of the entries set to their default
1. Scroll down to the 'Derived Addresses' section and you should now see a list of addresses that will match the list of addresses in blockchain.info for your wallet. 
1. Find the address in question and copy its private key. 
1. Once you have this you can go to https://www.omniwallet.org and click '**Create a New Wallet**' (or log into a wallet you already created).
1. Once you have created/logged into your wallet go to the '**My Address**' page and click the '**Import Address with Private Key**' Button.
1. Enter the private key you exported from blockchain.info and in a few moments that address should be added to your wallet and displayed in the list below giving you access to your BTC and any Omni Protocol Properties on that address.
1. If the newly imported address does NOT match the address you are expecting try taking a look at this article: [After importing my private key and the address I get is different than what I expected!](https://github.com/OmniLayer/omniwallet/wiki/Help,-After-importing-my-private-key-and-the-address-I-get-is-different-than-what-I-expected!)

## For Blockchain.info addresses imported into the New Blockchain.info Wallet from Blockchain.info's Classic Wallets

1. Login to your wallet on Blockchain.info 
1. Goto the 'Settings' Menu on the left
1. Goto the 'Addresses' Submenu under 'Settings' Menu
1. On the right side find the section named 'Imported Addresses'
1. Click on 'Manage Addresses'
1. On the new screen find the address you want to export the private key from
1. Click on the 'More Options' on far right side of that address
1. Select 'Private Key' and then 'Continue'
1. Choose the 'Private Key Format' : 'WIF'
1. Copy the Private Key listed and go to your Omniwallet
1. Once you have this you can go to https://www.omniwallet.org and click '**Create a New Wallet**' (or log into a wallet you already created).
1. Once you have created/logged into your wallet go to the '**My Address**' page and click the '**Import Address with Private Key**' Button.
1. Enter the private key you exported from blockchain.info and in a few moments that address should be added to your wallet and displayed in the list below giving you access to your BTC and any Omni Protocol Properties on that address.
1. If the newly imported address does NOT match the address you are expecting try taking a look at this article: [After importing my private key and the address I get is different than what I expected!](https://github.com/OmniLayer/omniwallet/wiki/Help,-After-importing-my-private-key-and-the-address-I-get-is-different-than-what-I-expected!)

## For Blockchain.info Classic Wallets

1. Login to your wallet on Blockchain.info 
1. Click '**Import/Export**' link in the second header 
1. Click '**I Understand**' to the advanced warning 
1. On the left side menu click '**Export unencrypted**' 
1. Enter your secondary password 
1. Select the '**Private Key Format**' of '**Bitcoin-QT Format**' 
1. In the window underneath you will see a bunch of json formatted text (text enclosed in {} braces).
1. Search for the last few lines that look like _"addr":"1Pd3<Your Address>","priv":"........"_
1. Your private key will be the shown after the "_priv_" and will start with either the number 5 or the letter K
1. Once you have this you can go to https://www.omniwallet.org and click '**Create a New Wallet**' (or log into a wallet you already created).
1. Once you have created/logged into your wallet go to the '**My Address**' page and click the '**Import Address with Private Key**' Button.
1. Enter the private key you exported from blockchain.info and in a few moments that address should be added to your wallet and displayed in the list below giving you access to your BTC and any Omni Protocol Properties on that address.
1. If the newly imported address does NOT match the address you are expecting try taking a look at this article: [After importing my private key and the address I get is different than what I expected!](https://github.com/OmniLayer/omniwallet/wiki/Help,-After-importing-my-private-key-and-the-address-I-get-is-different-than-what-I-expected!)