# 1. Imagen base: Debian vacía
FROM debian:latest

# 2. Actualizar e instalar Apache, PHP y librerías necesarias
RUN apt-get update && apt-get install -y \
    apache2 \
    php \
    libapache2-mod-php \
    nano \
    net-tools

# 3. Habilitar SSL en Apache (el candado)
RUN a2enmod ssl

# 4. Copiar nuestra web (igual que antes)
RUN mkdir -p /var/www/html/web1/public_html
COPY web1/public_html /var/www/html/web1/public_html

# 5. Copiar certificados (igual que antes)
COPY web1/tls/certs/ca_web1.crt /etc/ssl/certs/
COPY web1/tls/private/ca_web1.key /etc/ssl/private/

# 6. Copiar configuración del sitio
COPY web1/web1.com.conf /etc/apache2/sites-available/
RUN a2ensite web1.com.conf

# 7. Exponer puertos
EXPOSE 80 443

# 8. ¡IMPORTANTE! Arrancar Apache en primer plano
# (Esto es obligatorio en Debian o el contenedor se apaga al instante)
CMD ["apache2ctl", "-D", "FOREGROUND"]
