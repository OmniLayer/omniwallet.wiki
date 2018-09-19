At the moment Omniwallet does not natively support importing Mnemonic recovery phrases or XPRIV formatted private keys. This is because these represent more than 1 address so in order to import the address you want you first need to extract the specific private key for the address contained within. 

### Tools Required: 
* Offline Computer (highly recommend)
* Offline version of the site: https://iancoleman.io/bip39/ (see download link at bottom of link) 

### Steps
1. On your offline machine load up / open the offline version of the bip39 site
1. Either Enter your `recovery phrase` under the BIP39 Mnemonic section or if you have an `xprv` enter it under the BIP32 Root Key section
1. Scroll down to the 'Derivation path' and select the corresponding option used by your wallet software
   * Note: the default configuration options under BIP32, BIP44, ... should generally work. If you are having difficulty locating your address in the 'Derived Addresses' list you will need to consult the wallet software providers support documents or helpdesk for any special configuration information they utilized. 
1. Once you have select the appropriate 'Derivation Path' and updated any applicable path configuration details scroll down to the 'Derived Addresses' section
1. You should see a list of addresses, public keys and private keys which should match the list of addresses used by your wallet. 
1. Find the corresponding address you wish to import and copy the private key from the 'Private Key' column
1. If your address starts with `1` you may now follow these instructions to [Import a private key into Omniwallet](https://github.com/OmniLayer/omniwallet/wiki/Importing-a-Private-Key-into-Omniwallet.org)
1. If your address starts with `3` please continue on to our article about [Recovering Funds from a Segwit Address](https://github.com/OmniLayer/omniwallet/wiki/Recovering-funds-from-a-Segwit-Address)

