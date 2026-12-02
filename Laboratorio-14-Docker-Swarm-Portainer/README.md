# Laboratorio 14 — Docker Swarm con Portainer

Entrega del laboratorio basada en la [guía del clúster](https://github.com/isaca0315/docker-cluster-redes/blob/main/docs/guia-cluster.md).

## Estado

Validación final: el Swarm muestra `cachy-pc` como `Leader` y la VM Debian `lab14-worker` como `Ready`; Portainer está en `1/1` y su agente global en `2/2`. La cuenta administradora inicial quedó creada y el entorno `primary` disponible. Las siete pruebas de la guía pasan, incluida la red plana, el aislamiento, DNS `.local` y HTTP. El gateway responde `401` sin credenciales y nginx registra `200` autenticado para la aplicación y Portainer.

La VM worker se ejecuta en QEMU durante esta sesión. Debido a que el manager conserva `192.168.1.10`, dirección que ya no tiene el host, la VM usa una ruta NAT y una regla temporal dentro de la VM para alcanzar el endpoint Swarm. La evidencia documenta esta limitación y el valor `127.0.0.1` observado en el campo de dirección de estado del worker, mientras su Docker Engine anuncia `10.30.14.2`. Las capturas actuales de Portainer siguen pendientes: las dos imágenes incluidas son referencias visuales de la guía, no capturas de esta ejecución. Consulta [`docs/resultados.md`](docs/resultados.md) y [`evidencias/validacion-final-2026-12-01.md`](evidencias/validacion-final-2026-12-01.md).

## Archivos

- `docker-compose-network-planos.yml`: demostración web→db en una red compartida.
- `docker-compose-network.yml`: red `front`/`back` segmentada con DNS interno.
- `docker-compose-portainer.yml`: servicio de Portainer para Swarm.
- `infra/gateway/`: configuración nginx con Basic Auth.
- `docs/resultados.md`: resultados observados, fallos y pendientes.
- `evidencias/`: transcripción de terminal, validación final y referencias visuales de Portainer. Las capturas reales de Portainer aún deben añadirse.

Los archivos `.env`, `.htpasswd`, `gateway.pass`, llaves privadas e imágenes de VM se excluyen mediante `.gitignore`. No añadas secretos a la transcripción ni al informe.
