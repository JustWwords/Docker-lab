# Лабораторная работа № 3. Docker

## Задача 1. Образ Nginx

Созданы [Dockerfile](Dockerfile) на основе `nginx:1.21.1` и страница [index.html](index.html). Образ `justwww/custom-nginx:1.0.0` подготовлен для публикации. Образ custom-nginx  был загружен на Docker Hub.

```bash
sudo docker build -t justwww/custom-nginx:1.0.0 .
sudo docker login -u justwww
sudo docker push justwww/custom-nginx:1.0.0
```

[Репозиторий Docker Hub](https://hub.docker.com/repository/docker/justwww/custom-nginx)

## Задача 2. Запуск и проверка

Контейнер `custom-nginx-t2` запущен, проверены журнал и HTML-страница. На скриншоте опубликован порт `127.0.0.1:8081`.

![Проверка контейнера и журнала](<Screenshots/date and other.png>)

![Ответ страницы](<Screenshots/curl check 80 81.png>)

## Задача 3. Изменение Nginx

После перезапуска контейнера конфигурация Nginx изменена: вместо порта `80` используется `81`. На `80` соединение отклонялось, на `81` страница отвечала. Публикация порта хоста продолжала вести на `80`, поэтому доступ через неё не работал.

![Изменение конфигурации и проверка портов](<Screenshots/3.png>)

## Задача 4. Общая папка

Контейнеры CentOS и Debian подключены к общей папке хоста `/data`. Файлы, созданные из обоих контейнеров и на хосте, доступны в Debian.

![Проверка общей папки](<Screenshots/4.png>)

## Задача 5. Compose, Registry и Portainer

При наличии `compose.yaml` и `docker-compose.yaml` команда Compose выбрала `compose.yaml` и запустила Portainer.

![Запуск Portainer](<Screenshots/docker compose test.png>)

После удаления `compose.yaml` Compose выбрал оставшийся манифест Registry. Запуск не удался: порт `5000` уже занят. Появилось предупреждение об orphan-контейнере Portainer; Docker предложил `--remove-orphans`. Затем выполнен `docker compose down`.

![Ошибка Registry и остановка Compose](<Screenshots/docker compose error.png>)

![Параметры контейнера из Docker Inspect](<Screenshots/Inspect Config.png>)

Текущий [docker-compose.yaml](docker-compose.yaml) запускает `registry:2` на порту `5000`.