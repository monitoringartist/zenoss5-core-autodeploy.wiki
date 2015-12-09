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