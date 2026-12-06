# HW9.

## 1. Процедуры

```sql
CREATE OR REPLACE PROCEDURE up_session_price_by_100(
	movie_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
	UPDATE Session
	SET price = price + 100
	WHERE movieid = movie_id;
END;
$$;
```

```sql
CREATE OR REPLACE PROCEDURE down_session_price_by_100(
	movie_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
	UPDATE Session
	SET price = price - 100
	WHERE movieid = movie_id;
END;
$$;
```

```sql
CREATE OR REPLACE PROCEDURE session_price_10_percent_discount(
	session_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
	UPDATE Session s
	SET price = 0.9 * price
	WHERE s.sessionid = session_id;
END;
$$;
```

```sql
SELECT routine_name, routine_type
FROM information_schema.routines
WHERE routine_type = 'PROCEDURE' AND routine_schema = 'public';
```

![alt text](image.png)

## 2. Функции

```sql
CREATE OR REPLACE FUNCTION show_sessions_with_price_higher_than_300()
RETURNS SETOF session
LANGUAGE plpgsql
AS $$
BEGIN
	RETURN QUERY
	SELECT *
	FROM Session
	WHERE price > 300;
END;
$$;
```

```sql
CREATE OR REPLACE FUNCTION show_movies_with_nolan()
RETURNS SETOF movie
LANGUAGE plpgsql
AS $$
BEGIN
	RETURN QUERY
	SELECT *
	FROM movie
	WHERE director LIKE '%Нолан%';
END;
$$;
```

```sql
CREATE OR REPLACE FUNCTION show_10_last_movies()
RETURNS SETOF movie
LANGUAGE plpgsql
AS $$
BEGIN
	RETURN QUERY
	SELECT *
	FROM movie
	ORDER BY movieid DESC
	LIMIT 10;
END;
$$;
```

```sql
CREATE OR REPLACE FUNCTION get_avg_session_price(
	movie_id INT
)
RETURNS FLOAT
LANGUAGE plpgsql
AS $$
DECLARE
	avg_price FLOAT;
BEGIN
	SELECT AVG(price)
	INTO avg_price
	FROM session
	WHERE movieid = movie_id;

	RETURN avg_price;
END;
$$;
```

```sql
CREATE OR REPLACE FUNCTION get_count_session_from_date(
	date_from DATE
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
	session_quantity INT;
BEGIN
	SELECT COUNT(sessionid)
	INTO session_quantity
	FROM session
	WHERE date_from::timestamp <= timestart;

	RETURN session_quantity;
END;
$$;
```

```sql
CREATE OR REPLACE FUNCTION get_avg_session_price_from_date(
	date_from DATE
)
RETURNS FLOAT
LANGUAGE plpgsql
AS $$
DECLARE
	avg_price FLOAT;
BEGIN
	SELECT AVG(price)
	INTO avg_price
	FROM session
	WHERE date_from::timestamp <= timestart;

	RETURN avg_price;
END;
$$;
```

```sql
SELECT routine_name, routine_type
FROM information_schema.routines
WHERE routine_type = 'FUNCTION' AND routine_schema = 'public';
```

![alt text](image-1.png)

## 3. DO, IF, CASE, WHILE, EXCEPTION, RAISE

Категория цены сеансов 101–104. Сеанса 105 нет, поэтому на этом шаге срабатывает `RAISE`, и ошибку ловит внутренний `EXCEPTION`. Обработчик стоит внутри цикла: иначе PostgreSQL откатывает все `INSERT`, сделанные в том же блоке до ошибки.

```sql
DROP TABLE IF EXISTS session_price_category;

CREATE TEMP TABLE session_price_category (
	session_id INT,
	price NUMERIC,
	category TEXT
);

DO $$
DECLARE
	current_id INT := 101;
	session_price NUMERIC;
	price_category TEXT;
BEGIN
	WHILE current_id <= 105 LOOP
		BEGIN
			SELECT price
			INTO session_price
			FROM Session
			WHERE sessionid = current_id;

			IF session_price IS NULL THEN
				RAISE EXCEPTION 'Сеанс % не найден', current_id;
			END IF;

			price_category := CASE
				WHEN session_price < 500 THEN 'низкая'
				WHEN session_price < 700 THEN 'средняя'
				ELSE 'высокая'
			END;

			INSERT INTO session_price_category (session_id, price, category)
			VALUES (current_id, session_price, price_category);
		EXCEPTION
			WHEN OTHERS THEN
				INSERT INTO session_price_category (session_id, price, category)
				VALUES (current_id, NULL, SQLERRM);
		END;

		current_id := current_id + 1;
	END LOOP;
END;
$$;

SELECT * FROM session_price_category;
```
