# infra
Local infrastructure via Docker + Nginx reverse proxy + Mysql + Mongo + Redis 

## Installing

```bash
git clone git@gitlab.com:r1team/d2c/infra/local-dev.git
```

```bash
cd local-dev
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

Перезагрузить web-server config
```bash
docker exec infra-web-server nginx -s reload
```

Добавить в .hosts
```bash
127.0.0.1 gateway-r1.localhost
```

## Mysql
Креды для сервисов
```bash
Host: infra-mysql
Port: 3306
User: root
Password: root
```

Каждый сервис сам ответственнен, чтобы заводить себе базу

```mysql
CREATE DATABASE IF NOT EXISTS my_service;
```