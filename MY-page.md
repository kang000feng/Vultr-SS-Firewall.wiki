Welcome to the Vultr-SS-Firewall wiki!

欢迎转载，请附上链接

0障碍SS最详尽菜鸟教程 手把手教你一站式搭建科学上网教程#史上最详尽 

如有不清楚或出现错误，请在下面留言，记得附上错误的相关信息

本超速科学上网教程：

就是可以科学上网

上网速度满速

服务器端安全性高

0障碍




本教程的VPS服务商以Vultr为例，系统为Centos 7 64位，python 2.7.8。最终效果为能够跑满用户的本地带宽，10M的网速表现为流程观看Youtube 1080P，无暂停。主要步骤为：

1、 注册Paypal(有10$的新手奖励)
  需要准备的材料有： 一张普通信用卡或者普通带银联标识的借记卡

2、注册Vultr，选择支付方式，选定套餐5$每月，每月1000G的流量，部署VPS


3、在VPS和本地电脑上部署shadowsocks(用来科学上网)



教程正式开始：

注册、支付：

**1、 现在注册Paypal(有10$的新手奖励)**

以下以带visa标识的信用卡为例，其他卡等同

选Paypal是可以避免信用卡盗刷，万一被盗刷，Paypal的赔付速度也是很快的) 注册地址: https://www.paypal.com/c2/webapps/mpp/account-selection ,注册Paypal时选择个人账户(外币转换手续费不用你支付，由卖家支付)，创建账户并验证邮箱后，在我的账户中上方可以看到账户状态，显示未认证(找不到的同学用ctrl+f搜索“未认证”)，进行认证，绑定你的信用卡 /借记卡，Palpay会从你的信用卡 /借记卡扣除几毛钱左右的费用，等2-3天美元账单入账后，你会从银行卡的入账单中看到4 位数的 code，登录进Paypal中输入4 位数的 code就认证完成了

**然后打客服电话， https://www.paypal.com/selfhelp/contact/call 输入自己的动态识别码，跟连线客服表达自己是新账户，希望申请 10$的代金券，向他询问能否直接打到自己的账户余额，一般都会同意，等10分钟就到Paypal账上了，这样就没有使用时间限制了。**

**2. 注册Vultr(有20$的代金券*2)**

点击http://www.vultr.com/?ref=6920738或者http://www.vultr.com/?ref=6920741-3B 进入官网，点sign up 注册(通过第二个链接注册可得20$现金抵用，配合20$优惠码，总共40$)，优惠码：NGINX20 (20美元优惠码，时效1年，使用时，先remove预设的50$新账户优惠码，50$的不划算，只能用2个月，而20$可以用12个月)，支付方式选择Palpay(需要预存10$－250$，直接预存Paypal的10$新手奖励）。

这样一共就有免费的30$/50$(通过第二个链接注册)，可以用6 or 10个月


部署：

3、支付完毕后，回到Vulrt的界面，点击右侧的＋号，deploy一个新的VPS(虚拟服务器)。名字自己取，IP选择日本，操作系统选择CentOS 7，套餐选5$一个月的。点生成，之后跳转到管理页面，当显示绿色的running时，该VPS就部署好了，然后你注册的邮箱可以看到VPS的IP，在VPS管理页面点那个眼睛，可以看到你的ROOT账户的密码。

4.VPS端一键安装Shadowsocks (SS Python版一键安装脚本支持CentOS 6，7，Debian所有版本，Ubuntu所有版本)，

VPS上一键安装SS步骤：
使用root用户登录，以此运行以下三行命令(请把每一行单独复制粘贴并按回车)：
wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh
chmod +x shadowsocks.sh
./shadowsocks.sh 2>&1 | tee shadowsocks.log

中间会提示输入SS SERVER使用的端口和连接密码。不输入则是系统默认.

安装完成后，脚本提示如下：
Congratulations, shadowsocks install completed!
Your Server IP:your_server_ip
Your Server Port:your_server_port
Your Password:your_password
Your Local IP:127.0.0.1
Your Local Port:1080
Your Encryption Method:aes-256-cfb

看到以上提示后就表明VPS上SS已经安装成功，并且已经设置了开机启动，VPS重启后不用手工启动SS。
到此就安装成功可以科学上网了

5、安装电脑端的SS (可选)视频教程


@ Windows8.1/Windows7/Windows 10下视频教程

链接:http://pan.baidu.com/s/1dDkwJwX 密码: y4ej

@ Mac OSX下使用教程

链接:http://pan.baidu.com/s/1eQ7vBgA 密码: mfet





一些常用的命令

ifconfig eth0
#查阅vps的ip

ssserver -c /etc/shadowsocks.json  -d restart; tail  -f -n 20 /var/log/shadowsocks.log
#重启SS+查看最后20行

pip show shadowsocks
#查看当前版本

sh /fs/restart.sh; tail -f -n 20 /fs/server.log
#重启＋查看日志最后20行

Iptables -D INPUT X #删除INPUT 
Iptables -I INPUT X  #新建规则插入到第六6条
iptables -A INPUT -p all -j REJECT

sudo ssserver -c /etc/shadowsocks.json  -d stop #停止SS 
shadowsocks桌面端下载

https://shadowsocks.org/en/download/clients.html