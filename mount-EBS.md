mkfs -t xfs /dev/xvdf
mkdir /test
mount /dev/xvdf /test
lsblk
xfs_admin -u /dev/xvdf
xfs_admin -u /dev/xvdf | sed -e "s/\$/ \/webMD\/userA ext4 defaults 0 2/"