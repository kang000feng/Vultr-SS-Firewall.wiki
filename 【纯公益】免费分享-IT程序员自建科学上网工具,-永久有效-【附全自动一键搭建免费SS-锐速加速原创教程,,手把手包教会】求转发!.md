【纯公益】免费分享 IT程序员自建科学上网工具, 永久有效 【附全自动一键搭建免费SS+锐速加速原创教程,,手把手包教会】求转发!


本教程VPS服务商为Vultr ，vps系统为Debian 7 64位，最终效果为能够跑满用户的本地带宽，10M的网速表现为流畅观看Youtube 1080P，无暂停。 晚高峰时段，服务器平均ping值约180

声明:由于本分享账号使用人数太多，速度和稳定性可能无法得到保障, 想要高速 稳定 安全账号的网友请按底下教程快速搭建一个属于自己的免费SS.

节点：149.56.44.242

端口：19282

密码：nZhmHtTDf7

加密：aes-256-cfb

其实现在也有很多网站提供SS服务，但是安全性无法得到保障，你的所有数据包都会暴漏给这些网站的SS服务器，很容易泄漏一些账号密码之类的敏感信息。其次是速度和稳定性的问题，有一些免费的账号使用人数太多，速度和稳定性都无法得到保障。即便是付费购买的账号，由于SS提供商对于流量和带宽的限制，永远没有自己搭建的服务器实在, 还要承担SS供应商跑路的风险。所以从安全和实用角度,真的很有必要申请一台只属于自己的单独SS服务器.

教程正式开始：

1. 这里需要申请一台免费的Vultr 主机（1000Mbps经典网络，不限流量），使用本推荐链接注册账户免费领取 $50美刀 http://www.vultr.com/?ref=6920741-3B 免费送 50G 备份空间

点击 http://www.vultr.com/?ref=6920741-3B 进入官网，点sign up 注册，关联信用卡(不论是银联还是任何其他的信用卡都可以)或者paypal。(没有信用卡的朋友也不要灰心,可以注册一个paypal账号(2016新注册paypal用户有10$美金的新手奖励, 如果你有信用卡也可以不用注册paypal,直接在vultr网站上关联信用卡.

选Paypal还可以避免信用卡盗刷，万一被盗刷，Paypal的赔付速度也是很快的) 注册地址 https://www.paypal.com/c2/webapps/mpp/account-selection ,注册Paypal时选择个人账户(外币转换手续费不用你支付，由卖家支付)，创建账户并验证邮箱后，在我的账户中上方可以看到账户状态，显示未认证，绑定你的信用卡 /借记卡/储蓄卡/银行卡进行认证，，Palpay会从你的信用卡 /借记卡/储蓄卡/银行卡扣除几毛钱左右的费用，这样认证就完成了,认证完成后几毛钱会再退回给你, 认证完打开链接: https://www.paypal.com/selfhelp/contact/call ,打里面的客服电话(客服讲中文),输入自己的动态识别码，跟连线客服表达自己是新账户，希望申请 10$的代金券，一般都会同意，不同意就多打几次，不同意就多打几次，不同意就多打几次(有网友反应客服以活动结束之类的理由不发代金券, 客服可能以为你在骗领10美金,并不是用来海外消费, 要是不幸碰上这样的客服,只能先挂断电话,再多打几次换别的客服重新申请,态度好点表明用意基本上没问题,目前已经有好多网友成功申领到10美金了)。然后等10分钟就到Paypal账上了(友情提醒:每人只申领一次就好,不要多次申领小心被封号)

2.注册Vultr(有20$的代金券*2)

点击 http://www.vultr.com/?ref=6920741-3B 进入官网，点sign up 注册，验证邮箱登陆后右边
Billing 账单方式选择关联信用卡或者Paypal (如果选择Paypal需要预存10$－250$，直接预存Paypal的10$新手奖励)

这样一共就有免费的50-65$(通过我的推荐链接注册) 可以用


