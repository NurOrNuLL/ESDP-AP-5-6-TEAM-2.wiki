# Django и Celery. Установка
### Вступление
* Зачем проекту Django нужен **Celery**
>Celery может помочь запускать задачи в рабочем процессе вместо web-процесса, поэтому в web-процессе мы можем немедленно вернуть HTTP-ответ (даже если задача worker process все еще выполняется) нашему пользователю, цикл запроса не будет заблокирован, и пользовательский интерфейс будет отзывчивым

* **Redis**
>Брокер сообщений - это хранилище, которое взаимодействует как транспорт между производителем и потребителем.
Бэкэнд результатов - это хранилище, в котором сохраняется информация о результатах и ​​ошибках или задача Celery.
Redis рекомендуется как брокер для celery.

* **Flower**
> может позволить нам отслеживать Celery на удобной для пользовательского интерфейса веб-странице, потому что это может помочь нам лучше понять более подробную информацию о Celery, поэтому я решил поговорить об этом, прежде чем углубляться в дальнейшие исследования.

### Как настроить celery, redis, flower

1. Celery
``` pip install celery```
* В корневой папке настроек Django (например: она называется **core**) в вашем проекте создаете файл **celery.py** и туда записываете настройки описанные ниже
```
import os

from celery import Celery

# Set the default Django settings module for the 'celery' program.
os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'core.settings')

app = Celery('core')

# Using a string here means the worker doesn't have to serialize
# the configuration object to child processes.
# - namespace='CELERY' means all celery-related configuration keys
#   should have a `CELERY_` prefix.
app.config_from_object('django.conf:settings', namespace='CELERY')

# Load task modules from all registered Django apps.
app.autodiscover_tasks()


@app.task(bind=True)
def debug_task(self):
    print(f'Request: {self.request!r}')
```

* В той же папке в файле **__init__.py** записываем следующие настройки :
```
# This will make sure the app is always imported when
# Django starts so that shared_task will use this app.
from .celery import app as celery_app

__all__ = ('celery_app',)
```

* В core/settings.py для того чтобы иметь возможность запускать проект можем записать дополнительные настройки

```
REDIS_HOST = '0.0.0.0'
REDIS_PORT = '6379'
CELERY_BROKER_URL = 'redis://' + REDIS_HOST + ':' + REDIS_PORT + '/0'
CELERY_BROKER_TRANSPORT_OPTIONS = {'visibility_timeout': 3600}
CELERY_RESULT_BACKEND = 'redis://' + REDIS_HOST + ":" + REDIS_PORT + '/0'
CELERY_ACCEPT_CONTENT = ['application/json']
CELERY_TASK_SERIALIZER = 'json'
CELERY_RESULT_SERIALIZER = 'json'
```

2. Redis

```pip install redis```

