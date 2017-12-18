> **Notice**: HashWallet GUI mainnet test version is only for test. The Hcash from CPU solo mining, CPU mining or transactions, is only for test.   

### 1. Download HcashWallet GUI mainnet test version.
Please download the latest version from [https://github.com/HcashOrg/hcashwallet/releases](https://github.com/HcashOrg/hcashwallet/releases).  
+ Windows\_X64 version can be running on 64-bit Windows.  
+ Windows\_X86 version can be running on 32-bit Windows.  
+ MacOS version can be running on MacOS.  

### 2. Create wallet  
1. Press "Create wallet" button   
![login panel](images/user-guides/walllet-gui/en/2-1-1.png)
![create wallet](images/user-guides/walllet-gui/en/2-1-2.png)  
2. Setting up wallet password    
![set password](images/user-guides/walllet-gui/en/2-2-1.png)  
3. Copy wallet seed, and save your seed in your personal computer. The seed is important, and keep it secret. It is used for recovering wallet.  
![save the seed](images/user-guides/walllet-gui/en/2-3-1.png)  
4. After creating wallet successfully, HcashWallet will go to home page.  
![wallet main panel](images/user-guides/walllet-gui/en/2-4-1.png)

### 3. Two methods to get Hcash for test
#### Method 1：CPU solo mining
1. Setting CPU PoW mining threads  
![set threads](images/user-guides/walllet-gui/en/3-1-1.png)  
2. Press start, and start CPU mining  
![start mining](images/user-guides/walllet-gui/en/3-2-1.png)  
#### Method 2: Request Hcash for test from Dev. team  
Please send your hcash wallet address to **hypercash@qq.com** or **hypercashcn@gmail.com** (please choose only one email address). And then Dev. team will send you 100 hcash for test.  

### 4. Buy PoS ticket for PoS mining
> Note: Fees for buying PoS ticket is only locking, it will return and can be spendable after 40960 key blocks. After your ticket is selected, you will receive PoS reward.  
![PoS reward1](images/user-guides/walllet-gui/en/4-1-1.png)  
![PoS reward2](images/user-guides/walllet-gui/en/4-1-2.png)    

### 5. Transfer Hcash
![transfer](images/user-guides/walllet-gui/en/5-1-1.png)  
### 6. Test Post-Quantum feature  
Hcash mainnet supports post-quantum feature which is more secure. Hcash mainnet is flexible that it supports both Post-Quantum and unPost-Quantum features. HcashWallet address with prefix "Hb" is used for post-quantum feature, and HcashWallet address with prefix "Hs" is used for unpost-quantum features. Currently, Post-Quantum feature is only running on console window.
1. Go into console window  
![cmd mode](images/user-guides/walllet-gui/en/6-1-1.png)  
2. list wallet post-quantum account (default account name for post-quantum: `postquantum`, command: `hcashctl --wallet listaccounts`)  
![check account](images/user-guides/walllet-gui/en/6-2-1.png)   
3. Get Post-Quantum wallet address: (Post-Quantum address is with prefix "Hb". Command:` hcashctl --wallet getnewaddress "postquantum"`)
![get address](images/user-guides/walllet-gui/en/6-3-1.png)     
4. Transfer hcash to Post-Quantum address (command: `hcashctl --wallet sendtoaddress "Hbxxxxxx" "amount"`)  
![transfer](images/user-guides/walllet-gui/en/6-4-1.png)   
And then you can verify postquantum account balance with command: `hcashctl --wallet getbalance`)  
 
### 7. Recover Wallet  
We can use HcashWallet seed to recover your previous HcashWallet and get back your Hcash.
1. Press "Create wallet" buttom
![create wallet](images/user-guides/walllet-gui/en/7-1-1.png)  
2. Recover Wallet
![recover wallet](images/user-guides/walllet-gui/en/7-1-2.png)   
3. Setting password
![set password](images/user-guides/walllet-gui/en/7-1-3.png)  
4. Copy and paste seed to recover wallet
![recover wallet](images/user-guides/walllet-gui/en/7-1-4.png)  
