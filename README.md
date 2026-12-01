# sauron-infra · Publicación de servicios con Docker y Nginx Proxy Manager

![Debian 13](https://img.shields.io/badge/Debian-13_trixie-A81D33?logo=debian)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)
![Nginx Proxy Manager](https://img.shields.io/badge/Nginx_Proxy_Manager-2.17.1-F15833)
![Let's Encrypt](https://img.shields.io/badge/SSL-Let's_Encrypt-003A70?logo=letsencrypt)

Infraestructura del VPS **sauron** (Debian 13): varios servicios en contenedores Docker
publicados por subdominio y por **HTTPS** detrás de un único proxy inverso,
**Nginx Proxy Manager (NPM)**, que también emite y renueva los certificados de Let's Encrypt.

Proyecto de la práctica P12 *SRI + SAD: ¿qué bonita unión?* (2º ASIR, IES Politécnico Jesús Marín),
documentado siguiendo la filosofía **Docs as Code**.

## Servicios publicados

| Servicio | URL | Qué es |
|---|---|---|
| Nginx Proxy Manager | `https://npm.prueba4asir.es` | Proxy inverso + certificados SSL |
| Uptime Kuma | `https://ukuma.prueba4asir.es` | Monitorización de disponibilidad |
| osTicket | `https://osticket.prueba4asir.es` | Sistema de tickets de soporte |
| LAMP | `https://lamp.prueba4asir.es` | Imagen propia: Apache + PHP + MariaDB |
| PHP simple | `https://php.prueba4asir.es` | Imagen propia: servidor PHP |

Solo NPM publica puertos en Internet (80 y 443). El resto de contenedores únicamente
son accesibles a través de la red Docker `proxy`.

## Tecnologías

Debian 13 · Docker Engine + Compose · Nginx Proxy Manager · Let's Encrypt (HTTP-01 y DNS-01) ·
Uptime Kuma · osTicket · MariaDB · Apache · PHP · Mermaid.js

## Arranque rápido

```bash
git clone https://github.com/TU_USUARIO/sauron-infra.git && cd sauron-infra
docker network create proxy
cd stacks/npm && docker compose up -d
```

La guía completa, desde un servidor vacío, está en [docs/deployment.md](docs/deployment.md).

## Documentación

| Documento | Contenido |
|---|---|
| [docs/README.md](docs/README.md) | Índice de la documentación |
| [docs/architecture.md](docs/architecture.md) | Arquitectura, redes, puertos y modelo de datos (diagramas Mermaid) |
| [docs/deployment.md](docs/deployment.md) | Despliegue paso a paso desde cero |
| [docs/user_manual.md](docs/user_manual.md) | Manual de uso de NPM, Uptime Kuma y osTicket + troubleshooting |

## Estructura del repositorio

```text
sauron-infra/
├── README.md
├── docs/                 documentación (Markdown + Mermaid)
├── stacks/               un docker-compose.yml por servicio
│   ├── npm/
│   ├── uptime-kuma/
│   ├── osticket/
│   ├── lamp/
│   └── php-simple/
└── legacy/on-premise/    configuración anterior (Apache + nginx + Certbot), desactivada
```

## Autor

Daniel Rueda Molina · 2º CFGS ASIR · Curso 2026-2027
