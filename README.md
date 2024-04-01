# Команды

#### Поднять только инфраструктуру

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up kafka kowl postgres` - создать

#### Поднять инфраструктуру + вспомогательные сервисы

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up postgres rabbitmq geo discount notification basket backoffice` - создать

#### Поднять инфраструктуру + все сервисы

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up` - создать

# Управление
#### RabbitMQ
Admin Panel - http://localhost:15672/#/

#### Postgres
Используйте PgAdmin:

![Postgres](/assets/images/postgres.png)

