# О проекте
**Docker Compose** — это инструментальное средство, входящее в состав Docker. Оно предназначено для решения задач, связанных с развёртыванием проектов.
Технология Docker Compose, если описывать её упрощённо, позволяет, с помощью одной команды, запускать множество контейнеров.
В самом Docket Container мы можем запустить что угодно: микросервис, базу данных, брокер сообщений.

Данный проект позволяет запустить следующие сервисы:

- PostgreSQL
- Kafka
- [Kowl](http://localhost:8087)
- [Geo](http://localhost:8084)
- [Discount](http://localhost:8083)
- [Notification](http://localhost:8085)
- [Basket](http://localhost:8081)
- [Backoffice](http://localhost:8086)

# Команды

#### Поднять только инфраструктуру

Cоздать:
```
docker-compose up postgres kafka kowl
```

Уничтожить:
```
docker-compose down --remove-orphans
```

#### Поднять инфраструктуру и все сервисы кроме Delivery

Cоздать:
```
<!-- docker-compose up postgres kafka kowl geo discount notification backoffice -->
docker-compose up postgres kafka kowl geo discount notification backoffice basket
```

Уничтожить:
```
docker-compose down --remove-orphans
```

#### Полная очистка всех Docker Container/Image/Volume

Используется в крайнем случае, если Docker закешировал слои. Иногда так бывает, что был сделан фикс, вы запускаете проект, но ошибка не уходит. Возможно это связано с кешированием слоев, поэтому вам нужно сделать полную очистку.
```
docker rm -vf $(docker ps -aq)
docker volume rm $(docker volume ls -q)
docker rmi -f $(docker images -aq)
```

# Управление

#### Kafka 

Admin Panel (kowl) - http://localhost:8087

#### Postgres

Для подключения используйте [PgAdmin](https://www.pgadmin.org/) или аналоги

Реквизиты:
```
Server: localhost
Port: 5432
Username: username
Password: secret
```

![Postgres](/assets/images/postgres.png)