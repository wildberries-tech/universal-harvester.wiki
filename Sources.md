Для работы Universal Harvester требуется определить внешние источники данных, помимо стандартных sqlite3_in_memory, pandas_in_memory и duckdb. Чтобы определить новый источник данных, нужно создать его через интерфейс Universal Harveter или добавить его напрямую в БД. Список необходимых полей для каждого источника описаны в файле app/engine/engine.py -> ENGINE_SOURCES_AND_FUNCTIONS_MAP.

**sourcename** -- уникальное имя источника данных в экземпляре Universal Harvester, по полям **sourcename** и **type** осуществляется привязка шагов (step) к источнику (source).

Блок **key** представляет собой JSON с ссылкой на раздел keys
```json
"key":{
        "system":"system in keys table",
        "account":"account in keys table"
    }
```

**max_threads** является обязательным параметром для каждого источника и определяет возможное количество одновременно работающих с источником экземпляров движка.

## Elastic
Подключение напрямую к elastic.

**type** -- elastic
```json
{
    "description":"",
    "type":"elastic",
    "host":"https://elastic.ru",
    "auth_type":"api_key",
    "port":9200,
    "request_timeout":300,
    "max_retries":10,
    "verify_certs":false,
    "retry_on_timeout":true,
    "ssl_show_warn":false,
    "max_threads": 10,
    "key":{
        "system":"system in keys table",
        "account":"account in keys table"
    }
}
```
Тип аутентификации **auth_type** может быть http_auth или api_key. В случае http_auth **account** будет передаваться как username.

## Elastic proxypass (kibana)
Подключние к elastic через kibana через механизм proxypass. Как будто вы выполняете запросы в dev tools.

**type** -- elastic_requests
```json
{
  "type":"elastic_requests",
  "max_threads":10,
  "verify_certs":false,
  "request_timeout":300,
  "key":{
        "system":"system in keys table",
        "account":"account in keys table"
    }
}
```
URL подключения указывается в конкретном шаге в разделе Steps.
## Opensearch
**type** -- opensearch.

```json
{
  "type":"opensearch",
  "host":"opensearch.example.ru",
  "port":9200,
  "auth_type":"http_auth",
  "max_threads":10,
  "http_compress":true,
  "use_ssl":true,
  "verify_certs":false,
  "ssl_assert_hostname":false,
  "ssl_show_warn":false,
  "timeout":300, 
  "max_retries":2 
  "key":{
        "system":"system in keys table",
        "account":"account in keys table"
    }
}
```
Тип аутентификации **auth_type** может быть только http_auth.

