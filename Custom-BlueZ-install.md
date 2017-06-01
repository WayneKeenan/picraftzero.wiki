BlueZ Custom install location




# BlueZ deps
sudo apt-get update
sudo apt-get install -y build-essential  autoconf  glib2.0 libglib2.0-dev libdbus-1-dev libudev-dev libical-dev libreadline-dev

wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.45.tar.xz
tar xf bluez-5.45.tar.xz
cd bluez-5.45

wget https://gist.github.com/pelwell/c8230c48ea24698527cd/archive/3b07a1eb296862da889609a84f8e10b299b7442d.zip
unzip 3b07a1eb296862da889609a84f8e10b299b7442d.zip
git apply  -v c8230c48ea24698527cd-3b07a1eb296862da889609a84f8e10b299b7442d/*.patch

./configure --exec-prefix=/opt/bubbleworks/bluez/usr --prefix=/opt/bubbleworks/bluez/usr             --mandir=/opt/bubbleworks/bluez/usr/share/man             --sysconfdir=/opt/bubbleworks/bluez/etc             --localstatedir=/opt/bubbleworks/bluez/var             --enable-experimental             --enable-maintainer-mode   --enable-sixaxis     --disable-cups     --disable-obex       --with-dbusconfdir=/opt/bubbleworks/bluez/dbus --program-prefix=bble- --with-udevdir=/opt/bubbleworks/bluez/udev  --disable-systemd  


#--with-systemdsystemunitdir=/opt/bubbleworks/bluez/systemd.unit		 --with-systemduserunitdir=/opt/bubbleworks/bluez/systemd.user


# --disable-systemd  

make -j 4 


sudo apt-get install checkinstall

mkdir -p /opt/bubbleworks/bluez/usr/libexec
mkdir -p /opt/bubbleworks/bluez/usr/lib/bluetooth
mkdir -p /opt/bubbleworks/bluez/usr/share
mkdir -p /opt/bubbleworks/bluez/var
mkdir -p /opt/bubbleworks/bluez/etc
mkdir -p /opt/bubbleworks/bluez/usr/share/man
mkdir -p /opt/bubbleworks/bluez/dbus/dbus-1
mkdir -p /opt/bubbleworks/bluez/udev
#mkdir -p /opt/bubbleworks/bluez/systemd.unit
#mkdir -p /opt/bubbleworks/bluez/systemd.user

sudo checkinstall --pkgname=bubbleworks-bluez --pkggroup=bluetooth --maintainer=support@thebubbleworks.com --provides=bubbleworks-bluez --requires=bluez






#sudo sed -i '/^ExecStart.*bluetoothd\s*$/ s/$/ --experimental/' /lib/systemd/system/bluetooth.service

sudo systemctl stop bluetooth

sudo nano /lib/systemd/system/bluetooth.service
#ExecStart=/opt/bubbleworks/bluez/usr/libexec/bluetooth/bble-bluetoothd --experimental

sudo systemctl start bluetooth



OPTIONAL (for Android compatibility)
???
nano /etc/bluetooth/main.conf
ControllerMode = le
<<<

sudo systemctl daemon-reload
sudo service bluetooth restart

service bluetooth status

bluetoothctl


sudo reboot
