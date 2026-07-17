# Secure Multi-Site Network Infrastructure

Laboratorio de infraestructura empresarial segura con tres LAN, direccionamiento público de documentación, DHCP, NAT/PAT, ACL, VPN Site-to-Site IKEv1/IKEv2, seguridad Layer 2 y autenticación AAA mediante Windows Server NPS/RADIUS.

> **Autor:** Julio Eliecer Pujols Rivas  
> **Matrícula:** 2025-0692  
> **Video:** https://youtu.be/IkwI6mwnJCA  
> **Repositorio:** https://github.com/julioepujols/secure-multisite-network-infrastructure

## Objetivo

Diseñar y validar una red multisede donde la comunicación entre las LAN se proteja mediante IPsec, el servidor solo reciba HTTP e ICMP desde los clientes, y la administración de los routers se autentique en Active Directory con privilegios 15, 10 y 1.

## Topología

![Topología lógica](topology/logical-topology.png)

Los switches de acceso se incorporaron para implementar y demostrar controles Layer 2. La topología física de acceso es:

```text
CLIENT01 - SW1 - R1 - ISP
SERVER   - SW2 - R2 - ISP
CLIENTE2 - SW3 - R3 - ISP

R1 <-> R2 : VPN Site-to-Site IKEv1
R2 <-> R3 : VPN Site-to-Site IKEv2
```

## Direccionamiento

### LAN

| Sitio | Red | Gateway | Endpoint |
|---|---|---:|---|
| Cliente 1 | `10.25.69.32/27` | `10.25.69.33` | CLIENT01 por DHCP `.40-.62` |
| Servidor | `10.25.69.0/27` | `10.25.69.1` | JULIO-SERVER `10.25.69.10` |
| Cliente 2 | `10.25.69.64/27` | `10.25.69.65` | Host Windows por DHCP `.70-.94` |

### WAN pública de laboratorio

| Enlace | ISP | Router |
|---|---:|---:|
| ISP-R1 `203.0.113.0/30` | `203.0.113.1` | `203.0.113.2` |
| ISP-R2 `203.0.113.4/30` | `203.0.113.5` | `203.0.113.6` |
| ISP-R3 `203.0.113.8/30` | `203.0.113.9` | `203.0.113.10` |

[FLAG LAB] `203.0.113.0/24` y `198.51.100.0/24` son rangos reservados para documentación; no representan Internet real.

## Controles implementados

- DHCP en R1 y R3.
- Rutas por defecto hacia ISP.
- Rutas estáticas entre redes protegidas.
- NAT/PAT con exención para tráfico VPN.
- VPN IKEv1 entre R1 y R2.
- VPN IKEv2 entre R2 y R3.
- ACL `PROTEGER-SERVER` para HTTP, ICMP y excepciones RADIUS.
- Port-Security, DHCP Snooping, DAI, BPDU Guard/Root Guard, VTP transparent y DTP deshabilitado.
- AD DS, DNS, IIS y NPS en Windows Server.
- AAA/RADIUS en R1, R2 y R3.
- Usuarios AD con privilegios 15, 10 y 1.

## Políticas NPS

| Política | Grupo AD | Service-Type | Cisco-AV-Pair |
|---|---|---|---|
| `NP_RADIUS_NIVEL15` | `GG_RADIUS_NIVEL15` | `NAS Prompt User` | `shell:priv-lvl=15` |
| `NP_RADIUS_NIVEL10` | `GG_RADIUS_NIVEL10` | `NAS Prompt User` | `shell:priv-lvl=10` |
| `NP_RADIUS_NIVEL1` | `GG_RADIUS_NIVEL1` | `NAS Prompt User` | `shell:priv-lvl=1` |

## Pruebas de aceptación

Desde CLIENT01:

```powershell
ipconfig
tracert -d 10.25.69.10
ping 10.25.69.10
Test-NetConnection 10.25.69.10 -Port 80
Test-NetConnection 10.25.69.10 -Port 3389
```

Resultados observados durante la práctica:

```text
ICMP         -> permitido
HTTP/80      -> permitido
RDP/3389     -> bloqueado
IIS          -> accesible
IKEv1/IPsec  -> activo
IKEv2/IPsec  -> activo
RADIUS       -> privilegios 15, 10 y 1
```

Para VPN Site-to-Site, los clientes conservan sus IP LAN. La evidencia del cifrado se obtiene con las Security Associations y los contadores `encaps/decaps`, no con una IP de túnel asignada al cliente.

## Documentación

- [Guía completa de implementación](HOW_TO.md)
- [Informe técnico Word](documentation/secure-multisite-network-infrastructure-report.docx)
- [Informe técnico PDF](documentation/secure-multisite-network-infrastructure-report.pdf)
- [Configuraciones de referencia sanitizadas](configurations/)
- [Script para abrir nueve sesiones SSH](scripts/Open-Nine-RADIUS-SSH-Sessions.ps1)
- [Checklist de evidencia](evidence/README.md)

## Consideraciones técnicas

- Las Clouds de PNETLab sobre Hyper-V pueden presentar varias MAC. Port-Security con `maximum 1` y `violation shutdown` produjo `err-disabled`; se ajustó el control para el entorno virtual.
- `Service-Type = Administrative` elevaba los usuarios a privilegio 15. Se corrigió a `NAS Prompt User`.
- La ACL estricta bloquea DNS hacia el servidor; la demostración IIS se realizó por IP. Para resolución remota deben agregarse excepciones TCP/UDP 53.
- IOS 15.4 requiere algoritmos SSH heredados; la excepción debe limitarse a las IP del laboratorio.
- La conectividad funcional utiliza rutas estáticas y VPN policy-based. Un proceso OSPF pasivo, si permanece en la running-config por requisito académico, no debe anunciar rutas al ISP ni considerarse fuente funcional de routing.

## Estructura

```text
secure-multisite-network-infrastructure/
├── README.md
├── HOW_TO.md
├── CHECKLIST.md
├── SECURITY.md
├── documentation/
├── topology/
├── configurations/
├── scripts/
└── evidence/
```

## Seguridad de publicación

No publique PSK, shared secrets, contraseñas, hashes, claves privadas ni `startup-config` sin sanitizar. Este laboratorio es individual y la evidencia debe corresponder al entorno realmente implementado.
