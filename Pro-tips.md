Quick dirty uninstall and umount partitions:
```
3x (yes, 3 times):
yum remove -y docker-engine zenoss-repo zenoss-docker zenoss-core-service zenoss-resmgr-service serviced; umount /dev/sdb1; umount /dev/sdb2; umount /dev/sdc1; umount /dev/sdc2; rm -rf /opt/serviced/; rm -rf /etc/yum.repos.d/docker*; rm -rf /tmp/zenoss_*
```
Install fping:
```
serviced service shell -s Fping -i Zope yum install -y http://fr2.rpmfind.net/linux/dag/redhat/el7/en/x86_64/dag/RPMS/fping-3.10-1.el7.rf.x86_64.rpm
serviced snapshot commit Fping
serviced service restart Zope
```
