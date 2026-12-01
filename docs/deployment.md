# Guía de despliegue

Esta guía levanta toda la infraestructura **desde un servidor vacío**. Siguiéndola en orden,
cualquier persona (un nuevo miembro del equipo, el cliente o la profesora) debe obtener el mismo resultado.

**Tiempo estimado:** 30-45 minutos, más la propagación del DNS.

## 0. Requisitos previos

| Requisito | Detalle |
|---|---|
| Servidor | VPS con Debian 13 (trixie), IP pública, 2 GB de RAM mínimo |
| Acceso | SSH con un usuario con `sudo` |
| Dominio | Un dominio propio con acceso a su zona DNS (aquí `prueba4asir.es`) |
| Puertos | 80 y 443 libres en el servidor y abiertos en el cortafuegos del proveedor |
| Cuenta | Docker Hub, solo si vas a reconstruir y publicar las imágenes propias |

Comprueba que los puertos 80 y 443 no los usa nadie (por ejemplo, un Apache o nginx del sistema):

```bash
# ss -tulpn | grep -E ':80 |:443 '
```

Si aparece algo, detenlo y desactívalo. En este proyecto había servicios on-premise anteriores:

```bash
# systemctl stop nginx apache2
# systemctl disable nginx apache2
```

## 1. DNS

En el panel del proveedor del dominio crea los registros que apuntan a la IP del VPS.

**Opción A: un registro por servicio**

| Nombre | Tipo | Valor |
|---|---|---|
| `npm` | A | `IP_VPS` |
| `ukuma` | A | `IP_VPS` |
| `osticket` | A | `IP_VPS` |
| `lamp` | A | `IP_VPS` |
| `php` | A | `IP_VPS` |

**Opción B (recomendada): registro comodín**

| Nombre | Tipo | Valor |
|---|---|---|
| `*` | A | `IP_VPS` |

Con el comodín, cualquier subdominio nuevo ya resuelve al servidor sin tocar el DNS.

Comprueba la resolución:

```bash
$ dig +short ukuma.prueba4asir.es
$ dig +short cualquiercosa.prueba4asir.es   # con comodín también devuelve la IP
```

## 2. Instalar Docker

Repositorio oficial de Docker para Debian:

```bash
# apt update && apt install -y ca-certificates curl git
# install -m 0755 -d /etc/apt/keyrings
# curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
# chmod a+r /etc/apt/keyrings/docker.asc
# echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  > /etc/apt/sources.list.d/docker.list
# apt update
# apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
# systemctl enable --now docker
# usermod -aG docker frodo        # tu usuario; cierra sesión y vuelve a entrar
```

Verificación:

```bash
$ docker --version
$ docker compose version
$ docker run --rm hello-world
```

## 3. Clonar el repositorio y crear la red compartida

```bash
$ git clone https://github.com/TU_USUARIO/sauron-infra.git ~/stacks
$ cd ~/stacks
$ docker network create proxy
$ docker network ls | grep proxy
```

La red `proxy` se crea **una sola vez**. Todos los stacks la usan como red externa.

## 4. Nginx Proxy Manager

```bash
$ cd ~/stacks/stacks/npm
$ docker compose up -d
$ docker compose logs -f npm      # Ctrl+C cuando termine de arrancar
```

El panel (puerto 81) solo escucha en `127.0.0.1:8181`. Para entrar desde tu equipo, abre un túnel SSH:

```bash
ssh -L 8181:127.0.0.1:8181 frodo@IP_VPS
```

y navega a `http://localhost:8181`. En el primer acceso crea el usuario administrador
(en versiones anteriores de NPM el acceso inicial era `admin@example.com` / `changeme`, que hay que cambiar de inmediato).

## 5. Servicios

Cada servicio es un stack independiente. Los que llevan contraseñas tienen un `.env.example`:
cópialo a `.env` y cambia los valores **antes** del primer arranque.

### 5.1 Uptime Kuma

```bash
$ cd ~/stacks/stacks/uptime-kuma
$ docker compose up -d
```

### 5.2 osTicket + MariaDB

```bash
$ cd ~/stacks/stacks/osticket
$ cp .env.example .env
$ nano .env                       # contraseñas y secreto de instalación
$ docker compose up -d
$ docker compose ps               # osticket-db debe aparecer como (healthy)
```

> `osticket` espera a que la base de datos esté *healthy* gracias al `healthcheck` de MariaDB.
> La primera vez tarda uno o dos minutos en instalarse.

### 5.3 Imágenes propias: LAMP y PHP simple

Usando las imágenes ya publicadas en Docker Hub:

