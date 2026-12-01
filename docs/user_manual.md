# Manual de usuario y resolución de problemas

## 1. Nginx Proxy Manager

**Acceso:** `https://npm.prueba4asir.es` o, por túnel SSH, `http://localhost:8181`
(ver [deployment.md](deployment.md#4-nginx-proxy-manager)).

### Publicar un servicio nuevo

1. Levanta el contenedor conectado a la red `proxy`:

   ```yaml
   services:
     mi-servicio:
       image: ...
       container_name: mi-servicio
       networks: [proxy]
   networks:
     proxy:
       external: true
   ```

2. Si no usas registro DNS comodín, crea el registro A del subdominio.
3. En NPM: **Hosts → Proxy Hosts → Add Proxy Host**.
   - *Domain Names*: `mi-servicio.prueba4asir.es`
   - *Forward Hostname / IP*: `mi-servicio` (nombre del contenedor)
   - *Forward Port*: el puerto **interno** del contenedor
4. Pestaña **SSL**: pide un certificado nuevo (o elige el comodín), activa *Force SSL* y *HTTP/2*. Guarda.

### Otras secciones del panel

| Sección | Para qué sirve |
|---|---|
| Proxy Hosts | Reglas dominio → contenedor |
| Redirection Hosts | Redirigir un dominio a otra URL |
| SSL Certificates | Ver, renovar o crear certificados (incluido el comodín) |
| Access Lists | Proteger un host con usuario/contraseña o por IP |
| Users | Usuarios del panel y sus permisos |
| Audit Log | Quién cambió qué y cuándo |

## 2. Uptime Kuma

**Acceso:** `https://ukuma.prueba4asir.es`. La primera vez pide crear el usuario administrador.

Para vigilar un servicio: **Add New Monitor** → tipo **HTTP(s)** → URL (por ejemplo `https://osticket.prueba4asir.es`)
→ intervalo de comprobación → **Save**. El panel muestra el estado, la latencia y el historial de caídas.
En **Settings → Notifications** se configuran avisos (correo, Telegram, Discord…).

## 3. osTicket

| Parte | URL | Quién la usa |
|---|---|---|
| Portal de clientes | `https://osticket.prueba4asir.es` | Usuarios que abren tickets |
| Panel de agentes | `https://osticket.prueba4asir.es/scp` | Personal de soporte y administrador |

**Abrir un ticket (cliente):** *Open a New Ticket* → correo, nombre, tema de ayuda y descripción → *Create Ticket*.
Recibe un número de ticket para consultar su estado en *Check Ticket Status*.

**Atender un ticket (agente):** entra en `/scp` → pestaña **Tickets** → abre el ticket → responde en
*Post Reply*, cambia el estado (*Open*, *Resolved*, *Closed*) o asígnalo a otro agente o departamento.

**Administración:** en `/scp`, **Admin Panel** → *Agents* (dar de alta personal), *Departments*, *Help Topics*
y *Emails* (correo de entrada/salida).

## 4. LAMP y PHP simple

- `https://lamp.prueba4asir.es` muestra la tabla `productos` de la base de datos `tienda`.
  El enlace **Ver QR de Docker Hub** abre `qr.php`, con un QR hacia la cuenta del autor.
- `https://php.prueba4asir.es` muestra la versión de PHP y el sistema operativo del contenedor.

## 5. Resolución de problemas (troubleshooting)

### Diagnóstico general

```bash
$ docker ps -a                                    # ¿está el contenedor en marcha?
$ docker compose logs --tail=100 <servicio>       # ¿qué dice al arrancar?
$ docker exec npm curl -sI http://<servicio>:<puerto>   # ¿llega NPM al servicio?
$ ss -tulpn | grep -E ':80 |:443 '                # ¿quién ocupa los puertos?
$ dig +short <subdominio>                         # ¿resuelve a la IP del VPS?
```

### Problemas conocidos

| Síntoma | Causa | Solución |
|---|---|---|
| NPM devuelve **502 Bad Gateway** | El contenedor no está en la red `proxy`, está parado o el puerto del proxy host es incorrecto | `docker network connect proxy <contenedor>` y revisar que *Forward Port* sea el puerto **interno** |
| NPM no arranca: `address already in use` en 80/443 | Un nginx o Apache del sistema sigue activo | `systemctl stop nginx apache2 && systemctl disable nginx apache2` |
| Falla la emisión del certificado (HTTP-01) | El subdominio no resuelve aún a la IP del VPS, o el puerto 80 está cerrado en el cortafuegos del proveedor | Esperar a la propagación del DNS (`dig +short`) y abrir el puerto 80 |
| No se puede pedir el certificado comodín | El proveedor DNS (Nominalia) no está en la lista de NPM para DNS-01 | Delegar el DNS en Cloudflare (ver [deployment.md §6.1](deployment.md#61-opcional-certificado-comodín-dns-01)) |
| Con Cloudflare, el certificado que se ve no es el de NPM | Registros en modo *Proxied* (nube naranja) | Cambiarlos a **DNS only** (nube gris) |
| `osticket` se reinicia en bucle tras el primer arranque | La base de datos aún no estaba lista o las contraseñas del `.env` no coinciden con las del primer arranque | Esperar a `(healthy)`; si se cambiaron, `docker compose down` y borrar `db-data/` para reinstalar |
| Uptime Kuma se desconecta o no actualiza en tiempo real | Falta *Websockets Support* en su proxy host | Activarlo en NPM |
| La tabla de `lamp` muestra caracteres raros (`mecÃ¡nico`) | El `init.sql` se cargó sin indicar UTF-8 | Añadir `SET NAMES utf8mb4;` al inicio de `init.sql` y `$conn->set_charset('utf8mb4')` en PHP; recrear el volumen |
| Los datos de `lamp` desaparecen al recrearlo | Se borró el volumen (`docker compose down -v`) | No usar `-v` salvo para reiniciar la base de datos a propósito |

### Problemas de la fase on-premise (histórico)

| Síntoma | Causa | Solución |
|---|---|---|
| `certbot certonly --standalone` falla | nginx ocupaba el puerto 80 | `systemctl stop nginx`, emitir y `systemctl start nginx` |
| 502 al mover/copiar ficheros por WebDAV | El cliente envía `Destination: https://...` y Apache recibe HTTP | Reescribir la cabecera `Destination` a `http://` en nginx (ver `legacy/on-premise/nginx`) |
| Subidas WebDAV de más de 1 MB fallan | Límite por defecto de nginx | `client_max_body_size 0;` en el `location` |
| Apache no recarga: `AH00526 ... DocumentRoot takes one argument` | Error de sintaxis en `webdav-asir4dwin.conf` | `apache2ctl configtest` antes de cada `reload` |
