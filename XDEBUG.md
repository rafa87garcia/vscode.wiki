# Xdebug con DDEV en ubuntu.

Crear archivo .ddev/php/xdebug_client_port.ini con el contenido

`[PHP]`
`xdebug.mode=debug`
`xdebug.start_with_request=trigger`
`xdebug.client_port=9003`