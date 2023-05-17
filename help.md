# Docker compose
docker-compose down --remove-orphans
docker-compose up

//base
docker-compose down --remove-orphans
docker-compose up rabbitmq postgres

//api gateway and services
docker-compose down --remove-orphans
docker-compose up rabbitmq postgres krakend basket delivery
