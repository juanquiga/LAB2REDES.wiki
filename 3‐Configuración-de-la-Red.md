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