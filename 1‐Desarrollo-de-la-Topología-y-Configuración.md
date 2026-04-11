##  1. Desarrollo de la Topología y Configuración

---

### 🖧 1.1 Montaje de la topología en Cisco Packet Tracer

Se realizó el montaje de la topología propuesta utilizando los siguientes dispositivos:

- Switches Cisco 2960  
- Router Cisco 2811  
- Wireless LAN Controller (WLC) 3504  
- Lightweight Access Point (LAP) 3702i  
- PCs y dispositivos móviles  

La topología se construyó siguiendo el diseño lógico planteado en la guía, asegurando la correcta interconexión entre redes LAN, WLAN y enlaces WAN.

![WhatsApp Image 2026-04-11 at 15 41 18](https://github.com/user-attachments/assets/dde3c5f6-a2c4-4166-9df8-eb68606a6cb2)


---

###  1.2 Diseño del esquema de direccionamiento IPv4

Se utilizó subneteo VLSM para optimizar el uso de direcciones IP según los requerimientos de cada VLAN.

#### Método aplicado:

Se asignaron bloques de direcciones según la cantidad de hosts necesarios:

- VLAN 30 y VLAN 50 → /22 (1022 hosts)  
- VLAN 65 y VLAN 99 → /24 (254 hosts)  

#### Tabla de Subneteo

| VLAN | Subred | Máscara | Hosts |
|------|--------|--------|------|
| 30 | 192.168.3.0/22 | 255.255.252.0 | 1022 |
| 50 | 192.168.7.0/22 | 255.255.252.0 | 1022 |
| 65 | 192.168.12.0/24 | 255.255.255.0 | 254 |
| 99 | 192.168.11.0/24 | 255.255.255.0 | 254 |


---

###  1.3 Configuración básica de switches y routers

Se configuraron parámetros básicos en todos los dispositivos:

- Nombre del dispositivo (hostname)  
- Contraseñas de acceso  
- Configuración de líneas console y VTY  
- Activación de interfaces  

#### Ejemplo:

```bash
enable
configure terminal
hostname R_SOHO
no ip domain-lookup
enable secret cisco