# HOW TO - Secure Multi-Site Network Infrastructure

> Guía reproducible para PNETLab + Hyper-V + Cisco IOL + Windows Server 2022.  
> Autor: Julio Eliecer Pujols Rivas - 2025-0692  
> Video: https://youtu.be/IkwI6mwnJCA  
> Repositorio: https://github.com/julioepujols/secure-multisite-network-infrastructure

> [FLAG LAB] Use esta guía únicamente en un laboratorio aislado. Los secretos aparecen como marcadores y deben reemplazarse localmente. No publique contraseñas, PSK ni shared secrets.

---

## 1. Objetivo y dependencias

Implementar tres LAN conectadas a un ISP de laboratorio, proteger la comunicación entre LAN mediante VPN Site-to-Site IKEv1 e IKEv2, publicar una página IIS, restringir el acceso al servidor y autenticar R1/R2/R3 mediante NPS/RADIUS con privilegios 15, 10 y 1.

### Plataformas utilizadas

- PNETLab con Cisco IOL L3 IOS 15.4(1)T.
- Cisco IOL L2 `i86bi_linux_l2-advipservicesk9...`.
- Hyper-V con switches internos para integrar Windows y PNETLab.
- Windows Server 2022 build 20348 con AD DS, DNS, IIS y NPS.
- Windows 10/11 como CLIENT01 y CLIENTE2.

[VERSIÓN-DEPENDIENTE: IOS 15.4(1)T y Windows Server 2022] Algunas rutas GUI y comandos crypto pueden variar en otras imágenes/builds.

---

## 2. Topología

```text
                     ISP
               /      |      \
             R1       R2       R3
              |        |        |
             SW1      SW2      SW3
              |        |        |
          CLIENT01   SERVER   CLIENTE2

R1-R2: VPN Site-to-Site IKEv1
R2-R3: VPN Site-to-Site IKEv2
```

Los switches no aparecen en el diagrama lógico simplificado del enunciado, pero son necesarios para demostrar Port-Security, DHCP Snooping, DAI, STP, VTP y DTP.

---

## 3. Direccionamiento

### 3.1 WAN pública de laboratorio

| Enlace | ISP | Router |
|---|---:|---:|
| ISP-R1 `203.0.113.0/30` | `203.0.113.1` | R1 `203.0.113.2` |
| ISP-R2 `203.0.113.4/30` | `203.0.113.5` | R2 `203.0.113.6` |
| ISP-R3 `203.0.113.8/30` | `203.0.113.9` | R3 `203.0.113.10` |

ISP Loopback para prueba de NAT: `198.51.100.100/32`.

### 3.2 LAN

| LAN | Red | Router | Switch SVI | Endpoint |
|---|---|---:|---:|---|
| CLIENT01 | `10.25.69.32/27` | R1 `.33` | SW1 `.34` | DHCP `.40-.62` |
| SERVER | `10.25.69.0/27` | R2 `.1` | SW2 `.2` | Server `.10` |
| CLIENTE2 | `10.25.69.64/27` | R3 `.65` | SW3 `.66` | DHCP `.70-.94` |

---

## 4. Integración Hyper-V y PNETLab

1. Mantener una NIC de PNETLab para administración.
2. Agregar tres NIC de datos conectadas a switches internos separados:
   - LAN CLIENT01.
   - LAN SERVER.
   - LAN CLIENTE2.
3. Habilitar MAC Address Spoofing en las NIC de datos de PNETLab.
4. Dentro de PNETLab confirmar el mapeo real con:

```bash
ip -br link | egrep 'eth|pnet'
brctl show
```

5. Asociar cada Cloud al `pnetX` verificado y conectarla al puerto de acceso del switch correspondiente.

[PREMISA NO VERIFICADA: el número exacto de `pnetX` depende del orden de las NIC en cada PNETLab]. No asumir Cloud1/Cloud2/Cloud3 sin comparar MAC y bridge.

---

## 5. ISP

