### Introduction

The OBSR blockchain includes the privacy-focused Zerocoin protocol (Learn More). This enables anonymous storage, spending, and staking of OBSR coin by way of Zero-Knowledge Proofs and an on-network mixing pool.

**How does it do this?**

Let's think of the OBSR network in layers — the first layer consists of basic, transparent pseudonymous transactions, and built on top of that is a more complex, privacy layer.

Zerocoin thus offers full anonymity by providing an integrated mixing service, separate from the blockchain: OBSR can be converted to a secondary off-chain token known as zOBSR, stored indefinitely, and spent anonymously to any OBSR address.

You can see this from the `Privacy` tab in the wallet.

[![Image from Gyazo](https://i.gyazo.com/45a8ad2e4899c037d9fa4a03b5b47f95.png)](https://gyazo.com/45a8ad2e4899c037d9fa4a03b5b47f95)

***

#### How do I take part in Zerocoin and its functions

On a newly installed wallet, a set amount of 10% of your total supply zOBSR will be minted by the wallet automatically, you can stop autominting, change the automint percentage and the preferred denominations that the zOBSR are minted in. You can find these settings at:

`Settings > Options > Main tab > You will then see zOBSR settings`

#### Manual minting with the QT

From the QT GUI wallet, open the Privacy tab, enter the amount of OBSR you would like to mint from your OBSR balance - you can use coin control to select the inputs too. You will need to enter whole numbers without decimals and once you are happy with amount and settings, click the 'Mint zerocoin' button. Some computational activity will occur and then after this the zOBSR will mature after 21 confirmations.

#### Do I have to take part in the Zerocoin minting and network operations?

Taking part is not mandatory - you can turn off Zerocoin in the settings via the GUI wallet. However taking part by minting as a collective will improve the liquidity of the zOBSR pool and effectiveness of the anonymity function. 

#### IMPORTANT

Any zOBSR you own is stored within the wallet.dat file, as with your regular OBSR coins. Refer to [this guide](https://github.com/observernet/obsr/wiki/Guide-to-backing-up-and-restoring-the-OBSR-Wallet) for detailed instructions. With zOBSR V2 the private keys can be backed up, more info on this process can be found [here](https://github.com/observernet/obsr/wiki/Backing-up-and-restoring-from-a-zOBSR-(zerocoin)-seed.).