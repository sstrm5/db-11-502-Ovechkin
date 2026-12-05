# HW7. CTE, операции над множествами и оконные функции

## 1. CTE

**Запрос 1.** Общее табличное выражение считает число сеансов и среднюю цену по каждому фильму. Внешний запрос присоединяет название фильма.

```sql
WITH movie_sessions AS (
    SELECT movieID,
           COUNT(*) AS session_count,
           AVG(price) AS average_price
    FROM Session
    GROUP BY movieID
)
SELECT m.name AS movie_name,
       ms.session_count,
       ms.average_price
FROM movie_sessions AS ms
JOIN Movie AS m ON m.movieID = ms.movieID
ORDER BY ms.session_count DESC, m.name;
```

![результат](results/image-1.png)

**Запрос 2.** Два CTE: число проданных билетов по сеансам и среднее такое число. Внешний запрос оставляет сеансы, где билетов больше среднего.

```sql
WITH ticket_counts AS (
    SELECT sessionID, COUNT(*) AS ticket_count
    FROM Ticket
    WHERE status = 'Sold'
    GROUP BY sessionID
),
average_count AS (
    SELECT AVG(ticket_count) AS avg_tickets
    FROM ticket_counts
)
SELECT s.sessionID,
       m.name AS movie_name,
       tc.ticket_count
FROM ticket_counts AS tc
JOIN Session AS s ON s.sessionID = tc.sessionID
JOIN Movie AS m ON m.movieID = s.movieID
CROSS JOIN average_count AS ac
WHERE tc.ticket_count > ac.avg_tickets
ORDER BY tc.ticket_count DESC, s.sessionID;
```

![результат](results/image-2.png)

**Запрос 3.** Рекурсивное CTE строит все календарные дни от первого сеанса до последнего. К этим дням присоединяются сеансы.

```sql
WITH RECURSIVE screening_days AS (
    SELECT MIN(timeStart)::date AS day
    FROM Session
    UNION ALL
    SELECT (day + INTERVAL '1 day')::date
    FROM screening_days
    WHERE day < (SELECT MAX(timeStart)::date FROM Session)
)
SELECT d.day,
       COUNT(s.sessionID) AS session_count
FROM screening_days AS d
LEFT JOIN Session AS s ON s.timeStart::date = d.day
GROUP BY d.day
ORDER BY d.day;
```

![результат](results/image-3.png)

## 2. UNION, INTERSECT, EXCEPT

**Запрос 4.** `UNION` объединяет фильмы утренних сеансов и фильмы, на которые продан билет на VIP-место. Повторяющиеся названия остаются в результате один раз.

```sql
SELECT m.name
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
WHERE s.timeStart::time < TIME '12:00:00'
UNION
SELECT m.name
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
JOIN Ticket AS t ON t.sessionID = s.sessionID
JOIN Place AS p ON p.placeID = t.placeID
WHERE t.status = 'Sold'
  AND p.seat_type = 'VIP'
ORDER BY name;
```

![результат](results/image-4.png)

**Запрос 5.** `INTERSECT` оставляет фильмы, которые одновременно длиннее 140 минут и идут в первом зале.

```sql
SELECT movieID, name
FROM Movie
WHERE duration_minutes > 140
INTERSECT
SELECT m.movieID, m.name
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
WHERE s.hallID = 1
ORDER BY name;
```

![результат](results/image-5.png)

**Запрос 6.** `EXCEPT` убирает из списка фильмов те, на сеансы которых есть возвращённый билет.

```sql
SELECT movieID, name
FROM Movie
EXCEPT
SELECT m.movieID, m.name
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
JOIN Ticket AS t ON t.sessionID = s.sessionID
WHERE t.status = 'Returned'
ORDER BY name;
```

![результат](results/image-6.png)

## 3. Оконные функции

### 3.1. `PARTITION BY`

**Запрос 7.** Для каждого места вывести, сколько мест находится в том же зале.

```sql
SELECT placeID,
       hallID,
       seat_type,
       COUNT(*) OVER (PARTITION BY hallID) AS places_in_hall
FROM Place
ORDER BY hallID, placeID;
```

![результат](results/image-7.png)

**Запрос 8.** Для каждого билета вывести, сколько билетов имеют тот же статус.

```sql
SELECT ticketID,
       status,
       sessionID,
       COUNT(*) OVER (PARTITION BY status) AS same_status_count
FROM Ticket
ORDER BY status, ticketID;
```

![результат](results/image-8.png)

### 3.2. `PARTITION BY` и `ORDER BY`

**Запрос 9.** Нарастающая сумма цен сеансов внутри зала в порядке времени начала.

```sql
SELECT sessionID,
       hallID,
       timeStart,
       price,
       SUM(price) OVER (
           PARTITION BY hallID
           ORDER BY timeStart
       ) AS running_price
FROM Session
ORDER BY hallID, timeStart;
```

![результат](results/image-9.png)

**Запрос 10.** Нарастающее среднее цены сеансов одного фильма в порядке времени начала.

```sql
SELECT s.sessionID,
       m.name AS movie_name,
       s.timeStart,
       s.price,
       AVG(s.price) OVER (
           PARTITION BY s.movieID
           ORDER BY s.timeStart
       ) AS cumulative_avg_price
FROM Session AS s
JOIN Movie AS m ON m.movieID = s.movieID
ORDER BY m.name, s.timeStart;
```

