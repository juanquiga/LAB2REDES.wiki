##  2. Resultados y análisis

### 2.1 Respuestas

- Se utilizó asignación dinámica (DHCP) para PCs  
- NAT dinámico con sobrecarga  
- Sin routing no hay comunicación entre VLANs porque son redes distintas  
- El root bridge fue el switch con menor prioridad  

### 2.2 Servicios

- DHCP → automatiza IPs  
- DNS → resolución de nombres  
- NAT → salida a otras redes  
- HTTP → acceso web  

### 2.3 Flujo de datos

1. Cliente consulta DNS  
2. DNS responde IP  
3. Cliente accede al servidor  
4. NAT traduce IP  