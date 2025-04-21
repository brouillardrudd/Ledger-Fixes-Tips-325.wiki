A slow Bitcoin (BTC) transaction may occur when the fee attached is low during peak network activity. This results in other transactions with higher fees taking priority, causing your transaction to take longer to process. Rest assured, your funds are completely secure, and it’s possible to resolve this issue by using a wallet such as Electrum, which allows you to increase the fee and expedite the process. 

However, please note that once a Bitcoin transaction has been confirmed on the blockchain, it is final and can no longer be sped up, reverted, or canceled. 

#### ****** **Have a Taproot BTC account and need to speed up your BTC transaction?**

If you have a Taproot account and want to accelerate your Bitcoin (BTC) transaction, consider using Sparrow Wallet instead of Electrum.

This article describes how to **speed up** a **stuck or slow Bitcoin (BTC) transaction** with **Electrum**.

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## Before you start

* Make sure to **update Ledger Live** to the **latest version**.
* Make sure that your Ledger device is running the latest OS (firmware) version.
* Make sure you’re running the **latest version** of the [Bitcoin (BTC) app](https://support.ledger.com/article/115005195945-zd).
* [Download and install Electrum](https://electrum.org/#download) on your computer.

## Video instructions

## Step-by-step

1. Connect your Ledger to your computer, unlock it then open the **Bitcoin app**.
   Your Ledger displays: **Bitcoin is ready**.
2. Open **Electrum**.
3. Select **Next**.
   The “**Wallet:** field at the top does **not** need to be changed.
4. Select **Standard Wallet** then click **Next**.
   ![images/6184876558621.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037A?oid=00D06000001SxsQ)
5. Select **Use a hardware device** then click **Next**.
   Before clicking **Next**, make sure that your Ledger device is **unlocked** and the **Bitcoin (BTC) app** is **opened** on your Ledger device.
   ![images/6184913014301.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037B?oid=00D06000001SxsQ)
6. Select your Ledger device then click **Next**.
   ![images/6184835425693.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037C?oid=00D06000001SxsQ)
7. Select the **derivation path.**
   If your Bitcoin account was created via **Ledger Live**, the **default** derivation path is **native segwit (p2wpkh).**
   ![images/6184916380317.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037D?oid=00D06000001SxsQ)
8. Tick **Encrypt wallet file** and click **Next.**

   Electrum displays your account **transaction history**.
   If not, [please go back to step 7](https://support.ledger.com/article/6183300395037-zd#try_again) and **try a different derivation path/address type.**
9. **Right-click** the **stuck (unconfirmed)** transaction and select **Increase fee**.
   ![images/6185215210141.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037F?oid=00D06000001SxsQ)
10. Navigate to the **New Fee rate** field, type in a higher fee rate (sat/byte) then click **Ok**.
    You can use [https://bitcoinfees.gitlab.io/](https://bitcoinfees.gitlab.io/) to find the **optimal** fee rate for your transaction.
    ![images/6185222799901.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037G?oid=00D06000001SxsQ)
11. Click **Sign**.
    ![images/6185257084061.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037H?oid=00D06000001SxsQ)
    Electrum displays:  **Confirm Transaction on your Ledger device…**
    Your Ledger displays: **Review output #**
12. Using the buttons, carefully review the **Amount**, **Address** then select **Accept**.
    Your Ledger displays: **Confirm transaction**.
13. Using the buttons again, review the new **Fees** and, if all looks good, **Confirm and send.**
    Your Ledger displays: **Application is ready.**
14. Back to Electrum click **Broadcast**.
    ![images/6185362348829.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037J?oid=00D06000001SxsQ)
    Electrum displays: **Payment sent** and the **destination address**.
15. Click **Ok**.
    You’re done!
    ![images/6185415890205.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_6183300395037K?oid=00D06000001SxsQ)