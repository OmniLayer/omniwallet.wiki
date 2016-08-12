How to export your Private key from Blockchain.info so you can import it into Omniwallet.org

**Note: This guide is NOT applicable to blockchain.info's newer Wallets, The ones that use a recovery phrase. At this time we are working on a new way to support these wallets.**

1. Login to blockchain.info 
1. Click '**Import/Export**' link in the second header 
1. Click '**I Understand**' to the advanced warning 
1. On the left side menu click '**Export unencrypted**' 
1. Enter your secondary password 
1. Select the '**Private Key Format**' of '**Bitcoin-QT Format**' 
1. In the window underneath you will see a bunch of json formatted text (text enclosed in {} braces).
1. Search for the last few lines that look like _"addr":"1Pd3<Your Address>","priv":"........"_
1. Your private key will be the shown after the "_priv_" and will start with either the number 5 or the letter K
1. Once you have this you can go to https://www.omniwallet.org and click '**Create a New Wallet**' (or log into a wallet you already created).
1. Once you have created and logged into your new wallet go to the '**My Address**' page and click the '**Import Address with Private Key**' Button.
1. Enter the private key you exported from blockchain.info and in a few moments that address should be added to your wallet and displayed in the list below giving you access to your BTC and any Omni Protocol Properties on that address.