```bash
$ cd ~/stacks/stacks/lamp && docker compose up -d
$ cd ~/stacks/stacks/php-simple && docker compose up -d
```

Para reconstruirlas desde el `Dockerfile` y publicarlas:

```bash
$ cd ~/stacks/stacks/lamp
$ docker compose up -d --build
$ docker login
$ docker push druemol2312/lamp:1.0
```

### 5.4 Comprobación

```bash
$ docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
$ docker network inspect proxy -f '{{range .Containers}}{{.Name}} {{end}}'
```

Deben aparecer `npm`, `uptime-kuma`, `osticket`, `lamp` y `php-simple` en la red `proxy`.
Comprueba que NPM llega a cada servicio por su nombre:

```bash
$ docker exec npm curl -sI http://uptime-kuma:3001 | head -1
$ docker exec npm curl -sI http://osticket:80      | head -1
$ docker exec npm curl -sI http://lamp:80          | head -1
$ docker exec npm curl -sI http://php-simple:8080  | head -1
```

## 6. Proxy hosts y certificados en NPM

En el panel: **Hosts → Proxy Hosts → Add Proxy Host**.

| Domain Names | Scheme | Forward Hostname | Forward Port | Websockets |
|---|---|---|---|---|
| `npm.prueba4asir.es` | http | `npm` | 81 | No |
| `ukuma.prueba4asir.es` | http | `uptime-kuma` | 3001 | **Sí** |
| `osticket.prueba4asir.es` | http | `osticket` | 80 | No |
| `lamp.prueba4asir.es` | http | `lamp` | 80 | No |
| `php.prueba4asir.es` | http | `php-simple` | 8080 | No |

En la pestaña **SSL** de cada uno: *Request a new Certificate*, activa **Force SSL** y **HTTP/2 Support**, y guarda.
NPM valida el dominio por el puerto 80 (reto HTTP-01) y deja el certificado instalado.

> Se indica el **nombre del contenedor** y su **puerto interno**, no el puerto publicado en el host.

### 6.1 Opcional: certificado comodín (DNS-01)

Para no pedir un certificado por servicio, se puede emitir uno solo para `*.prueba4asir.es`.
Requiere que el DNS lo gestione un proveedor compatible con NPM. Nominalia no lo es, así que se delega en Cloudflare:

1. En Nominalia, anota todos los registros DNS actuales y desactiva DNSSEC si estaba activo.
2. Crea una cuenta gratuita en Cloudflare, añade el dominio (plan Free) y revisa que importa todos los registros.
   Los registros que apuntan al VPS deben quedar como **DNS only** (nube gris), no *Proxied*.
3. En Nominalia, cambia los servidores de nombres por los dos que indica Cloudflare. Espera a que el dominio aparezca como **Active**.
4. En Cloudflare, crea un **API Token** con la plantilla *Edit zone DNS*, limitado a esa zona.
5. En NPM: **SSL Certificates → Add SSL Certificate → Let's Encrypt**, con los dominios
   `prueba4asir.es` y `*.prueba4asir.es`, activa **Use a DNS Challenge**, elige Cloudflare y pon:

   ```ini
   dns_cloudflare_api_token = TU_TOKEN
   ```

6. En cada proxy host, pestaña SSL, selecciona ese certificado en lugar de pedir uno nuevo.

## 7. Verificación final

```bash
$ curl -I http://ukuma.prueba4asir.es       # 301 → https://
$ curl -I https://ukuma.prueba4asir.es      # 200 o 302, Server: openresty
$ curl -I https://osticket.prueba4asir.es
$ curl -I https://lamp.prueba4asir.es
$ ss -tulpn | grep -E ':80 |:443 |:8181'     # solo docker-proxy
```

Desde el navegador, cada URL debe abrirse con el candado y sin indicar puerto.

## 8. Copias de seguridad

```bash
$ cd ~/stacks/stacks
# Configuración y certificados de NPM, datos de Uptime Kuma y base de datos de osTicket
$ tar czf ~/backup-sauron-$(date +%F).tar.gz npm/data npm/letsencrypt uptime-kuma/data
$ docker exec osticket-db sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" osticket' \
    > ~/osticket-$(date +%F).sql
# Base de datos de la imagen LAMP (volumen lamp_datos)
$ docker run --rm -v lamp_lamp_datos:/datos -v ~/:/backup debian:12-slim \
    tar czf /backup/lamp_datos-$(date +%F).tar.gz -C /datos .
```

## 9. Actualizar o retirar un servicio

```bash
$ cd ~/stacks/stacks/<servicio>
$ docker compose pull && docker compose up -d     # actualizar
$ docker compose down                             # parar y borrar contenedores (los datos se conservan)
```
