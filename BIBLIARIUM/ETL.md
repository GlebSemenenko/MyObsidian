
---
# ELT, Pipeline, Batch & Streaming

> [!abstract] Определение
> **ELT** — процесс преобразования данных: **Extract → Load → Transform**. В отличие от ETL, преобразования выполняются **уже внутри DWH**, после загрузки «сырых» данных.

## 🔄 ELT vs ETL

|                   | **ETL**                           | **ELT**                                      |
| ----------------- | --------------------------------- | -------------------------------------------- |
| Порядок           | Extract → **Transform** → Load    | Extract → Load → **Transform**               |
| Где трансформация | Вне хранилища (staging-сервер)    | **Внутри DWH**                               |
| Мощность          | Ограничена промежуточным сервером | Использует compute хранилища                 |
| Сырые данные      | Не сохраняются                    | Сохраняются (можно пересчитать)              |
| Когда выбирать    | Мало данных, старый DWH           | Облачные DWH (Snowflake, BigQuery, Redshift) |

### ELT — шаги
- **Extract** — извлечение данных из источников.
- **Load** — загрузка «как есть» в хранилище (обычно в Staging-слой).
- **Transform** — преобразование и очистка **уже внутри DWH**.

> [!tip] Ключевая идея
> ELT = **extract → load → transform**. Сырые данные сначала попадают в DWH, а преобразования выполняются средствами самого хранилища.

---

## 🛠️ Pipeline

> [!info] Определение
> **Pipeline** — набор инструментов, позволяющий выполнять процесс миграции и преобразования данных.

### Инструменты
- [[Airflow]] — для создания и управления Pipeline.

### Правила
> [!warning] НЕТ ЦИКЛОВ
> Pipeline — это **DAG (Directed Acyclic Graph)**. Всегда должен быть конец, циклов быть не может.

```
[Source] → [Extract] → [Load] → [Transform] → [DWH]
```

### Связи
- [[Airflow]] — оркестратор.
- [[DBT]] — для Transform-шага.

---

## 📦 Batch загрузка

> [!info] Определение
> **Batch** — загрузка данных **пакетом**. Данные накапливаются и загружаются по расписанию (например, раз в сутки).

### Сценарий
> **Интернет-магазин** хранит заказы в операционной БД **PostgreSQL**. Каждую ночь в **02:00** нужно загружать в хранилище все заказы, которые созданы или изменены за прошедшие сутки.

```sql
-- Extract (watermark-based)
SELECT *
FROM public.orders
WHERE updated_at > :last_watermark
  AND updated_at <= :current_batch_time;
```

```sql
-- Apply (идемпотентный MERGE)
MERGE INTO core.fact_order AS tgt
USING (
    SELECT order_id, customer_id, order_status,
           order_amount, created_at, updated_at
    FROM stg.orders
    WHERE load_dt = CURRENT_DATE
) AS src
ON tgt.order_id = src.order_id
WHEN MATCHED AND src.updated_at > tgt.updated_at THEN
    UPDATE SET
        customer_id  = src.customer_id,
        order_status = src.order_status,
        order_amount = src.order_amount,
        updated_at   = src.updated_at
WHEN NOT MATCHED THEN
    INSERT (order_id, customer_id, order_status,
            order_amount, created_at, updated_at)
    VALUES (src.order_id, src.customer_id, src.order_status,
            src.order_amount, src.created_at, src.updated_at);
```

### ✅ Достоинства
- Просто реализовать.
- Можно разделить загрузку на **маленькие пакеты**.
- Не нужно постоянное подключение к источнику.

### ⚠️ Недостатки
- Если прошёл сбой — **всю загрузку пакета надо делать заново**.

---

## ⚡ Streaming загрузка

> [!info] Определение
> **Streaming** — передаёт данные в **live-режиме**, непрерывным потоком событий.

### Реализуется через
- [[Kafka]] — брокер сообщений.
- [[Spark Streaming]] — обработка потоков.
- [[CDC]] — захват изменений из источника.

```
[Source] → CDC → Kafka → [Stream Processing] → DWH
```

### ✅ Достоинства
- Данные в **актуальном времени**.
- **Равномерная нагрузка** на систему.

### ⚠️ Недостатки
- **Сложнее** в реализации и эксплуатации.

---

## 🆚 Batch vs Streaming

| Критерий | **Batch** | **Streaming** |
|---|---|---|
| Задержка | Часы / сутки | Секунды / минуты |
| Нагрузка на источник | Пиковая (например, ночью) | Ровная, постоянная |
| Подключение | Периодическое | Постоянное |
| Сложность | Низкая | Высокая |
| Инструменты | [[Airflow]], [[dbt]] | [[Kafka]], [[Spark Streaming]], [[CDC]] |
| При сбое | Повтор всего пакета | Ретрай с offset / checkpoint |
| Когда выбирать | Отчётность, DWH со SLA «на день» | Real-time аналитика, операционные витрины |

---

## 🔗 Связи

- [[CDC (Change Data Capture)]] — способ доставки изменений для streaming.
- [[Core-слой хранилища]] — куда применяются данные после Transform.
- [[Data Vault]] — методология моделирования DWH.
- [[Airflow]], [[Dagster]] — оркестраторы Pipeline.
- [[dbt]] — инструмент Transform.
- [[Kafka]], [[Spark Streaming]] — транспорт и обработка стрима.

## 🧠 Итог

> [!quote] Формулы
> - **ELT** = Extract → Load → Transform (трансформация внутри DWH).
> - **Pipeline** = DAG без циклов, управляется [[Airflow]].
> - **Batch** = пакетная загрузка по расписанию (просто, но сбой = перезапуск всего пакета).
> - **Streaming** = live-поток через [[Kafka]] / [[CDC]] (актуально, но сложно).

## 📚 Источники

- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Martin Kleppmann — Designing Data-Intensive Applications](https://dataintensive.net/)