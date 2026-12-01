# Resultados — Laboratorio 14

Ejecución documentada el 1 de diciembre de 2026. La transcripción íntegra de
los comandos ejecutados en el host está en
[`evidencias/ejecucion-terminal.txt`](../evidencias/ejecucion-terminal.txt).
El estado y las pruebas repetidas están en
[`evidencias/validacion-final-2026-12-01.md`](../evidencias/validacion-final-2026-12-01.md).

## Resumen de estado

| Área | Resultado documentado |
|---|---|
| Red plana | Correcta como demostración: `web` resolvió y alcanzó `db:5432`; HTTP 200. |
| Red segmentada y siete comprobaciones | Correctas según la transcripción: aislamiento `web`→`db`, conexión `api`→`db`, tres respuestas DNS y HTTP 200. |
| Subredes | El primer despliegue falló por solapamiento con redes Lab8 vacías. Se retiraron esas redes y el siguiente despliegue creó `front` y `back`. |
| Portainer | `portainer_portainer` está en `1/1`, se creó el administrador inicial y el entorno existente `primary` aparece disponible. Se conservó el volumen. |
| Nodos Swarm | `cachy-pc` está `Ready` y `Leader`; no hay un segundo nodo. Su dirección anunciada `192.168.1.10` no coincide con la IP actual observada `192.168.40.26`. |
| Gateway | La prueba sin credenciales respondió 401; nginx registró solicitudes autenticadas a la app y a `/api/health` con 200. La ruta `/portainer/` redirigió con 307. |

## Hosts y Swarm

- Host Linux conocido: `cachy-pc` (CachyOS).
- Dirección observada del host: `192.168.40.26`.
- Dirección anunciada guardada en Swarm: `192.168.1.10` (obsoleta).
- Nodo worker: no disponible. El contenedor `lab14-qemu-worker` es Alpine con `sleep infinity`, no un Docker Engine unido al Swarm. No se afirma que el clúster tenga dos nodos.
- Portainer: la transcripción anterior muestra `portainer_portainer 1/1` y los puertos publicados `8000`, `9001` y `9443`. La interfaz llegó a mostrar timeout; se ejecutó `docker service update --force portainer_portainer`, Swarm convergió a `1/1`, se creó el administrador inicial y quedó disponible el entorno existente `primary`.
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

La transcripción inicial registró estos fallos del gateway antes de su corrección:

```text
sin auth -> 401
con auth -> 500
app -> 500
api via web -> 500
portainer via gateway -> 500
```

La pantalla mostró inicialmente un timeout de seguridad. Tras forzar la recreación, Swarm reportó `1/1`; el usuario creó el administrador inicial. El asistente permitió conectar una entrada `Swarm local`, pero se retiró porque duplicaba `primary`. No se registra la contraseña. Antes de esa inicialización, `/portainer/` devolvió 307 a `/timeout.html`; esa ruta aún necesita una nueva verificación después de crear el administrador.

Las imágenes en [`evidencias/portainer/`](../evidencias/portainer/) son referencias copiadas de la guía fuente, no capturas de este host. Faltan capturas actuales de servicios, redes y nodos; el servicio permanece `1/1` y el entorno existente `primary` aparece `Up`.

## Fallos y correcciones registradas

1. **Subredes solapadas:** la creación inicial de `lab14-segmentado_back` falló porque el rango ya estaba ocupado por redes Lab8 vacías. Se retiraron esas redes y el despliegue posterior creó las dos redes segmentadas.
2. **Gateway:** la prueba inicial registró 500 con credenciales; se modificó la configuración. La validación posterior confirmó 401 sin credenciales y 200 autenticado para la app y `/api/health`. La única respuesta registrada de `/portainer/` es 307 antes de crear el administrador de Portainer; queda pendiente volver a probar esa ruta.
3. **Swarm/Portainer:** los primeros comandos Docker de esta sesión devolvieron `permission denied` al acceder a `/var/run/docker.sock`. Con acceso elevado se forzó la recreación; el usuario creó el administrador inicial y el entorno existente `primary` quedó disponible. El volumen se conservó.

## Higiene de la entrega

El `.env` y `infra/gateway/.htpasswd` existen solo como archivos locales ignorados por Git. El `.env` contiene la clave de PostgreSQL y no debe añadirse, imprimirse ni copiarse a evidencias. La transcripción usa una variable para la clave del gateway, sin revelar su valor.

La repetición de las siete pruebas y el detalle de los límites pendientes están en [`evidencias/validacion-final-2026-12-01.md`](../evidencias/validacion-final-2026-12-01.md).

La captura de las vistas actuales de Portainer sigue pendiente. El entorno de automatización del navegador dejó de permitir acceso local durante esta continuación, por lo que no se sustituyeron las referencias de la guía por capturas fabricadas.
