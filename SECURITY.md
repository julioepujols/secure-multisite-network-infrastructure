# Security Notes

Este repositorio contiene configuraciones de laboratorio para VPN, RADIUS, AAA y seguridad de red.

No publicar:

- PSK IKEv1/IKEv2.
- Shared secret NPS/RADIUS.
- Contraseñas de usuarios AD.
- `enable secret` o secretos locales Cisco.
- Claves RSA privadas.
- Exportaciones NPS con secretos.
- Running-config o startup-config sin sanitizar.

Los algoritmos SHA-1, `ssh-rsa`, AES-CBC y HMAC-SHA1 se usan únicamente para interoperar con IOS 15.4 en un laboratorio aislado.
