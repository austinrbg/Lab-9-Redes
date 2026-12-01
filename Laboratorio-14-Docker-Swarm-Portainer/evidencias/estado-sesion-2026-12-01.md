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

## Acción pendiente de usuario en Portainer

Portainer está `1/1`. Después de reiniciarlo, la página muestra `Please create the initial administrator user` y exige una contraseña de al menos 12 caracteres. No se ingresó ni se guardó una contraseña; la pestaña quedó abierta para que el usuario cree su cuenta. La ruta `/portainer/` redirige a `/timeout.html` mientras no se complete ese paso.
