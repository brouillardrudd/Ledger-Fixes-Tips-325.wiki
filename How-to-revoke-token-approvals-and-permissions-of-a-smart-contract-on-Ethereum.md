This article explains how to revoke token approvals and permissions of a smart contract on Ethereum.

If you signed a [malicious smart contract](https://www.ledger.com/academy/smart-contract-functions-essential-red-flags-to-know-about) or if the signed smart contract was exploited, you can revoke your approvals and permissions. You also can revoke the approvals if you don’t want to interact with a specific smart contract.

## What is a smart contract? 

Smart contracts are programs that are stored on the blockchain and run when the predetermined conditions are met. Smart contracts are used to simplify and automate the execution of the agreement between the parties. They also reduce the time for execution and exclude or minimize the involvement of intermediaries.

## What are token approvals and permissions?

Token approvals and permissions are granted by you to decentralized applications (smart contracts and protocols) to access tokens and NFTs in your crypto wallet. Approvals can apply to ERC-20, ERC-721, and ERC-1155 tokens and NFTs. 

#### **Important note**

The Etherscan Token Approval tool is working in the beta version. Ledger does not give any warranties and will not be liable for any loss, direct or indirect through continued use of this tool.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## Before you start

* Close Ledger Live as it may conflict with the MetaMask wallet.
* Make sure you’re [connected to your Ledger ETH account on MetaMask](https://support.ledger.com/article/4404366864657-zd).
* [E](https://support.ledger.com/hc/en-us/articles/4405481324433-Enable-blind-signing-in-the-Ethereum-ETH-app?support=true)[nable Blind Signing for the ETH app on the Ledger device](https://support.ledger.com/article/4405481324433-zd).

## How to revoke a token approval

In this tutorial, for revoking the token approval of a smart contract, we will be using [Etherscan’s Token Approval tool](https://etherscan.io/tokenapprovalchecker). As this tool is provided by a third party, we cannot guarantee its complete functionality. Revoking a transaction will cost gas fees.

1. Go to [Etherscan’s Token Approval tool website](https://etherscan.io/tokenapprovalchecker).
2. Click **Connect to Web3.**
3. Choose **MetaMask** in the pop-up window.
4. In MetaMask, choose your Ledger ETH account and click **Next**.
5. Click **Connect**.
6. In [Etherscan’s Token Approval tool](https://etherscan.io/tokenapprovalchecker), you will see all the approvals for that account:
   * Select the ERC-20 tab for token approvals
   * Select the ERC-721 tab for NFT approvals
   * Select the ERC-1155 tab for NFT approvals
7. Once you located the approval that you want to revoke, click the **Revoke** button next to it.
8. Check the Token information & Spender and click **Revoke**.
9. Check the transaction details on MetaMask and click **Confirm** (make sure your Ledger device is unlocked and the ETH app is open).
10. Review the transaction on your Ledger device and click **Accept and send**.

You’ve successfully revoked a token approval.

<img height="800" width="1425" alt="images/8725376375453.gif" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_8700644160925A.gif" />