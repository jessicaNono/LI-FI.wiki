#  Configuration d'un Raspberry Pi comme point d'accès dans un réseau autonome (NAT)

## Installation et Update de Raspbian

Pour installer Raspbian qu'il est le système d'exploitation sous Raspberry Pi, il y'a un bon tutoriel sur le site officiel qui detaille toutes les étapes. Le lien: [Installation Raspbian](https://www.raspberrypi.org/documentation/installation/) 

Lorsque c'est fait avant toute chose, il est impératif de "Update" le Système.
***
`sudo apt-get update`
***
`sudo apt-get upgrade`

***
Après avoir fait un "Upgrade" il est conseillé de reboot le système avec  **`sudo reboot`**

## Installation de **hostpad** et **dnsmasq**

Ces deux programmes vous permettront de faire de votre Raspberry Pi un point d'accès sans fil à votre réseau.

***
`sudo apt-get install hostapd`
***
`sudo apt-get install dnsmasq`
***


