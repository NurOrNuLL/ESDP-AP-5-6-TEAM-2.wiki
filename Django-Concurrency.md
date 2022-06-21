https://github.com/saxix/django-concurrency
# Django Concurrency

### Описание
Django Concurrency — это библиотека реализующая оптимистичную блокировки для Django.

Некоторые причины, по которым Вы можете захотеть использовать библиотеку django-concurrency:

Не позволяет пользователям выполнять одновременное редактирование в Django как из пользовательского интерфейса, так и из команды django.
Обеспечение консистентности данных при параллельных запросах на их изменение.
Легко добавить к существующим моделям (просто добавьте [VersionField](https://django-concurrency.readthedocs.io/en/latest/fields.html#concurrency-fields-versionfield)).
Можно добавить с помощью внутренних моделей Django (например, auth.User или auth.Group).
Обрабатывает http-сообщение и стандартный код Python (например, команды управления django).
Предоставляет набор тестов.
Может обрабатывать внешние обновления.

### Как это работает
django-concurrency работает путём добавления concurrency.fields.VersionField к каждой модели. Каждый раз при сохранении записи, номер версии изменяется (используемый алгоритм зависит от реализации используемого concurrency.fields (см. [Fields](https://django-concurrency.readthedocs.io/en/latest/fields.html#fields)).

```
from django.db import models
from concurrency.fields import IntegerVersionField

class ConcurrentModel( models.Model ):
    version = IntegerVersionField( )
    name = models.CharField(max_length=100)
```

Каждое обновление преобразуется в следующий SQL, например:
```
UPDATE mymodel SET version=NEW_VERSION, ... WHERE id = PK AND version = VERSION_NUMBER
```


### Установка
Установите с помощью pip, включая любые дополнительные пакеты, которые вы хотите...

```
pip install django-concurrency
pip install markdown       # Markdown support for the browsable API.
pip install django-filter  # Filtering support
```
...или клонируйте проект с github.
```
git clone https://github.com/encode/django-rest-framework
```
Добавьте 'rest_framework' в свою INSTALLED_APPS настройку.
```
INSTALLED_APPS = [
    ...
    'rest_framework',
]
```
Если вы собираетесь использовать доступный для просмотра API, вы, вероятно, также захотите добавить представления входа в систему и выхода из системы REST. Добавьте следующее в корневой urls.pyфайл.
```
urlpatterns = [
    ...
    path('api-auth/', include('rest_framework.urls'))
]
```
Обратите внимание, что URL-адрес может быть любым.
### Пример
Давайте рассмотрим краткий пример использования среды REST для создания простого API на основе модели.

Мы создадим API для чтения и записи для доступа к информации о пользователях нашего проекта.

Любые глобальные настройки API-интерфейса REST framework хранятся в одном словаре конфигурации с именем REST_FRAMEWORK. Начните с добавления следующего в ваш settings.pyмодуль:
```
REST_FRAMEWORK = {
    # Use Django's standard `django.contrib.auth` permissions,
    # or allow read-only access for unauthenticated users.
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.DjangoModelPermissionsOrAnonReadOnly'
    ]
}
```
Не забудьте убедиться, что вы также добавили rest_frameworkв свой файл INSTALLED_APPS.

Теперь мы готовы создать наш API. Вот корневой urls.pyмодуль нашего проекта:
```
from django.urls import path, include
from django.contrib.auth.models import User
from rest_framework import routers, serializers, viewsets

# Serializers define the API representation.
class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ['url', 'username', 'email', 'is_staff']

# ViewSets define the view behavior.
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer

# Routers provide an easy way of automatically determining the URL conf.
router = routers.DefaultRouter()
router.register(r'users', UserViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLs for the browsable API.
urlpatterns = [
    path('', include(router.urls)),
    path('api-auth/', include('rest_framework.urls', namespace='rest_framework'))
]
```
Теперь вы можете открыть API в своем браузере по адресу http://127.0.0.1:8000/ и просмотреть новый «пользовательский» API. Если вы используете элемент управления входом в систему в правом верхнем углу, вы также сможете добавлять, создавать и удалять пользователей из системы.

