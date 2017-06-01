### BlueZero

```sudo apt-get install -y python3-dbus
git clone https://github.com/ukBaz/python-bluezero.git
sudo cp python-bluezero/examples/ukBaz.bluezero.conf /etc/dbus-1/system.d/
export PYTHONPATH=~/python-bluezero/
cd python-bluezero/examples/level10
```

### Picon Zero Board

```sudo apt-get install python-smbus python3-smbus python-dev python3-dev
echo dtparam=i2c1=on | sudo tee --append /boot/config.txt
echo dtparam=i2c_arm=on | sudo tee --append /boot/config.txt
wget http://4tronix.co.uk/piconz.sh -O piconz.sh
```
