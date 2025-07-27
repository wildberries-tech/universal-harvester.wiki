## Развёртывание приложения
Развёртывание можно осуществить двумя способами: просто запустить в подготовленном окружении front.py или использовать docker-контейнер.

### Обычный запуск
1. Клонируйте репозиторий.
2. Обеспечте окружение python (pip install -r requirements.txt).
3. Сгенерируйте master_key (с помощью ноутбука base64_json_object_creator.ipynb).
4. Определите используемую БД (с помощью ноутбука base64_json_object_creator.ipynb).
5. Сгенерируйте ключ nicegui storage (с помощью ноутбука base64_json_object_creator.ipynb).
6. Сформируйте строку запуска.
7. Запустите front.py со всеми необходимыми параметрами.
8. Интерактивно введите master_key.

### Docker контейнер
1. Клонируйте репозиторий.
2. Соберите под нужную архитектуру и доставьте docker контейнер на хост.
3. Сгенерируйте master_key (с помощью ноутбука base64_json_object_creator.ipynb).
4. Определите используемую БД (с помощью ноутбука base64_json_object_creator.ipynb).
5. Сгенерируйте ключ nicegui storage (с помощью ноутбука base64_json_object_creator.ipynb).
6. Сформируйте строку запуска.
7. Запустите контейнер -> front.py со всеми необходимыми параметрами.
8. Интерактивно введите master_key.

## Подготовка
Для работы работы Universal Harvester необходимы параметры **nicegui_storage_key_object** и **db_conf_object**. Они представляют собой зашифрованные на **master_key** блоки данных, которые можно подготовить с помощью jupyter ноутбука **base64_json_object_creator.ipynb**. Это сделано для того, чтобы чувствительные данные не попадали в системы журналирования хоста.

Следуйте шагам **base64_json_object_creator.ipynb** для получения **nicegui_storage_key_object** и **db_conf_object**.

## Запуск и параметры запуска
Для запуска необходимо подготовить строку запуска.

Параметры:
* --host (--host='0.0.0.0') -- параметр [NiceGUI ui.run](https://nicegui.io/documentation/run) host, определяет, откуда Universal Harvester будет принимать подключения пользователей;
* --port (--port=443) -- параметр [NiceGUI ui.run](https://nicegui.io/documentation/run) port, определяет, какой порт будет использоваться Universal Harvester;
* --storage_path='/srv/storage' -- путь, который будет использовать приложение в качестве хранилища;
* --ssl_keyfile='path' --ssl_certfile='path' -- параметры NiceGUI ui.run, используемый SSL сертификат для защиты соединения;
* --itself_link='https://universalharvester.local:443/' -- параметр необходим для формирования ссылок на результат выполнения сценариев при включении уведомлений (mattermost или telegram);
* --engine_module_path='engine.py' -- путь к модулю исполнения шагов;
* --health_module_path='health.py' --scheduler_module_path='scheduler.py' (TBD);
* --nicegui_storage_key_object -- параметр [NiceGUI ui.run](https://nicegui.io/documentation/run) storage_secret, ключ шифрования для browser-based storage;
* --db_conf_object -- параметр подключения к БД.


Обычный запуск:
```bash
python front.py --host='0.0.0.0' --port=443 --ssl_keyfile='path' --ssl_certfile='path' --itself_link='https://universalharvester.local:443/' --storage_path='/srv/storage' --health_module_path='health.py' --scheduler_module_path='scheduler.py' --engine_module_path='engine.py' --nicegui_storage_key_object='[сформировано с помощью ноутбука base64_json_object_creator.ipynb]' --db_conf_object='[сформировано с помощью ноутбука base64_json_object_creator.ipynb]'
```

Запуск docker-контейнера:
```bash
docker run --log-driver syslog --network=host --log-opt syslog-address=udp://127.0.0.1:514 --mount type=bind,source=/mnt/storage/universal_harvester/storage,target=/srv/storage -it universal_harvester_docker_amd64 front.py --host='0.0.0.0' --port=443 --ssl_keyfile='path' --ssl_certfile='path' --itself_link='https://universalharvester.local:443/' --storage_path='/srv/storage' --health_module_path='health.py' --scheduler_module_path='scheduler.py' --engine_module_path='engine.py' --nicegui_storage_key_object='[сформировано с помощью ноутбука base64_json_object_creator.ipynb]' --db_conf_object='[сформировано с помощью ноутбука base64_json_object_creator.ipynb]'
```
Блок 
```bash 
... --log-driver syslog --network=host --log-opt syslog-address=udp://127.0.0.1:514
```
отвечает за механизмы логирования и доступа к Universal Harvester по сети.

Блок 
```bash 
... --mount type=bind,source=/mnt/storage/universal_harvester/storage,target=/srv/storage
```
отвечает за доступ к хранилищу из контейнера. Убедитесь, что существование хранилища не зависит от существования контейнера.
