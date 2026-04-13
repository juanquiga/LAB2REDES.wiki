##  2. Resultados y análisis

###  2.1 Respuestas a las preguntas del laboratorio

- **Asignación de direcciones IP:**  
Se utilizó asignación dinámica mediante el protocolo DHCP para los equipos finales (PCs), lo que permitió automatizar la configuración de red y evitar errores manuales en la asignación de direcciones IP. Esta estrategia facilita la administración de la red, especialmente cuando hay múltiples dispositivos conectándose constantemente.

- **Tipo de NAT implementado:**  
Se configuró NAT dinámico con sobrecarga (PAT), el cual permite que múltiples dispositivos de la red interna compartan una única dirección IP pública. Esto optimiza el uso de direcciones IP y permite la salida hacia redes externas, manteniendo la seguridad de las direcciones privadas.

- **Comunicación entre VLANs:**  
Los PCs pertenecientes a diferentes VLANs no pueden comunicarse directamente debido a que cada VLAN representa una red lógica independiente. Para permitir la comunicación entre ellas, es necesario implementar enrutamiento inter-VLAN mediante el uso de un router o un switch de capa 3.

- **Elección del root bridge en STP:**  
El switch raíz (root bridge) fue seleccionado automáticamente por el protocolo STP como el dispositivo con menor prioridad. Esto garantiza una topología libre de bucles y optimiza la ruta de los datos dentro de la red.

---

###  2.2 Servicios de red requeridos

- **DHCP (Dynamic Host Configuration Protocol):**  
Permite la asignación automática de direcciones IP a los dispositivos de la red, reduciendo la carga administrativa y evitando conflictos de direcciones.

- **DNS (Domain Name System):**  
Se encarga de traducir nombres de dominio (como *dtj.net*) a direcciones IP, facilitando el acceso a servicios sin necesidad de memorizar direcciones numéricas.

- **NAT (Network Address Translation):**  
Permite que los dispositivos con direcciones IP privadas puedan comunicarse con redes externas mediante la traducción a una dirección IP pública.

- **HTTP (HyperText Transfer Protocol):**  
Protocolo utilizado para el acceso a páginas web. En este laboratorio permitió validar el funcionamiento del servidor web configurado.

---

###  2.3 Análisis del flujo de datos

El flujo de datos al acceder al dominio *dtj.net* se desarrolla de la siguiente manera:

1. El cliente realiza una solicitud DNS para resolver el nombre del dominio.  
2. El servidor DNS responde con la dirección IP correspondiente al servidor web.  
3. El cliente envía una solicitud HTTP hacia la dirección IP obtenida.  
4. El router aplica NAT, traduciendo la dirección IP privada del cliente a una dirección pública.  
5. La solicitud llega al servidor web, el cual responde con la página solicitada.  
6. Finalmente, la respuesta retorna al cliente siguiendo el camino inverso.

Este proceso evidencia la integración de múltiples servicios de red (DNS, NAT y HTTP), los cuales trabajan de manera conjunta para permitir la comunicación eficiente entre dispositivos.