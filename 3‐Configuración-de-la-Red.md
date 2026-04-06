##  3. Configuración de la Red

###  Configuración básica del Router

```bash
enable
configure terminal
hostname R_SOHO

no ip domain-lookup
enable secret cisco

line console 0
password cisco
login

line vty 0 4
password cisco
login
transport input telnet

### Creación de VLANs

enable
configure terminal

vlan 30
name VLAN30

vlan 50
name VLAN50

vlan 65
name VLAN65

vlan 99
name VLAN99

### Asignación de puertos

interface range fa0/1-10
switchport mode access
switchport access vlan 30

interface range fa0/11-20
switchport mode access
switchport access vlan 50

### Configuración de Trunk

interface fa0/24
switchport mode trunk