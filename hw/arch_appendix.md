
## Потенциально узкие места

### Booking Service

* Исключение двойной продажи одного места:

  ```sql
  CREATE UNIQUE INDEX uq_active_seat
  ON booking(event_id, seat_id)
  WHERE status IN ('HOLD','CONFIRMED');
  ```
* Индекс на места в статусе “Бронь” для сброса по TTL.
* Rate limit на бронь по одному `user_id`.
* Поток оплаты:

    * Booking инициирует оплату асинхронно через Outbox.
    * Payment получает команду, обращается к провайдеру асинхронно.
    * В Payment настроены ретраи и circuit breaker.
    * Команда оплаты идемпотентна (передаётся уникальный ключ).
    * При задержке оплаты можно продлить бронь автоматически.

### EventSearch Service

* Основная нагрузка — подбор мероприятий.
* Необходима оптимизация индексов и маппинга:

  ```json
  {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "refresh_interval": "1s",
      "analysis": {
        "normalizer": {
          "lc_norm": {
            "type": "custom",
            "filter": ["lowercase"]
          }
        }
      },
      "index.sort.field": ["event_date", "event_id"],
      "index.sort.order": ["asc", "asc"]
    },
    "mappings": {
      "properties": {
        "event_id":   { "type": "keyword" },
        "title":      { "type": "text", "analyzer": "russian", "fields": {"kw": {"type": "keyword","ignore_above":256}} },
        "description":{ "type": "text", "analyzer": "russian" },
        "city":       { "type": "keyword", "normalizer": "lc_norm" },
        "venue":      { "type": "keyword", "normalizer": "lc_norm" },
        "region":     { "type": "keyword" },
        "genre":      { "type": "keyword" },
        "status":     { "type": "keyword" },
        "event_date": { "type": "date" },
        "price_min":  { "type": "scaled_float","scaling_factor":100 },
        "price_max":  { "type": "scaled_float","scaling_factor":100 }
      }
    }
  }
  ```
* Пагинация для ограничения выборки.
* Мониторинг нагрузки по шардам и балансировка.
* Кэширование горячих запросов.

### SeatAvailability Service

* В пиках высокий поток чтения карты свободных мест.
* Ключ Redis должен равномерно распределять нагрузку:

    * На старте:

      ```
      avail:e:{eventId}:s:{sectorId}
      ```
    * Значение — битовая последовательность (0 — свободно, 1 — занято).
    * В будущем:

      ```
      avail:e:{eventId}:s:{sectorId}:r:{row}
      ```
