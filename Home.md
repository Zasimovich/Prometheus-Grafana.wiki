Подробную информацию о параметрах конфигурации Prometheus можно найти [здесь](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config)

Metricks - https://github.com/prometheus/node_exporter#collectors


Удаление Time Series Метрик

Используйте следующий синтаксис, чтобы удалить все метрики временных рядов, которые соответствуют некоторому ярлыку (label):

`$ curl -X POST \`
    `-g 'http://localhost:9090/api/v1/admin/tsdb/delete_series?match[]={foo="bar"}'`

Чтобы удалить метрики временных рядов, соответствующие определенному job или instance, выполните:

`$ curl -X POST -g 'http://localhost:9090/api/v1/admin/tsdb/delete_series?match[]={job="node_exporter"}'`
`$ curl -X POST -g 'http://localhost:9090/api/v1/admin/tsdb/delete_series?match[]={instance="192.168.0.1:9100"}'`

Чтобы удалить все данные из Prometheus, выполните:

`$ curl -X POST -g 'http://localhost:9090/api/v1/admin/tsdb/delete_series?match[]={__name__=~".+"}'`

Обратите внимание, что приведенные выше API-вызовы не удаляют данные немедленно.

Фактические данные все еще существуют на диске и будут очищены через определенные период в будущем.

Используйте опцию --storage.tsdb.retention, чтобы задать период по прошествию которого необходимо удалять старые данные, например --storage.tsdb.retention='365d' (по умолчанию Prometheus хранит данные 15 дней).

Чтобы окончательно очистить данные удаленные с помощью delete_series, необходимо отправить clean_tombstones запрос к API:

`$ curl -X POST -g 'http://localhost:9090/api/v1/admin/tsdb/clean_tombstones'`

Успешный код завершения для обоих delete_series и clean_tombstones — 204.