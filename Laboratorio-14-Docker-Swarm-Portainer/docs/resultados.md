# Resultados — Laboratorio 14

Validación final realizada el 1 de diciembre de 2026 (hora local del host). La guía seguida es [`docs/guia-cluster.md`](https://github.com/isaca0315/docker-cluster-redes/blob/main/docs/guia-cluster.md). Los resultados repetidos se registran en [`evidencias/validacion-final-2026-12-01.md`](../evidencias/validacion-final-2026-12-01.md). La transcripción histórica está en [`evidencias/ejecucion-terminal.txt`](../evidencias/ejecucion-terminal.txt).

## Estado final observado

| Requisito | Resultado |
|---|---|
| Swarm | `cachy-pc` `Ready`, `Active`, `Leader`; `lab14-worker` `Ready`, `Active`, worker. |
| Portainer | `portainer_portainer` `1/1`; volumen `portainer_portainer_data` conservado. El usuario creó el administrador inicial y el entorno `primary` quedó disponible. |
| Agente Portainer | Servicio global `portainer_agent` `2/2`, una tarea por nodo. |
| Red plana | `web-planos` conectó directamente a `db:5432`; su endpoint HTTP devolvió `200`. |
| Red segmentada | `web`, `api` y `db` saludables; `back` interna; PostgreSQL sin puertos publicados. |
| Siete comprobaciones | Las siete salidas coinciden con la guía; ver la tabla y los comandos en la evidencia final. |
| Gateway | Sin credenciales: `401`. Con Basic Auth: nginx registró `200` para la app, la app local y `/portainer/`. |
| Capturas de Portainer | Pendientes. Las imágenes incluidas están identificadas como referencias de la guía, no como evidencia de esta ejecución. |

## Nodos y conectividad

| Nodo | Sistema | Rol/estado observado | Dirección del Engine |
|---|---|---|---|
| `cachy-pc` | CachyOS | Manager, `Leader`, `Ready` | Dirección Swarm guardada: `192.168.1.10`; IP actual del host: `192.168.40.26`. |
| `lab14-worker` | Debian 13 en VM QEMU | Worker, `Ready` | Engine local anuncia `10.30.14.2`; `docker node inspect` del manager informó `127.0.0.1` en `.Status.Addr`. |

El worker es una VM Linux independiente, no un contenedor que comparte el kernel del host. Para esta sesión usa la red de laboratorio `10.30.14.0/24`. El manager conserva como dirección anunciada la IP obsoleta `192.168.1.10`, y el entorno no permite añadir esa IP como alias del bridge del host. El worker se unió por la dirección NAT de QEMU `10.0.2.2:2377`; una regla nftables temporal dentro de la VM redirige el destino antiguo del manager hacia esa dirección NAT. Con esa ruta, ambos nodos quedaron `Ready` y el agente global convergió a `2/2`.

Esta disposición demuestra el clúster de dos nodos durante la ejecución, pero la regla NAT vive dentro de la VM temporal y no está configurada para persistir tras reiniciar el guest. No se reinicializó ni se cambió la dirección anunciada del Swarm existente. El overlay entre nodos requiere revisar la dirección de estado observada para el worker antes de usar este montaje fuera de la demostración.

## Red plana y segmentación

La red plana demostró el problema de exposición: `web-planos` conectó a `db:5432`. La app segmentada mantiene `web` en `front`, `db` solo en `back` (`Internal=true`) y `api` como puente entre ambas. La DB no publica puertos al host.

| # | Comprobación de la guía | Resultado observado |
|---:|---|---|
| 1 | `web` no resuelve `db` | sin salida; código `2`. |
| 2 | `web` no conecta a `172.28.20.20:5432` | `exit=1`. |
| 3 | `api` conecta a `172.28.20.20:5432` | `API -> DB OK`. |
| 4 | `web.local` consultado en `172.28.10.53` | `172.28.10.10`. |
| 5 | `api.local` consultado en `172.28.10.53` | `172.28.10.20`. |
| 6 | `db.local` consultado en `172.28.10.53` desde `api` | `172.28.20.20`. |
| 7 | HTTP en `127.0.0.1:8080` | `200`. |

El contenedor `dnsmasq` sirve estos nombres explícitamente; las pruebas DNS usan el servidor `172.28.10.53`, tal como prescribe la guía. `web` no resuelve el nombre Docker `db`, que es la comprobación de aislamiento de la guía.

## Gateway y Portainer

La primera validación del gateway tuvo fallos: sin credenciales devolvía `401`, mientras las rutas autenticadas llegaron a devolver `500`. Se corrigió la configuración y nginx registró `200` para `/`, `/api/health` y la app. Antes de inicializar el administrador de Portainer, `/portainer/` redirigía a la página de timeout con `307`. Después de que el usuario creó el administrador, la verificación actual de `/portainer/` por gateway registró `200`.

En la última verificación, la ruta sin credenciales volvió a registrar `401`; con Basic Auth, los logs de nginx registraron `200` en `127.0.0.1:9000/`, `127.0.0.1:8088/` y `127.0.0.1:9090/portainer/`. La credencial del gateway queda solo en el archivo local ignorado por Git. El volumen `portainer_portainer_data` no se eliminó ni recreó. La cuenta de administrador de Portainer fue creada por el usuario; ninguna contraseña se guardó en el repositorio.

La automatización de navegador local está deshabilitada en la configuración de Work, así que no fue posible guardar capturas actuales de las vistas Services, Networks y Nodes. Los PNG de `evidencias/portainer/` son referencias de la guía. Para cerrar este punto, faltan capturas auténticas de Portainer en esta ejecución.

## Fallos observados y correcciones

1. **Solapamiento de subredes:** la primera creación de `lab14-segmentado_back` falló porque redes Lab8 vacías ocupaban los rangos. Se retiraron esas redes y el despliegue posterior creó `front` y `back`.
2. **Gateway:** las primeras solicitudes autenticadas devolvieron `500`; se corrigió la configuración y nginx confirmó `200`. La ruta de Portainer dio `307` antes de crear el usuario; tras inicializarlo, se volvió a probar y dio `200`.
3. **Worker:** el primer intento no pudo alcanzar la dirección obsoleta del manager y expiró. La VM se unió por el endpoint NAT de QEMU y una regla temporal local a la VM; el resultado final muestra dos nodos `Ready` y el agente `2/2`.
4. **Cliente de verificación HTTP:** BusyBox `wget` no admite `--password`; se descartó esa prueba y se repitió con una cabecera Basic generada en memoria. La credencial local se rotó y nginx confirmó las respuestas finales. Ninguna clave se incorporó a las evidencias.

## Higiene y artefactos pendientes

`.env`, `infra/gateway/.htpasswd`, la clave de gateway y la llave privada de la VM no forman parte de la entrega. El volumen de Portainer se conservó. Las capturas actuales de Portainer siguen pendientes; las imágenes de referencia no deben presentarse como capturas de esta ejecución.
