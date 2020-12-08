## Дедок

Дедок читает документы в различных форматах (doc, docx, odt, csv, и других) и извлекает из них
- Метаинформацию
- Текст документа + то как текст написан (жирность, курсив, размер шрифта)
- Логическую структуру (опционально). 

 Дедок предпочитает чтобы с ним общались через rest-api, но может работать и через python. 

### Установка

Дедок можно запустить в контейнере так и без него. 

#### Запуск в контейнере

1. Убедитесь что у вас установлен [docker](https://docs.docker.com/engine/install/)
2. Скачайте проект 
```shell
git clone https://gitlab.at.ispras.ru/Ilya/dedoc_project.git

cd dedoc_project/
```
3. Соберите контейнер и запустите. 
```shell
docker build . -t dedoc_container
docker run -p 1231:1231 --rm dedoc_container:latest python3.5 /dedoc/main.py
```
После запуска можно проверить что Дедок запустился. Для этого можно открыть [localhost:1231](localhost:1231) и прочитать онлайн-документацию. Если Дедок запущен, то формат возвращаемых данных можно посмотреть [тут](http://localhost:1231/static_file?fname=html_eng/format_description.html).
 #### Запуск не в контейнере

Мы тестировали Дедок на ubuntu 18 и python3.5. Проще всего будет посмотреть Dockerfile и установить аналогичным образом. 

#### Проверка работоспособности

Мы запустили dedoc и хотим проверить, что он работает. Для этого 
- перейдите http://localhost:1231
- Нажмите Supported Formats (внизу страницы)
- Нажмите на любой result in html 
- Должен прийти результат, похожий на такой:![](https://downloader.disk.yandex.ru/preview/905c8cd2cdea6ef06618e6cf1d677a1cc9bfe9d09dba48e70913973b66d88564/5fcfddf9/E0NxBcyOPNydaD2OidQ1qDQQsnSAz4UFgcMVoHumN1Tx2hoIHkFjlSzc1dUOLD5fBc5RXP1Ha0TdTRfJ-xSzkA%3D%3D?uid=0&filename=dedoc_table.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&owner_uid=0&tknv=v2&size=2048x2048)

#### Отправляем свой документ через rest API

Приведём пример с python + requests. 

```python
import json
import os

import requests

"""specify file name and directory"""
directory_path = "..."
file_name = "..."

file_path = os.path.join(directory_path, file_name)

with open(file_path, 'rb') as file:
    
    files = {'file': (file_name, file)}
    """put additional parameter to data dict, you may look to the online docs for additional parameters"""
    data = {}
    """send request and get response"""
    response = requests.post("http://localhost:1231/upload", files=files, data=data)

    """Check if everything is OK"""
    if response.status_code != 200:
        raise Exception("Fail to parse file {}".format(response.status_code))
    """parse result from json """
    result = json.loads(response.content.decode())
```