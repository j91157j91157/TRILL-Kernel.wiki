# Step 1: Install
## Compile & install TRILL Kernel

**Operating System：Ubuntu 14.04.6 LTS (Trusty Tahr)**
```Bash
$ sudo apt-get install git build-essential kernel-package fakeroot libncurses5-dev libssl-dev ccache bison flex build-essential ncurses-dev xz-utils libncurses-dev openssl dkms libelf-dev libudev-dev libpci-dev libiberty-dev autoconf

$ git clone https://github.com/j91157j91157/TRILL-Kernel.git
$ cd TRILL-Kernel

$ cp /boot/config-X.X.X-XX-generic .
(Need to use "uname -a" to check correct kernel version config)

$ make menuconfig (Save & Exit)
$ nano "after copyed .config"
(Add CONFIG_TRILL=y & CONFIG_TRILL_VNT=y)

$ sudo make -j "CPUs number" clean
$ sudo make -j "CPUs number"
$ sudo make modules -j "CPUs number"
$ sudo make modules_install
$ sudo make install
```
<br>**Use grub to choose kernel version & Boot on compiled kernel**
```Bash
$ sudo nano /etc/default/grub
Find:
"GRUB_HIDDEN_TIMEOUT=0"
"GRUB_HIDDEN_TIMEOUT_QUIET=true"
Set:
"#GRUB_HIDDEN_TIMEOUT=0"
"#GRUB_HIDDEN_TIMEOUT_QUIET=true"
$ sudo update-grub
$ sudo reboot
```

## TRILL Quagga install
```Bash
$ git clone https://github.com/j91157j91157/TRILL-Quagga.git
$ sudo apt-get install libreadline-dev texlive-latex-base texlive-generic-recommended libcap-dev texinfo imagemagick ghostscript groff autotools-dev hardening-wrapper libpcre3-dev gawk chrpath libsnmp30 libsnmp-dev libtool libpam0g-dev libnl-genl-3-dev
$ cd TRILL-Quagga/
$ ./update-autotools (Option)
$ ./bootstrap.sh
$ ./configure --localstatedir=/var/run/quagga --enable-isisd --enable-trilld --enable-trilld-monitoring --disable-ipv6 --disable-ospfd --disable-ospfclient --disable-ripd --disable-babeld --disable-bgpd
$ make
$ sudo make install
```

## Bridge-utils install
```Bash
$ sudo apt-get install bridge-utils (recommend)

or

$ git clone -b trill https://github.com/Gandi/bridge-utils.git
$ cd bridge-utils/
$ autoconf
$ ./configure
$ make
$ sudo make install
```
------------------------------------------------------------------
# Step 2： Use
## TRILL Quagga
```Bash
$ sudo su
# cd TRILL-Quagga/zebra
# cp zebra.conf.sample /usr/local/etc/zebra.conf
# cd TRILL-Quagga/isisd
# cp trilld.conf.sample /usr/local/etc/trilld.conf
# cd /usr/local/etc
# nano trilld.conf (configure TRILL router)
# ./zebra -f /usr/local/etc/zebra.conf -P 2121 -u quagga -g quagga -i /var/run/quagga/zserv.pid (in /quagga/zebra/)
# ./trilld -f /usr/local/etc/trilld.conf -P 2021 -u quagga -g quagga -i /var/run/quagga/trilld.pid (in /quagga/isisd/)
```
<br>**You need a correct port flag configuration (Default is 0):**<br>
0 -> If the interface connected **all are RBridges**<br>
2 -> If the interface connected **at least one host**<br>
Example:
```Bash
echo 2 > /sys/class/net/eth0/brport/trill_state

or

sudo nano /sys/class/net/eth0/brport/trill_state
(Change the value to 2 and save)
```
## Bridge-utils (brctl)
Example: 
```Bash
$ sudo brctl addbr br0
$ sudo brctl addif br0 eth0
$ sudo brctl addif br0 eth1
$ sudo brctl addif br0 eth2
$ sudo ifconfig br0 up
$ sudo ifconfig eth0 up
$ sudo ifconfig eth1 up
$ sudo ifconfig eth2 up
```
------------------------------------------------------------------
# Step 3： Troubleshooting
## If arise error is: "privs_init: could not lookup user quagga"
```Bash
$ sudo su
# groupadd quagga
# useradd quagga -g quagga
# chown quagga:quagga /var/run/
# chmod 777 /var/run/
# chown quagga:quagga /usr/local/etc/
# chmod 777 /usr/local/etc/
```

## If arise error is: "Can't bind to unix socket /var/run/quagga/zserv.pid: Permission denied"
```Bash
$ sudo mkdir /var/run/quagga
$ sudo chown quagga:quagga /var/run/quagga
```
<br><br>

**★And then happy to use TRILL Quagga~~~★**