![результат](results/image-10.png)

### 3.3. `ROWS`

**Запрос 11.** Сумма цены текущего сеанса и непосредственно предыдущего по времени. Рамка задана в физических строках.

```sql
SELECT sessionID,
       timeStart,
       price,
       SUM(price) OVER (
           ORDER BY timeStart
           ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
       ) AS price_with_previous
FROM Session
ORDER BY timeStart;
```

![результат](results/image-11.png)

**Запрос 12.** Средняя цена предыдущего, текущего и следующего сеанса внутри одного зала.

```sql
SELECT sessionID,
       hallID,
       timeStart,
       price,
       AVG(price) OVER (
           PARTITION BY hallID
           ORDER BY timeStart
           ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
       ) AS neighbor_avg_price
FROM Session
ORDER BY hallID, timeStart;
```

![результат](results/image-12.png)

### 3.4. `RANGE`

**Запрос 13.** Сумма цен сеансов, цена которых отличается от текущей не больше чем на 100. Границы рамки считаются по значению `price`, а не по номеру строки.

```sql
SELECT sessionID,
       price,
       SUM(price) OVER (
           ORDER BY price
           RANGE BETWEEN 100 PRECEDING AND 100 FOLLOWING
       ) AS sum_near_price
FROM Session
ORDER BY price;
```

![результат](results/image-13.png)

**Запрос 14.** Число сеансов, которые начались не раньше чем за 6 часов до текущего, включая сам сеанс.

```sql
SELECT sessionID,
       timeStart,
       price,
       COUNT(*) OVER (
           ORDER BY timeStart
           RANGE BETWEEN INTERVAL '6 hours' PRECEDING AND CURRENT ROW
       ) AS sessions_within_6_hours
FROM Session
ORDER BY timeStart;
```

![результат](results/image-14.png)

### 3.5. Ранжирующие функции

**Запрос 15.** `ROW_NUMBER` — уникальный номер строки.

```sql
SELECT name,
       director,
       ROW_NUMBER() OVER (ORDER BY director, name) AS row_num
FROM Movie
ORDER BY row_num;
```

![результат](results/image-15.png)

**Запрос 16.** `RANK` — одинаковый ранг у одного режиссёра, следующий ранг перескакивает через занятые места.

```sql
SELECT name,
       director,
       RANK() OVER (ORDER BY director) AS director_rank
FROM Movie
ORDER BY director, name;
```

![результат](results/image-16.png)

**Запрос 17.** `DENSE_RANK` — одинаковый ранг у одного режиссёра, следующий ранг идёт следующим числом.

```sql
SELECT name,
       director,
       DENSE_RANK() OVER (ORDER BY director) AS director_dense_rank
FROM Movie
ORDER BY director, name;
```

![результат](results/image-17.png)

**Запрос 18.** `NTILE(2)` делит сеансы, упорядоченные по цене, на две как можно более равные группы.

```sql
SELECT sessionID,
       price,
       NTILE(2) OVER (ORDER BY price) AS price_group
FROM Session
ORDER BY price;
```

![результат](results/image-18.png)

**Запрос 19.** `PERCENT_RANK` — относительный ранг сеанса по цене: от 0 у самого дешёвого до 1 у самого дорогого.

```sql
SELECT sessionID,
       price,
       PERCENT_RANK() OVER (ORDER BY price) AS price_percent_rank
FROM Session
ORDER BY price;
```

![результат](results/image-19.png)

**Запрос 20.** `CUME_DIST` — доля сеансов с ценой не выше текущей.

```sql
SELECT sessionID,
       price,
       CUME_DIST() OVER (ORDER BY price) AS price_cume_dist
FROM Session
ORDER BY price;
```

![результат](results/image-20.png)

### 3.6. Функции смещения

**Запрос 21.** `LAG` — цена предыдущего сеанса в том же зале.

```sql
SELECT sessionID,
       hallID,
       timeStart,
       price,
       LAG(price) OVER (
           PARTITION BY hallID
           ORDER BY timeStart
       ) AS previous_price
FROM Session
ORDER BY hallID, timeStart;
```

![результат](results/image-21.png)

**Запрос 22.** `LEAD` — время начала следующего сеанса в том же зале.

```sql
SELECT sessionID,
       hallID,
       timeStart,
       LEAD(timeStart) OVER (
           PARTITION BY hallID
           ORDER BY timeStart
       ) AS next_start
FROM Session
ORDER BY hallID, timeStart;
```

![результат](results/image-22.png)

**Запрос 23.** `FIRST_VALUE` — наименьшая цена сеанса в том же зале.

```sql
SELECT sessionID,
       hallID,
       price,
       FIRST_VALUE(price) OVER (
           PARTITION BY hallID
           ORDER BY price
       ) AS cheapest_in_hall
FROM Session
ORDER BY hallID, price;
```

![результат](results/image-23.png)

**Запрос 24.** `LAST_VALUE` — наибольшая цена сеанса в том же зале. Рамка расширена до конца раздела: рамка по умолчанию заканчивается на текущей строке.

```sql
SELECT sessionID,
       hallID,
       price,
       LAST_VALUE(price) OVER (
           PARTITION BY hallID
           ORDER BY price
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS most_expensive_in_hall
FROM Session
ORDER BY hallID, price;
```

![результат](results/image-24.png)
