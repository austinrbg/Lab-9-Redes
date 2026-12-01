# Estado al continuar la entrega — 2026-12-01

Esta nota complementa la transcripción de ejecución previa; no sustituye sus
salidas ni declara como exitosas pruebas que no se repitieron.

- La sesión de Codex no pudo usar Docker: los comandos `docker node ls`, `docker stack services portainer` y `docker compose ... ps` devolvieron `permission denied` al conectar a `/var/run/docker.sock`.
- En `http://127.0.0.1:9001`, Portainer mostró `Your Portainer instance timed out for security purposes` y `Unable to retrieve server settings and status`.
- La información previa de esta entrega confirma un único nodo, `cachy-pc`. El worker de dos nodos no está comprobado.
- La IP observada del host es `192.168.40.26`; Swarm conserva el valor obsoleto `192.168.1.10`.
- El historial terminal del gateway termina en `401` sin credenciales y `500` con credenciales, para la aplicación y Portainer. Una modificación posterior de `nginx.conf` aún necesita pruebas.
- La consulta de `origin` no pudo resolver `github.com` en esta sesión. No fue posible comprobar la rama remota ni subir cambios durante esta ejecución.

Las capturas `referencia-*.png` de `evidencias/portainer/` proceden de las
capturas de la guía del repositorio fuente. Se incluyen como referencias
visuales identificadas, no como evidencia de estado del host `cachy-pc`.

## Reinicio de Portainer

Tras ejecutar `docker service update --force portainer_portainer` en el manager,
Swarm informó que el servicio convergió. La verificación mostró `1/1` y la tarea
actual en estado `Running`. Al abrir `http://127.0.0.1:9001`, Portainer volvió a
mostrar el formulario de inicio de sesión en vez del mensaje de timeout. El
volumen `portainer_portainer_data` se conservó.

## Validación repetida

La validación posterior confirmó las siete pruebas de segmentación, la red plana
(web→db), el recorrido web→api y la conexión api→db. nginx registró 401 sin
credenciales y 200 para solicitudes autenticadas a la app y `/api/health`; la
ruta `/portainer/` respondió 307. El detalle está en
[`validacion-final-2026-12-01.md`](validacion-final-2026-12-01.md).

Sigue faltando un segundo nodo. `docker node ls` solo muestra `cachy-pc`, y
`docker node inspect self` confirma `192.168.1.10` como dirección anunciada,
mientras la IP actual del host es `192.168.40.26`. No hay otro Linux/VM
proporcionado. No reinicialicé el Swarm existente porque mantiene otros servicios
activos.

## Inicialización de Portainer completada

El usuario creó el administrador inicial en la página de Portainer. El asistente mostró que faltaba conectar un entorno; el entorno existente `primary` ya estaba configurado en la lista. Durante la prueba se añadió una entrada `Swarm local`, se comprobó que Portainer la creara y luego se retiró esa entrada duplicada. Quedó `primary` como entorno configurado. El volumen persistente del servicio se conservó; no se documentó ni compartió la contraseña.

No se pudo guardar una captura auténtica de los paneles de Portainer en esta continuación porque la herramienta de navegador local quedó deshabilitada por la configuración de Work. Las imágenes `referencia-*.png` siguen etiquetadas como referencias de la guía.
