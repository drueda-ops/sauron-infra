FROM debian:12-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends php-cli \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html
COPY index.php .

EXPOSE 8080
# Servidor web integrado de PHP (suficiente para pruebas)
CMD ["php", "-S", "0.0.0.0:8080", "-t", "/var/www/html"]
