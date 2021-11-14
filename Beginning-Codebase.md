I'm deriving MWL from SeaMonk, my first dApp on Cardano, which is a powerful automated tool for setting up a swap mechanism, an auction with minting capabilities, or a simple sale/swap..with the option to utilize smartcontracts. This is the obvious evolution for SeaMonk, which will most likely receive minimal changes going forward.

The codebase I'm beginning MWL with is a clone of the SeaMonk main repository as of the date when the source files are added to this repository. This state of code has the following functions:

Profile Type: Swaps (no batch processing)
* SmartContract Swap - BYOSmartContract or Compile-on-the-fly and dynamically compile your own in-app. Acts as a smartcontract "gateway", allowing you to share a normal wallet address which the app monitors and interacts with the SC on behalf of the transaction.
* Standard Wallet Swap - No smartcontract, just add a balance and tokens to the wallet to be monitored and the app will process incoming transactions according to the profile settings.

Profile Type: Mint/Auction
* Mint-on-Demand after Traditional/Timed Auction (timing can be triggered by transaction events)
* Mint-on-Demand after Reserve Price is hit, immediately to that buyer
* Mint-on-Demand after Sale, either a specific NFT or a Random NFT from a set/collection

Manual Run
* Mint an NFT manually/step-by-step

