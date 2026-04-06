## 🌍 2. Esquema de direccionamiento IPv4

Se diseñó el direccionamiento considerando los requerimientos de hosts por VLAN.

**Valor de X = 3**

| VLAN | Hosts | Subred | Máscara | Gateway |
|------|------|--------|--------|---------|
| VLAN 30 | 1022 | 192.168.3.0/22 | 255.255.252.0 | 192.168.3.1 |
| VLAN 50 | 1022 | 192.168.7.0/22 | 255.255.252.0 | 192.168.7.1 |
| VLAN 99 | 254 | 192.168.11.0/24 | 255.255.255.0 | 192.168.11.1 |
| VLAN 65 | 254 | 192.168.12.0/24 | 255.255.255.0 | 192.168.12.1 |