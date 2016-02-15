## Method 1
Edit `/etc/network/interfaces`, replacing any references to the wireless interface `wlan0` with

    allow-hotplug wlan0
    iface wlan0 inet dhcp
        wpa-conf /etc/wpa_supplicant.conf

Edit `/etc/wpa_supplicant.conf`, adding information about your wifi access points(s)

    network={
        ssid="your_access_point_ssid_here"
        psk="you_access_point_passcode_here"
     }
 
`reboot`.  Confirm an ip address was assigned with `ifconfig `

## Method 2
First create a wpa_supplicant-wlan0.conf:

    $ sudo wpa_passphrase MyNetwork MyPassword > ./wpa_supplicant-wlan0.conf
    $ sudo mv ./wpa_supplicant-wlan0.conf /etc/wpa_supplicant/


Create a /lib/systemd/system/wpa_supplicant@.service file with the following contents:

    [Unit]
    Description=WPA supplicant daemon (interface-specific version)
    Requires=sys-subsystem-net-devices-%i.device
    After=sys-subsystem-net-devices-%i.device
 
    # NetworkManager users will probably want the dbus version instead.
 
    [Service]
    Type=simple
    ExecStart=/sbin/wpa_supplicant -c/etc/wpa_supplicant/wpa_supplicant-%I.conf -i%I
 
    [Install]
    Alias=multi-user.target.wants/wpa_supplicant@%i.service


Enable it so that it runs on boot:

    $ sudo systemctl enable wpa_supplicant@wlan0.service


Create a file /etc/systemd/network/00-wireless-dhcp.network with the following contents:

    [Match]
    Name=wlan0

    [Network]
    DHCP=yes


Now ensure that systemd-networkd.service is enabled.

    $ sudo systemctl enable systemd-networkd.service


Reboot.

Source: https://bbs.archlinux.org/viewtopic.php?pid=1393759#p1393759