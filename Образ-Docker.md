Вы можете скачать готовый образ с установленным Web-сервером и готовым приложением. Для этого:

1. Скачайте образ [Docker](http://xsolla.antkaz.ru/xsolla.tar.gz)
2. Загрузите образ из архива:

	```sh
	$ docker load < xsolla.tar.gz
	```
3. Запустите образ:

	```sh
	$ docker run -itd -h $name --name $name -p 80:80 -p 443:443 xsolla:test
	```
	- $name -- имя хоста
	- -h $name -- назначаемый хост в контейнере
	- --name $name -- имя контейнера (docker ps --all, столбец NAMES)
	- -p 22:22 [-p NN:NN, ...] -- проброс портов с хоста(22) в контейнер(22)
	- xsolla:test -- имя образа 
4. Выполните команды для запуска Web-сервера и сервера базы данных

	```sh
	$ docker exec -it $name /etc/init.d/apache2 start
	$ docker exec -it $name /etc/init.d/mysql start
	```