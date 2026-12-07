# Триггеры, поддержка заполнения витрин // ДЗ 12

## Постановка
создать триггер для поддержки витрины данных в актуальном состоянии;
Описание/Пошаговая инструкция выполнения домашнего задания:
Скрипт и развернутое описание задачи – в файле hw_triggers.sql
В БД создана структура, описывающая товары (таблица goods) и продажи (таблица sales).
Есть запрос для генерации отчета – сумма продаж по каждому товару.
БД была денормализована, создана таблица (витрина), структура которой повторяет структуру отчета.
Создать триггер на таблице продаж, для поддержки данных в витрине в актуальном состоянии (вычисляющий при каждой продаже сумму и записывающий её в витрину)
Подсказка: не забыть, что кроме INSERT есть еще UPDATE и DELETE

Задание со звездочкой *
Чем такая схема (витрина+триггер) предпочтительнее отчета, создаваемого "по требованию" (кроме производительности)?
Подсказка: В реальной жизни возможны изменения цен.

## Развернем базу для выполнения ДЗ

```sql
DROP SCHEMA IF EXISTS pract_functions CASCADE;
CREATE SCHEMA pract_functions;

SET search_path = pract_functions, publ;

-- товары:
CREATE TABLE goods
(
    goods_id    integer PRIMARY KEY,
    good_name   varchar(63) NOT NULL,
    good_price  numeric(12, 2) NOT NULL CHECK (good_price > 0.0)
);
INSERT INTO goods (goods_id, good_name, good_price)
 VALUES (1, 'Спички хозайственные', .50),(2, 'Автомобиль Ferrari FXX K', 185000000.01);

-- Продажи
CREATE TABLE sales
(
    sales_id    integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    good_id     integer REFERENCES goods (goods_id),
    sales_time  timestamp with time zone DEFAULT now(),
    sales_qty   integer CHECK (sales_qty > 0)
);

INSERT INTO sales (good_id, sales_qty) VALUES (1, 10), (1, 1), (1, 120), (2, 1);

-- отчет:
SELECT G.good_name name, sum(1) sls_cnt, sum(G.good_price * S.sales_qty) sls_sum
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;

-- с увеличением объёма данных отчет стал создаваться медленно
-- Принято решение денормализовать БД, создать таблицу
CREATE TABLE good_sum_mart
(
 good_name varchar(63) NOT NULL,
 sum_sale numeric(16, 2) NOT NULL
);
```

проведем тестовую выборку из отчета

```sql
SELECT G.good_name, sum(G.good_price * S.sales_qty)
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;
```

```sql
        good_name         |     sum
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозайственные     |        65.50
```

На мой взгляд отчет мало информативен, так как ни содержит количество совершенных сделок, ни количество товара в штуках.
Скорее всего менеджи вскоре придут за дополнительными данными и будет разумно предусмотреть их требования на уровне
проектирования витрины.

Расширим Отчет и Витрину, немного усложнив себе задачу, но сделаем дополнительную платфору под новые требования.

```sql
SELECT G.good_name sls_name, sum(1) sls_cnt, sum(S.sales_qty) sls_qty, sum(G.good_price * S.sales_qty) sls_sum FROM
FROM goods G	
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;
```

```sql
         sls_name         | sls_cnt | sls_qty |   sls_sum
--------------------------+---------+---------+--------------
 Автомобиль Ferrari FXX K |       1 |       1 | 185000000.01
 Спички хозайственные     |       3 |     131 |        65.50
```

Создадим витрину под расширенный отчет

```sql
DROP TABLE IF EXISTS good_sum_mart;
REATE TABLE good_sum_mart
(
    sls_name varchar(63) NOT NULL,  -- товар
    sls_cnt  numeric(10) NOT NULL,  -- количество продаж
    sls_qty  numeric(10) NOT NULL,  -- количество проданых штук
    sls_sum  numeric(16, 2) NOT NULL -- общая сумма за проданный товар
);
```

## Создадим триггер для Витрины

Что бы учесть уже имеющиеся в базе данные проведем первичное наполнение,
создадим триггерную функцию и сам триггер. 

```sql
-- Первичное наполнение витрины по уже существующим продажам
INSERT INTO good_sum_mart (sls_name, sls_cnt, sls_qty, sls_sum)
SELECT G.good_name sls_name, sum(1) sls_cnt, sum(S.sales_qty) sls_qty, sum(G.good_price * S.sales_qty) sls_sum
FROM goods G
INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;

-- Триггерная функция
CREATE OR REPLACE FUNCTION update_good_sum_mart()
RETURNS TRIGGER AS $$
DECLARE
    v_good_name  varchar(63);
    v_good_price numeric(12, 2);
    v_delta_sum  numeric(16, 2);
BEGIN
    -- 1. При удалении или обновлении вычитаем 1 продажу, старое количество (OLD.sales_qty) и старую сумму
    IF (TG_OP = 'DELETE' OR TG_OP = 'UPDATE') THEN
        SELECT good_name, good_price 
        INTO v_good_name, v_good_price
        FROM goods 
        WHERE goods_id = OLD.good_id;

        v_delta_sum := OLD.sales_qty * v_good_price;

        UPDATE good_sum_mart
        SET sls_cnt = sls_cnt - 1,
            sls_qty = sls_qty - OLD.sales_qty,
            sls_sum = sls_sum - v_delta_sum
        WHERE sls_name = v_good_name;

        -- Удаляем запись, если продаж по товару больше не осталось 
        DELETE FROM good_sum_mart
        WHERE sls_name = v_good_name AND sls_cnt <= 0;
    END IF;

    -- 2. При вставке или обновлении прибавляем 1 продажу, новое количество (NEW.sales_qty) и новую сумму
    IF (TG_OP = 'INSERT' OR TG_OP = 'UPDATE') THEN
        SELECT good_name, good_price 
        INTO v_good_name, v_good_price
        FROM goods 
        WHERE goods_id = NEW.good_id;

        v_delta_sum := NEW.sales_qty * v_good_price;

        UPDATE good_sum_mart
        SET sls_cnt = sls_cnt + 1,
            sls_qty = sls_qty + NEW.sales_qty,
            sls_sum = sls_sum + v_delta_sum
        WHERE sls_name = v_good_name;

        -- Если товара в витрине еще нет — добавляем новую строку
        IF NOT FOUND THEN
            INSERT INTO good_sum_mart (sls_name, sls_cnt, sls_qty, sls_sum)
            VALUES (v_good_name, 1, NEW.sales_qty, v_delta_sum);
        END IF;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Создаем триггер на таблице sales
DROP TRIGGER IF EXISTS trg_sales_good_sum_mart ON sales;
CREATE TRIGGER trg_sales_good_sum_mart
AFTER INSERT OR UPDATE OR DELETE ON sales
FOR EACH ROW
EXECUTE FUNCTION update_good_sum_mart();
```

