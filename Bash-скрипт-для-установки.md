Bash скрипт для установки приложения на сервере через [Composer](https://getcomposer.org/).

Создать файл "shk4-install.sh" с таким содержимым:
~~~
#!/bin/bash

DIR=$(pwd)
DOWNLOAD_PATH=https://github.com/andchir/shopkeeper4/archive/
DOWNLOAD_FILENAME=v1.0beta12.tar.gz
OWNER_GROUP=www-data
OWNER_USER=www-data

echo ""
echo -e "\e[94m\e[1m=== SHOPKEEPER 4 INSTALLER ===\e[0m"
echo ""
read -n1 -r -p "Press ENTER to continue..." key
echo ""

if [ "$key" = '' ]; then

    echo -e "\e[2m...Downloading archive...\e[0m"
    echo ""
    
    wget $DOWNLOAD_PATH$DOWNLOAD_FILENAME >> $DIR/shk4-install.log 2>> $DIR/shk4-install.log
    
    if [ $? == 0 ]
    then
        echo -e "\e[32mDownloaded Successfully.\e[0m"
        echo ""
    else
        echo -e "\e[31mERROR: Unable to download archive file\e[0m"
        echo ""
        exit 1
    fi
    
    mkdir $DIR/package
    
    echo -e "\e[2m...Unpacking the archive into the current directory...\e[0m"
    echo ""
    
    tar -C $DIR -zxvf $DOWNLOAD_FILENAME --strip-components 1 >> $DIR/shk4-install.log 2>> $DIR/shk4-install.log
    if [ $? == 0 ]
    then
        echo -e "\e[32mUnpacked successfully.\e[0m"
        echo ""
    else
        echo -e "\e[31mERROR: Unable to unpack the archive file.\e[0m"
        echo ""
        exit 1
    fi
    
    touch $DIR/app/config/settings.yml
    
    sudo chown -R $OWNER_USER:$OWNER_GROUP $DIR
    sudo chmod -R 775 $DIR
    
    echo -e "\e[2m...Running \"composer install\" for dependencies installation...\e[0m"
    echo ""
    
    sleep 2s
    
    composer install

else
    echo ""
    echo -e "\e[31mCANCELED"
    echo ""
fi

~~~

Загрузить файл на сервер в папку, в которой Вы хотите установить приложение.

Установить права на исполнение: ``sudo chmod +x shk4-install.sh``.

Запустить скрипт: ``./shk4-install.sh``.