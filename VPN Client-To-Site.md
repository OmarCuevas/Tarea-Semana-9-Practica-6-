# LABORATORIO REALIZADO COMPLETAMENTE DESDE CLI EN FORTIGATE 

# FortiGate Remote Access IPsec VPN Lab (Client-to-Site) - PNETLab

## Descripción general
En este laboratorio se implementó una **VPN de acceso remoto IPsec (Client-to-Site)** utilizando un **FortiGate** como servidor VPN dentro de **PNETLab**, con un **router Cisco** simulando Internet y dos redes LAN: una LAN remota donde se encuentra el cliente VPN y una LAN interna (HQ) protegida por el firewall.

**Importante:** toda la práctica fue realizada **desde CLI**, no desde GUI.  
La configuración del FortiGate, del router, las verificaciones y el troubleshooting se hicieron por consola.  
En el lado del cliente se utilizó **FortiClient VPN** para establecer el túnel y validar la conectividad.

La autenticación del túnel se hizo usando:
- **IKEv1**
- **Aggressive Mode**
- **Pre-Shared Key**
- **Usuario local con XAUTH**
- **Mode Config** para asignar IP al cliente remoto

La conectividad final se comprobó con:
- `ipconfig`
- `ping`
- `tracert`
- `get vpn ipsec tunnel summary`

--------------------------------------------------

## Topología



<img width="1312" height="769" alt="image" src="https://github.com/user-attachments/assets/f989d81f-51e6-4c21-8cfb-6c95565f605c" />



--------------------------------------------------

## Direccionamiento IP

- **Win (cliente VPN):** `192.168.10.10/24`
- **Gateway Win:** `192.168.10.1`

- **R2 e0/0:** `192.168.10.1/24`
- **R2 e0/1:** `200.1.1.1/30`

- **FortiGate port1 (WAN):** `200.1.1.2/30`
- **FortiGate port2 (LAN HQ):** `10.1.1.1/24`

- **Win2 (host LAN HQ):** `10.1.1.254/24`
- **Gateway Win2:** `10.1.1.1`

- **Pool VPN (Mode Config):** `172.16.100.10 - 172.16.100.50`

--------------------------------------------------

## Objetivo del laboratorio

Permitir que un cliente remoto, ubicado en la LAN `192.168.10.0/24`, establezca una VPN de acceso remoto con el FortiGate y pueda acceder a la red interna `10.1.1.0/24`, verificando la conectividad mediante **ping** y **trace-route** entre redes LAN.

--------------------------------------------------

## Configuración del Router R2 (CLI)

### Configuración aplicada

```bash
enable
configure terminal
hostname R2

interface e0/0
 description LAN_REMOTA
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface e0/1
 description HACIA_FORTIGATE
 ip address 200.1.1.1 255.255.255.252
 no shutdown
 exit

end
write memory
```

### Verificación utilizada en el router

```bash
show ip interface brief
show running-config
ping 200.1.1.2
```

--------------------------------------------------

## Configuración del FortiGate (CLI)

### 1. Configuración de interfaces

**Nota:** inicialmente `port1` estaba en modo dinámico/DHCP, por lo que fue necesario cambiarla a modo estático para poder asignar manualmente la IP WAN.

```bash
config system interface
 edit "port1"
  set alias "WAN"
  set mode static
  set ip 200.1.1.2 255.255.255.252
  set allowaccess ping https ssh http
 next
 edit "port2"
  set alias "LAN_HQ"
  set mode static
  set ip 10.1.1.1 255.255.255.0
  set allowaccess ping https ssh http
 next
end
```

### Verificación de interfaces

```bash
show system interface port1
show system interface port2
get system interface
```

--------------------------------------------------

### 2. Ruta por defecto

```bash
config router static
 edit 1
  set dst 0.0.0.0 0.0.0.0
  set gateway 200.1.1.1
  set device "port1"
 next
end
```

### Verificación de ruta

```bash
get router info routing-table all
execute ping 200.1.1.1
```

--------------------------------------------------

### 3. Creación de usuario local VPN

```bash
config user local
 edit "omar"
  set type password
  set passwd 12345678
 next
end
```