```cisco
hostname ISP
!
interface Ethernet0/0
 description HACIA_R1
 ip address 203.0.113.1 255.255.255.252
 no shutdown
!
interface Ethernet0/1
 description HACIA_R2
 ip address 203.0.113.5 255.255.255.252
 no shutdown
!
interface Ethernet0/2
 description HACIA_R3
 ip address 203.0.113.9 255.255.255.252
 no shutdown
!
interface Loopback0
 description PRUEBA_NAT
 ip address 198.51.100.100 255.255.255.255
!
no cdp run
banner motd ^CACCESO EXCLUSIVO AL LABORATORIO^C
```

No configurar OSPF, EIGRP, RIP ni BGP en ISP.

Verificación:

```cisco
show ip interface brief
show running-config | section router
```

---

## 6. Configuración base de R1, R2 y R3

En cada router adaptar hostname e IP:

```cisco
hostname R1
no ip domain-lookup
ip domain-name julio.local
banner motd ^CACCESO SOLO PARA PERSONAL AUTORIZADO^C
service timestamps log datetime msec
service timestamps debug datetime msec
no cdp run
```

### R1

```cisco
interface Ethernet0/0
 description LAN_CLIENTE1
 ip address 10.25.69.33 255.255.255.224
 ip nat inside
 no shutdown
!
interface Ethernet0/1
 description WAN_ISP
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 10.25.69.0 255.255.255.224 203.0.113.6
```

### R2

```cisco
interface Ethernet0/0
 description LAN_SERVER
 ip address 10.25.69.1 255.255.255.224
 ip nat inside
 no shutdown
!
interface Ethernet0/1
 description WAN_ISP
 ip address 203.0.113.6 255.255.255.252
 ip nat outside
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.5
ip route 10.25.69.32 255.255.255.224 203.0.113.2
ip route 10.25.69.64 255.255.255.224 203.0.113.10
```

### R3

```cisco
interface Ethernet0/0
 description LAN_CLIENTE2
 ip address 10.25.69.65 255.255.255.224
 ip nat inside
 no shutdown
!
interface Ethernet0/1
 description WAN_ISP
 ip address 203.0.113.10 255.255.255.252
 ip nat outside
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 203.0.113.9
ip route 10.25.69.0 255.255.255.224 203.0.113.6
```

---

## 7. DHCP

### R1 — CLIENT01

```cisco
ip dhcp excluded-address 10.25.69.33 10.25.69.39
ip dhcp pool LAN_R1
 network 10.25.69.32 255.255.255.224
 default-router 10.25.69.33
 dns-server 10.25.69.10
 domain-name julio.local
```

### R3 — CLIENTE2

```cisco
ip dhcp excluded-address 10.25.69.65 10.25.69.69
ip dhcp pool LAN_R3
 network 10.25.69.64 255.255.255.224
 default-router 10.25.69.65
 dns-server 10.25.69.10
 domain-name julio.local
```

Verificación:

```cisco
show ip dhcp pool
show ip dhcp binding
show ip dhcp conflict
```

En Windows:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

---

## 8. NAT/PAT con exención de VPN

### R1

```cisco
ip access-list extended NAT-R1
 deny ip 10.25.69.32 0.0.0.31 10.25.69.0 0.0.0.31
 permit ip 10.25.69.32 0.0.0.31 any
!
ip nat inside source list NAT-R1 interface Ethernet0/1 overload
```

### R2

```cisco
ip access-list extended NAT-R2
 deny ip 10.25.69.0 0.0.0.31 10.25.69.32 0.0.0.31
 deny ip 10.25.69.0 0.0.0.31 10.25.69.64 0.0.0.31
 permit ip 10.25.69.0 0.0.0.31 any
!
ip nat inside source list NAT-R2 interface Ethernet0/1 overload
```

### R3

```cisco
ip access-list extended NAT-R3
 deny ip 10.25.69.64 0.0.0.31 10.25.69.0 0.0.0.31
 permit ip 10.25.69.64 0.0.0.31 any
!
ip nat inside source list NAT-R3 interface Ethernet0/1 overload
```

Prueba desde un cliente:

```powershell
ping 198.51.100.100
```

Y en el router:

```cisco
show ip nat translations
show ip nat statistics
```

---

## 9. VPN IKEv1 entre R1 y R2

Reemplace `<PSK_MATRICULA>` localmente. No lo suba a GitHub.

### R1

