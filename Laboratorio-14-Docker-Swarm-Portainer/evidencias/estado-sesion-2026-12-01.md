# Continuación y estado final — 2026-12-01

Esta nota actualiza el estado heredado al cambiar de chat. La entrega permanece
exclusivamente en `Lab-9-Redes/Laboratorio-14-Docker-Swarm-Portainer/`.

- Se inició una VM Debian 13 en QEMU y se instaló Docker Engine `29.10.1`.
- `docker node ls` confirma `cachy-pc` como manager `Leader` y `lab14-worker`
  como worker; ambos aparecen `Ready` y `Active`.
- El manager conserva la dirección anunciada `192.168.1.10`, obsoleta frente a
  la IP actual `192.168.40.26`. La VM se unió usando el endpoint NAT QEMU
  `10.0.2.2:2377` y una regla nftables temporal dentro de la VM.
- Portainer permanece `1/1`, el agente global está `2/2` y se conservó el
  volumen `portainer_portainer_data`. El usuario creó la cuenta administradora
  inicial; el entorno `primary` sigue disponible.
- La red plana confirma el acceso web→DB. En la segmentada pasaron las siete
  comprobaciones de la guía; `back` es interna y PostgreSQL no publica puertos.
- Nginx registró `401` sin autenticación y `200` autenticado para la app, la app
  local y Portainer. La clave local del gateway se rotó y quedó fuera de Git.
- No hay capturas actuales de Portainer: la automatización del navegador local
  está deshabilitada por la configuración de Work. Las imágenes presentes son
  referencias de la guía y están identificadas como tales.

Los resultados detallados y límites de esta ejecución están en
[`validacion-final-2026-12-01.md`](validacion-final-2026-12-01.md) y
[`../docs/resultados.md`](../docs/resultados.md).
