# VPN Site-to-Site IPSec IKEv2 — GRE Tunnel
**Autor:** Yeury Lopez | **Matrícula:** 20250780 | **Repositorio:** YeuryLopez_20250780_IPSecIKEv2-GRE

---

## Video de demostración

[![Ver en YouTube](https://img.shields.io/badge/YouTube-Ver%20Video-red?logo=youtube)](https://youtu.be/v8q2Q2muIRE)

**Enlace directo:** https://youtu.be/v8q2Q2muIRE

---

## 1. Objetivo
Configurar una VPN Site-to-Site con túnel GRE cifrado por IPSec IKEv2. GRE encapsula el tráfico y soporta multicast y protocolos de enrutamiento dinámico. IKEv2 reemplaza a IKEv1 como mecanismo de negociación, siendo más seguro y eficiente. IPSec en modo transport cifra el payload GRE.

---

## 2. Topología

> <img width="940" height="589" alt="image" src="https://github.com/user-attachments/assets/33e4a6d6-8c70-4070-903e-f996efdcc2ee" />

---

## 3. Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Rol |
|---|---|---|---|
| R1 | Fa0/0 | 10.7.80.1/30 | WAN → ISP |
| R1 | Fa1/0 | 192.168.7.1/24 | LAN |
| R1 | Tunnel0 (GRE) | 172.16.78.1/30 | GRE Tunnel |
| ISP | Fa0/1 | 10.7.80.2/30 | WAN → R1 |
| ISP | Fa0/0 | 10.7.81.1/30 | WAN → R2 |
| R2 | Fa0/0 | 10.7.81.2/30 | WAN → ISP |
| R2 | Fa1/0 | 192.168.80.1/24 | LAN |
| R2 | Tunnel0 (GRE) | 172.16.78.2/30 | GRE Tunnel |

---

## 4. Parámetros VPN

| Parámetro | Valor |
|---|---|
| Tipo de VPN | GRE over IPSec IKEv2 |
| Protocolo Túnel | GRE |
| IKEv2 — Cifrado | AES-CBC-128 |
| IKEv2 — Integridad | SHA-1 |
| Fase 2 — Modo | Transport |
| Tunnel Mode | tunnel mode gre ip |
| Pre-Shared Key | Yeury0780 |

---

## 5. Configuración

### 5.1 Configuración R1


```
crypto ipsec transform-set TS esp-aes esp-sha-hmac
 mode transport
crypto ipsec profile VPN-PROFILE
 set transform-set TS
 set ikev2-profile PROF-IKEv2
interface Tunnel0
 ip address 172.16.78.1 255.255.255.252
 tunnel source FastEthernet0/0
 tunnel destination 10.7.81.2
 tunnel mode gre ip
 tunnel protection ipsec profile VPN-PROFILE
```

## 6. Verificación y Funcionamiento

### 6.1 Estado IKEv2 SA

Ejecutar en R1:
```
show crypto ikev2 sa
```
> <img width="1050" height="210" alt="image" src="https://github.com/user-attachments/assets/30aa0acb-e21c-4107-a9bb-9de306816c18" />


### 6.2 Estado Tunnel0 GRE con IKEv2

Ejecutar en R1:
```
show interface tunnel0
```
> <img width="1123" height="308" alt="image" src="https://github.com/user-attachments/assets/320ba4de-0770-4d2d-bd3f-193fc535a641" />

> <img width="817" height="370" alt="image" src="https://github.com/user-attachments/assets/0e0e5d7d-6375-4f7e-af50-9528fff48cc1" />
