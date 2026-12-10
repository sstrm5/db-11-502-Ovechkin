# HW10.

## 1. Триггеры

### 1.1. Таблица аудита

```sql
CREATE TABLE IF NOT EXISTS ticket_trigger_log (
    log_id BIGSERIAL PRIMARY KEY,
    operation TEXT NOT NULL,
    trigger_level TEXT NOT NULL,
    ticket_id INT,
    old_status TEXT,
    new_status TEXT,
    logged_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 1.2. BEFORE-триггеры

```sql
CREATE OR REPLACE FUNCTION check_ticket_before_insert()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.status IS NULL THEN
        NEW.status := 'Booked';
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_ticket_before_insert
BEFORE INSERT ON Ticket
FOR EACH ROW
EXECUTE FUNCTION check_ticket_before_insert();
```

```sql
CREATE OR REPLACE FUNCTION check_ticket_before_update()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.status = 'Sold' AND NEW.status <> 'Sold' THEN
        RAISE EXCEPTION 'Нельзя изменить статус проданного билета';
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_ticket_before_update
BEFORE UPDATE ON Ticket
FOR EACH ROW
EXECUTE FUNCTION check_ticket_before_update();
```

### 1.3. AFTER-триггеры

```sql
CREATE OR REPLACE FUNCTION log_ticket_after_insert()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO ticket_trigger_log (
        operation, trigger_level, ticket_id, new_status
    )
    VALUES ('INSERT', 'ROW', NEW.ticketid, NEW.status);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_ticket_after_insert
AFTER INSERT ON Ticket
FOR EACH ROW
EXECUTE FUNCTION log_ticket_after_insert();
```

```sql
CREATE OR REPLACE FUNCTION log_ticket_after_update()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO ticket_trigger_log (
        operation, trigger_level, ticket_id, old_status, new_status
    )
    VALUES ('UPDATE', 'ROW', NEW.ticketid, OLD.status, NEW.status);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_ticket_after_update
AFTER UPDATE ON Ticket
FOR EACH ROW
EXECUTE FUNCTION log_ticket_after_update();
```

### 1.4. Триггеры уровня STATEMENT

```sql
CREATE OR REPLACE FUNCTION log_ticket_before_delete_statement()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO ticket_trigger_log (operation, trigger_level)
    VALUES ('DELETE', 'STATEMENT');
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_ticket_before_delete_statement
BEFORE DELETE ON Ticket
FOR EACH STATEMENT
EXECUTE FUNCTION log_ticket_before_delete_statement();
```

```sql
CREATE OR REPLACE FUNCTION log_session_after_update_statement()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO ticket_trigger_log (operation, trigger_level)
    VALUES ('UPDATE SESSION', 'STATEMENT');
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_session_after_update_statement
AFTER UPDATE ON Session
FOR EACH STATEMENT
EXECUTE FUNCTION log_session_after_update_statement();
```

### 1.5. Проверка работы триггеров

```sql
INSERT INTO Ticket (ticketID, sessionID, placeID, customer_email)
VALUES (1998, 101, 1, 'trigger_test@example.com');

SELECT *
FROM Ticket
WHERE ticketID = 1998;
```

```sql
UPDATE Ticket
SET status = 'Sold'
WHERE ticketID = 1998;

SELECT *
FROM ticket_trigger_log
WHERE ticket_id = 1998
ORDER BY log_id;
```

![alt text](image.png)

```sql
UPDATE Ticket
SET status = 'Booked'
WHERE ticketID = 1998;
```

```sql
UPDATE Session
SET price = price
WHERE sessionID = 101;

DELETE FROM Ticket
WHERE ticketID = 1998;

SELECT *
FROM ticket_trigger_log
ORDER BY log_id;
```

### 1.6. Просмотр списка триггеров

```sql
SELECT
    trigger_name,
    event_object_table AS table_name,
    event_manipulation AS event,
    action_timing AS timing,
    action_orientation AS trigger_level
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY event_object_table, trigger_name;
```

![alt text](image-1.png)

## 2. Крон-задачи (pg_cron)

### 2.1. Подключение расширения и таблица журнала

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;

CREATE TABLE IF NOT EXISTS cron_execution_log (
    log_id BIGSERIAL PRIMARY KEY,
    job_name TEXT NOT NULL,
    executed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    details TEXT
);
```

### 2.2. Создание трёх заданий

```sql
SELECT cron.schedule(
    'cron_every_minute',
    '* * * * *',
    $$
        INSERT INTO cron_execution_log (job_name, details)
        VALUES ('cron_every_minute', 'Проверка каждую минуту');
    $$
);
```

```sql
SELECT cron.schedule(
    'cron_every_five_minutes',
    '*/5 * * * *',
    $$
        INSERT INTO cron_execution_log (job_name, details)
        VALUES ('cron_every_five_minutes', 'Проверка каждые пять минут');
    $$
);
```

```sql
SELECT cron.schedule(
    'cron_daily',
    '0 0 * * *',
    $$
        INSERT INTO cron_execution_log (job_name, details)
        VALUES ('cron_daily', 'Ежедневная проверка');
    $$
);
```

### 2.3. Просмотр созданных кронов

```sql
SELECT
    jobid,
    jobname,
    schedule,
    command,
    active
FROM cron.job
ORDER BY jobid;
```

![alt text](image-2.png)

### 2.4. Просмотр выполнения кронов

```sql
SELECT
    runid,
    jobid,
    status,
    return_message,
    start_time,
    end_time
FROM cron.job_run_details
ORDER BY start_time DESC
LIMIT 20;
```

![alt text](image-3.png)

Записи, которые были добавлены в таблицу журнала:

```sql
SELECT *
FROM cron_execution_log
ORDER BY executed_at DESC;
```

![alt text](image-4.png)
