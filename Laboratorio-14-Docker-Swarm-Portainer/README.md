# Laboratorio 14 — Docker Swarm con Portainer

Entrega del laboratorio basada en la [guía del clúster](https://github.com/isaca0315/docker-cluster-redes/blob/main/docs/guia-cluster.md).

## Estado

La red plana y las siete comprobaciones de segmentación se repitieron con éxito; Portainer está en `1/1`, pero requiere crear el administrador inicial desde la pestaña abierta; no compartas la contraseña. El gateway devuelve 401 sin credenciales y 200 autenticado para la app. Sigue pendiente un segundo nodo Linux: no hay otra VM/equipo disponible y el manager anuncia la IP obsoleta `192.168.1.10`. También faltan capturas actuales de las vistas de Portainer; las imágenes incluidas son referencias de la guía. Consulta [`docs/resultados.md`](docs/resultados.md) y [`evidencias/validacion-final-2026-12-01.md`](evidencias/validacion-final-2026-12-01.md).

## Archivos

- `docker-compose-network-planos.yml`: demostración web→db en una red compartida.
- `docker-compose-network.yml`: red `front`/`back` segmentada con DNS interno.
- `docker-compose-portainer.yml`: servicio de Portainer para Swarm.
- `infra/gateway/`: configuración nginx con Basic Auth.
- `docs/resultados.md`: resultados observados, fallos y pendientes.
- `evidencias/`: transcripción de terminal, estado de continuación y referencias visuales de Portainer.

Los archivos `.env`, `.htpasswd`, `gateway.pass`, llaves privadas e imágenes de VM se excluyen mediante `.gitignore`. No añadas secretos a la transcripción ni al informe.