```cisco
ip access-list extended VPN12
 permit ip 10.25.69.32 0.0.0.31 10.25.69.0 0.0.0.31
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
!
crypto isakmp key <PSK_MATRICULA> address 203.0.113.6
crypto ipsec transform-set TS-IKEV1 esp-aes 256 esp-sha-hmac
 mode tunnel
!
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 203.0.113.6
 set transform-set TS-IKEV1
 match address VPN12
!
interface Ethernet0/1
 crypto map VPN-MAP
```

### R2

```cisco
ip access-list extended VPN12
 permit ip 10.25.69.0 0.0.0.31 10.25.69.32 0.0.0.31
!
crypto isakmp policy 10
 encryption aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
!
crypto isakmp key <PSK_MATRICULA> address 203.0.113.2
crypto ipsec transform-set TS-IKEV1 esp-aes 256 esp-sha-hmac
 mode tunnel
!
crypto map VPN-MAP 10 ipsec-isakmp
 set peer 203.0.113.2
 set transform-set TS-IKEV1
 match address VPN12
!
interface Ethernet0/1
 crypto map VPN-MAP
```

Verificación:

```cisco
show crypto isakmp sa
show crypto ipsec sa
```

Estado esperado: `QM_IDLE` y contadores `encaps/decaps` mayores que cero después de generar tráfico.

---

## 10. VPN IKEv2 entre R2 y R3

[VERSIÓN-DEPENDIENTE: IOS 15.4(1)T] Compruebe primero `crypto ikev2 ?`.

### R2

```cisco
ip access-list extended VPN23
 permit ip 10.25.69.0 0.0.0.31 10.25.69.64 0.0.0.31
!
crypto ikev2 proposal IKEV2-PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy IKEV2-POL
 proposal IKEV2-PROP
!
crypto ikev2 keyring IKEV2-KR
 peer R3
  address 203.0.113.10
  pre-shared-key local <PSK_MATRICULA>
  pre-shared-key remote <PSK_MATRICULA>
!
crypto ikev2 profile IKEV2-PROFILE
 match identity remote address 203.0.113.10 255.255.255.255
 identity local address 203.0.113.6
 authentication remote pre-share
 authentication local pre-share
 keyring local IKEV2-KR
!
crypto ipsec transform-set TS-IKEV2 esp-aes 256 esp-sha256-hmac
 mode tunnel
!
crypto map VPN-MAP 20 ipsec-isakmp
 set peer 203.0.113.10
 set transform-set TS-IKEV2
 set ikev2-profile IKEV2-PROFILE
 match address VPN23
```

### R3

```cisco
ip access-list extended VPN23
 permit ip 10.25.69.64 0.0.0.31 10.25.69.0 0.0.0.31
!
crypto ikev2 proposal IKEV2-PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy IKEV2-POL
 proposal IKEV2-PROP
!
crypto ikev2 keyring IKEV2-KR
 peer R2
  address 203.0.113.6
  pre-shared-key local <PSK_MATRICULA>
  pre-shared-key remote <PSK_MATRICULA>
!
crypto ikev2 profile IKEV2-PROFILE
 match identity remote address 203.0.113.6 255.255.255.255
 identity local address 203.0.113.10
 authentication remote pre-share
 authentication local pre-share
 keyring local IKEV2-KR
!
crypto ipsec transform-set TS-IKEV2 esp-aes 256 esp-sha256-hmac
 mode tunnel
!
crypto map VPN-MAP 20 ipsec-isakmp
 set peer 203.0.113.6
 set transform-set TS-IKEV2
 set ikev2-profile IKEV2-PROFILE
 match address VPN23
!
interface Ethernet0/1
 crypto map VPN-MAP
```

Verificación:

```cisco
show crypto ikev2 sa
show crypto ipsec sa
```

Los clientes no reciben una IP de túnel; se muestra su IP LAN y las redes protegidas en las SAs.

---

## 11. Seguridad de switches

### Base por switch

```cisco
vtp mode transparent
no cdp run
spanning-tree portfast default
!
vlan 999
 name PARKING_LOT
```

### Puerto hacia router

