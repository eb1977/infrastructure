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
docker-compose up postgres kafka kowl geo discount notification basket backoffice
```

Уничтожить:
```
docker-compose down --remove-orphans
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