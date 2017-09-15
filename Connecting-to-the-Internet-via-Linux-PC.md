This guide will help you connect to the internet on the Zybo, using your Linux PC as the gateway. 

***

# Making the Connection
### 1. Prerequisites

- SD card with working installation of Linux: [Installing Linux on the Zybo](https://github.com/SDU-Embedded/linux_zynq/wiki/Installing-Linux-on-the-ZYBO)
- Working SSH connection to the Zybo: [Getting Started](https://github.com/SDU-Embedded/linux_zynq/wiki/Getting-Started)
- Linux PC with root access.

### 2. Preparing your PC

In order to allow the Zybo to connect to the internet through your PC, first set up your ethernet connection. This menus to be traversed may vary slightly depending on your desktop, however the general steps should remain constant for all systems using Network Manager.

- Open Network settings > Wired > Edit your wired connection.
- Go to the IPv4 tab. Set up a manual address.
- Set Address: 192.168.137.1, Netmask: 255.255.255.0 
- Apply.

Now enable port forwarding in the kernel:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

The next step requires the name of the network to be shared. This is the WiFi connection. Determine the name of the WiFi network interface by:

```bash
ifconfig
```

This should produce a list of at least three interfaces; A local loopback, an ethernet connection and a WiFi connection.
Any modern system uses the [Predictable Network Interface Names](https://www.freedesktop.org/wiki/Software/systemd/PredictableNetworkInterfaceNames/) scheme (Which is awesome for many reasons) in which a WLAN interface' name starts with wl.
On the machine of the author the appropriate entry from ```ifconfig``` is ```wlp3s0```.
On an ancient machine the interface will probably be called ```wlan0``` or ```wlan1``` or whatever other number was assigned to that interface on this boot.

When the name of the interface is found an entry can be made in the ```iptable``` which allows incoming traffic to be rerouted to the WiFi interface. Do:

```bash
sudo iptables -t nat -A POSTROUTING -o <interface_name> -j MASQUERADE
```
### 3. Connect!
This should be all.
Now you can SSH to the Zybo and verify that the internet exists by running 

```bash
ping 8.8.8.8
```
***
Maintainers: 

Thomas Søndergaard Christensen <thomc12@student.sdu.dk> 



