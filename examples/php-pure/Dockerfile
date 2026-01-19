FROM php:8.5-cli-alpine
WORKDIR /var/www/html
COPY index.php ./
EXPOSE 80
CMD ["php", "-S", "0.0.0.0:80", "-t", "/var/www/html"]
