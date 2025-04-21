This guide provides steps to analyze a Bitcoin (BTC) extended public key (xPub) with a block explorer. This is a quick way to understand your Bitcoin (BTC) balance. It focuses solely on Bitcoin (BTC) xPubs. Analysis for xPubs from other Bitcoin-like accounts, including Litecoin (LTC), Bitcoin Cash (BCH), or Zcash (ZEC), is not currently supported. You can **learn more** about xPubs [here](https://www.ledger.com/academy/crypto/what-are-hierarchical-deterministic-hd-wallets).

#### **Is it safe?**

Yes, [unlike sharing your 24-word recovery phrase](https://support.ledger.com/article/360005514233-zd), it is **safe** to share your xPub (extended public key). However, anyone with access to your xPub could use it to **spy** on your Bitcoin accounts. As such it’s best to keep your xPub as private as possible.\\



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## Step-by-step

1. Open **Ledger Live** and select your **Bitcoin (BTC) account**.
2. In the account, select the **settings wrench** icon.
    <img height="72" width="588" alt="images/6275524993309.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6275459128989A?oid=00D06000001SxsQ" />
    
3. Click on **> Advanced** to reveal your **xPub** and **copy** it.
   Make sure to **only** copy the characters contained **inside** the **” “,**
   *For example:*
   ***xpub**6BkMTgBrwVvFZ8bDfVCKv88(…)KLCFLiNc4XbuQUaXXXJa*
    <img height="333" width="588" alt="images/6275562513053.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6275459128989B?oid=00D06000001SxsQ" />
    
4. Click [this link](https://jlopp.github.io/xpub-converter/) to access the **converter tool**
5. Paste your xpub in the text box.

   ![images/10589471420573.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6275459128989C?oid=00D06000001SxsQ)
6. Select the **version** you want to convert your xpub into:

   ![images/10589486588445.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6275459128989D?oid=00D06000001SxsQ)
    **Which version should I choose?**

   The tool will output a **zpub…** or a **ypub…** public key.
   * It depends on your account type.
   * Ledger Live displays the **account type** next to the account name: <img height="71" width="552" alt="images/6279049207197.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6275459128989E?oid=00D06000001SxsQ" />
   * If you’re converting a **Native Segwit xPub**, select **zpub** spelled with a lowercase “z”.
   * If you’re converting a **Segwit xPub**, select **ypub** with a lowercase “y”.
   * Converting a **Legacy** or **Taproot** account is **not supported**.
7. **Copy** the zpub or ypub public key and navigate to [this website](https://blockpath.com/).
   Alternatively, you can also use [the Trezor Bitcoin explorer](https://btc1.trezor.io/).
8. **Paste** the public key into the **search box** and click **Explore**.
   Your account’s entire **transaction history**, **total received/sent** and **balance** appears.

<img height="581" width="1622" alt="images/6275939153821.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_6275459128989F.png" />