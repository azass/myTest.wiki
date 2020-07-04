            UserData:
                Fn::Base64: !Sub |
                    #!/bin/bash -xe
                    sudo yum install -y https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/linux_amd64/amazon-ssm-agent.rpm
                    sudo yum install -y lvm2
                    pvcreate /dev/xvdf
                    vgcreate vg0 /dev/xvdf
                    lvcreate -l 80%vg -n userA vg0
                    lvcreate -l 10%vg -n userB vg0
                    lvcreate -l 10%vg -n userC vg0
                    mkfs.ext4 /dev/vg0/userA > /tmp/mke2fs1.log 2>&1
                    mkfs.ext4 /dev/vg0/userB > /tmp/mke2fs2.log 2>&1
                    mkfs.ext4 /dev/vg0/userC > /tmp/mke2fs3.log 2>&1
                    mkdir /webMD
                    mkdir /webMD/userA
                    mkdir /webMD/userB
                    mkdir /webMD/userC
                    tune2fs -l /dev/mapper/vg0-userA | grep UUID | sed -e 's/Filesystem UUID:/UUID=/g' | sed -e 's/ //g' | sed -e "s/\$/ \/webMD\/userA ext4 defaults 0 2/" >> /etc/fstab
                    tune2fs -l /dev/mapper/vg0-userB | grep UUID | sed -e 's/Filesystem UUID:/UUID=/g' | sed -e 's/ //g' | sed -e "s/\$/ \/webMD\/userB ext4 defaults 0 2/" >> /etc/fstab
                    tune2fs -l /dev/mapper/vg0-userC | grep UUID | sed -e 's/Filesystem UUID:/UUID=/g' | sed -e 's/ //g' | sed -e "s/\$/ \/webMD\/userC ext4 defaults 0 2/" >> /etc/fstab
                    mount -a
                    sudo useradd -d /webMD/userA userA > /tmp/useradd1.log 2>&1
                    sudo useradd -d /webMD/userB userB > /tmp/useradd2.log 2>&1
                    sudo useradd -d /webMD/userC userC > /tmp/useradd3.log 2>&1
                    sudo chown -R userA:userA /webMD/userA
                    sudo chown -R userB:userB /webMD/userB
                    sudo chown -R userC:userC /webMD/userC
                    set -o errexit
                    sudo yum -y update aws-cfn-bootstrap
                    /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --resource EC2Instance --region ${AWS::Region}
                    /opt/aws/bin/cfn-signal --exit-code $? --stack ${AWS::StackName} --resource EC2Instance --region ${AWS::Region}
