# Validación final — 2026-12-01

Repetición de comprobaciones desde los contenedores activos. No se imprimieron
contraseñas ni hashes.

## Swarm y Portainer

```text
docker node ls:
cachy-pc  Ready  Active  Leader

portainer_portainer: replicated 1/1
Portainer: administrador inicial creado por el usuario; asistente abierto
```

El servicio fue recreado con `docker service update --force
portainer_portainer`; Swarm informó convergencia y el volumen
`portainer_portainer_data` se conservó. Solo hay un nodo. `docker node inspect
self` devuelve `Address=192.168.1.10`, mientras que la IP actual observada del
host es `192.168.40.26`.

El contenedor `lab14-qemu-worker` no es un nodo Swarm: usa `alpine:3.24` con
`sleep infinity`, sin otro Docker Engine. No hay otra máquina/VM Linux disponible
para unir. El Swarm actual mantiene otros servicios activos; no se reinicializó
ni se cambió su dirección anunciada porque ello podría interrumpirlos.

El usuario creó el administrador inicial de Portainer. Se verificó el entorno
`primary` existente en el asistente; se retiró la entrada `Swarm local` creada
durante la prueba para no dejar duplicados. En la lista de entornos ambos aparecían
`Up` antes de retirar la entrada duplicada; al finalizar quedó el entorno original
`primary`.

## Red plana y aplicación

- `web-planos` conectó con `db-planos:5432` (`exit=0`) y respondió HTTP 200.
- `web` → `/api/health` respondió `{"service":"api","status":"healthy"}`.
- `api` conectó a `172.28.20.20:5432` (`API -> DB OK`).
- `web`, `api` y `db` estaban `healthy`; `dnsmasq` estaba en ejecución.
- `lab14-segmentado_back`: `Internal=true`, subred `172.28.20.0/24`.
- PostgreSQL no publica puertos (`5432/tcp: null`).

## Las siete pruebas de segmentación

| # | Resultado observado en esta repetición |
|---:|---|
| 1 | `web` no resolvió `db` (salida vacía, exit 2). |
| 2 | `web` no conectó a `172.28.20.20:5432` (`exit=1`). |
| 3 | `api` conectó a la DB (`API -> DB OK`). |
| 4 | `web.local` resolvió a `172.28.10.10`. |
| 5 | `api.local` resolvió a `172.28.10.20`. |
| 6 | `db.local` resolvió a `172.28.20.20`. |
| 7 | HTTP local de `web` respondió `200 OK`. |

## Gateway

La prueba sin credenciales desde el contenedor nginx respondió `401 Unauthorized`.
Los logs de acceso de nginx registran las peticiones autenticadas del usuario
`lab14` a `/` con `200`, y a `/api/health` con `200`. No se registró el valor de
la clave. Antes de crear el administrador inicial, la ruta protegida
`/portainer/` devolvió `307` a `/timeout.html`. No se volvió a probar después de
crear la cuenta. El gateway para la app y la API quedó comprobado con 200.

## Evidencias visuales

Las capturas bajo `evidencias/portainer/referencia-*.png` son referencias de la
guía fuente, no capturas del host actual. Faltan capturas auténticas de las vistas actuales de servicios, redes y nodos; la
vista de nodos mostraría por ahora solo `cachy-pc`.

El usuario completó la creación del administrador inicial. No se guardará la contraseña en la entrega.

No se guardaron capturas actuales del panel porque durante esta continuación la herramienta de navegador local quedó deshabilitada por la configuración de Work.
