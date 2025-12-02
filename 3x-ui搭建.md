# 3x-ui搭建教程

> 本教程采用的是Ubuntu 24.04系统

## 一、域名解析

直接添加A记录到DNS中，将域名(3xui.redseason.tk)解析到ip(107.182.25.207)。解析需要一定时间，可ping域名测试是否成功。

## 二、 安装各种依赖包

```bash
sudo apt-get update -y && apt-get install -y curl && apt-get install -y socat

timedatectl list-timezones | grep 'Asia/Shanghai'  
sudo timedatectl set-timezone Asia/Shanghai
```

## 三、 开放端口

可以开放特定接口，这里为了省事，直接全关防火墙。

```bash
sudo apt-get install ufw
sudo ufw disable
```

## 四、 安装crontab

`crontab`是一个用于设置周期性执行任务的工具，它允许用户安排命令或者脚本在特定的时间执行。这里主要是为了`acme`的自动续签证书，没有这个工具后面申请证书会失败。

```bash
sudo apt-get update
sudo apt-get install  cron
```

## 五、 搭建代码

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

## 六、 申请证书

首先选择18 SSL Certificate Management,然后选择1 Get SSL，最后在“Would you like to set this certificate for the panel? (y/n): ”中选择y为此面板设置这个刚申请的证书。

## 七、 BBR加速

在面板中选择对应的序号即可。

## 八、 最终资料

Username: reson
Password: bjh
Port: 27020
WebBasePath: reson
Access URL: https://3xui.redseason.tk:27020/reson/

/root/cert/3xui.redseason.tk/fullchain.pem

/root/cert/3xui.redseason.tk/privkey.pem



107.182.25.207

h-ui Panel Port: 9091
h-ui Login Username: 647sxz
h-ui Login Password: t0ol2W
h-ui Connection Password: 647sxz.t0ol2W
