Bitcoin (BTC) transactions often include **two** destination addresses: one for the recipient and another as a **change address** linked to your Ledger account. This system resembles cash transactions and stems from Bitcoin’s use of [UTXOs](https://www.ledger.com/academy/glossary/unspent-transaction-output-utxo#:~\:text=An%20Unspent%20Transaction%20Output%20or,leftover%20cryptocurrency%20in%20a%20transaction.) to track your BTC balance.

This change-address system is also seen in blockchains similar to Bitcoin, which employ UTXO accounting, such as Bitcoin Cash (BCH), Cardano (ADA), Litecoin (LTC), Dogecoin (DOGE), Avalanche X-Chain, Horizen (ZEN) and Zcash (ZEC).

However, the change-address system does **not** apply to accounts like Ethereum (ETH), XRP, and many others. For instance, Ethereum (ETH) or XRP addresses are **static** and remain unchanged after each transaction.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## How it works

When a transaction does not entirely consume the coins it is spending, the difference is known as change. The change is sent back to an automatically generated address called the **change address**.

You can compare UTXO-based transactions with cash. Imagine you buy a hotdog that costs $5 with a $10 bill. In return, you will get a $5 bill of change. This change belongs to you and it will come back to your wallet. In that comparison, your wallet with $5 is a ‘**change address’**, still yours but a different bill. The same goes for BTC.

Example: 

1. John has 1 BTC and sends it to me. John has 0 BTC, and I now have 1 BTC.
2. I then send 0.2 BTC to my friend Suzy
   * 0.2 BTC goes to Suzy’s account
   * 0.8 BTC goes to **my** change address => my BTC account
3. My total account reflects the remaining 0.8 BTC

<img height="305" width="1177" alt="images/6470394372253.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360033802154A.png" />

* Ledger Live automatically generates a fresh change address for every new transaction that does not fully spend its inputs.
* Ledger Live automatically takes care of change, you do not have to track the coins on your change addresses.
* It is not possible to check which address is your change address in Ledger Live. You can check your Bitcoin change addresses using [Electrum](https://support.ledger.com/article/115005161925-zd).

####  Address verification

Always verify receiving addresses on your Ledger device and send a small amount first before sending larger amounts. Never assume that an address shown in the transaction details is yours!

## Change addresses in Ledger Live

It is not only Bitcoin that uses the change addresses model in Ledger Live but other crypto-assets apply the same UTXO model too:

* Bitcoin
* All Bitcoin-similar crypto-assets
  * Bitcoin Cash
  * Bitcoin SV
  * Litecoin
  * Dogecoin
* Zcash
* Dash
* Cardano
* Qtum
* Other assets that use [xpub](https://support.ledger.com/article/360011069619-zd) (extended public key) and generate different receiving addresses