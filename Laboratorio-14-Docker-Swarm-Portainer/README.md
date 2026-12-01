# Laboratorio 14 — Docker Swarm con Portainer

Entrega del laboratorio basada en la [guía del clúster](https://github.com/isaca0315/docker-cluster-redes/blob/main/docs/guia-cluster.md).

## Estado

La red plana y las siete comprobaciones de segmentación tienen resultados registrados. La entrega también documenta los fallos encontrados. Siguen pendientes la incorporación y evidencia de un worker Ready, la recuperación/verificación actual de Portainer, las respuestas 200 del gateway autenticado y las capturas actuales de Portainer. Consulta [`docs/resultados.md`](docs/resultados.md) y [`evidencias/estado-sesion-2026-12-01.md`](evidencias/estado-sesion-2026-12-01.md).

## Archivos

- `docker-compose-network-planos.yml`: demostración web→db en una red compartida.
- `docker-compose-network.yml`: red `front`/`back` segmentada con DNS interno.
- `docker-compose-portainer.yml`: servicio de Portainer para Swarm.
- `infra/gateway/`: configuración nginx con Basic Auth.
- `docs/resultados.md`: resultados observados, fallos y pendientes.
- `evidencias/`: transcripción de terminal, estado de continuación y referencias visuales de Portainer.

Los archivos `.env`, `.htpasswd`, `gateway.pass`, llaves privadas e imágenes de VM se excluyen mediante `.gitignore`. No añadas secretos a la transcripción ni al informe.
