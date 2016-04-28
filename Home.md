本超速科学上网教程适用范围：

1、0 Linux基础

2、有一定英语基础的同学(CET 400分，IELTS writing reading 达到4.5分)

3、有好奇心，不抗拒折腾

－－－－－－－－－

本教程的VPS服务商以Vultr为例，系统为Centos 7 64位，python 2.7.8。最终效果为能够跑满用户的本地带宽，10M的网速表现为流程观看Youtube 1080P，无暂停。主要步骤为：

1、注册Vultr，选择支付方式，选定套餐，部署VPS

2、建立防火墙，设置非ROOT账户(一下简称A)，赋予sudo权限，禁止ROOT账户用密码，用凭证(SSH Key)登陆等措施。最终实现用SSH Key登陆A，必要时可用```sudo su```转到ROOT账户，确保自己vps的安全。

3、在VPS和本地电脑上部署shadowsocks(用来科学上网)

4、在VPS和本地电脑上部署Finaspeed(用来加速)