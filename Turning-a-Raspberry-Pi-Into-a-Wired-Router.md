Here's a guide for turning a Raspberry Pi into a router that receives an internet (WAN) connection over WiFi, and allows clients to connect over Ethernet. This is basically the reverse of how a normal router works. By having the main RPi in JONA function as a router, we don't need to have an additional external router on the surface. All you need to do to connect is simply plug the ethernet cable from the tether into the topside client.

This tutorial should work for all RPi 4s and 5s running Raspberry Pi OS Bookworm.

1. **Install Raspberry Pi OS Bookworm**: 

Make sure you have Raspberry Pi OS Bookworm installed on your Raspberry Pi 4/5. You can download it from the official Raspberry Pi website and follow their installation instructions.

2. **Update and Upgrade Packages**:

After installing the OS, it's a good practice to update and upgrade the packages to ensure you have the latest software versions. You can do this by running the following commands:

***
```
sudo apt update
sudo apt upgrade
```
3. **Configure WiFi Connection**: 

Set up your Raspberry Pi to connect to your WiFi network. You can do this by editing the `wpa_supplicant.conf` file:
```
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```
Add the following lines to the file, replacing `YOUR_SSID` and `YOUR_PASSWORD` with your WiFi network's SSID and password:
```
network={
    ssid="YOUR_SSID"
    psk="YOUR_PASSWORD"
}
```
4. **Enable IP Forwarding**:

 IP forwarding needs to be enabled on the Raspberry Pi to allow it to forward packets between its network interfaces. You can enable IP forwarding by editing the `/etc/sysctl.conf` file:

```
sudo nano /etc/sysctl.conf
```
Uncomment the line `net.ipv4.ip_forward=1` (remove the `#` if it exists). Save and exit the file.

5. **Configure DHCP Server for Ethernet Clients**: 

Install `dnsmasq`
```
sudo apt install dnsmasq
```
Configure `dnsmasq` to provide DHCP service on the Ethernet interface (`eth0`) by editing the configuration file:
```
sudo nano /etc/dnsmasq.conf
```
Add or modify the following lines:
```
interface=eth0
dhcp-range=192.168.1.1,192.168.1.100,255.255.255.0,infinite
```

6. **Set Up NAT (Network Address Translation)**:

Enable NAT to allow traffic from Ethernet clients to access the internet through the WiFi connection. You can do this using `iptables`.
Install `iptables-persistent` to save iptables settings.
```
sudo apt install iptables-persistent
```
Then update the iptables settings and save them.
```
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
sudo iptables-save > /etc/iptables/rules.v4
```

7. **Configure Ethernet Interface**:

Edit the `/etc/network/interfaces` file to configure the Ethernet interface (`eth0`). You may need to specify a static IP address for this interface:

```
sudo nano /etc/network/interfaces
```

Add the following lines:
```
auto eth0
iface eth0 inet static
address 192.168.1.1
netmask 255.255.255.0
```

8. **Restart Services and Reboot**:

After making all the configuration changes, restart networking and dnsmasq services:

```
sudo systemctl restart networking
sudo systemctl restart dnsmasq
```
Reboot your Raspberry Pi for the changes to take effect:

```
sudo reboot
```
9. **Connect Ethernet Clients**:

Once the Raspberry Pi has rebooted, connect your Ethernet clients to the Raspberry Pi's Ethernet port. They should now be able to obtain IP addresses from the Raspberry Pi and access the internet through its WiFi connection.

