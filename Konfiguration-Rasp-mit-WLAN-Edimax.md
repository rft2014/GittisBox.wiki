WLAN Adapter: Edimax EW-7612UAn v2


### Vorbereitung

    dd bs=1M if=[img] of=[DEVICE] (in der Form /dev/sdd)
    sudo raspi-config (default login pi/raspberry)

    sudo apt-get update   
    sudo apt-get dist-upgrade  
    sudo apt-get install dnsmasq hostapd vim
    sudo systemctl stop dnsmasq  
    sudo systemctl stop hostapd  

***
### Konfiguration
    #/etc/network/interfaces 
 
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
    up service dnsmasq restart  

***
    # /etc/default/hostapd 
  
    DAEMON_CONF="/etc/hostapd.conf"

***
    # /etc/hostapd.conf  
 
    # Schnittstelle
    interface=wlan0
 
    # Treiber  
    driver=nl80211
 
    # WLAN Konfiguration  
    ssid=<servername>   
    channel=1  
    hw_mode=g  
 
    # ESSID sichtbar  
    ignore_broadcast_ssid=0  
 
    # Verschluesselung wpa2  
    wpa=2  
    wpa_key_mgmt=WPA-PSK  
    rsn_pairwise=CCMP  
    wpa_passphrase=<WLANPasswort>  
    auth_algs=3  
 
    # Schluesselintervalle  
    wpa_group_rekey=600  
    wpa_ptk_rekey=600  
    wpa_gmk_rekey=86400  
 
    # Laendereinstellungen  
    country_code=DE  
    ieee80211d=1  
 
    # MAC Authentifizierung (0=Aus)  
    macaddr_acl=0  

***
    # /etc/dnsmasq.conf  
 
    interface=wlan0  
    no-dhcp-interface=eth0  
    dhcp-range=interface:wlan0,192.168.66.100,192.168.66.200,infinite  
 
***
### Programminstallation

    sudo apt-get update
    sudo apt-get install nginx nodejs npm

### Aktuelle Version von Nodejs installieren
    curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
    sudo apt-get install -y nodejs

### Konfiguration des Raspi nach Installation
    Mongo selbst kompiliert, da default Version zu alt war
    zum automatischen Start von mongod ein crontab mit sudo crontab -e
    danach im editor @reboot /usr/bin/mongod &
    Fuer node ein shellscript unter /etc/init.d/gittisbox.sh
    mit sudo chmod +x gittisbox.sh ausfuerbar machen und mit
    sudo update-rc.d gittisbox.sh defaults ausfuehrbar machen. 
