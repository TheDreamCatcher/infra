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

## Mongo
Креды для сервисов
```bash
Host: infra-mongo
Port: 27017
User: root
Password: root
```

Если нужен дамп сервиса, можно через lens прокинуть порт
```bash
mongodump \
  --uri="mongodb://web-dev:qwerty123@172.26.0.1:27018/web_static_content" \
  --out ./web_static_content.dump
```

```bash
& "C:\Program Files\MongoDB\Tools\100\bin\mongorestore.exe" `
  --host localhost `
  --port 27017 `
  --username root `
  --password root `
  --drop `
  "C:\Users\thedr\Desktop\web_static_content.dump"
```




Каждый сервис сам ответственнен, чтобы заводить себе базу

## Redis
Креды для сервисов
```bash
Host: infra-redis
Port: 6379
User: root
Password: root
```
