HcashWallet GUI 主链测试版本使用指南
====================================

声明：HcashWallet
GUI主链测试版本仅供主链测试使用，挖矿产生的Hcash，以及在钱包中所产生的交易都仅供测试使用。

1.  下载HcashWallet GUI版本钱包

> 请到地址：[*https://github.com/HcashOrg/hcashwallet/releases*](https://github.com/HcashOrg/hcashwallet/releases)
> 下载最新版本的HcashWallet GUI钱包。
>
> Windows\_X64版本仅用于在64位Windows中运行
>
> Windows\_X86版本仅用于在32位Windows中运行
>
> MacOS版本仅用于在MacOS中运行

1.  创建钱包

> 步骤1：选择创建钱包
>
> ![](media/image1.png){width="2.0329669728783903in"
> height="1.3731353893263343in"}
>
> ![](media/image2.png){width="3.675824584426947in"
> height="2.9924759405074366in"}
>
> 步骤2：设置钱包密码
>
> ![](media/image3.png){width="3.6245811461067365in"
> height="2.450867235345582in"}
>
> 步骤3：复制钱包种子，并把钱包种子妥善保存，以后恢复钱包需要使用钱包种子
>
> ![](media/image4.png){width="3.5in" height="2.8362073490813646in"}
>
> 步骤4：创建钱包成功后，进入到钱包主界面
>
> ![](media/image5.png){width="3.4682075678040243in"
> height="2.1269411636045494in"}

1.  通过两种方法获取测试使用的Hcash

> 方法一：使用PoW挖矿

步骤1：设置CPU PoW挖矿线程数

![](media/image6.png){width="4.035610236220473in"
height="2.630057961504812in"}

步骤2：点击启动按钮，启动CPU挖矿

![](media/image7.png){width="3.8670516185476815in"
height="2.535129046369204in"}

> 方法二: 向开发者请求测试用的Hcash

请把你的hcash钱包地址发送到hypercash@qq.com或者hypercashcn@gmail.com(两个邮箱发送其中一个即可)，收到邮件后，Hcash研发团队将会向你的地址发送100个hcash以供测试<span
id="OLE_LINK1" class="anchor"></span>。

1.  PoS投票以及PoS挖矿

> PoS购票所花的Hcash，并不是转账给任何人，这些Hcash，还是归你所有，只是被暂时锁定，以后会自动归还。PoS购票仅仅需要花费非常少量的交易费用。
>
> PoS购票后，如果你的投票被选中，你将会有一笔PoS挖矿奖励。
>
> ![](media/image8.png){width="4.121386701662292in"
> height="2.7189227909011375in"}
>
> ![](media/image9.png){width="4.13781605424322in"
> height="2.7109831583552055in"}

1.  转账交易

> ![](media/image10.png){width="4.152691382327209in"
> height="2.7225426509186352in"}

1.  测试抗量子功能特性

> Hcash主链底层代码已经支持抗量子加密特性，同时也兼容非抗量子加密特性，用户可以自主选择，在这两种特性中灵活选择。主要体现在，抗量子特性的钱包地址是以“Hb”开头，其他钱包地址是非抗量子特性。用户可以在抗量子特性或者非抗量子特性的钱包地址中灵活转移Hcash。
>
> 注：
>
> 目前，抗量子特性功能需要通过命令行来执行。
>
> 抗量子特性地址 ： 以 Hb 开头
>
> 普通ECDSA地址： 以 Hs 开头

测试步骤：

> 点击命令行按钮，进入命令行模式
>
> ![](media/image11.png){width="4.153543307086614in"
> height="2.7258562992125985in"}
>
> 查看钱包抗量子特性账户（账户名为： postquantum, 命令： hcashctl
> --wallet listaccounts）
>
> ![](media/image12.png){width="4.145339020122485in"
> height="2.720472440944882in"}
>
> 获取抗量子特性地址（地址以Hb 开头，命令： hcashctl --wallet
> getnewaddress “postquantum”）
>
> ![](media/image13.png){width="4.145339020122485in"
> height="2.720472440944882in"}
>
> 向抗量子特性地址转账，转账发起者可以是抗量子特性账户，也可以是非抗量子账户
>
> （命令： hcashctl --wallet sendtoaddress “Hb开头地址” “金额”
> ，返回值为： 交易ID）
>
> ![](media/image14.png){width="4.145339020122485in"
> height="2.720472440944882in"}
>
> 查看账户金额变动（命令：hcashctl --wallet getbalance ,
> 如果转账交易发送成功， postquantum 账户下可看到该笔金额处于
> unconfirmed 状态， 等待更多区块确认）
>
> ![](media/image15.png){width="4.145339020122485in"
> height="2.720472440944882in"}
>
> 抗量子特性账户向其他地址转账，收钱地址可以是抗量子地址，也可以是非抗量子地址（命令：
> hcashctl --wallet sendfrom “postquantum” “收钱地址” “金额” ，
> 返回值为：交易ID）
>
> ![](media/image16.png){width="4.145339020122485in"
> height="2.720472440944882in"}
>
> 查看收钱地址金额变动（命令： hcashctl --wallet getbalance ,
> 如果转账交易发送成功， 收钱账户下可看到该笔金额处于 unconfirmed 状态，
> 等待更多区块确认）
>
> ![](media/image17.png){width="4.145339020122485in"
> height="2.720472440944882in"}

1.  恢复钱包

> 如果因为种种原因导致钱包不可用，只要保存了钱包的种子，就可以把钱包恢复回来。步骤如下图所示：
>
> 点击创建钱包
>
> ![](media/image1.png){width="2.0329669728783903in"
> height="1.3731353893263343in"}
>
> 点击恢复钱包
>
> ![](media/image18.png){width="3.7292016622922133in"
> height="3.0520231846019246in"}
>
> 设置密码
>
> ![](media/image3.png){width="3.6245811461067365in"
> height="2.450867235345582in"}
>
> 使用之前保存的钱包种子恢复钱包
>
> ![](media/image19.png){width="3.4739884076990375in"
> height="2.8502701224846896in"}
>
> 然后点击“下一步”，再点击“恢复”即可