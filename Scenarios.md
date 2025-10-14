Сценарием является последовательность шагов, которая будет выполнена по запросу с переданными параметрами.
Блок steps содержит список выполняемых шагов, в каждом шаге должны быть определены следующие параметры:
* step_name -- идентификатор выполняемого шага;
* data_name -- имя данных в рамках выполнения сценария, по этому имени данных другие шаги смогут получить доступ к данным этого шага, должно быть уникально для сценария;
* description -- описание шага, нужно для рисования красивой демонстрационной схемы сценария;
* show -- необходимость учёта данны в результат, данные с True попадают в результат выполнения pretty, json, xlsx, csv.

Необязательные параметры:
* default_parameters_replacement -- переопределение параметров по умолчанию для шага в рамках текущего сценария.
* apply_replacement -- переопределение блока apply для шага в рамках текущего сценария.
* generate_parameters_replacement -- переопределение блока generate_parameters для шага в рамках текущего сценария.

Блок (необязательный) conjoined_parameters позволяет задать правило объединения параметров разных шагов. Т.е. передача объединённого параметра автоматически определит все зависимые параметры.
description -- описание сценария, для сего он нужен, какую задачу выполняет.
Блок LLM сценария доступен для шагов ollama/llama, позволяет передать контекст выполняемой задачи.
```json
{
  "steps": [
    {
      "step_name": "[STATISTIC] Important step 1",
      "data_name": "foo",
      "description": "Получение списка foo",
      "show": false
    },
    {
      "step_name": "[PREPARATORY] Generic field filter",
      "data_name": "foo_filtred",
      "description": "Фильтрация списка foo",
      "show": false,
      "default_parameters_replacement": {
        "data_name": "foo",
        "filtred_field": "foo_terms",
        "filter_value": "LIKE '%' LIMIT 5"
      }
    },
    {
      "step_name": "[STATISTIC] Important step 2",
      "data_name": "bar",
      "description": "Получение bar",
      "show": false,
      "default_parameters_replacement": {
        "apply_target_data": "foo_filtred",
        "apply_target_field": "foo_terms",
        "host_ident_field": "foo_id"
      },
      "apply_replacement": {
        "target_data": "unioned_tags",
        "target_parameters": [
          {
            "column_name": "tag",
            "as": "tag"
          }
        ],
        "output_unique_fields": [
          "x1",
          "x2"
        ]
      }
    },
    {
      "step_name": "[PREPARATORY] Generic field filter",
      "data_name": "bar_filtred",
      "description": "Сортировка событий osquery audit",
      "show": false,
      "default_parameters_replacement": {
        "data_name": "bar",
        "filtred_field": "bar.id",
        "filter_value": "LIKE '%' ORDER BY `bar.id`"
      }
    },
    {
      "step_name": "[PREPARATORY] Generic pandas shift",
      "data_name": "bar_filtred_shifted",
      "description": "Сдвиг идентификаторов bar на 1",
      "show": false,
      "default_parameters_replacement": {
        "target_data": "bar_filtred",
        "list_to_str_dict": {},
        "groupby_list": [
          "barname",
          "applied_target"
        ],
        "target_column": "bar.id",
        "result_column": "bar.id_shift",
        "shift": -1,
        "fill_value": "empty"
      }
    },
    {
      "step_name": "[STATISTIC] Postprocessing aggs result",
      "data_name": "result",
      "description": "Результат",
      "show": true,
      "default_parameters_replacement": {
        "target_data": "bar_filtred_shifted"
      }
    }
  ],
  "conjoined_parameters": {
    "timestamp_start": [
      "0:timestamp_start",
      "2:timestamp_start"
    ],
    "timestamp_stop": [
      "0:timestamp_stop",
      "2:timestamp_stop"
    ]
  },
  "description": "Сценарий предназначен для анализа foobar",
  "llm": {
    "preprompt": "",
    "postprompt": ""
  }
}
```