# HW6. Подзапросы

## 1. Подзапрос в списке `SELECT`

**Запрос 1.** Для каждого фильма вывести количество его сеансов с помощью скалярного подзапроса.

```sql
SELECT m.name AS movie_name,
       (SELECT COUNT(*)
        FROM Session AS s
        WHERE s.movieID = m.movieID) AS session_count
FROM Movie AS m
ORDER BY m.name;
```

![результат](results/image-1.png)

**Запрос 2.** Для каждого сеанса вывести цену и среднюю цену всех сеансов.

```sql
SELECT s.sessionID,
       s.price,
       (SELECT AVG(price) FROM Session) AS average_price
FROM Session AS s
ORDER BY s.sessionID;
```

![результат](results/image-2.png)

## 2. Подзапрос в `FROM`

**Запрос 3.** Сгруппировать сеансы по фильмам во вложенной таблице и вывести фильмы с количеством сеансов.

```sql
SELECT m.name AS movie_name,
       session_stats.session_count
FROM (
    SELECT movieID, COUNT(*) AS session_count
    FROM Session
    GROUP BY movieID
) AS session_stats
JOIN Movie AS m ON m.movieID = session_stats.movieID
ORDER BY session_stats.session_count DESC, m.name;
```

![результат](results/image-3.png)

**Запрос 4.** Найти среднюю цену сеансов по залам во вложенной таблице.

```sql
SELECT hall_stats.hallID,
       hall_stats.average_price
FROM (
    SELECT hallID, AVG(price) AS average_price
    FROM Session
    GROUP BY hallID
) AS hall_stats
ORDER BY hall_stats.hallID;
```

![результат](results/image-4.png)

## 3. Подзапрос в `WHERE`

**Запрос 5.** Найти сеансы с ценой выше средней цены всех сеансов.

```sql
SELECT sessionID, timeStart, price
FROM Session
WHERE price > (SELECT AVG(price) FROM Session)
ORDER BY price DESC;
```

![результат](results/image-5.png)

**Запрос 6.** Найти фильмы, для которых в базе есть хотя бы один сеанс.

```sql
SELECT movieID, name
FROM Movie
WHERE movieID IN (SELECT movieID FROM Session)
ORDER BY name;
```

![результат](results/image-6.png)

## 4. Подзапрос в `HAVING`

**Запрос 7.** Показать залы, в которых сеансов больше, чем среднее количество сеансов по залам.

```sql
SELECT hallID, COUNT(*) AS session_count
FROM Session
GROUP BY hallID
HAVING COUNT(*) > (
    SELECT AVG(hall_session_count)
    FROM (
        SELECT COUNT(*) AS hall_session_count
        FROM Session
        GROUP BY hallID
    ) AS hall_counts
)
ORDER BY hallID;
```

![результат](results/image-7.png)

**Запрос 8.** Показать фильмы, число сеансов которых не меньше максимального числа сеансов у одного фильма.

```sql
SELECT movieID, COUNT(*) AS session_count
FROM Session
GROUP BY movieID
HAVING COUNT(*) >= (
    SELECT MAX(movie_session_count)
    FROM (
        SELECT COUNT(*) AS movie_session_count
        FROM Session
        GROUP BY movieID
    ) AS movie_counts
)
ORDER BY movieID;
```

![результат](results/image-8.png)

## 5. Оператор `ALL`

**Запрос 9.** Найти сеансы с максимальной ценой, сравнив цену с ценами всех сеансов.

```sql
SELECT sessionID, price
FROM Session
WHERE price >= ALL (SELECT price FROM Session)
ORDER BY sessionID;
```

![результат](results/image-9.png)

**Запрос 10.** Найти фильмы, длительность которых больше длительности каждого фильма режиссёра Ланы Вачовски.

```sql
SELECT name, duration_minutes
FROM Movie
WHERE duration_minutes > ALL (
    SELECT duration_minutes
    FROM Movie
    WHERE director = 'Лана Вачовски'
)
ORDER BY duration_minutes DESC;
```

![результат](results/image-10.png)

## 6. Оператор `IN`

**Запрос 11.** Найти фильмы, у которых есть сеансы в первом зале.

```sql
SELECT movieID, name
FROM Movie
WHERE movieID IN (
    SELECT movieID
    FROM Session
    WHERE hallID = 1
)
ORDER BY name;
```

![результат](results/image-11.png)

**Запрос 12.** Найти места, для которых зарегистрирован хотя бы один билет.

```sql
SELECT placeID, hallID, seat_type
FROM Place
WHERE placeID IN (SELECT placeID FROM Ticket)
ORDER BY hallID, placeID;
```

![результат](results/image-12.png)

## 7. Оператор `ANY`

**Запрос 13.** Найти сеансы, цена которых выше цены хотя бы одного сеанса во втором зале.

