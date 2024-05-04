# Команды

#### Поднять только инфраструктуру

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up postgres kafka kowl` - создать

#### Поднять инфраструктуру и все сервисы кроме Delivery

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up postgres kafka kowl geo discount notification basket backoffice` - создать

# Управление
Kafka Admin Panel (kowl) - http://localhost:8087

#### Postgres
Используйте PgAdmin или аналоги:
![Postgres](/assets/images/postgres.png)