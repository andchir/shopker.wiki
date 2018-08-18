Для оптимизации JS и CSS файлов используется [Assetic Bundle](https://symfony.com/doc/3.3/frontend/assetic/asset_management.html) с фильтрами.

Пример использования для CSS:
~~~
{% block stylesheets -%}
    {% stylesheets
        'shk-app/node_modules/bootstrap/dist/css/bootstrap.min.css'
        'shk-app/node_modules/nouislider/distribute/nouislider.min.css'
        'shk-app/css/icomoon/style.css'
        'shk-app/css/styles.css'
        filter='minifycsscompressor'
        output='css/app.min.css'%}{% endstylesheets %}
    <link href="{{ asset('css/app.min.css') }}" rel="stylesheet">
{% endblock %}
~~~
Здесь используется фильтр "minifycsscompressor". CSS объединяется, сжимается и сохраняется в один файл, путь к которому указывается в параметре "output".



Дополнительные материалы
------------------------
- [How to Use Assetic for Asset Management](https://symfony.com/doc/3.3/frontend/assetic/asset_management.html)

