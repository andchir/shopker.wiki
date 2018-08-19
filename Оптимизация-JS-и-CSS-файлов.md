Для оптимизации JS и CSS файлов используется [Assetic Bundle](https://symfony.com/doc/3.3/frontend/assetic/asset_management.html) с фильтрами.

Пример использования для CSS:
~~~
{% stylesheets
    'shk-app/node_modules/bootstrap/dist/css/bootstrap.min.css'
    'shk-app/node_modules/nouislider/distribute/nouislider.min.css'
    'shk-app/css/icomoon/style.css'
    'shk-app/css/styles.css'
    filter='minifycsscompressor'
    output='css/app.min.css'
%}
    <link href="{{ asset_url }}" rel="stylesheet">
{% endstylesheets %}
~~~
Здесь используется фильтр "minifycsscompressor". CSS объединяется, сжимается и сохраняется в один файл, путь к которому указывается в параметре "output".

Пример использования для JS:
~~~
{% javascripts
    'shk-app/node_modules/jquery/dist/jquery.min.js'
    'shk-app/node_modules/popper.js/dist/umd/popper.min.js'
    'shk-app/node_modules/bootstrap/dist/js/bootstrap.min.js'
    'shk-app/node_modules/wnumb/wNumb.js'
    'shk-app/node_modules/nouislider/distribute/nouislider.min.js'
    'shk-app/js/shopkeeper.js'
    filter='jsmin'
    output='js/app.min.js'
%}
    <script src="{{ asset_url }}"></script>
{% endjavascripts %}
~~~

Для сохранения/обновления оптимизированных файлов нужно использовать команду:
~~~
php bin/console assetic:dump --env=prod --no-debug
~~~

Автоматическое обновление JS/CSS при изменении:
~~~
php bin/console assetic:watch
~~~

В режиме разработки (environment=dev) каждый файл сохраняется отдельно, поэтому разработчик имеет возможность отладки.

Дополнительные материалы
------------------------
- [How to Use Assetic for Asset Management](https://symfony.com/doc/3.3/frontend/assetic/asset_management.html)

