## HcashWallet GUI 主链测试版本用户使用指南

声明：HcashWallet GUI主链测试版本仅供主链测试使用，挖矿产生的Hcash，以及在钱包中所产生的交易都仅供测试使用。

### 1. 下载HcashWallet GUI版本钱包  
 请到地址：[*https://github.com/HcashOrg/hcashwallet/releases*](https://github.com/HcashOrg/hcashwallet/releases)下载最新版本的HcashWallet GUI钱包。  
  + Windows\_X64版本仅用于在64位Windows中运行
  + Windows\_X86版本仅用于在32位Windows中运行
  + MacOS版本仅用于在MacOS中运行

### 2. 创建钱包  
1. 选择创建钱包  
![钱包登录界面](images/user-guides/wallet-gui/cn/2-1-1.png)
![创建钱包](images/user-guides/wallet-gui/cn/2-1-2.png)

2. 设置钱包密码
![设置密码](images/user-guides/wallet-gui/cn/2-2-1.png)

3. 复制钱包种子，并把钱包种子妥善保存，以后恢复钱包需要使用钱包种子
![保存种子](images/user-guides/wallet-gui/cn/2-3-1.png)

4. 创建钱包成功后，进入到钱包主界面
![钱包主界面](images/user-guides/wallet-gui/cn/2-4-1.png)

### 3. 通过两种方法获取测试使用的Hcash  
#### 方法一：使用PoW挖矿  
  1. 设置CPU PoW挖矿线程数  
    ![设置CPU PoW挖矿线程数](images/user-guides/wallet-gui/cn/3-1-1.png)  
  2. 点击启动按钮，启动CPU挖矿  
    ![开始挖矿](images/user-guides/wallet-gui/cn/3-2-1.png)

#### 方法二: 向开发者请求测试用的Hcash  
请把你的hcash钱包地址发送到hypercash@qq.com或者hypercashcn@gmail.com(两个邮箱发送其中一个即可)，收到邮件后，Hcash研发团队将会向你的地址发送100个hcash以供测试。注意，发送的Hcash只能用于主链的测试链。

### 4. PoS投票以及PoS挖矿  
PoS购票所花的Hcash，并不是转账给任何人，这些Hcash，还是归你所有，只是被暂时锁定，以后会自动归还。PoS购票仅仅需要花费非常少量的交易费用。  

PoS购票后，如果你的投票被选中，你将会有一笔PoS挖矿奖励。
![PoS挖矿奖励1](images/user-guides/wallet-gui/cn/4-1-1.png)  
![PoS挖矿奖励2](images/user-guides/wallet-gui/cn/4-1-2.png)    
### 5. 转账交易
![转账交易](images/user-guides/wallet-gui/cn/5-1-1.png)
### 6. 测试抗量子功能特性  
Hcash主链底层代码已经支持抗量子加密特性，同时也兼容非抗量子加密特性，用户可以自主选择，在这两种特性中灵活选择。主要体现在，抗量子特性的钱包地址是以“Hb”开头，其他钱包地址是非抗量子特性。用户可以在抗量子特性或者非抗量子特性的钱包地址中灵活转移Hcash。

> + 目前，**抗量子特性功能**需要通过**命令行**来执行。  
> + 抗量子特性地址 ： 以Hb开头  
> + 普通ECDSA地址： 以Hs开头  

测试步骤：  
  1. 点击命令行按钮，进入命令行模式  
    ![命令行模式](images/user-guides/wallet-gui/cn/6-1-1.png)  
  2. 查看钱包抗量子特性账户（账户名为： `postquantum`, 命令：`hcashctl --wallet listaccounts`）
    ![查看账户](images/user-guides/wallet-gui/cn/6-1-2.png)   
  3. 获取抗量子特性地址（地址以`Hb`开头，命令： `hcashctl --wallet getnewaddress postquantum`） 
    ![获取地址](images/user-guides/wallet-gui/cn/6-1-3.png)   
  4. 向抗量子特性地址转账，转账发起者可以是抗量子特性账户，也可以是非抗量子账户（命令： `hcashctl --wallet sendtoaddress “Hb开头地址” “金额”`，返回值为： 交易ID）  
    ![转账](images/user-guides/wallet-gui/cn/6-1-4.png) 
  5. 查看账户金额变动（命令：`hcashctl --wallet getbalance`，如果转账交易发送成功， postquantum 账户下可看到该笔金额处`unconfirmed`状态， 等待更多区块确认）  
    ![查看金额变动](images/user-guides/wallet-gui/cn/6-1-5.png)
  6. 抗量子特性账户向其他地址转账，收钱地址可以是抗量子地址，也可以是非抗量子地址（命令：`hcashctl --wallet sendfrom “postquantum” “收钱地址” “金额” `，返回值为：交易ID）  
    ![转账](images/user-guides/wallet-gui/cn/6-1-6.png)  
  7. 查看收钱地址金额变动（命令： `hcashctl --wallet getbalance`，如果转账交易发送成功， 收钱账户下可看到该笔金额处于`unconfirmed` 状态，等待更多区块确认）  
    ![查看金额变动](images/user-guides/wallet-gui/cn/6-1-7.png)  

### 7. 恢复钱包  
如果因为种种原因导致钱包不可用，只要保存了钱包的种子，就可以把钱包恢复回来。步骤如下图所示：  
1. 点击创建钱包  
![创建钱包](images/user-guides/wallet-gui/cn/7-1-1.png)  
2. 点击恢复钱包  
![恢复钱包](images/user-guides/wallet-gui/cn/7-1-2.png)  
3. 设置密码  
![设置密码](images/user-guides/wallet-gui/cn/7-1-3.png)  
4. 使用之前保存的钱包种子恢复钱包  
![恢复钱包](images/user-guides/wallet-gui/cn/7-1-4.png)  
5. 然后点击“下一步”，再点击“恢复”即可  
