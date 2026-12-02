# Validación final — 2026-12-01

Comprobaciones repetidas con los contenedores activos, siguiendo los comandos
de la guía. No se guardaron contraseñas, hashes, tokens ni llaves.

## Swarm, Portainer y nodos

```text
docker node ls
cachy-pc       Ready  Active  Leader  29.9.3
lab14-worker   Ready  Active          29.10.1

portainer_portainer: 1/1
portainer_agent: 2/2
```

El worker es una VM Debian 13 en QEMU con Docker Engine `29.10.1`. Su Engine
reporta Swarm `active` y dirección local `10.30.14.2`. El manager reporta
`127.0.0.1` en `docker node inspect lab14-worker --format '{{.Status.Addr}}'`;
se registra tal cual. El manager es el host CachyOS `cachy-pc`, cuyo Engine
mantiene la dirección Swarm obsoleta `192.168.1.10` pese a que la IP actual
observada del host es `192.168.40.26`.

El worker se unió por el endpoint NAT de QEMU `10.0.2.2:2377`. Una regla
nftables temporal dentro de la VM redirige la dirección antigua del manager al
endpoint NAT. Con esa ruta, los dos nodos quedaron `Ready`, y el agente global
de Portainer convergió a `2/2`. No se cambió ni se reinicializó el Swarm del
host, que también ejecuta servicios de otros laboratorios. La regla vive en la
VM temporal y no se configuró para sobrevivir a un reinicio de la VM.

Portainer se mantiene en `1/1`; el volumen `portainer_portainer_data` se
conservó. El usuario creó el administrador inicial. El entorno existente
`primary` quedó disponible y se eliminó la entrada de entorno duplicada creada
durante la revisión.

## Red plana y servicios

- `web-planos` conectó directamente a `db:5432` y mostró `web alcanza db (inseguro)`.
- Una solicitud HTTP a `web-planos` terminó correctamente; la transcripción anterior registra `200`.
- `web`, `api` y `db` están `healthy`; `dnsmasq` está en ejecución.
- `lab14-segmentado_back`: `Internal=true`, subred `172.28.20.0/24`.
- PostgreSQL no publica puertos al host.
- La app consultó `/api/health` con resultado `{"service":"api","status":"healthy"}` en una validación previa de esta sesión.

## Las siete pruebas de segmentación

| # | Comprobación según la guía | Resultado de la repetición |
|---:|---|---|
| 1 | `docker exec web getent hosts db` | sin salida, `exit=2`. |
| 2 | `nc -z -w 3 172.28.20.20 5432` desde `web` | `exit=1`. |
| 3 | socket TCP desde `api` a `172.28.20.20:5432` | `API -> DB OK`. |
| 4 | `web nslookup web.local 172.28.10.53` | `172.28.10.10`. |
| 5 | `web nslookup api.local 172.28.10.53` | `172.28.10.20`. |
| 6 | `api nslookup db.local 172.28.10.53` | `172.28.20.20`. |
| 7 | HTTP de `web` en `127.0.0.1:8080` | `200`. |

## Gateway

- Solicitud a `127.0.0.1:9000/` sin credenciales: nginx registró `401`.
- Con Basic Auth, nginx registró `200` para `127.0.0.1:9000/` (app),
  `127.0.0.1:8088/` (app local) y `127.0.0.1:9090/portainer/` (Portainer).
- Al iniciar Portainer, antes de crear el administrador, `/portainer/` llegó a
  responder `307` hacia la página de timeout. Se repitió tras la inicialización
  y la ruta devolvió `200`.
- Un primer intento de cliente de prueba usó una opción no admitida por BusyBox
  `wget`; se descartó ese resultado y se repitió con cabecera Basic generada en
  memoria. La credencial local se rotó; la nueva sigue solo en archivos locales
  ignorados por Git.

## Capturas

No se guardaron capturas actuales de Portainer porque la automatización del
navegador local está deshabilitada por la configuración de Work. Los archivos
`referencia-*.png` son imágenes de la guía fuente, no capturas de esta sesión.
Quedan pendientes imágenes auténticas de Services, Networks y Nodes.
