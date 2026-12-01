# Arquitectura

## 1. Visión general

Todos los servicios corren como contenedores Docker en el VPS **sauron** (Debian 13).
Un único contenedor, **Nginx Proxy Manager (NPM)**, escucha en Internet (puertos 80 y 443),
termina el TLS y reparte el tráfico a cada contenedor **por su nombre**, a través de la red
Docker compartida `proxy`. Ningún otro servicio publica puertos al exterior.

```mermaid
flowchart TB
    U["Usuario<br/>navegador"]
    DNS["DNS del dominio<br/>prueba4asir.es<br/>*.prueba4asir.es → IP del VPS"]
    LE["Let's Encrypt<br/>emite y renueva certificados"]
    HUB["Docker Hub<br/>hub.docker.com/u/druemol2312"]

    U -->|"1. resuelve el nombre"| DNS
    U -->|"2. HTTPS :443"| NPM

    subgraph VPS["VPS sauron · Debian 13"]
        subgraph PROXY["Red Docker: proxy"]
            NPM["Nginx Proxy Manager<br/>:80 :443 públicos<br/>panel :81 → 127.0.0.1:8181"]
            UK["uptime-kuma<br/>:3001"]
            OT["osticket<br/>:80"]
            LP["lamp<br/>:80 · druemol2312/lamp:1.0"]
            PH["php-simple<br/>:8080 · druemol2312/php:1.0"]
        end
        subgraph DBNET["Red Docker: osticket_db"]
            DB[("MariaDB 11.4<br/>osticket-db")]
        end
        NPM -->|ukuma.prueba4asir.es| UK
        NPM -->|osticket.prueba4asir.es| OT
        NPM -->|lamp.prueba4asir.es| LP
        NPM -->|php.prueba4asir.es| PH
        NPM -->|npm.prueba4asir.es| NPM
        OT --- DB
    end

    NPM -.->|"ACME HTTP-01 / DNS-01"| LE
    HUB -.->|docker pull| VPS
```

## 2. Componentes

| Componente | Imagen | Función |
|---|---|---|
| Nginx Proxy Manager | `jc21/nginx-proxy-manager:2.17.1` | Proxy inverso, redirección HTTP→HTTPS, certificados Let's Encrypt |
| Uptime Kuma | `louislam/uptime-kuma:2` | Monitoriza la disponibilidad de los servicios |
| osTicket | `ghcr.io/dtsoden/osticket:1.18.4` | Gestión de tickets de soporte |
| MariaDB | `mariadb:11.4` | Base de datos de osTicket |
| LAMP | `druemol2312/lamp:1.0` (propia) | Apache + PHP + MariaDB en un contenedor; muestra la tabla `productos` y un QR a Docker Hub |
| PHP simple | `druemol2312/php:1.0` (propia) | Servidor web integrado de PHP |

