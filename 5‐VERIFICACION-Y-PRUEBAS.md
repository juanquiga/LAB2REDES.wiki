##  2. Verificación y Pruebas

Para validar el correcto funcionamiento de la red SOHO se realizaron pruebas integrales que abarcan direccionamiento IP, conectividad, VLANs, interfaces, STP, enrutamiento, NAT y servicios como DNS, HTTP y acceso remoto.

### Verificación general

Se inició verificando la asignación de direcciones IP en los dispositivos finales mediante:
```bash
ipconfig
```
Con esto se confirmó que cada equipo obtuvo correctamente su dirección IP, máscara, gateway y DNS a través de DHCP.

Luego se comprobó la conectividad básica con:
```bash
ping 192.168.X.1
```
Esto permitió validar la comunicación con el gateway, la conectividad dentro de la misma VLAN y entre diferentes VLANs gracias al enrutamiento inter-VLAN.

Para validar la segmentación de red se utilizó:
```bash
show vlan brief
```
Confirmando la correcta creación de VLANs y la asignación adecuada de puertos en los switches.

También se verificó el estado de las interfaces con:
```bash
show ip interface brief
```
Asegurando que todas estuvieran activas (up/up) y correctamente configuradas.

El funcionamiento del protocolo STP se comprobó con:
```bash
show spanning-tree
```
Identificando el root bridge y verificando que no existan bucles en la red.

El enrutamiento dinámico se validó mediante:
```bash
show ip route
```
Comprobando la presencia de rutas y la comunicación entre redes diferentes usando OSPF.

Para verificar la traducción de direcciones se utilizó:
```bash
show ip nat translations
```
Confirmando el funcionamiento del NAT dinámico (PAT) y la conversión de direcciones privadas a públicas.

El servicio DNS se validó con:
```bash
nslookup dtj.net
```
Verificando la correcta resolución del dominio a su dirección IP.

El acceso al servidor web se comprobó ingresando en el navegador:
```
http://dtj.net
```
Confirmando el funcionamiento del servicio HTTP y su integración con DNS.

Finalmente, el acceso remoto se verificó mediante:
```bash
telnet 192.168.X.X
```
Comprobando que los dispositivos permiten administración remota correctamente.

