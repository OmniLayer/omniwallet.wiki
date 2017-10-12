To export a private key from your Bitcoin-Qt / Bitcoin Core client:

1. Launch your Bitcoin client
1. Click on '**help**' in the menu bar (top right)
1. Click on '**debug window'**
1. Select the '**console**' tab
1. If your wallet is protected by a passphrase (i.e. you have to enter a passphrase before you can send) unlock it by typing
 *    walletpassphrase "your walletpassphrase here" 600  
    dumpprivkey [your Bitcoin address here]  
 * This will return the private key which will start with the number 5
1. Once you have your private key if you had to unlock your wallet you can relock it by exiting or typing:
 * walletlock
1. Once you have this you can go to https://www.omniwallet.org and click '**Create a New Wallet**' (or log into a wallet you already created).
1. Once you have created and logged into your new wallet go to the '**My Address**' page and click the '**Import Address with Private Key**' Button.
1. Enter the private key you exported and in a few moments that address should be added to your wallet and displayed in the list below giving you access to your BTC and any Omni Protocol properties on that address.