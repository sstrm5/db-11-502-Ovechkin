# HW5.

## 1. COUNT(), SUM(), AVG(), MIN(), MAX(), STRING_AGG()

**Запрос 1.** Статистика по фильмам: количество сеансов, общая и средняя цена, минимальная и максимальная цена, список времени сеансов.

```sql
SELECT m.name AS movie_name,
       COUNT(s.sessionID) AS session_count,
       SUM(s.price) AS total_price,
       AVG(s.price) AS average_price,
       MIN(s.price) AS min_price,
       MAX(s.price) AS max_price,
       STRING_AGG(TO_CHAR(s.timeStart, 'YYYY-MM-DD HH24:MI'), ', ' ORDER BY s.timeStart) AS session_times
FROM Movie AS m
LEFT JOIN Session AS s ON s.movieID = m.movieID
GROUP BY m.movieID, m.name
ORDER BY m.name;
```

![alt text](results/image-1.png)

**Запрос 2.** Количество билетов каждого статуса и список их идентификаторов.

```sql
SELECT status,
       COUNT(ticketID) AS ticket_count,
       STRING_AGG(ticketID::text, ', ' ORDER BY ticketID) AS ticket_ids
FROM Ticket
GROUP BY status
ORDER BY status;
```

![alt text](results/image.png)

## 2. GROUP BY, HAVING

**Запрос 3.** Фильмы, для которых запланировано не менее двух сеансов.

```sql
SELECT m.name AS movie_name,
       COUNT(s.sessionID) AS session_count
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
GROUP BY m.movieID, m.name
HAVING COUNT(s.sessionID) >= 2
ORDER BY session_count DESC, m.name;
```

![alt text](results/image-8.png)

**Запрос 4.** Статусы билетов, встречающиеся более одного раза.

```sql
SELECT status,
       COUNT(*) AS ticket_count
FROM Ticket
GROUP BY status
HAVING COUNT(*) > 1
ORDER BY ticket_count DESC, status;
```

![alt text](results/image-3.png)

## 3. GROUPING SETS, ROLLUP и CUBE

**Запрос 5.** Количество сеансов и их суммарная стоимость по залу и фильму, отдельно по каждому залу, по каждому фильму и по всей таблице (`GROUPING SETS`).

```sql
SELECT s.hallID,
       m.name AS movie_name,
       COUNT(s.sessionID) AS session_count,
       SUM(s.price) AS total_price
FROM Session AS s
JOIN Movie AS m ON m.movieID = s.movieID
GROUP BY GROUPING SETS (
    (s.hallID, m.name),
    (s.hallID),
    (m.name),
    ()
)
ORDER BY s.hallID NULLS LAST, movie_name NULLS LAST;
```

![alt text](results/image-4.png)

**Запрос 6.** Итоги по сеансам с уровнями сводки: по залу и фильму, промежуточные итоги `ROLLUP` по залу, а также комбинации залов и фильмов `CUBE`.

```sql
SELECT s.hallID,
       m.name AS movie_name,
       COUNT(s.sessionID) AS session_count,
       SUM(s.price) AS total_price
FROM Session AS s
JOIN Movie AS m ON m.movieID = s.movieID
GROUP BY ROLLUP (s.hallID), CUBE (m.name)
ORDER BY s.hallID NULLS LAST, movie_name NULLS LAST;
```

![alt text](results/image-5.png)

## 4. SELECT, FROM, WHERE, GROUP BY, HAVING, ORDER BY

**Запрос 7.** Суммарная стоимость и количество сеансов дороже 500 рублей для каждого фильма; оставить фильмы минимум с одним таким сеансом.

```sql
SELECT m.name AS movie_name,
       COUNT(s.sessionID) AS session_count,
       SUM(s.price) AS total_price
FROM Movie AS m
JOIN Session AS s ON s.movieID = m.movieID
WHERE s.price > 500
GROUP BY m.movieID, m.name
HAVING COUNT(s.sessionID) >= 1
ORDER BY total_price DESC, movie_name;
```

![alt text](results/image-6.png)

**Запрос 8.** Количество проданных билетов для каждого сеанса; включить сеансы, в которых продано больше одного билета.

```sql
SELECT s.sessionID,
       s.timeStart,
       COUNT(t.ticketID) AS sold_ticket_count
FROM Session AS s
JOIN Ticket AS t ON t.sessionID = s.sessionID
WHERE t.status = 'Sold'
GROUP BY s.sessionID, s.timeStart
HAVING COUNT(t.ticketID) > 1
ORDER BY sold_ticket_count DESC, s.timeStart;
```

![alt text](results/image-7.png)
