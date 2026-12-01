FROM debian:12-slim

ARG DOCKERHUB_USER=druemol2312
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      apache2 libapache2-mod-php php php-mysql \
      mariadb-server qrencode \
 && rm -rf /var/lib/apt/lists/* \
 && rm -f /var/www/html/index.html

COPY www/ /var/www/html/
COPY init.sql /docker-entrypoint-initdb.d/init.sql
COPY entrypoint.sh /entrypoint.sh

# Genera el QR en build apuntando a tu perfil de Docker Hub
RUN echo -n "https://hub.docker.com/u/${DOCKERHUB_USER}" > /var/www/html/dockerhub_url.txt \
 && qrencode -s 10 -m 2 -o /var/www/html/qr.png "https://hub.docker.com/u/${DOCKERHUB_USER}" \
 && chmod +x /entrypoint.sh \
 && chown -R www-data:www-data /var/www/html

VOLUME /var/lib/mysql
EXPOSE 80
ENTRYPOINT ["/entrypoint.sh"]