```cisco
interface Ethernet0/0
 description UPLINK_ROUTER
 switchport mode access
 switchport access vlan <VLAN_LAN>
 switchport nonegotiate
 ip dhcp snooping trust
 ip arp inspection trust
```

### Puerto hacia Cloud/endpoint

```cisco
interface Ethernet0/1
 description CLOUD_ENDPOINT
 switchport mode access
 switchport access vlan <VLAN_LAN>
 switchport nonegotiate
 spanning-tree portfast
 switchport port-security
 switchport port-security maximum 8
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 ip dhcp snooping limit rate 15
```

> En PNETLab/Hyper-V la Cloud puede presentar varias MAC. No usar `maximum 1` + `shutdown` sin observar primero `show mac address-table`; produjo `err-disabled` durante el laboratorio.

### DHCP Snooping y DAI

SW1:

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
no ip dhcp snooping information option
ip arp inspection vlan 10
```

SW3: sustituir VLAN 10 por VLAN 30. En el segmento del servidor estático, DAI/IP Source Guard requiere bindings estáticos o una ARP ACL; no habilitarlo a ciegas sobre el puerto del servidor.

### Puertos no utilizados

```cisco
interface range Ethernet0/2 - 3
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
 shutdown
```

Verificación:

```cisco
show interfaces status
show port-security interface Ethernet0/1
show ip dhcp snooping
show ip arp inspection
show spanning-tree summary
show vtp status
```

---

## 12. Interfaces pasivas

Para cumplir el control sin anunciar rutas por el ISP, se puede mantener un proceso OSPF sin vecinos y todas las interfaces en modo pasivo:

```cisco
router ospf 69
 passive-interface default
 network <RED_LAN> <WILDCARD> area 0
```

No configurar ningún routing protocol en ISP. Verificar:

```cisco
show ip protocols
```

[PREMISA NO VERIFICADA: confirmar en la `running-config` final si este proceso se conservó].

---

## 13. Windows Server: AD DS e IIS

Servidor:

```text
Hostname: julio-server
FQDN: julio-server.julio.local
IP: 10.25.69.10/27
Gateway: 10.25.69.1
DNS: 10.25.69.10
```

[VERSIÓN-DEPENDIENTE: Windows Server 2022]

Instalar roles desde Server Manager o PowerShell:

```powershell
Install-WindowsFeature AD-Domain-Services,DNS,Web-Server,NPAS -IncludeManagementTools
```

Validar:

```powershell
Get-Service NTDS,DNS,W3SVC,IAS
Get-Website
Invoke-WebRequest http://localhost -UseBasicParsing
```

La página IIS puede alojarse en `C:\inetpub\wwwroot\index.html`.

---

## 14. Active Directory para RADIUS

```powershell
Import-Module ActiveDirectory

New-ADOrganizationalUnit -Name 'LAB-RADIUS' -Path 'DC=julio,DC=local'

'15','10','1' | ForEach-Object {
    New-ADGroup -Name "GG_RADIUS_NIVEL$_" -GroupScope Global -GroupCategory Security `
        -Path 'OU=LAB-RADIUS,DC=julio,DC=local'
}
```

Crear los usuarios `radius15`, `radius10` y `radius1`, habilitarlos y agregarlos únicamente al grupo correspondiente. No documentar la contraseña.

Verificación:

```powershell
'radius15','radius10','radius1' | ForEach-Object {
    Write-Host "Usuario: $_"
    Get-ADAccountAuthorizationGroup $_ |
        Where-Object Name -Like 'GG_RADIUS_NIVEL*' |
        Select-Object Name
}
```

Cada usuario debe aparecer en un solo grupo de privilegio.

---

## 15. NPS/RADIUS

Abrir `nps.msc`.

### RADIUS Clients

| Friendly Name | Dirección |
|---|---:|
| R1 | `10.25.69.33` |
| R2 | `10.25.69.1` |
| R3 | `10.25.69.65` |

Vendor: `RADIUS Standard`. Shared secret: `<SHARED_SECRET_NPS>`.

### Network Policies

Orden recomendado:

1. `NP_RADIUS_NIVEL15`
2. `NP_RADIUS_NIVEL10`
3. `NP_RADIUS_NIVEL1`

En cada política:

- `Policy enabled`.
- `Grant access`.
- `Ignore user account dial-in properties` o Dial-in controlado por NPS.
- Condición única: Windows Group correspondiente.
- Método: PAP/SPAP.
- Standard RADIUS Attribute: `Service-Type = NAS Prompt User`.
- Vendor Specific: `Cisco-AV-Pair = shell:priv-lvl=X`.

No usar `Service-Type = Administrative` para niveles 10 y 1: Cisco puede elevarlos a 15.

Reiniciar:

```powershell
Restart-Service IAS
```

Eventos:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=6272,6273; StartTime=(Get-Date).AddMinutes(-10)} |
    Select-Object TimeCreated,Id,Message
