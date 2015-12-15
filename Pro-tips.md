Quick dirty uninstall and umount partitions:
```
3x (yes, 3 times):
yum remove -y docker-engine zenoss-repo zenoss-docker zenoss-core-service zenoss-resmgr-service serviced; umount /dev/sdb1; umount /dev/sdb2; umount /dev/sdc1; umount /dev/sdc2; rm -rf /opt/serviced/; rm -rf /etc/yum.repos.d/docker*
```
