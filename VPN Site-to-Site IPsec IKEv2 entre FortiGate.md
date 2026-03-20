# VPN Site-to-Site IPsec IKEv2 entre FortiGate

## Descripción del laboratorio

En este laboratorio se implementó una VPN Site-to-Site utilizando IPsec con IKEv2 entre dos dispositivos FortiGate en un entorno de laboratorio usando PNETLab.

El objetivo fue establecer comunicación segura entre dos redes LAN diferentes a través de una red intermedia no confiable. Para lograrlo se configuró un túnel IPsec que cifra el tráfico entre ambas redes.

Después de establecer el túnel VPN, los equipos de la red 192.168.10.0/24 pueden comunicarse con los equipos de la red 192.168.20.0/24 de forma segura.

---

# Topología de red


<img width="1453" height="559" alt="image" src="https://github.com/user-attachments/assets/1d70032d-66cb-4f51-8fcf-eb8944009ada" />





PC-A (192.168.10.10)  
│  
│  
FortiGate-A  
port2 → 192.168.10.1  
port1 → 200.1.1.2  
│  
│  
Router ISP  
│  
│  
FortiGate-B  
port1 → 200.1.1.6  
port2 → 192.168.20.1  
│  
│  
PC-B (192.168.20.10)

---

# Direccionamiento IP

Red LAN A  
Red: 192.168.10.0/24  
Gateway: 192.168.10.1  
Host: 192.168.10.10  

Red LAN B  
Red: 192.168.20.0/24  
Gateway: 192.168.20.1  
Host: 192.168.20.10  

Red WAN  
FortiGate-A port1 → 200.1.1.2/30  
Router ISP → 200.1.1.1  
Router ISP → 200.1.1.5  
FortiGate-B port1 → 200.1.1.6/30  

---

# Configuración FortiGate-A

Configuración Phase 1 (IKEv2)

config vpn ipsec phase1-interface  
edit "VPN-SITE"  
set interface "port1"  
set ike-version 2  
set peertype any  
set net-device enable  
set proposal des-sha256  
set dhgrp 14  
set remote-gw 200.1.1.6  
set psksecret vpn123  
next  
end  

---

Configuración Phase 2 (IPsec)

config vpn ipsec phase2-interface  
edit "VPN-SITE-P2"  
set phase1name "VPN-SITE"  
set proposal des-sha256  
set auto-negotiate enable  
set src-subnet 192.168.10.0 255.255.255.0  
set dst-subnet 192.168.20.0 255.255.255.0  
next  
end  

---

Ruta estática hacia la red remota

config router static  
edit 20  
set dst 192.168.20.0 255.255.255.0  
set device "VPN-SITE"  
next  
end  

---

Política de firewall LAN → VPN

config firewall policy  
edit 1  
set name "LAN-to-VPN"  
set srcintf "port2"  
set dstintf "VPN-SITE"  
set srcaddr "all"  
set dstaddr "all"  
set action accept  
set schedule "always"  
set service "ALL"  
set nat disable  
next  
end  

---

Política de firewall VPN → LAN

config firewall policy  
edit 2  
set name "VPN-to-LAN"  
set srcintf "VPN-SITE"  
set dstintf "port2"  
set srcaddr "all"  
set dstaddr "all"  
set action accept  
set schedule "always"  
set service "ALL"  
set nat disable  
next  
end  

---

# Configuración FortiGate-B

Configuración Phase 1

config vpn ipsec phase1-interface  
edit "VPN-SITE"  
set interface "port1"  
set ike-version 2  
set peertype any  
set net-device enable  
set proposal des-sha256  
set dhgrp 14  
set remote-gw 200.1.1.2  
set psksecret vpn123  
next  
end  

---

Configuración Phase 2

config vpn ipsec phase2-interface  
edit "VPN-SITE-P2"  
set phase1name "VPN-SITE"  
set proposal des-sha256  
set auto-negotiate enable  
set src-subnet 192.168.20.0 255.255.255.0  
set dst-subnet 192.168.10.0 255.255.255.0  
next  
end  

---

Ruta estática

config router static  
edit 20  
set dst 192.168.10.0 255.255.255.0  
set device "VPN-SITE"  
next  
end  

---

Política LAN → VPN

config firewall policy  
edit 1  
set name "LAN-to-VPN"  
set srcintf "port2"  
set dstintf "VPN-SITE"  
set srcaddr "all"  
set dstaddr "all"  
set action accept  
set schedule "always"  
set service "ALL"  
set nat disable  
next  
end  

---

Política VPN → LAN

config firewall policy  
edit 2  
set name "VPN-to-LAN"  
set srcintf "VPN-SITE"  
set dstintf "port2"  
set srcaddr "all"  
set dstaddr "all"  
set action accept  
set schedule "always"  
set service "ALL"  
set nat disable  
next  
end  

---

# Verificación del túnel VPN

Para verificar el estado del túnel IPsec se utilizó el comando:

diagnose vpn tunnel list  

El resultado mostró que el túnel estaba activo y que los contadores de paquetes transmitidos y recibidos estaban incrementando.

Ejemplo de salida relevante:

accept_traffic=1  
rxp=5  
txp=5  

Esto indica que el tráfico está siendo cifrado y transmitido correctamente a través del túnel VPN.

---

# Prueba de conectividad

Se realizó una prueba de conectividad utilizando ICMP.

Desde la red LAN A se ejecutó un ping hacia un host en la red LAN B:

ping 192.168.20.10  

El resultado confirmó que la comunicación entre ambas redes es exitosa, demostrando que el túnel IPsec está funcionando correctamente.

---

# Conclusión

La implementación de la VPN Site-to-Site utilizando IPsec con IKEv2 permitió establecer un canal seguro de comunicación entre dos redes LAN separadas. El tráfico entre ambas redes es cifrado utilizando IPsec, garantizando la confidencialidad e integridad de los datos transmitidos a través de la red intermedia.

Este tipo de configuración es ampliamente utilizado en entornos empresariales para conectar sucursales remotas o infraestructuras distribuidas de forma segura.
