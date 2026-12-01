# Resultados — Laboratorio 14

Ejecución documentada el 1 de diciembre de 2026. La transcripción íntegra de
los comandos ejecutados en el host está en
[`evidencias/ejecucion-terminal.txt`](../evidencias/ejecucion-terminal.txt).
El estado observado al continuar esta entrega está en
[`evidencias/estado-sesion-2026-12-01.md`](../evidencias/estado-sesion-2026-12-01.md).

## Resumen de estado

| Área | Resultado documentado |
|---|---|
| Red plana | Correcta como demostración: `web` resolvió y alcanzó `db:5432`; HTTP 200. |
| Red segmentada y siete comprobaciones | Correctas según la transcripción: aislamiento `web`→`db`, conexión `api`→`db`, tres respuestas DNS y HTTP 200. |
| Subredes | El primer despliegue falló por solapamiento con redes Lab8 vacías. Se retiraron esas redes y el siguiente despliegue creó `front` y `back`. |
| Portainer | Se registró `1/1` en la transcripción. Al revisar después, la interfaz mostraba timeout de seguridad y error al recuperar el estado. No se pudo volver a verificar el servicio desde Docker en esta sesión. |
| Nodos Swarm | Solo `cachy-pc` está confirmado en el estado conocido; su dirección anunciada guardada (`192.168.1.10`) está obsoleta frente a la IP observada `192.168.40.26`. No hay evidencia de un worker Ready. |
| Gateway | La última transcripción disponible registra 401 sin autenticación, pero 500 con credenciales y en los proxys. El `nginx.conf` fue ajustado después; no hay una ejecución posterior que confirme la corrección. |

## Hosts y Swarm

- Host Linux conocido: `cachy-pc` (CachyOS).
- Dirección observada del host: `192.168.40.26`.
- Dirección anunciada guardada en Swarm: `192.168.1.10` (obsoleta).
- Nodo worker: no confirmado; no se afirma que el clúster tenga dos nodos.
- Portainer: la transcripción anterior muestra `portainer_portainer 1/1` y los puertos publicados `8000`, `9001` y `9443`. La interfaz revisada posteriormente muestra timeout; hace falta reactivar el servicio y volver a verificar.
- Se conservó el volumen `portainer_portainer_data`.

## Red plana

La transcripción registra que `web-planos` resolvió `db` en `172.19.0.3`, conectó a PostgreSQL en el puerto 5432 y respondió HTTP 200. Este resultado muestra la exposición directa que corrige la segmentación.

## Red segmentada: siete pruebas

| # | Comprobación | Salida registrada | Estado |
|---:|---|---|---|
| 1 | `web` no resuelve `db` | sin direcciones; código 2 | Correcta |
| 2 | `web` no conecta a `172.28.20.20:5432` | `exit=1` | Correcta |
| 3 | `api` conecta a PostgreSQL | `API -> DB OK` | Correcta |
| 4 | `web.local` | `172.28.10.10` | Correcta |
| 5 | `api.local` | `172.28.10.20` | Correcta |
| 6 | `db.local` | `172.28.20.20` | Correcta |
| 7 | web por HTTP | `200` en `127.0.0.1:8080` | Correcta |

La inspección registrada indica `back` con `Internal=true` y PostgreSQL sin puertos publicados. Los servicios `web`, `api` y `db` llegaron a `healthy`; `dnsmasq` estaba en ejecución.

## Gateway y Portainer en navegador

La última ejecución guardada de los comandos del gateway fue:

```text
sin auth -> 401
con auth -> 500
app -> 500
api via web -> 500
portainer via gateway -> 500
```

La pantalla revisada en Portainer mostró que la instancia había excedido el tiempo de espera por seguridad y que no podía recuperar el estado del servidor. Por eso, los códigos 200 requeridos para las rutas protegidas están pendientes de una nueva ejecución.

Las imágenes en [`evidencias/portainer/`](../evidencias/portainer/) son referencias copiadas de la guía fuente, no capturas de este host. Deben sustituirse por capturas actuales de servicios, redes y nodos una vez que Portainer vuelva a estar disponible.

## Fallos y correcciones registradas

1. **Subredes solapadas:** la creación inicial de `lab14-segmentado_back` falló porque el rango ya estaba ocupado por redes Lab8 vacías. Se retiraron esas redes y el despliegue posterior creó las dos redes segmentadas.
2. **Gateway:** se registró 401 sin credenciales, pero 500 para autenticación válida y los proxys. Se modificó la configuración del gateway después de ese resultado; la sesión no pudo acceder a Docker para repetir las pruebas, así que la corrección queda sin validar.
3. **Swarm/Portainer:** en esta sesión los comandos Docker devolvieron `permission denied` al acceder a `/var/run/docker.sock`. La interfaz Portainer mostró timeout. No se cambió ni se eliminó su volumen.

## Higiene de la entrega

El `.env` y `infra/gateway/.htpasswd` existen solo como archivos locales ignorados por Git. El `.env` contiene la clave de PostgreSQL y no debe añadirse, imprimirse ni copiarse a evidencias. La transcripción usa una variable para la clave del gateway, sin revelar su valor.
