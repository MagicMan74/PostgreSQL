# Резервное копирование и восстановление // ДЗ 13

# Постановка 
Цель: применить логический бэкап; восстановиться из бэкапа;

Описание/Пошаговая инструкция выполнения домашнего задания:

0. Развернуть PostgreSQL (ВМ/Docker).
1. В БД test_db создать схему my_schema и две одинаковые таблицы (table1, table2).
2. Заполнить table1 100 строками с помощью generate_series.
3. Создать каталог /var/lib/postgresql/backups/ под пользователем postgres.
4. Бэкап через COPY: Выгрузить table1 в CSV командой \copy.
5. Восстановление из COPY: Загрузить данные из CSV в table2.
6. Бэкап через pg_dump: создать кастомный сжатый дамп (-Fc) только схемы my_schema.
7. Восстановление через pg_restore: В новую БД restored_db восстановить только table2 из дампа.
Важно: Предварительно создать схему my_schema в restored_db.

## 1. В БД test_db создать схему my_schema и две одинаковые таблицы (table1, table2).

Воспользуемся наработками прошлых Домашних работ, запустим ранее установленный WSL c Ubuntu.
Выполним SQL-запросы для создания базы, схемы, таблиц.
```sql
-- Создаем БД и переключаемся в нее
CREATE DATABASE test_db;
\c test_db

-- Создаем схему
CREATE SCHEMA my_schema;

-- Создаем две одинаковые таблицы
CREATE TABLE my_schema.table1 (
    id INT PRIMARY KEY,
    name TEXT,
    created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE my_schema.table2 (
    id INT PRIMARY KEY,
    name TEXT,
    created_at TIMESTAMP DEFAULT now()
);
```

## 2. Заполнить table1 100 строками с помощью generate_series.

Заполним данными первую таблицу.

```sql
-- Заполняем table1 100 строками
INSERT INTO my_schema.table1 (id, name)
SELECT s, 'Item ' || s
FROM generate_series(1, 100) AS s;

-- Проверяем результат
SELECT count(*) FROM my_schema.table1;
```

```sql
 count
-------
   100
```

## 3. Создать каталог /var/lib/postgresql/backups/ под пользователем postgres.

Переключимся на системного пользователя postgres и
создадим директорию для хранения дампов.
```bash
sudo -i -u postgres
mkdir -p /var/lib/postgresql/backups
```

## 4. Бэкап через COPY

вернемся в терминал psql и выгрузим таблицу

```sql
\c test_db
-- Выгрузка данных из table1 в CSV с заголовками
\copy my_schema.table1 TO '/var/lib/postgresql/backups/table1.csv' WITH (FORMAT csv, HEADER true);
```

## 5. Восстановление из COPY

```sql
-- Загрузка данных из CSV в table2
\copy my_schema.table2 FROM '/var/lib/postgresql/backups/table1.csv' WITH (FORMAT csv, HEADER true);

-- Проверка данных в table2
SELECT count(*) FROM my_schema.table2;
SELECT * FROM my_schema.table2 LIMIT 5;
```

```sql
 count
-------
   100

 id |  name  |         created_at
----+--------+----------------------------
  1 | Item 1 | 2026-12-16 16:25:20.177574
  2 | Item 2 | 2026-12-16 16:25:20.177574
  3 | Item 3 | 2026-12-16 16:25:20.177574
  4 | Item 4 | 2026-12-16 16:25:20.177574
  5 | Item 5 | 2026-12-16 16:25:20.177574
```

## 6. Бэкап через pg_dump: создать кастомный сжатый дамп (-Fc) только схемы my_schema.

Вернемся в bash под пользователем postgres и сделаем дамп схемы my_schema.
 -d test_db - укажем исходную базу данных,
 -n my_schema — укажем схему, 
 -Fc - выберем кастомный формат архива со сжатием по умолчанию,
 -f - укажем путь к выходному файлу.

```bash
pg_dump -d test_db -n my_schema -Fc -f /var/lib/postgresql/backups/my_schema.dump
```

## 7. Восстановление через pg_restore: В новую БД restored_db восстановить только table2 из дампа.

Работы по восстановлению данных удобней вести напрямую из bash.

```bash
# Создаем целевую БД и переключаемся в нее
psql -c "CREATE DATABASE restored_db;"

# Создаем схему
psql -d restored_db -c "CREATE SCHEMA my_schema;"

# Восстановим только table2 из дампа
pg_restore -d restored_db -n my_schema -t table2 /var/lib/postgresql/backups/my_schema.dump

# Проверим, что в restored_db появилась только table2 с данными, а table1 отсутствует
psql -d restored_db -c "\dt my_schema.*"
```

```sql
           List of relations
  Schema   |  Name  | Type  |  Owner
-----------+--------+-------+----------
 my_schema | table2 | table | postgres
```

```bash
# Проверим наполнение таблицы
psql -d restored_db -c "SELECT count(*) FROM my_schema.table2;"
```

```sql
 count
-------
   100
```

## 8. Список решенных проблем и особенности выполнения

1. Отсутствие схемы при выборочном восстановлении через pg_restore:
При восстановлении одной конкретной таблицы с флагом `-t table2` утилита pg_restore не создает родительскую схему автоматически и завершается с ошибкой `schema "my_schema" does not exist`.
По этому требуется предварительно создать схему my_schema в целевой БД restored_db до запуска восстановления.
2. Права доступа к каталогу `/var/lib/postgresql/backups/`:
Создание директории и запись файлов в системный каталог PostgreSQL недоступны из-под обычного пользователя ОС.
По этому требуется выполнение операций с каталогом и утилитами pg_dump / `\copy` из-под учетной записи postgres.