```

---

## 16. AAA, RADIUS y SSH en R1/R2/R3

En cada router, adaptar únicamente hostname e IP de origen RADIUS:

```cisco
enable secret <REDACTED>
username adminlocal privilege 15 secret <REDACTED>
ip domain-name julio.local
crypto key generate rsa modulus 2048
ip ssh version 2
!
radius server NPS
 address ipv4 10.25.69.10 auth-port 1812 acct-port 1813
 key <SHARED_SECRET_NPS>
!
ip radius source-interface Ethernet0/0
!
aaa new-model
aaa group server radius NPS-GROUP
 server name NPS
!
aaa authentication login VTY_AUTH group NPS-GROUP local
aaa authorization exec VTY_AUTHZ group NPS-GROUP local if-authenticated
aaa accounting exec VTY_ACCT start-stop group NPS-GROUP
aaa accounting commands 1 VTY_CMD1 start-stop group NPS-GROUP
aaa accounting commands 10 VTY_CMD10 start-stop group NPS-GROUP
aaa accounting commands 15 VTY_CMD15 start-stop group NPS-GROUP
!
line vty 0 4
 login authentication VTY_AUTH
 authorization exec VTY_AUTHZ
 accounting exec VTY_ACCT
 accounting commands 1 VTY_CMD1
 accounting commands 10 VTY_CMD10
 accounting commands 15 VTY_CMD15
 transport input ssh
```

Prueba local del servidor RADIUS:

```cisco
test aaa group NPS-GROUP radius15 <PASSWORD_LAB> legacy
test aaa group NPS-GROUP radius10 <PASSWORD_LAB> legacy
test aaa group NPS-GROUP radius1 <PASSWORD_LAB> legacy
```

Verificación:

```cisco
show aaa servers
show aaa sessions
show ip ssh
```

---

## 17. ACL del servidor

En R2:

```cisco
ip access-list extended PROTEGER-SERVER
 5 permit tcp any host 10.25.69.10 established
 10 permit tcp any host 10.25.69.10 eq 80
 20 permit icmp any host 10.25.69.10
 30 permit udp host 10.25.69.33 host 10.25.69.10 eq 1812
 40 permit udp host 10.25.69.33 host 10.25.69.10 eq 1813
 50 permit udp host 10.25.69.65 host 10.25.69.10 eq 1812
 60 permit udp host 10.25.69.65 host 10.25.69.10 eq 1813
 70 permit udp host 10.25.69.1 host 10.25.69.10 eq 1812
 80 permit udp host 10.25.69.1 host 10.25.69.10 eq 1813
 90 deny ip any host 10.25.69.10 log
 100 permit ip any any
!
interface Ethernet0/0
 ip access-group PROTEGER-SERVER out
```

La secuencia 5 permite respuestas TCP de conexiones iniciadas por el propio servidor, pero no nuevas conexiones hacia él.

Prueba desde CLIENT01:

```powershell
ping 10.25.69.10
Test-NetConnection 10.25.69.10 -Port 80
Test-NetConnection 10.25.69.10 -Port 3389
Start-Process 'http://10.25.69.10'
```

Resultado esperado: ICMP exitoso, TCP/80 `True`, TCP/3389 `False`.

---

## 18. Compatibilidad SSH desde Windows

IOS 15.4 ofrece algoritmos heredados. Crear `%USERPROFILE%\.ssh\config`:

```text
Host 10.25.69.33 10.25.69.1 10.25.69.65
    KexAlgorithms +diffie-hellman-group14-sha1
    HostKeyAlgorithms +ssh-rsa
    PubkeyAcceptedAlgorithms +ssh-rsa
    Ciphers +aes128-cbc
    MACs +hmac-sha1
    PreferredAuthentications password
    PubkeyAuthentication no
