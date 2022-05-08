# **Интеграция Swagger в Django проект**

### Описание

Swagger — это технология, которая позволяет документировать REST-сервисы. Swagger поддерживает множество языков программирования и фреймворков. Также Swagger предоставляет UI для просмотра документации.

### Установка

Для начала установите drf-spectacular:
```
$ pip install drf-spectacular
```

Теперь нам необходимо изменить наш конфигурационный файл core/settings.py:
```
INSTALLED_APPS = [
    ...
    'drf_spectacular',
]


REST_FRAMEWORK = {
    ...
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}


SPECTACULAR_SETTINGS = {
    'TITLE': 'Ваш title, который будет виден на странице сваггера',
    'DESCRIPTION': 'Ваше описание',
    'VERSION': 'Ваша версия сайта',
    'SERVE_INCLUDE_SCHEMA': False,
}
```

Далее добавляем в файл core/urls.py:
```
...
from drf_spectacular.views import SpectacularAPIView, SpectacularRedocView, SpectacularSwaggerView

urlpatterns = [
    ...
    path('api/schema/', SpectacularAPIView.as_view(), name='schema'),
    path('api/schema/swagger-ui/', SpectacularSwaggerView.as_view(url_name='schema'), name='swagger-ui'),
    path('api/schema/redoc/', SpectacularRedocView.as_view(url_name='schema'), name='redoc'),
]
```

Попробуйте открыть документацию своего api в браузере: http://localhost:8000/api/schema/swagger-ui/

### Авторизация на swagger-ui
Чтобы авторизоваться по токену необходимо:
1. Получить токен:
Для этого вы должны написать свою точку входа для авторизации и получения токена в ответе. Далее отправляем на запрос на авторизацию через swagger с телом:
```
{
  "username": "admin",
  "password": "admin"
}
```
2. Копируем токен, далее нажимаем на кнопку Authorize. В открывшемся поле вставляем токен в таком виде:
```
Token ab7517278988581d0cf0a1af245ecc4000e22eff # У вас токен будет другой!!!
```
3. Нажимаем кнопку Authorize и все готово, вы авторизовались и теперь токен будет автоматически подставляться на странице swagger-ui в запросах

## Важно
Если у вас view для api написаны через наследование от **APIView**, то необходимо переписать их на наследование от **GenericAPIView** или **ModelViewSet**. Иначе при загрузке, swagger-ui не будет видеть параметры для автогенерации json при отправке api для изменения БД
Например:
```
from rest_framework.generics import GenericAPIView
from rest_framework.viewsets import ModelViewSet
from api.serializers import TestSerializer


class TestAPIView(GenericAPIView):
    serializer_class=TestSerializer
    ...

class TestViewSet(ModelViewSet):
    serializer_class=TestSerializer
    ...
```