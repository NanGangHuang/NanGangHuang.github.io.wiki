## ssh登录不上可以按顺序检查：

1.两台机器是否能互相访问？  
2.ssh服务是否已经开启？  
3.是否有设置防火墙限制？  
4.ssh用户是否允许远程登陆？  

## linux下允许root用户远程登录

   1.登入root账户

   2.编辑ssh的配置文件,命令：`vim /etc/ssh/sshd_config`

   3.将“`PermitRootLogin without-password`”改为“`PermitRootLogin yes`”

   4.保存和退出

   5.重新启动ssh服务，命令：`sudo service ssh restart`

## 允许root用户无密码登录

   第三步改为将“`PermitEmptyPasswords no`”改为“`PermitEmptyPasswords yes`”

## linuxmint 下开启和关闭防火墙
   
   需要root才可以开启和关闭防火墙 
   如果没有root,可以用sudo su命令进入root权限

   防火墙状态   
   `ufw status`

   开启防火墙   
   `ufw enable`

   关闭防火墙   
   `ufw disable`

## CentOS7查看和关闭防火墙
   
   查看防火墙状态
   `firewall-cmd --state`
   
   停止firewall
   `systemctl stop firewalld.service`

   禁止firewall开机启动
   `systemctl disable firewalld.service`
   