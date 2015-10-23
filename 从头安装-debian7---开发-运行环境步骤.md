# 安装 debian 系统

下载 debian 7.9 amd64 最小安装镜像  
http://cdimage.debian.org/cdimage/archive/7.9.0/amd64/iso-cd/debian-7.9.0-amd64-netinst.iso

使用 vmware 或者 virtualbox 创建虚拟机，使用 `debian-7.9.0-amd64-netinst.iso` 安装系统

# 给 debian 安装 开发/运行 环境
```
# 安装基本工具
apt-get install curl
apt-get install sudo
apt-get install git
apt-get install chkconfig

# 安装 nginx
apt-get install nginx

# 安装 mongodb 2.6
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
echo 'deb http://downloads-distro.mongodb.org/repo/debian-sysvinit dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
sudo apt-get update
sudo apt-get install -y mongodb-org

# 安装 nodejs
curl --silent --location https://deb.nodesource.com/setup_0.12 | bash -
apt-get install --yes nodejs
apt-get install --yes build-essential

# 安装 java
apt-get install openjdk-7-sdk

# 安装 rvm
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
curl -sSL https://get.rvm.io | bash -s stable

# 安装 bundle
gem install bundler

```

# 安装 elasticsearch
https://github.com/mindpin/tech-exp/issues/89