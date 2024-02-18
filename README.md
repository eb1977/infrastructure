Инфраструктура
====

## Инфраструктурные системы

- Postgres
- RabbitMq

## Сервисы

- Discount

## Команды

**Поднять только инфраструктуру**

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up rabbitmq postgres` - создать

**Поднять инфраструктуру + сервисы**

`docker-compose down --remove-orphans` - уничтожить

`docker-compose up` - создать
