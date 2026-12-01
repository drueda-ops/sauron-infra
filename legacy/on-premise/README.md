# Fase on-premise (desactivada)

Configuración de la primera fase del proyecto, con los servicios instalados directamente en Debian:

- **Apache** en `127.0.0.1:8888` (sitio principal) y `127.0.0.1:8889` (WebDAV, usuario `frodo`).
- **nginx** como proxy inverso en 80/443, con certificado de Let's Encrypt obtenido con Certbot.

Se desactivó (`systemctl disable nginx apache2`) para liberar los puertos 80 y 443 a Nginx Proxy Manager.
Se conserva como referencia y para comparar ambas arquitecturas ([docs/architecture.md §7](../../docs/architecture.md#7-evolución-de-on-premise-a-docker)).

| Fichero | Destino en el servidor |
|---|---|
| `apache/ports.conf` | `/etc/apache2/ports.conf` |
| `apache/web8888.conf` | `/etc/apache2/sites-available/web8888.conf` |
| `apache/webdav-asir4dwin.conf` | `/etc/apache2/sites-available/webdav-asir4dwin.conf` |
| `nginx/asir4dwin` | `/etc/nginx/sites-available/asir4dwin` |