```sql
SELECT sessionID, hallID, price
FROM Session
WHERE price > ANY (
    SELECT price
    FROM Session
    WHERE hallID = 2
)
ORDER BY price, sessionID;
```

![результат](results/image-13.png)

**Запрос 14.** Найти фильмы, длительность которых меньше длительности хотя бы одного фильма Кристофера Нолана.

```sql
SELECT name, duration_minutes
FROM Movie
WHERE duration_minutes < ANY (
    SELECT duration_minutes
    FROM Movie
    WHERE director = 'Кристофер Нолан'
)
ORDER BY duration_minutes;
```

![результат](results/image-14.png)

## 8. Оператор `EXISTS`

**Запрос 15.** Найти фильмы, для которых существует хотя бы один сеанс.

```sql
SELECT m.movieID, m.name
FROM Movie AS m
WHERE EXISTS (
    SELECT 1
    FROM Session AS s
    WHERE s.movieID = m.movieID
)
ORDER BY m.name;
```

![результат](results/image-15.png)

**Запрос 16.** Найти залы, в которых есть хотя бы одно VIP-место.

```sql
SELECT h.hallID, h.address
FROM Hall AS h
WHERE EXISTS (
    SELECT 1
    FROM Place AS p
    WHERE p.hallID = h.hallID
      AND p.seat_type = 'VIP'
)
ORDER BY h.hallID;
```

![результат](results/image-16.png)

## 9. Сравнение по нескольким столбцам

**Запрос 17.** Найти пары «фильм — зал», для которых запланирован сеанс, используя сравнение двух столбцов через `IN`.

```sql
SELECT m.movieID, m.name, s.hallID
FROM Movie AS m
CROSS JOIN (SELECT DISTINCT hallID FROM Session) AS s
WHERE (m.movieID, s.hallID) IN (
    SELECT movieID, hallID
    FROM Session
)
ORDER BY m.movieID, s.hallID;
```

![результат](results/image-17.png)

**Запрос 18.** Найти места, совпадающие по идентификатору и залу с местами, на которые оформлены билеты.

```sql
SELECT p.placeID, p.hallID, p.seat_type
FROM Place AS p
WHERE (p.placeID, p.hallID) IN (
    SELECT t.placeID, p2.hallID
    FROM Ticket AS t
    JOIN Place AS p2 ON p2.placeID = t.placeID
)
ORDER BY p.hallID, p.placeID;
```

![результат](results/image-18.png)

## 10. Коррелированные подзапросы

**Запрос 19.** Для каждого фильма посчитать число его сеансов. Подзапрос связан с внешним запросом через `movieID`.

```sql
SELECT m.movieID,
       m.name,
       (SELECT COUNT(*)
        FROM Session AS s
        WHERE s.movieID = m.movieID) AS session_count
FROM Movie AS m
ORDER BY m.movieID;
```

![результат](results/image-19.png)

**Запрос 20.** Найти сеансы, цена которых выше средней цены сеансов в том же зале.

```sql
SELECT s.sessionID, s.hallID, s.price
FROM Session AS s
WHERE s.price > (
    SELECT AVG(s2.price)
    FROM Session AS s2
    WHERE s2.hallID = s.hallID
)
ORDER BY s.hallID, s.price DESC;
```

![результат](results/image-20.png)

**Запрос 21.** Найти билеты, идентификатор которых выше среднего идентификатора билетов того же сеанса.

```sql
SELECT t.ticketID, t.sessionID, t.status
FROM Ticket AS t
WHERE t.ticketID > (
    SELECT AVG(t2.ticketID)
    FROM Ticket AS t2
    WHERE t2.sessionID = t.sessionID
)
ORDER BY t.sessionID, t.ticketID;
```

![результат](results/image-21.png)

**Запрос 22.** Найти фильмы, для которых есть сеанс дороже среднего по тому же залу.

```sql
SELECT m.movieID, m.name
FROM Movie AS m
WHERE EXISTS (
    SELECT 1
    FROM Session AS s
    WHERE s.movieID = m.movieID
      AND s.price > (
          SELECT AVG(s2.price)
          FROM Session AS s2
          WHERE s2.hallID = s.hallID
      )
)
ORDER BY m.movieID;
```

![результат](results/image-22.png)

**Запрос 23.** Найти залы, в которых число мест больше среднего числа мест по всем залам.

```sql
SELECT h.hallID, h.address
FROM Hall AS h
WHERE (
    SELECT COUNT(*)
    FROM Place AS p
    WHERE p.hallID = h.hallID
) > (
    SELECT AVG(place_count)
    FROM (
        SELECT COUNT(*) AS place_count
        FROM Place
        GROUP BY hallID
    ) AS hall_place_counts
)
ORDER BY h.hallID;
```

![результат](results/image-23.png)
