CentOS/RHEL 7:
```
cat > /etc/yum.repos.d/docker-main.repo << EOF
[docker-main-repo]
name=Docker main Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
yum -y -q install docker-engine-1.8.2
```

Ubuntu:
```
myRepo='http://apt.dockerproject.org/repo/pool/main/d/docker-engine'
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 \
  --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
curl -sO $myRepo/docker-engine_1.8.2-0~trusty_amd64.deb
dpkg -i docker-engine_1.8.2-0~trusty_amd64.deb
```
