# Команды

#### Поднять только инфраструктуру

`docker-compose up postgres kafka kowl` - создать

`docker-compose down --remove-orphans` - уничтожить

#### Поднять инфраструктуру и все сервисы кроме Delivery

`docker-compose up postgres kafka kowl geo discount notification basket backoffice` - создать

`docker-compose down --remove-orphans` - уничтожить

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