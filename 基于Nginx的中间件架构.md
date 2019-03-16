## Centos 防火墙

*  关闭firewall

   > firewall-cmd --state #查看默认防火墙状态（关闭后显示notrunning，开启后显示running）  
   > systemctl stop firewalld.service #停止firewall  
   > systemctl disable firewalld.service #禁止firewall开机启动  

## 环境调式确认

*  两项安装
   > yum -y install gcc gcc-c++ autoconf pcre pcre-devel make automake  
   > yum -y install wget httpd-tools vim  

*  一次初始化
   > cd /opt;mkdir app download logs work backup

## Nginx简述
   Nginx是一个开源且高性能、可靠的HTTP中间件、代理服务  

## 基本参数使用

*  安装目录
   > rpm -ql nginx  

   |路径|类型|作用|
   |------|------|------|
   |/etc/logrotate.d/nginx|配置文件|Nginx日志轮转，用于logrotate服务的日志切割|
   |/etc/nginx  etc/nginx/nginx.conf   /etc/nginx/conf.d /etc/nginx/conf.d/default.conf | 目录、配置文件 |Nginx主配置文件|
   |/etc/nginx/fastcgi_params  /etc/nginx/scgi_params /etc/nginx/uwsgi_params |配置文件|cgi配置相关，fastcgi配置|
   |/etc/nginx/koi-utf  /etc/nginx/koi-win /etc/nginx/win-utf|配置文件|编码转换映射转化文件|
   |/etc/nginx/mime.types |配置文件|设置http协议的Content-Type与扩展名对应的关系|
   |/etc/sysconfig/nginx  /etc/sysconfig/nginx-debug  /usr/lib/systemd/system/nginx-debug.service  /usr/lib/systemd/system/nginx.service | 配置文件|用于配置出系统守护进程管理器管理方式|
   |/usr/lib64/nginx/modules  /etc/nginx/modules |目录|Nginx模块目录|
   |/usr/sbin/nginx  /usr/sbin/nginx-debug |命令|Nginx服务的启动管理的终端命令|
   |/usr/share/doc/nginx-1.14.2  /usr/share/doc/nginx-1.14.2/COPYRIGHT  /usr/share/man/man8/nginx.8.gz |文件、目录|Nginx手册和帮助文件|
   |/var/cache/nginx |目录|Nginx缓存目录|
   |/var/log/nginx |目录 |Nginx日志目录|
*  编译参数



*  Nginx