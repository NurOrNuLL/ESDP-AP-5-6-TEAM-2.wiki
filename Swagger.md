# **Интеграция Swagger в Django проект**

### Описание

Swagger — это технология, которая позволяет документировать REST-сервисы. Swagger поддерживает множество языков программирования и фреймворков. Также Swagger предоставляет UI для просмотра документации.

### Установка

Для интеграции swagger, у вас должны быть установлены: **Python3, pip, virtualenv** и **drf-yasg** в виртуальное окружение. 

Для начала перейдем в проектную папку.
Далее в корне проекта создадим виртуальное окружение Python 3:
```
$ virtualenv -p python3 venv
```
или:
```
$ python3 -m virtualenv -p python3 venv
```
Если ни одна из приведённых команд не работает, убедитесь, что у вас корректно установлена библиотека virtualenv.

Далее активируем виртуальное окружение для установки пакетов внутри виртуального окружения:
```
$ source venv/bin/activate
```
или:
```
$ . venv/bin/activate
```
Для установки зависимостей из файла:
```
(venv) ...$ pip install -r requirements.txt
```
Также drf-yasg можно установить самостоятельно:
```
$ pip install drf-yasg
```
Далее добавляем в файл core/urls.py:
```
from drf_yasg.views import get_schema_view
from drf_yasg import openapi

schema_view = get_schema_view(
    openapi.Info(
        title="Snippets API",
        default_version='v1',
        description="Test description",
        terms_of_service="https://www.google.com/policies/terms/",
        contact=openapi.Contact(email="contact@snippets.local"),
        license=openapi.License(name="BSD License"),
    ),
    patterns=[path('api/', include('ваш url файл из приложения api')), ],
    public=True,
    permission_classes=(permissions.AllowAny,),
)

urlpatterns = [
    path(
        'swagger-ui/',
        TemplateView.as_view(
            template_name='swaggerui/swaggerui.html',
            extra_context={'schema_url': 'openapi-schema'}
        ),
        name='swagger-ui'),
    url(
        r'^swagger(?P<format>\.json|\.yaml)$',
        schema_view.without_ui(cache_timeout=0),
        name='schema-json'),
   ...
```

Для TemplateView нам понадобится создать шаблон в /templates/swaggerui/swaggerui.html:
```
<!DOCTYPE html>
<html>
  <head>
    <title>Swagger</title>
    <meta charset="utf-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" type="text/css" href="//unpkg.com/swagger-ui-dist@3/swagger-ui.css" />
  </head>
  <body>
    <div id="swagger-ui"></div>
    <script src="//unpkg.com/swagger-ui-dist@3/swagger-ui-bundle.js"></script>
    <script>
    const ui = SwaggerUIBundle({
        url: "{% url "schema-json" ".yaml" %}",
        dom_id: '#swagger-ui',
        presets: [
          SwaggerUIBundle.presets.apis,
          SwaggerUIBundle.SwaggerUIStandalonePreset
        ],
        layout: "BaseLayout",
        requestInterceptor: (request) => {
          request.headers['X-CSRFToken'] = "{{ csrf_token }}"
          return request;
        }
      })
    </script>
  </body>
</html>
```

Попробуйте открыть документацию своего api в браузере: http://localhost:8000/swagger-ui/

Более подробно с тестовым проектом https://habr.com/ru/company/otus/blog/583220/