回到Vulrt的界面，点击右侧的＋号，deploy一个新的VPS(虚拟服务器)。名字自己取，IP选择日本（或洛杉矶），操作系统选择Debian 7 64位（重要） , 套餐选5$一个月的(你也可以选更高级的套餐,总之价钱越高配置就越高级)。点生成，之后跳转到管理页面（Servers），当显示绿色的running时，该VPS就部署好了，然后你点击o/s下面的按钮就可以看到VPS的具体信息。
下载PUTTY(也可自己到网上搜索下载) http://pan.baidu.com/s/1sl1n6qT 复制你的VPS的IP, 打开putty在主机/IP栏粘贴你vps的IP地址, 点击打开, 接着点击是。输入root回车。复制你的VPS密码到putty(右击鼠标但是不会显示任何东西)回车。
然后运行以下三行命令(请把每一行单独复制粘贴到putty并按回车)：

第一行(此行由于代码较长, 可能在你屏幕上会显示成多个段落,请务必将它当作一整行复制到最后一个字母, 一次性复制到putty回车)

wget --no-check-certificate https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh

第二行
chmod +x shadowsocks.sh

第三行
./shadowsocks.sh 2>&1 | tee shadowsocks.log


期间没出现{root@vurlt~}就不要动，这个命令是给服务器装SS。中间会提示你输入你的SS SERVER的密码，和端口。建议你自己随便输入一个密码和端口,如果不输入,系统会启用默认密码端口。跑完命令后会出来你的SS客户端的信息。记得记下来。
上面的命令回车执行，如果没有报错，即为执行成功，出现确认提示的时候，输入 y 后，回车即可

安装完成后，脚本提示如下(记得记录下来)：
Congratulations, shadowsocks install completed!
Your Server IP:your_server_ip
Your Server Port:your_server_port
Your Password:your_password
Your Local IP:127.0.0.1
Your Local Port:1080
Your Encryption Method:aes-256-cfb

看到以上提示后就表明VPS上SS已经安装成功，并且已经设置了开机启动，VPS重启后不用手工启动SS。

此时，你的VPS重新启动，服务端已经完全配置完毕，putty会弹出一个连接已断开的提示框(不是报错)，关闭重新连接putty即可。到这里你就可以开始翻墙科学上网了, 剩下的就是下载客户端安装到你的手机和电脑上，记得修改客户端的相关设置保持和你的服务端参数一致哦。


已经翻墙成功且对速度满意的小伙伴可以直接略过下面的内容

锐速加速 安装方法
1. 请复制下面代码到putty里按回车：（复制到最后一个字母, 一次性复制到putty回车）：

wget -N --no-check-certificate https://raw.githubusercontent.com/91yun/serverspeeder/master/serverspeeder-all.sh && bash serverspeeder-all.sh

2. 然后再复制下面代码到putty里按回车：（复制到最后一个字母, 一次性复制到putty回车）：

vi /serverspeeder/etc/config

然后在键盘按方向键定位到要修改的数值上, 再按键盘上字母 i 进入编辑模式, 直接修改底下四个参数数值为1 (按键盘上字母1) ,编辑好后请按键盘上ESC键退出编辑模式 , 然后在键盘上按shift键加 : 键, 输入wq 回车保存，另外如果原来的数值和下面给出的一致，则不需要修改）：

rsc="1"
gso="1"
maxmode="1"
advinacc="1"


3. 重启加速服务完成优化(复制命令到putty并回车)：

service serverSpeeder restart


至此，就成功加速, 可以超高速看视频了.锐速加速效果还是很明显的。

别光顾着看教程哦，请不要吝啬你的举手之劳，转发本教程给身边朋友(公开) ，以帮助更多的人。谢谢！

(更新:1.想要免费搭Surge/ shadowrocket 免流量上网的,可以看我写的另一详细菜鸟教程:
https://plus.google.com/114529348026050003265/posts/cM9CeKiPvUs

*2.最先进的翻墙方法: 免费VPS 搭建goproxy- vps（goagent-vps phuslu）实现HTTP/2代理 *

https://plus.google.com/114529348026050003265/posts/Bx6WN4ngp6C

整个教程到这里就结束了，我按照自己写的内容重新搭建了一遍没有任何问题，大家有什么问题请尽量在 原帖子 下面提问，在提问之前请先 确保 你是 严格 按照教程一步步 认真 往下执行了的。最后请不要吝啬你的举手之劳，转发本教程给墙内外的朋友 ，以帮助更多的人。谢谢！﻿