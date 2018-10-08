### zOBSR Seed Backup

With the implementation of version 2 of Zerocoin, is it now possible and quite easy to export the zOBSR private seed for the client. This is a far safer way of backing up than just with the wallet.dat file alone that can by itself quite easily corrupt with sudden data loss or similar computer or user malfunction. The zOBSR seed is a character string, and can be safely stored away from the host machine and client on a couple of USB thumb drives, CDRs, Secure Photograph or even very carefully written down (but this is not generally advised)!!

#### How to Export the zOBSR seed

Whether the wallet is locked, or unlocked for staking / masternode functions, you will first need to fully unlock the wallet under the Settings menu.

1. Select **`Settings`**, then **`Unlock Wallet…`** and uncheck **`For anonymization, automint, and staking only`**.

> Alternatively, you can do this from Debug Console, which is where we will enter the export command anyway. Open the ‘Debug Console’ from the File Menu > Tools > Debug Console, then do:  
**`walletpassphrase <YourPassphrase> 600`**

2. In the debug console, run:
**`getzobsrseed`**

> A long character string with then be returned in the console - this is the PRIVATE seed of your zOBSR account holdings, keep this keep SAFE (preferably in encrypted storage), copy onto two external backup devices and do not disclose to anyone.

3. Don't forget to lock your wallet once again, and unlock for staking only if needed.

***

#### Importing the zOBSR seed phrase

1. Should you need to import the backed up zOBSR seed firstly unlock the wallet by doing:
**`walletpassphrase <YourPassphrase> 600`**  
2. After the wallet is unlocked for further functions, do: **`setzobsrseed <YourzOBSRseedHere>`**
 

After some computational time, the ‘success’ status will be returned and now the zOBSR seed has been imported into the client.





