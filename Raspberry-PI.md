#  Configuration d'un Raspberry Pi comme point d'accès dans un réseau autonome (NAT)

## Installation et Update de Raspbian

Pour installer Raspbian qui est le système d'exploitation sous Raspberry Pi, il y'a un bon tutoriel sur le site officiel qui detaille toutes les étapes. Le lien: [Installation Raspbian](https://www.raspberrypi.org/documentation/installation/) 

Lorsque c'est fait, avant toute chose, il est impératif d' "Update" le Système.

`sudo apt-get update`

`sudo apt-get upgrade`


Après avoir fait un "Upgrade", il est conseillé de redemarrer le système avec  **`sudo reboot`**

## Installation de **hostpad** et **dnsmasq**

Ces deux programmes vous permettront de faire de votre Raspberry Pi un point d'accès sans fil à votre réseau.


`sudo apt-get install hostapd`

Hostapd s'appuie sur les protocoles IEEE 802.11 AP et IEEE 802.1X/WPA/WPA2/EAP/RADIUS.
Il permet la création d'un point d'accès Wi-Fi, technologie sans fil utilisée pour se connecter à un réseau informatique.


`sudo apt-get install dnsmasq`

Dnsmasq est un serveur léger conçu pour fournir les services DNS, DHCP pour un petit réseau.


Pour la suite, nous allons stopper les deux services le temps de terminer la configuration.

`sudo systemctl stop hostapd`

`sudo systemctl stop dnsmasq`

## Configuration d'une IP statique pour l'interface wlan0

### Editer et modifier le fichier de configuration dhcpcd
`sudo nano /etc/dhcpcd.conf`

***

`interface wlan0`

`static ip_address=192.168.1.34/24`

`denyinterfaces eth0`	

`denyinterfaces wlan0`
***

## Configuration du serveur DHCP (dnsmasq)
Nous n'utiliserons pas le fichier par défaut car il contient beaucoup d'informations inutiles.
Nous allons le renommer et ensuite créer un nouveau fichier:
`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig`

`sudo nano /etc/dnsmasq.conf`

Une fois que c'est fait, copiez les lignes suivantes dans le nouveau fichier, ensuite sauvegardez le:

`interface=wlan0`

`dhcp-range=192.168.1.60,192.168.1.75,255.255.255.0,24h`


## Configuration du service hostapd

Nous allons créer un nouveau fichier:

`sudo nano /etc/hostapd/hostapd.conf`

Copiez les lignes suivantes dans le nouveau fichier, modifiez "Network" et "Password" ensuite sauvegardez:

`interface=wlan0`

`bridge=br0`

`hw_mode=g`

`channel=7`

`wmm_enabled=0`

`macaddr_acl=0`

`auth_algs=1`

`ignore_broadcast_ssid=0`

`wpa=2`

`wpa_key_mgmt=WPA-PSK`

`wpa_pairwise=TKIP`

`rsn_pairwise=CCMP`

`ssid=**NETWORK**`

`wpa_passphrase=**PASSWORD**`


Maintenant, nous devons indiquer au système où se trouve le fichier de configuration:

Nous allons pour cela, éditer le fichier /etc/default/hostapd, décommenter la ligne: #DAEMON_CONF="" et la modifier:

`sudo nano /etc/default/hostapd`

`DAEMON_CONF="/etc/hostapd/hostapd.conf"`


## Configuration du "Forwarding"

L'idée ici est que lorsque vous vous connectez à votre Pi, il transfère le trafic sur votre câble Ethernet. Nous allons donc transférer wlan0 via un câble Ethernet à votre modem. Cela implique la modification d'un autre fichier de configuration:

`sudo nano /etc/sysctl.conf`

Changer la ligne:  `#net.ipv4.ip_forward=1` en:  `net.ipv4.ip_forward=1`

## Ajouter une nouvelle règle dans "iptables"

Nous allons ajouter le masquage IP pour le trafic sortant sur eth0 à l'aide d'iptables:

`sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`
 
Et enregistrer la nouvelle règle iptables:

`sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"`

Afin de charger la règle au démarrage, nous devons modifier le fichier /etc/rc.local (sudo nano /etc/rc.local) et ajouter ce qui suit juste au-dessus de la ligne `exit 0`:

`iptables-restore < /etc/iptables.ipv4.nat`


##  Activer la connection internet

Notre Raspberry Pi à ce niveau agit comme un point d'accès auquel d'autres appareils peuvent se connecter. Cependant, ces appareils ne peuvent pas encore utiliser le Pi pour accéder à Internet. Pour rendre cela possible, nous devons construire un pont qui passera tout le trafic entre les interfaces wlan0 et eth0.

### installer le package necéssaire

`sudo apt-get install bridge-utils`  

### Ajouter un nouveau pont(br1):

`sudo brctl addbr br1`


### Connecter l'interface eth0 au pont créé(bridge)

` sudo brctl addif br1 eth0`

### Editer le ficher "interfaces"  `sudo nano /etc/network/interfaces` et ajouter les lignes suivantes:

`auto br1`

`iface br1 inet manual`

`bridge_ports eth0 wlan0`


Wouhaaah nous avons terminé. La dernière chose à faire c'est de redemarrer le système avec la commande suivant: 

`sudo reboot`


Maintenant, votre Pi devrait fonctionner comme un point d'accès sans fil. Éssayez de vous connecter à partir d'un autre ordinateur au réseau que vous avez créé.