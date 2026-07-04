# VPN Site-to-Site IKEv1 basada en Enrutamiento (VTI)

Video de referencia: https://youtu.be/3IDcAgPDPDU

## Descripción

VPN Site-to-Site **basada en enrutamiento (route-based)** usando una **VTI (Virtual Tunnel Interface)** — `interface Tunnel0` con `tunnel mode ipsec ipv4` y `tunnel protection ipsec profile`. A diferencia del modelo por políticas, aquí no se usa ACL ni crypto map: el tráfico interesante se define simplemente enrutando hacia la interfaz de túnel.

## Topología

```
LAN A (10.6.82.0/25) -- Peer A --Tunnel0 (30.6.82.0/30)-- ISP -- Peer B --Tunnel0-- LAN B (10.6.82.128/25)
```

## Direccionamiento IP

| Dispositivo | Interfaz | IP / Máscara            |
|-------------|----------|--------------------------|
| ISP         | e0/0     | 20.6.82.1 /30            |
| ISP         | e0/1     | 20.6.82.5 /30            |
| Peer A      | e0/0     | 20.6.82.2 /30            |
| Peer A      | e0/1     | 10.6.82.1 /25 (LAN A)    |
| Peer A      | Tunnel0  | 30.6.82.1 /30            |
| Peer B      | e0/0     | 20.6.82.6 /30            |
| Peer B      | e0/1     | 10.6.82.129 /25 (LAN B)  |
| Peer B      | Tunnel0  | 30.6.82.2 /30            |
| PC1 (VPCS)  | -        | 10.6.82.10/25, gw 10.6.82.1   |
| PC2 (VPCS)  | -        | 10.6.82.138/25, gw 10.6.82.129 |

## Parámetros IKEv1 / IPsec

| Parámetro    | Valor                     |
|--------------|---------------------------|
| encryption   | aes 256                   |
| hash         | sha256                    |
| group (DH)   | 14                        |
| lifetime     | 86400 s                   |
| transform-set| esp-aes 256 esp-sha256-hmac, modo tunnel |
| PSK          | CLAVE0682                 |
| ipsec profile| VTI-PROF                  |

## Configuración

### ISP

```
interface e0/0
 ip address 20.6.82.1 255.255.255.252
 no shut
interface e0/1
 ip address 20.6.82.5 255.255.255.252
 no shut
```

### Peer A

```
interface e0/0
 ip address 20.6.82.2 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.6.82.1 255.255.255.128
 no shutdown
ip route 0.0.0.0 0.0.0.0 20.6.82.1

crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400
crypto isakmp key CLAVE0682 address 20.6.82.6

crypto ipsec transform-set TS0682 esp-aes 256 esp-sha256-hmac
 mode tunnel

crypto ipsec profile VTI-PROF
 set transform-set TS0682

interface Tunnel0
 ip address 30.6.82.1 255.255.255.252
 tunnel source e0/0
 tunnel destination 20.6.82.6
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile VTI-PROF

ip route 10.6.82.128 255.255.255.128 Tunnel0
```

### Peer B

```
interface e0/0
 ip address 20.6.82.6 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.6.82.129 255.255.255.128
 no shutdown
ip route 0.0.0.0 0.0.0.0 20.6.82.5

crypto isakmp policy 10
 encryption aes 256
 hash sha256
 authentication pre-share
 group 14
 lifetime 86400
crypto isakmp key CLAVE0682 address 20.6.82.2

crypto ipsec transform-set TS0682 esp-aes 256 esp-sha256-hmac
 mode tunnel

crypto ipsec profile VTI-PROF
 set transform-set TS0682

interface Tunnel0
 ip address 30.6.82.2 255.255.255.252
 tunnel source e0/0
 tunnel destination 20.6.82.2
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile VTI-PROF

ip route 10.6.82.0 255.255.255.128 Tunnel0
```

### Hosts finales (VPCS)

```
PC1: ip 10.6.82.10/25 10.6.82.1
PC2: ip 10.6.82.138/25 10.6.82.129
```

## Verificación

```
show interface tunnel 0
show crypto isakmp sa
show crypto ipsec sa
show ip route
ping 10.6.82.138 source 10.6.82.10
```