Las dos imágenes propias se construyen a partir de `debian:12-slim` con los `Dockerfile` de
[`stacks/lamp`](../stacks/lamp) y [`stacks/php-simple`](../stacks/php-simple) y están publicadas en
[Docker Hub](https://hub.docker.com/u/druemol2312).

## 3. Redes y puertos

```mermaid
flowchart LR
    INET(("Internet"))
    subgraph HOST["Host sauron"]
        P80[":80"]
        P443[":443"]
        P8181["127.0.0.1:8181"]
    end
    subgraph PNET["red proxy (externa, compartida)"]
        N1["npm"]
        N2["uptime-kuma"]
        N3["osticket"]
        N4["lamp"]
        N5["php-simple"]
    end
    subgraph DNET["red osticket_db (interna)"]
        N6[("osticket-db")]
    end
    INET --> P80 --> N1
    INET --> P443 --> N1
    SSH["Túnel SSH<br/>del administrador"] --> P8181 --> N1
    N3 --- N6
```

| Servicio | Puerto en el contenedor | Publicado en el host | Acceso |
|---|---|---|---|
| NPM | 80 | `0.0.0.0:80` | Público: HTTP y validación de Let's Encrypt |
| NPM | 443 | `0.0.0.0:443` | Público: HTTPS de todos los servicios |
| NPM | 81 | `127.0.0.1:8181` | Panel de administración, solo local (túnel SSH) o por `npm.prueba4asir.es` |
| uptime-kuma | 3001 | — | Solo a través de NPM |
| osticket | 80 | — | Solo a través de NPM |
| lamp | 80 | `127.0.0.1:8080` (pruebas) | Solo a través de NPM |
| php-simple | 8080 | `127.0.0.1:8081` (pruebas) | Solo a través de NPM |
| osticket-db | 3306 | — | Solo osTicket, red `osticket_db` |

**Decisiones de diseño**

- La red `proxy` se crea **fuera** de los ficheros Compose (`docker network create proxy`) y cada stack la
  declara como `external: true`. Así cada servicio se despliega y se borra de forma independiente sin
  romper la red de los demás.
- NPM alcanza los contenedores **por nombre** (`uptime-kuma:3001`), gracias al DNS interno de Docker.
  No hace falta conocer ni fijar IPs.
- La base de datos de osTicket está en una red propia, `osticket_db`: ni NPM ni el resto de servicios pueden llegar a ella.
- Los puertos que se publican para pruebas lo hacen en `127.0.0.1`, nunca en `0.0.0.0`.

## 4. Flujo de una petición

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant D as DNS
    participant N as NPM (:443)
    participant K as uptime-kuma (:3001)
    U->>D: ¿IP de ukuma.prueba4asir.es?
    D-->>U: IP del VPS (registro comodín *)
    U->>N: GET https://ukuma.prueba4asir.es
    Note over N: TLS con el certificado<br/>de Let's Encrypt
    N->>K: GET http://uptime-kuma:3001 (red proxy)
    K-->>N: 200 OK
    N-->>U: 200 OK (cifrado)
```

Si el usuario entra por `http://`, NPM responde con una redirección a `https://` (opción **Force SSL**).

## 5. Certificados

| Método | Cuándo | Cómo |
|---|---|---|
| HTTP-01 | Un certificado por subdominio | NPM responde el reto de Let's Encrypt por el puerto 80. Requiere un registro DNS por subdominio |
| DNS-01 (comodín) | Un único certificado `*.prueba4asir.es` | NPM crea un registro TXT en el DNS por API. Requiere un proveedor DNS compatible (Cloudflare); Nominalia no lo es |

Ambos se renuevan automáticamente desde NPM antes de caducar (90 días).

## 6. Modelo de datos

### Base de datos `tienda` (imagen LAMP)

Se carga con `init.sql` la primera vez que arranca el contenedor y se guarda en el volumen `lamp_datos`.

```mermaid
erDiagram
    PRODUCTOS {
        int id PK
        varchar nombre
        varchar categoria
        decimal precio
        int stock
    }
```

### Base de datos `osticket`

La crea y gestiona osTicket en su instalación (tablas `ost_ticket`, `ost_user`, `ost_staff`,
`ost_department`, etc.). Se guarda en el bind mount `stacks/osticket/db-data`.

### Persistencia

| Servicio | Tipo | Origen → destino |
|---|---|---|
| NPM | bind mount | `./data` → `/data`, `./letsencrypt` → `/etc/letsencrypt` |
| uptime-kuma | bind mount | `./data` → `/app/data` |
| osticket-db | bind mount | `./db-data` → `/var/lib/mysql` |
| lamp | volumen | `lamp_datos` → `/var/lib/mysql` |

## 7. Evolución: de on-premise a Docker

El proyecto empezó con los servicios instalados directamente en el sistema (la configuración está en
[`legacy/on-premise`](../legacy/on-premise)). Se sustituyó por la arquitectura actual.

```mermaid
flowchart LR
    subgraph V1["Fase 1 · on-premise (desactivada)"]
        NG["nginx :80 :443<br/>+ Certbot"] -->|"/"| AP["Apache<br/>127.0.0.1:8888"]
        NG -->|"/crypta · crypta.asir4dwin.es"| WD["Apache WebDAV<br/>127.0.0.1:8889"]
    end
    subgraph V2["Fase 2 · Docker (actual)"]
        NPM2["Nginx Proxy Manager"] --> S["Contenedores<br/>en la red proxy"]
    end
    V1 ==>|"systemctl disable nginx apache2"| V2
```

| | On-premise | Docker + NPM |
|---|---|---|
| Publicar un servicio nuevo | Editar Apache, nginx, DNS y ampliar el certificado a mano | `docker compose up -d` + un proxy host en NPM |
| Certificados | Certbot `--standalone`, parando nginx | NPM los pide y renueva desde la web |
| Reproducibilidad | Depende de lo instalado en el servidor | Todo descrito en `docker-compose.yml` |