```

[FLAG LAB] Esta excepción no es apta para producción.

Prueba:

```powershell
ssh radius10@10.25.69.65
```

Dentro del router:

```cisco
show users
show privilege
```

Resultados: `radius15=15`, `radius10=10`, `radius1=1`.

---

## 19. Troubleshooting reproducible

### 19.1 DHCP no entrega IP y el switch muestra `err-disabled`

```cisco
show interfaces status err-disabled
show logging | include ERR_DISABLE|PSECURE|BPDU
show port-security interface Ethernet0/1
```

Causa observada: Port-Security detectó MAC adicionales del bridge Hyper-V/PNETLab. Ajustar máximo/modo y recuperar:

```cisco
interface Ethernet0/1
 shutdown
 no shutdown
```

### 19.2 RADIUS Reason Code 65

Significa que Dial-in estaba en `Deny access`. Marcar `Ignore user account dial-in properties` en la Network Policy o controlar Dial-in mediante NPS.

### 19.3 RADIUS Reason Code 48

La solicitud no coincidió con ninguna Network Policy. Revisar:

- Orden de políticas.
- Windows Group correcto.
- Grupo tipo Security/Global.
- Usuario en un solo grupo.
- PAP habilitado.

### 19.4 Los tres usuarios obtienen privilegio 15

Cambiar `Service-Type = Administrative` por `NAS Prompt User`. Cerrar la sesión SSH y abrir una nueva.

### 19.5 `no matching key exchange method`

Aplicar la configuración SSH por host del apartado 18.

### 19.6 Ping al servidor funciona pero SSH iniciado desde el servidor no

La ACL puede bloquear el SYN-ACK de retorno. Agregar antes del deny:

```cisco
permit tcp any host 10.25.69.10 established
```

---

## 20. Validación final

### Cisco

```cisco
show running-config
show ip interface brief
show ip route
show ip dhcp binding
show ip nat translations
show crypto isakmp sa
show crypto ikev2 sa
show crypto ipsec sa
show access-lists PROTEGER-SERVER
show aaa servers
show aaa sessions
show privilege
```

### Windows

```powershell
ipconfig
tracert -d 10.25.69.10
ping 10.25.69.10
Test-NetConnection 10.25.69.10 -Port 80
Test-NetConnection 10.25.69.10 -Port 3389
```

### Checklist

- [ ] ISP sin routing protocol.
- [ ] DHCP operativo en CLIENT01 y CLIENTE2.
- [ ] NAT hacia `198.51.100.100`.
- [ ] IKEv1 R1-R2 activa.
- [ ] IKEv2 R2-R3 activa.
- [ ] IPsec encaps/decaps incrementan.
- [ ] HTTP e ICMP permitidos al servidor.
- [ ] RDP bloqueado.
- [ ] IIS visible.
- [ ] `radius15`, `radius10` y `radius1` obtienen 15/10/1 en R1, R2 y R3.
- [ ] `undebug all` ejecutado.
- [ ] `copy running-config startup-config` en todos los equipos.
- [ ] Repositorio sanitizado.

---

## 21. Evidencias sugeridas

| ID | Evidencia |
|---|---|
| EVID-01 | Topología completa con nombre y matrícula |
| EVID-02 | `show running-config` de ISP/R1/R2/R3 |
| EVID-03 | `show crypto isakmp sa` con IKEv1 |
| EVID-04 | `show crypto ikev2 sa` con IKEv2 |
| EVID-05 | `show crypto ipsec sa` con contadores |
| EVID-06 | `ipconfig` de los dos clientes |
| EVID-07 | `tracert` y ping al servidor |
| EVID-08 | IIS visible desde CLIENT01 |
| EVID-09 | HTTP permitido y RDP bloqueado |
| EVID-10 | ACL `PROTEGER-SERVER` con contadores |
| EVID-11 | SSH RADIUS niveles 15, 10 y 1 |
