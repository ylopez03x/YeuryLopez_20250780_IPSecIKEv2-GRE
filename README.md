# VPN Site-to-Site IPSec IKEv2 — GRE Tunnel
**Autor:** Yeury Lopez | **Matrícula:** 20250780 | **Repositorio:** YeuryLopez_20250780_IPSecIKEv2-GRE

---

## 1. Objetivo
Configurar una VPN Site-to-Site con túnel GRE cifrado por IPSec IKEv2. GRE encapsula el tráfico y soporta multicast y protocolos de enrutamiento dinámico. IKEv2 reemplaza a IKEv1 como mecanismo de negociación, siendo más seguro y eficiente. IPSec en modo transport cifra el payload GRE.

---

## 2. Topología

```
[Linux1] --- [SW1] --- [R1] --- [ISP] --- [R2] --- [SW2] --- [Linux2]
```

> 📸 **SCREENSHOT:** Insertar captura de la topología completa en EVE-NG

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

> 📸 **SCREENSHOT:** Insertar captura del `show running-config` de R1 mostrando ikev2, transform-set mode transport y Tunnel0 con `tunnel mode gre ip`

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

### 5.2 Configuración R2

> 📸 **SCREENSHOT:** Insertar captura del `show running-config` de R2

---

## 6. Verificación y Funcionamiento

### 6.1 Estado IKEv2 SA

Ejecutar en R1:
```
show crypto ikev2 sa
```
> 📸 **SCREENSHOT:** Insertar captura mostrando estado **READY**

### 6.2 Estado Tunnel0 GRE con IKEv2

Ejecutar en R1:
```
show interface tunnel0
```
> 📸 **SCREENSHOT:** Insertar captura mostrando `Tunnel protocol/transport GRE/IP` y `Tunnel protection via IPSec` — confirma GRE over IPSec IKEv2

### 6.3 Demostración de conectividad

Ejecutar en Linux1:
```
ping -c 4 192.168.80.2
```
> 📸 **SCREENSHOT:** Insertar captura del ping exitoso

---

## 7. Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `YeuryLopez_20250780_Script_P6.txt` | Script de configuración |
| `YeuryLopez_20250780_Informe_P6.pdf` | Documentación técnica en PDF |
| `YeuryLopez_20250780_Links_P6.txt` | Enlace al video |
| `README.md` | Este archivo |