### Verificación

```bash
show user local
```

--------------------------------------------------

### 4. Creación del grupo de usuarios VPN

```bash
config user group
 edit "VPN_USERS"
  set member "omar"
 next
end
```

### Verificación

```bash
show user group
```

--------------------------------------------------

### 5. Creación del objeto de red para la LAN HQ

```bash
config firewall address
 edit "HQ_LAN"
  set subnet 10.1.1.0 255.255.255.0
 next
end
```

--------------------------------------------------

### 6. Creación del pool de direcciones para clientes VPN

```bash
config firewall address
 edit "VPN_POOL"
  set type iprange
  set start-ip 172.16.100.10
  set end-ip 172.16.100.50
 next
end
```

### Verificación de objetos

```bash
show firewall address
```

--------------------------------------------------

## Configuración de la VPN IPsec Remote Access (CLI)

### 7. Configuración de Phase 1

Esta fase quedó configurada en modo dinámico, utilizando `port1` como interfaz WAN, **IKEv1**, **Aggressive Mode**, **Mode Config** para asignación de IP y autenticación por grupo de usuarios.

**Importante:** en esta imagen/version de FortiGate utilizada en PNETLab, las propuestas aceptadas en Phase 1 fueron del tipo `des-md5`, `des-sha1`, etc. No se aceptó la sintaxis con AES que normalmente aparece en otras versiones.

```bash
config vpn ipsec phase1-interface
 edit "RA-VPN"
  set type dynamic
  set interface "port1"
  set mode aggressive
  set peertype any
  set net-device enable
  set mode-cfg enable
  set proposal des-md5 des-sha1
  set dhgrp 2
  set ipv4-start-ip 172.16.100.10
  set ipv4-end-ip 172.16.100.50
  set ipv4-netmask 255.255.255.255
  set ipv4-dns-server1 8.8.8.8
  set xauthtype auto
  set authusrgrp "VPN_USERS"
  set psksecret "Forti123!"
 next
end
```

### Verificación de Phase 1

```bash
show vpn ipsec phase1-interface
```

--------------------------------------------------

### 8. Configuración de Phase 2

```bash
config vpn ipsec phase2-interface
 edit "RA-VPN-P2"
  set phase1name "RA-VPN"
  set proposal des-sha1
  set src-subnet 0.0.0.0 0.0.0.0
  set dst-subnet 0.0.0.0 0.0.0.0
  set pfs disable
 next
end
```

### Verificación de Phase 2

```bash
show vpn ipsec phase2-interface
```

--------------------------------------------------

## Políticas de firewall (CLI)

### 9. Política desde VPN hacia LAN HQ

```bash
config firewall policy
 edit 1
  set name "VPN_to_HQ"
  set srcintf "RA-VPN"
  set dstintf "port2"
  set srcaddr "VPN_POOL"
  set dstaddr "HQ_LAN"
  set action accept
  set schedule "always"
  set service "ALL"
  set nat disable
 next
end
```

### 10. Política de retorno desde LAN HQ hacia VPN

```bash
config firewall policy
 edit 2
  set name "HQ_to_VPN"
  set srcintf "port2"
  set dstintf "RA-VPN"
  set srcaddr "HQ_LAN"
  set dstaddr "VPN_POOL"
  set action accept
  set schedule "always"
  set service "ALL"
  set nat disable
 next
end
```

### Verificación de políticas

```bash
show firewall policy
```

--------------------------------------------------

## Configuración del cliente VPN (FortiClient)

La conexión en FortiClient se configuró con los siguientes parámetros:

- **Connection Name:** `VPN-HQ`
- **Remote Gateway:** `200.1.1.2`
- **Authentication:** `Pre-shared Key`
- **PSK:** `Forti123!`

### Advanced Settings
- **IKE Version:** `IKEv1`
- **Mode:** `Aggressive`
- **Options:** `Mode Config`
- **Phase 1 Encryption:** `DES`
- **Phase 1 Authentication:** `SHA1`
- **DH Group:** `2`

### Phase 2
- **Encryption:** `DES`
- **Authentication:** `SHA1`
- **PFS:** deshabilitado / off

