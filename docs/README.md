# Documentación de sauron-infra

Índice de la documentación técnica del proyecto. Cada documento está pensado para un lector concreto.

| Documento | Para quién | Qué responde |
|---|---|---|
| [architecture.md](architecture.md) | Quien necesita entender el sistema | ¿Cómo está montado? ¿Qué habla con qué y por qué puerto? |
| [deployment.md](deployment.md) | Quien tiene que desplegarlo | ¿Cómo lo levanto desde un servidor vacío? |
| [user_manual.md](user_manual.md) | Quien usa o mantiene los servicios | ¿Cómo publico un servicio, abro un ticket o qué hago si falla? |

## Convenciones

- Los comandos que empiezan por `$` se ejecutan como usuario normal (miembro del grupo `docker`).
  Los que empiezan por `#` necesitan `root` o `sudo`.
- Los valores entre `<...>` o en MAYÚSCULAS (`TU_USUARIO`, `IP_VPS`) hay que sustituirlos.
- Las contraseñas **nunca** se suben al repositorio: van en ficheros `.env` (ignorados por Git).
  En cada stack hay un `.env.example` como plantilla.
- Los diagramas están escritos en **Mermaid** dentro de los propios `.md`; GitHub los dibuja automáticamente.

## Documentación relacionada

- Bitácora del proyecto (ADRs, incidencias, actas): wiki BookStack y Wiki.js del equipo.
- Repositorio de referencia consultado: [NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager),
  que mantiene su documentación como Markdown en la carpeta `docs/` del mismo repositorio que el código.
