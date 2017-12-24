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
请把你的hcash钱包地址发送到hypercash@qq.com，收到邮件后，Hcash研发团队将会向你的地址发送100个hcash以供测试。注意，发送的Hcash只能用于主链的测试链。

### 4. PoS投票以及PoS挖矿  
PoS购票所花的Hcash，并不是转账给任何人，这些Hcash，还是归你所有，只是被暂时锁定，以后会自动归还。PoS购票仅仅需要花费非常少量的交易费用。  

PoS购票后，如果你的投票被选中，你将会有一笔PoS挖矿奖励。
![PoS挖矿奖励1](images/user-guides/wallet-gui/cn/4-1-1.png)  
![PoS挖矿奖励2](images/user-guides/wallet-gui/cn/4-1-2.png)    
### 5. 转账交易
![转账交易](images/user-guides/wallet-gui/cn/5-1-1.png)
### 6. 抗量子账户  
Hcash主链支持抗量子加密特性，同时也兼容非抗量子加密特性。在Hcash钱包里面，为了体现这两种不同特性，分别有两个不同账户：普通账户和抗量子账户。用户可以自主选择，在这两个账户中灵活选择，可以在这自己的两个账户中灵活转移Hcash，也可以给别人的普通账户或者抗量子账户的钱包地址直接发送Hcash。

> + 抗量子账户的钱包地址 ： 以Hb开头  
> + 普通账户的钱包地址： 以Hs开头  

抗量子账户使用的是抗量子算法签名，普通账户使用的是传统的ECDSA算法签名，抗量子算法签名比ECDSA签名所占用的存储空间更大，因此抗量子账户的交易费也会更多。
在抗量子账户里面，用户可以点击```转入```或者```转出```普通账户与抗量子账户之间进行内部转账。

![抗量子账户](images/user-guides/wallet-gui/cn/6-1-1.png)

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
