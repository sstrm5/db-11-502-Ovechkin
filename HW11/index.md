# HW11.

## 1. Подготовка данных

+400 000 тестовых билетов.

```sql
BEGIN;

ALTER TABLE Ticket DISABLE TRIGGER USER;

INSERT INTO Ticket (
    ticketID, status, sessionID, placeID, customer_email
)
SELECT
    1000000 + n,
    CASE
        WHEN n % 3 = 0 THEN 'Sold'
        WHEN n % 3 = 1 THEN 'Booked'
        ELSE 'Returned'
    END,
    101,
    1,
    'user' || LPAD(n::TEXT, 6, '0') || '@cinema-test.ru'
FROM generate_series(1, 400000) AS n
ON CONFLICT (ticketID) DO NOTHING;

ALTER TABLE Ticket ENABLE TRIGGER USER;

COMMIT;
```

![alt text](image.png)

Проверка количества тестовых записей:

```sql
SELECT COUNT(*) AS test_rows
FROM Ticket
WHERE ticketID BETWEEN 1000001 AND 1400000;

![alt text](image-1.png)

SELECT ticketID, status, customer_email
FROM Ticket
WHERE ticketID BETWEEN 1000001 AND 1000010
ORDER BY ticketID;
```

![alt text](image-2.png)

Обновление статистики таблицы перед измерениями:

```sql
VACUUM (ANALYZE) Ticket;
```

## 2. Запросы для сравнения

Во всех четырёх случаях используется один столбец `customer_email`.

### 2.1. Сравнение больше (`>`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE customer_email > 'user399990@cinema-test.ru';
```

![alt text](image-3.png)

### 2.2. Точное равенство (`=`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE customer_email = 'user250000@cinema-test.ru';
```

![alt text](image-4.png)

### 2.3. Поиск подстроки с ведущим процентом (`LIKE '%...'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE customer_email LIKE '%250000@cinema-test.ru';
```

![alt text](image-5.png)

### 2.4. Поиск по префиксу (`LIKE '...%'`)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE customer_email LIKE 'user250000%';
```

![alt text](image-6.png)

## 3. Измерения без индексов

```sql
DROP INDEX IF EXISTS idx_ticket_email_btree;
DROP INDEX IF EXISTS idx_ticket_email_pattern;
DROP INDEX IF EXISTS idx_ticket_email_hash;
DROP INDEX IF EXISTS idx_ticket_status_email;

ANALYZE Ticket;
```

## 4. Измерения с B-tree индексом

```sql
CREATE INDEX idx_ticket_email_btree
ON Ticket (customer_email);

CREATE INDEX idx_ticket_email_pattern
ON Ticket (customer_email varchar_pattern_ops);

ANALYZE Ticket;
```

Повторное выполнение с EXPLAIN (ANALYZE, BUFFERS).
![alt text](image-7.png)
![alt text](image-8.png)
![alt text](image-9.png)
![alt text](image-10.png)

Ожидаемое поведение:

- **`>`** — B-tree может использовать диапазонный поиск по индексу.
- **`=`** — B-tree может найти точное значение по индексу.
- **`LIKE '%...'`** — обычный B-tree не может эффективно использовать индекс, поскольку шаблон начинается с `%`; ожидается последовательное сканирование.
- **`LIKE '...%'`** — индекс с `varchar_pattern_ops` может использоваться для поиска по фиксированному префиксу.

## 5. Измерения с Hash индексом

Перед созданием Hash индекса удаляются B-tree индексы, чтобы сравнение было корректным.

```sql
DROP INDEX IF EXISTS idx_ticket_email_btree;
DROP INDEX IF EXISTS idx_ticket_email_pattern;

CREATE INDEX idx_ticket_email_hash
ON Ticket USING HASH (customer_email);

ANALYZE Ticket;
```

Повторное выполнение с EXPLAIN (ANALYZE, BUFFERS).

![alt text](image-11.png)
![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)

Ожидаемое поведение:

- **`>`** — Hash индекс не поддерживает диапазонные сравнения; ожидается `Seq Scan`.
- **`=`** — Hash индекс подходит для точного равенства; PostgreSQL может выбрать `Index Scan` или другой индексный план.
- **`LIKE '%...'`** — Hash индекс не поддерживает поиск по шаблону; ожидается `Seq Scan`.
- **`LIKE '...%'`** — Hash индекс не поддерживает поиск по префиксу; ожидается `Seq Scan`.

## 7. Составной индекс

Составной индекс по двум полям: `status` и `customer_email`.

```sql
CREATE INDEX idx_ticket_status_email
ON Ticket (status, customer_email);

ANALYZE Ticket;
```

Проверка запроса с равенством по обоим полям:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE status = 'Sold'
  AND customer_email = 'user250000@cinema-test.ru';
```

![alt text](image-15.png)

```sql
DROP INDEX IF EXISTS idx_ticket_status_email;

EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM Ticket
WHERE status = 'Sold'
  AND customer_email = 'user250000@cinema-test.ru';
```

![alt text](image-16.png)
