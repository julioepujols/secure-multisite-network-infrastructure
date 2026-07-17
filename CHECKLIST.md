# Checklist de entrega

## Validación técnica

- [ ] DHCP en CLIENT01 y CLIENTE2
- [ ] Ping CLIENT01 -> SERVER
- [ ] Ping CLIENTE2 -> SERVER
- [ ] `show crypto isakmp sa` con IKEv1 activo
- [ ] `show crypto ikev2 sa` con IKEv2 activo
- [ ] Contadores `encaps/decaps` mayores que cero
- [ ] NAT/PAT demostrado
- [ ] HTTP/80 permitido
- [ ] ICMP permitido
- [ ] RDP/3389 bloqueado
- [ ] IIS visible desde Cliente Windows
- [ ] Usuarios `radius15`, `radius10` y `radius1` con privilegios correctos
- [ ] Running-config guardada

## Video - máximo 5 minutos

- [ ] Running-config de ISP, R1, R2 y R3
- [ ] Tracert cliente-servidor
- [ ] Acceso IIS
- [ ] Direccionamiento de clientes
- [ ] Prueba ACL
- [ ] Autenticación en todos los routers con los tres usuarios AD
- [ ] No se muestran contraseñas ni secretos

## Repositorio

- [ ] README y HOW_TO actualizados
- [ ] Informe DOCX y PDF
- [ ] Topología
- [ ] Configuraciones sanitizadas
- [ ] Enlace del video correcto
- [ ] Nombre del repositorio: `secure-multisite-network-infrastructure`
