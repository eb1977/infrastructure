# Docker
docker rm -vf $(docker ps -aq)
docker volume rm $(docker volume ls -q)
docker network prune

docker rmi -f $(docker images -aq)


docker-compose down --remove-orphans
docker-compose up