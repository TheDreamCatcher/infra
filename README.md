# infra
Local &amp; prod infrastructure via Docker + Nginx reverse proxy

## Installing

```bash
git clone git@github.com:TheDreamCatcher/infra.git
```

```bash
cd infra
```

## Example
Start web-server
```bash
docker-compose up -d
```

Start project
```bash
docker-compose -f ./examples/php-pure/docker-compose.yml up -d --build
```

Add nginx config
- Copy ./nginx/conf.d/service-name.conf.example -> ./nginx/conf.d/pure-php.conf
- Replace template data SERVICE_NAME / DOMAIN / PORT

Reload web-server config
```bash
docker exec infra-web-server nginx -s reload
```

Add info to .hosts file
```bash
127.0.0.1 php-pure.local
```