### Credenciales utilizadas al conectar
- **Usuario:** `omar`
- **Contraseña:** `12345678`

--------------------------------------------------

## Verificaciones de conectividad realizadas

### 1. Pruebas antes de levantar la VPN

Desde el cliente remoto se validó primero que existiera conectividad básica con el router y con la IP WAN del FortiGate.

```cmd
ping 192.168.10.1
ping 200.1.1.2
ping 10.1.1.254
```

**Resultado esperado antes de la VPN:**
- `192.168.10.1` responde
- `200.1.1.2` responde
- `10.1.1.254` no responde

--------------------------------------------------

### 2. Verificación de IP asignada por la VPN

Una vez conectado el FortiClient:

```cmd
ipconfig
```

**Resultado esperado:**
- Adaptador Fortinet con IP del rango `172.16.100.10 - 172.16.100.50`

En este laboratorio el cliente recibió:
- `172.16.100.10`

--------------------------------------------------

### 3. Verificación de conectividad con la LAN HQ

```cmd
ping 10.1.1.1
ping 10.1.1.254
```

Estas pruebas confirmaron conectividad con:
- La interfaz LAN del FortiGate
- El host interno de la sede HQ

--------------------------------------------------
<img width="1156" height="602" alt="image" src="https://github.com/user-attachments/assets/039a58cf-ca5b-4be6-b200-43e96e4cc64b" />

### 4. Verificación mediante trace-route entre redes LAN

```cmd
tracert 10.1.1.254

```

Este comando se utilizó para cumplir el requerimiento del profesor de **probar conectividad entre redes LAN mediante trace-route**, demostrando que el tráfico viaja correctamente por el túnel VPN hasta la red interna.

--------------------------------------------------

## Comandos de verificación usados en FortiGate

Estos comandos no cambian la configuración, pero sí se utilizaron para confirmar que todo estaba correcto.

```bash
show system interface port1
show system interface port2
get system interface
get router info routing-table all
show firewall address
show firewall policy
show user local
show user group
show vpn ipsec phase1-interface
show vpn ipsec phase2-interface
get vpn ipsec tunnel summary
diagnose vpn tunnel list
execute ping 200.1.1.1
```

--------------------------------------------------

## Troubleshooting real utilizado en el laboratorio

Durante la implementación la VPN no levantó al primer intento, por lo que se utilizaron comandos de debug para revisar la negociación IKE.

### Debug utilizado

```bash
diagnose debug reset
diagnose debug console timestamp enable
diagnose debug application ike -1
diagnose debug enable
```

Luego se intentó conectar nuevamente desde FortiClient.

Para detener el debug:

```bash
diagnose debug disable
```

### Errores observados durante el troubleshooting

En el proceso de depuración aparecieron errores como:

- `no SA proposal chosen`
- `expected PFS DH group`
- `negotiation failure`

### Qué significaron esos errores

1. **no SA proposal chosen**
   - El FortiGate y FortiClient no estaban coincidiendo en los algoritmos/proposals de negociación.
   - Se ajustó FortiClient para usar **DES / SHA1 / DH Group 2**, que fue lo compatible con la imagen de FortiGate utilizada.

2. **expected PFS DH group**
   - El FortiGate esperaba PFS en Phase 2, pero el cliente no lo estaba enviando.
   - La solución fue deshabilitar PFS en Phase 2.

### Ajuste final que resolvió el problema

```bash
config vpn ipsec phase2-interface
 edit "RA-VPN-P2"
  set pfs disable
 next
end
```

Ese ajuste fue clave para que el túnel levantara correctamente.

--------------------------------------------------

## Resumen de comandos realmente utilizados

### Configuración en Router
```bash
enable
configure terminal
hostname R2
interface e0/0
 description LAN_REMOTA
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface e0/1
 description HACIA_FORTIGATE
 ip address 200.1.1.1 255.255.255.252
 no shutdown
 exit
end
write memory
```

