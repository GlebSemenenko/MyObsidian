``` bash 
docker ps # список запущеных контейнеров
docker ps -a # список всех контейнеров
docker images # список образов

docker inspect <container_id>

docker pull <image> # скачивание образа

docker run<image> # запуск контейнера, если образ не скачан, то скачает автоматически
docker run --rm <image> # запуск контейнера и удаление после остановки

docker stop <image> # остановить контейнер 
docker stop $(docker ps -aq) # остановить все контейнеры 

docker rm <container-id> # удаление контейнера 
docker rm $(docker ps -aq) # удаление всех контейнеров

docker rmi <image_id> # удаление образа 
docker rmi $(docker images -q) # удаление всех образов
docker rmi -f $(docker images -q) # принудительное удаление 

docker network ls # список сетей

docker -- version # версия докер (проверяем что корректно установлен)
```