## проведем тестирование

```sql
-- (0) Исходное состояние
SELECT * FROM good_sum_mart ORDER BY sls_name;
```

```sql
         sls_name         | sls_cnt | sls_qty |   sls_sum
--------------------------+---------+---------+--------------
 Автомобиль Ferrari FXX K |       1 |       1 | 185000000.01
 Спички хозайственные     |       3 |     131 |        65.50
```

```sql
-- (1) Новый товар goods + новая продажа sales
INSERT INTO goods (goods_id, good_name, good_price) VALUES (3, 'Хлеб Бородинский', 55.00);
-- Добавляем продажу спичек (20 шт.) и 2 продажи хлеба (2 шт. и 3 шт.)
INSERT INTO sales (good_id, sales_qty) VALUES (1, 20), (3, 2), (3, 3);

-- Проверка
SELECT * FROM good_sum_mart ORDER BY sls_name;
```

```sql
         sls_name         | sls_cnt | sls_qty |   sls_sum
--------------------------+---------+---------+--------------
 Автомобиль Ferrari FXX K |       1 |       1 | 185000000.01
 Спички хозайственные     |       4 |     151 |        75.50
 Хлеб Бородинский         |       2 |       5 |       275.00
```

```sql
-- (2) Исправление ошибок в существующей продаже sales
-- Изменяем количество в последней продаже хлеба (было 3 шт., стало 10 шт.)
UPDATE sales 
SET sales_qty = 10 
WHERE sales_id = (SELECT max(sales_id) FROM sales WHERE good_id = 3);

-- Проверка
SELECT * FROM good_sum_mart WHERE sls_name = 'Хлеб Бородинский';
```

```sql
     sls_name     | sls_cnt | sls_qty | sls_sum
------------------+---------+---------+---------
 Хлеб Бородинский |       2 |      12 |  660.00
```

```sql
-- (3) Исправление ошибок в существующей продаже sales
-- ошибочно пробили Ferrari (sales_id = 4), меняем товар на Хлеб (good_id = 3)
UPDATE sales 
SET good_id = 3 
WHERE sales_id = 4;

-- Проверка
SELECT * FROM good_sum_mart ORDER BY sls_name;
```

```sql
       sls_name       | sls_cnt | sls_qty | sls_sum
----------------------+---------+---------+---------
 Спички хозайственные |       4 |     151 |   75.50
 Хлеб Бородинский     |       3 |      13 |  715.00
```

```sql
-- (4) удаление продажи 
-- отмена продажи 10 коробок по 5 рублей
DELETE FROM sales WHERE sales_id = 1;

-- Проверка
SELECT * FROM good_sum_mart WHERE sls_name = 'Спички хозайственные';
```

```sql
       sls_name       | sls_cnt | sls_qty | sls_sum
----------------------+---------+---------+---------
 Спички хозайственные |       3 |     141 |   70.50
```

## Задание со звездочкой

Проверим что произойдет, если случится изменение цены в справочнике goods

```sql
-- Повышаем цену на спички с 0.50 до 2.00 руб.
UPDATE goods SET good_price = 2.00 WHERE goods_id = 1;

-- Добавляем еще одну продажу спичек (10 шт. уже по новой цене = 20.00 руб.)
INSERT INTO sales (good_id, sales_qty) VALUES (1, 10);

-- Проверка Отчета 
SELECT G.good_name, count(*), sum(S.sales_qty), sum(G.good_price * S.sales_qty)
FROM goods G INNER JOIN sales S ON S.good_id = G.goods_id
GROUP BY G.good_name;
```

```sql
      good_name       | count | sum |  sum
----------------------+-------+-----+--------
 Хлеб Бородинский     |     3 |  13 | 715.00
 Спички хозайственные |     4 | 151 | 302.00
```

```sql
-- Проверка Витрины 
SELECT sls_name, sls_cnt, sls_qty, sls_sum FROM good_sum_mart;
```

```sql
       sls_name       | sls_cnt | sls_qty | sls_sum
----------------------+---------+---------+---------
 Хлеб Бородинский     |       3 |      13 |  715.00
 Спички хозайственные |       4 |     151 |   90.50
```

Видим расхождение в цене товара.
Схема «витрина + триггер» сохраняет историческую точность выручки при изменении цен в справочнике товаров.
Если товар подорожает, отчет задним числом пересчитает всю прошлую выручку по новой цене и исказит финансовую историю.
По этому предпочтительно пользоватся как раз Витриной.
