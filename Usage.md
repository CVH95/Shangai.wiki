# Usage

Clone this repository into your workspace:

```sh
$ cd /path/to/workspace/ 
$ git clone http://github.com/CVH95/Shangai/
```

## Simulation

## Physical robot

### Connecting to the robot:

In order to connect to the robot, it is necessary to create a wifi hotspot with WPA2-PSK security in your computer. Establish network's ssid and password. Then, access the robot controller's with the USB and the serial connection tool **minicom**. The objective is to set up the robot so that it connects to your hotspot automatically after booting. To do so, in the robot's controller:

 - Edit _wpa\_supplicant.conf_:

```sh
$ vi /etc/wpa_supplicant.conf

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="Your SSID Here"
    proto=RSN
    key_mgmt=WPA-PSK
    pairwise=CCMP TKIP
    group=CCMP TKIP
    psk="YourPresharedKeyHere"
}
```

 - Edit _interfaces_:

```sh
$ vi /etc/network/interfaces

# allow-hotplug wlan0
iface wlan0 inet manual
wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
iface default inet dhcp
```

Once the robot is connected, check its IP using **nmap** from your computer. You can either **ssh** into the locokit with:

```sh
$ ssh root@<robot-ip>
```

Or type its IP into a browser to open LocoKit's web interface.

### Sending the controller into the robot:
### Build & compile the controller:
### Running the controller:
### Command Line interface: