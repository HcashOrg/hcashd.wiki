## HcashWallet-GUI Mainet Beta Version User Guide

> **Notice**: HashWallet GUI mainnet test version is only for test. The Hcash from CPU solo mining, CPU mining or transactions, is only for test.   

### 1. Download HcashWallet GUI Beta Version.
Please download the latest version from [https://github.com/HcashOrg/hcashwallet/releases](https://github.com/HcashOrg/hcashwallet/releases).  
+ Windows\_X64 version can be running on 64-bit Windows.  
+ Windows\_X86 version can be running on 32-bit Windows.  
+ MacOS version can be running on MacOS.  

### 2. Create wallet  
1. Press "Create wallet" button   
  ![login panel](images/user-guides/wallet-gui/en/2-1-1.png)
  ![create wallet](images/user-guides/wallet-gui/en/2-1-2.png)  
2. Setting up wallet password    
  ![set password](images/user-guides/wallet-gui/en/2-2-1.png)  
3. Copy wallet seed, and save your seed in your personal computer. The seed is important, and keep it secret. It is used for recovering wallet.  
  ![save the seed](images/user-guides/wallet-gui/en/2-3-1.png)  
4. After creating wallet successfully, HcashWallet will go to home page.  
  ![wallet main panel](images/user-guides/wallet-gui/en/2-4-1.png)

### 3. Two methods to get Hcash for test
#### Method 1：CPU solo mining
1. Setting CPU PoW mining threads  
  ![set threads](images/user-guides/wallet-gui/en/3-1-1.png)  
2. Press start, and start CPU mining  
  ![start mining](images/user-guides/wallet-gui/en/3-1-2.png)  
#### Method 2: Request Hcash for test from Dev. team  
Please send your hcash wallet address to  **hypercashcn@gmail.com** . And then Dev. team will send you 100 hcash for test.  

### 4. Buy PoS ticket for PoS mining
> Note: Fees for buying PoS ticket is only locking, it will return and can be spendable after 40960 key blocks. After your ticket is selected, you will receive PoS reward.  
> ![PoS reward1](images/user-guides/wallet-gui/en/4-1-1.png)  
> ![PoS reward2](images/user-guides/wallet-gui/en/4-1-2.png)    

### 5. Transfer Hcash
![transfer](images/user-guides/wallet-gui/en/5-1-1.png)  
### 6. Test Post-Quantum feature  
Hcash mainnet supports Post-Quantum feature which is more secure. Hcash mainnet is flexible that it supports both Post-Quantum and unPost-Quantum features. There are two accounts in HcashWallet: one is general account which doesn't support Post-Quantum feature, the other is Post-Quantum account which supports Post-Quantum feature. HcashWallet address of general account has prefix "Hs". And HcashWallet address of Post-Quantum has prefix "Hb".

The size of Post-Quantum signature is larger than ECDSA signature, thus the transaction fees is also more expensive than general ones. Users can click ```in``` or ```out``` to transfer Hcash between general account and Post-Quantum account. 

> ![poat-quantum](images/user-guides/wallet-gui/en/6-1-1.png) 

### 7. Recover Wallet  
We can use HcashWallet seed to recover your previous HcashWallet and get back your Hcash.
1. Press "Create wallet" buttom
  ![create wallet](images/user-guides/wallet-gui/en/7-1-1.png)  
2. Recover Wallet
  ![recover wallet](images/user-guides/wallet-gui/en/7-1-2.png)   
3. Setting password
  ![set password](images/user-guides/wallet-gui/en/7-1-3.png)  
4. Copy and paste seed to recover wallet
  ![recover wallet](images/user-guides/wallet-gui/en/7-1-4.png)  
