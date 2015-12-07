# Interfaces - VLANs - Namespaces - SSH

### Zwei virtuelle Interfaces erstellen, die eth0 nutzen

`  sudo ip link add name Lan1 link eth0 type vlan id 10`

  `sudo ip addr add 192.168.1.13/24 brd 192.168.1.255 dev Lan1`

  `sudo ip link add name Lan2 link eth0 type vlan id 20`

  `sudo ip addr add 192.168.1.13/24 brd 192.168.1.255 dev Lan2`

###Zwei Namespaces erstellen
 
`  sudo ip netns add vnsp1`

  `sudo ip netns add vnsp2`

###Die virtuellen Interfaces auf beide Namespaces verteilen

`  sudo ip link set Lan1 netns vnsp1`

  `sudo ip link set Lan2 netns vnsp2`

###Die virtuellen Interfaces im entsprechenden Namespace konfigurieren

`  sudo ip netns exec vnsp1 ifconfig Lan1 192.168.1.13/24 up`

  `sudo ip netns exec vnsp2 ifconfig Lan2 192.168.1.13/24 up`

###Programmzugriff
Ein Programmzugriff(hier: ssh) kann nun über den Namespace geschehen.
Die IP kann die gleiche sein. Hier ist dann allerdings zubeachten, dass 
der Public-Key ein anderer ist. Dieser muss zurückgesetzt werden

`  sudo ip netns exec vnsp1 ssh simon@192.168.1.11`

  `sudo ip netns exec vnsp2 ssh-keygen -R 192.168.1.11`

  `sudo ip netns exec vnsp2 ssh bananapi@192.168.1.11`

###Löschen
Gelöscht werden die Namespaces mit

`sudo ip netns delete vnsp1`

`sudo ip netns delete vnsp2`

Wurden nur VLans erstellt, können diese mit folgendermaßen gelöscht werden

`sudo ip link delete Lan1`

`sudo ip link delete Lan2`