### Configuración en FortiGate
```bash
config system interface
 edit "port1"
  set alias "WAN"
  set mode static
  set ip 200.1.1.2 255.255.255.252
  set allowaccess ping https ssh http
 next
 edit "port2"
  set alias "LAN_HQ"
  set mode static
  set ip 10.1.1.1 255.255.255.0
  set allowaccess ping https ssh http
 next
end

config router static
 edit 1
  set dst 0.0.0.0 0.0.0.0
  set gateway 200.1.1.1
  set device "port1"
 next
end

config user local
 edit "omar"
  set type password
  set passwd 12345678
 next
end

config user group
 edit "VPN_USERS"
  set member "omar"
 next
end

config firewall address
 edit "HQ_LAN"
  set subnet 10.1.1.0 255.255.255.0
 next
end

config firewall address
 edit "VPN_POOL"
  set type iprange
  set start-ip 172.16.100.10
  set end-ip 172.16.100.50
 next
end

config vpn ipsec phase1-interface
 edit "RA-VPN"
  set type dynamic
  set interface "port1"
  set mode aggressive
  set peertype any
  set net-device enable
  set mode-cfg enable
  set proposal des-md5 des-sha1
  set dhgrp 2
  set ipv4-start-ip 172.16.100.10
  set ipv4-end-ip 172.16.100.50
  set ipv4-netmask 255.255.255.255
  set ipv4-dns-server1 8.8.8.8
  set xauthtype auto
  set authusrgrp "VPN_USERS"
  set psksecret "Forti123!"
 next
end

config vpn ipsec phase2-interface
 edit "RA-VPN-P2"
  set phase1name "RA-VPN"
  set proposal des-sha1
  set src-subnet 0.0.0.0 0.0.0.0
  set dst-subnet 0.0.0.0 0.0.0.0
  set pfs disable
 next
end

config firewall policy
 edit 1
  set name "VPN_to_HQ"
  set srcintf "RA-VPN"
  set dstintf "port2"
  set srcaddr "VPN_POOL"
  set dstaddr "HQ_LAN"
  set action accept
  set schedule "always"
  set service "ALL"
  set nat disable
 next
end

config firewall policy
 edit 2
  set name "HQ_to_VPN"
  set srcintf "port2"
  set dstintf "RA-VPN"
  set srcaddr "HQ_LAN"
  set dstaddr "VPN_POOL"
  set action accept
  set schedule "always"
  set service "ALL"
  set nat disable
 next
end
```

### Verificación y debug
```bash
show system interface port1
show system interface port2
get system interface
get router info routing-table all
show firewall address
show firewall policy
show user local
show user group
show vpn ipsec phase1-interface
show vpn ipsec phase2-interface
get vpn ipsec tunnel summary
diagnose vpn tunnel list
execute ping 200.1.1.1
diagnose debug reset
diagnose debug console timestamp enable
diagnose debug application ike -1
diagnose debug enable
diagnose debug disable
```

### Pruebas desde el cliente
```cmd
ipconfig
ping 192.168.10.1
ping 200.1.1.2
ping 10.1.1.1
ping 10.1.1.254
tracert 10.1.1.254
```

--------------------------------------------------

## Resultado final

El resultado final fue exitoso:

- El cliente remoto estableció la VPN correctamente
- El usuario `omar` fue autenticado
- Se asignó una IP VPN mediante Mode Config
- El cliente obtuvo la IP `172.16.100.10`
- Se logró hacer `ping` a `10.1.1.1` y `10.1.1.254`
- Se verificó la conectividad entre redes LAN mediante `tracert 10.1.1.254`
- El túnel apareció activo con `get vpn ipsec tunnel summary`

--------------------------------------------------

## Conclusión

Se implementó de forma exitosa una **VPN IPsec de acceso remoto Client-to-Site** utilizando **FortiGate** en **PNETLab**, configurando todo el laboratorio **completamente desde CLI**. El cliente remoto fue capaz de autenticarse, recibir una dirección IP virtual y acceder de forma segura a la red interna de la sede HQ.

Además de la configuración, también se realizó troubleshooting real mediante comandos de debug de IKE hasta encontrar y corregir el problema de negociación en Phase 2. Las pruebas finales de `ping` y `tracert` confirmaron que la conectividad entre la red remota y la red interna estaba funcionando correctamente a través del túnel VPN.
