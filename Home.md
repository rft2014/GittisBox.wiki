Konfiguration des Raspberry

WLAN Adapter: Edimax EW-7612UAn v2

`# Vorbereitung
 
sudo apt-get update
sudo apt-get dist-upgrade
 
sudo apt-get install dnsmasq hostapd
 
sudo systemctl stop dnsmasq
sudo systemctl stop hostapd`

`/etc/network/interfaces 
 
auto lo 
iface lo inet loopback
 
auto eth0 
iface eth0 inet dhcp #auf der LAN Buchse meldet er sich als dhcp client im LAN wenn es eines gibt
 
auto wlan0
allow-hotplug wlan0
iface wlan0 inet static
address 192.168.66.1  #subnetz 66 ist ausgedacht, das ist das Netz fuer die WLAN Clients
netmask 255.255.255.0
broadcast 192.168.66.255
 
up service hostapd restart
up service dnsmasq restart`
