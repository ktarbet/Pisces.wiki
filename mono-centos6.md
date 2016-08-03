## Compiling Pisces on CentOS 6

## Setup Mono 

cd /etc/yum.repos.d
yum install epel-release
wget https://copr.fedoraproject.org/coprs/tpokorra/mono-opt/repo/epel-6/tpokorra-mono-opt-epel-6.repo
yum install epel-release mono-opt wget

## Build Pisces

cd /home/pisces
git clone https://github.com/usbr/Pisces.git
cd Pisces
. /opt/mono/env.sh



Reference:

https://copr.fedorainfracloud.org/coprs/tpokorra/mono-opt/