# Proyecto Docker: Apache + PHP + SSL

Este proyecto despliega un contenedor con Apache y PHP configurado con HTTPS.

## Estructura
- Dockerfile: Receta de la imagen.
- web1/: Carpeta con el código web y certificados.

## Instrucciones
1. Construir la imagen:
   docker build -t mi-apache:1 .

2. Arrancar el contenedor:
   docker run -d -p 80:80 -p 443:443 --name contenedor-web mi-apache:1

## Accesos
- Web HTTP: http://localhost
- Web HTTPS: https://localhost
- Info PHP: http://localhost/info.php
