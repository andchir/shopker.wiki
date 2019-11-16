### Ubuntu 18.04.3 LTS

Войти на сервер по SSH:
~~~
ssh root@111.222.333.444
~~~
111.222.333.444 - пример IP-адреса сервера

Посмотреть список доступных локалей:
~~~
locale -a | grep ru
~~~
Сгенерировать русскую локаль:
~~~
locale-gen ru_RU.UTF-8
~~~

Обновить пакеты:
~~~
apt update && apt upgrade
~~~

Выбрать часовой пояс:
~~~
dpkg-reconfigure tzdata
~~~

Установить пакеты, которые пригодятся:
~~~
apt install software-properties-common wget nano unzip
~~~

### Добавляем нового супер-пользователя

~~~
adduser username
~~~
~~~
echo "username $(hostname)=(root) PASSWD: $(which su)" >> /etc/sudoers
~~~


