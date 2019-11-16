### Ubuntu 18.04.3 LTS

### Первоначальная настройка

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

Теперь, если мы выйдем и войдем под пользователем **username**, то мы не сможем выполнить ни одной команды с правами супер-пользователя (sudo), кроме **su**.

~~~
exit
~~~

На своем компьютере генерируем ключи, если их нет:  
**Linux:**
~~~
ssh-keygen -t rsa
~~~
**~/.ssh/id_rsa.pub** - публичный ключ

На **Windows** можно использовать **PuTTYgen**, которое устанавливается вместе с **PuTTY** ([https://www.putty.org/](https://www.putty.org/)).
Выберите тип ключа **SSH2-RSA** и нажмите **Generate**.
После генерации ввести секретную фразу и сохранить файлы приватного и публичного ключей.

~~~
ssh username@111.222.333.444
~~~

Добавляем свой публичный ssh-ключ:

~~~
mkdir .ssh
~~~
~~~
echo "ssh-rsa AAAAB3NzaC1yc2EAAAAD....." > ~/.ssh/authorized_key
~~~

Теперь, если выйти и снова войти под пользователем **username**, то запроса пароля не будет. Запрос на ввод пароля будет только после ввода команды **su** - стать супер-пользователем.

Cтать супер-пользователем, используя свой пароль:
~~~
sudo su -
~~~
"-" - установить переменные окружения именно пользователя root.

Теперь можно отключить вход по паролю и вход под пользователем **root**:
~~~
nano /etc/ssh/sshd_config
~~~
Раскомментировать строчки:
~~~
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication no
~~~
Обратите внимание, что в строке "PasswordAuthentication" нужно поставить "no" (по умолчанию - yes).

В строке "PermitRootLogin" меняем значение на "no":
~~~
PermitRootLogin no
~~~
Нажимаем клавиши **"Ctrl+x"** и затем клавишу **"y"** (подтвердить изменения).

Перезапустим sshd:
~~~
/etc/init.d/ssh restart
~~~

### Установка файрвола

~~~
apt install ufw
~~~
Проверим состояние:
~~~
ufw app list
~~~
Вы должны увидеть что-то вроде:
~~~
Available applications:
  Nginx Full
  Nginx HTTP
  Nginx HTTPS
  OpenSSH
~~~
Разрешить SSH соединения:
~~~
ufw allow OpenSSH
~~~

Включить файрвол:
~~~
ufw enable
~~~
Проверить статус:
~~~
ufw status
~~~

### Установка Nginx

~~~
apt install nginx
~~~

Разрешить трафик:
~~~
ufw allow 'Nginx HTTP'
~~~
~~~
ufw allow 'Nginx HTTPS'
~~~
Проверить статус:
~~~
ufw status
~~~

### Установка PHP 7.3



