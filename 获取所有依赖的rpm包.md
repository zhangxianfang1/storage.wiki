deb请参考[获取所有依赖的deb包](获取所有依赖的deb包)  
[各个系统yum和apt源](各个系统yum和apt源)  

# 获取rpms
找个相同版本的机器或docker执行这三个命令就得到所有rpm包了，可以根据需要修改里面的package:  
环境可以使用docker，例如： `docker run -ti -v/root:/root --rm centos:8 bash`  
```
yum install -y epel-release
yum install -y yum-utils
yum-config-manager  --add-repo https://mirrors.tuna.tsinghua.edu.cn/docker-ce/linux/centos/docker-ce.repo

yum install --releasever=/ --downloadonly --installroot=/tmp/files  -y p7zip mariadb docker-ce wget nginx nginx-all-modules rpm rpm-build-libs rpm-libs python3-rpm python3-dnf
mkdir -p rpms
find /tmp/files/var/cache/yum/ -name "*.rpm"  -exec  cp -avf {} rpms \;
find /tmp/files/var/cache/dnf/ -name "*.rpm"  -exec  cp -avf {} rpms \;
```
下载客户端和服务器需要的所有rpm，举例：  
```
# 如果yum源和本地不一致，需要指定-c,否则可以忽略这个参数  
mkdir -p /tmp/files/etc/yum.repos.d
cp /etc/yum.conf /tmp/files/etc/
cp Nfs-Base.repo /tmp/files/etc/yum.repos.d/
yum install -c etc/yum.conf  --releasever=/ --downloadonly --installroot=/tmp/files GConf2 libXt libXcursor libXdamage libXext libXi libXtst cups-libs libXScrnSaver libXrandr alsa-lib pango atk gtk3 nss libappindicator libappindicator-gtk3 dbus-x11  libX11  libXrender  libXext  libSM  libICE  ncurses-libs tzdata  cpio  fontconfig  hostname libappindicator-gtk3 libappindicator
```
没有libappindicator的可以用下面的替代：  
https://txra.alot.pw:8480/files/releases/files/prebuilt/fakes/libappindicator-0.0-1.noarch.rpm  
# 创建仓库  
```
yum install -y createrepo
createrepo rpms
tar cvf rpms.tar rpms
```
# 测试 
```
docker run -ti --rm -v $PWD/rpms:/rpms centos:7.5.1804 bash

```
# 安装时使用rpms
解压，进入到rpms目录  
```
tar xvf rpms.tar
cd rpms
folder=$(realpath $PWD)
#mv /etc/yum.repos.d/* /root
cat >> /etc/yum.repos.d/local.repo <<EOF
[local-rpms]
name=local-rpms
enabled=1
baseurl=file://$folder
gpgcheck=0
skip_if_unavailable=1
EOF
```
# 获取打包的依赖库
https://txra.alot.pw:8480/files/releases/files/    
https://txra.alot.pw:8480/files/releases/files/arm64    
https://txra.alot.pw:8480/files/releases/files/mips64el    
https://txra.alot.pw:8480/files/releases/files/x86_64    
