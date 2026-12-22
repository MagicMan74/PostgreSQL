Виды и устройство репликации в PostgreSQL // ДЗ 14

Цель:
реализовать свой миникластер на трех виртуальных машинах;


Описание/Пошаговая инструкция выполнения домашнего задания:
1. Настройте ВМ1:
Создайте таблицу test, которая будет для операций записи
Создайте таблицу test2, которая будет для чтения
Настройте публикацию таблицы test

2. Настройте ВМ2:
Создайте таблицу test2, которая будет для операций записи
Создайте таблицу test, которая будет для чтения
Настройте публикацию таблицы test2
Сделайте подписку таблицы test на публикацию таблицы test с ВМ1

3. на ВМ1:
Сделайте подписку таблицы test2 на публикацию таблицы test2 с ВМ2

4. Настройте ВМ3:
Создайте таблицы: test и test2
Подпишите test на публикацию таблицы test с ВМ1
Подпишите test2 на публикацию таблицы test2 с ВМ2
Используйте этот узел для чтения объединённых данных и резервного копирования
Проверьте работу системы:

Выполните вставку в test на ВМ1 — убедитесь, что данные появились в test на ВМ2 и ВМ3
Выполните вставку в test2 на ВМ2 — убедитесь, что данные появились в test2 на ВМ1 и ВМ3


-------------


PS C:\Windows\system32> wsl -d Ubuntu
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 5.10.16.3-microsoft-standard-WSL2 x86_64)

powershell
# Создаем рабочую директорию
mkdir C:\WSL_Cluster

# 1. Экспортируем эталон в tar-архив
# wsl --export Ubuntu-24.04 C:\WSL_Cluster\base_pg.tar
wsl --export Ubuntu C:\WSL_Cluster\base_pg.tar

# 2. Импортируем как три отдельных инстанса (ВМ1, ВМ2, ВМ3)
wsl --import pg-vm1 C:\WSL_Cluster\vm1 C:\WSL_Cluster\base_pg.tar
wsl --import pg-vm2 C:\WSL_Cluster\vm2 C:\WSL_Cluster\base_pg.tar
wsl --import pg-vm3 C:\WSL_Cluster\vm3 C:\WSL_Cluster\base_pg.tar

wsl -l -v
  NAME      STATE           VERSION
* Ubuntu    Stopped         2
  pg-vm1    Stopped         2
  pg-vm3    Stopped         2
  pg-vm2    Stopped         2


Пропишим включение systemd внутри каждой из трех ВМ:
echo -e "[boot]\nsystemd=true" > /etc/wsl.conf

Разведем по разным портам PG на виртуальных машинах

# VM1
sed -i 's/^#*port = [0-9]*/port = 5441/' /etc/postgresql/*/main/postgresql.conf && service postgresql restart

# VM2
sed -i 's/^#*port = [0-9]*/port = 5442/' /etc/postgresql/*/main/postgresql.conf && service postgresql restart

# VM3
sed -i 's/^#*port = [0-9]*/port = 5443/' /etc/postgresql/*/main/postgresql.conf && service postgresql restart




# проверим запуск запуск 
pg_lsclusters

Ver Cluster Port Status Owner    Data directory              Log file
17  main    5441 online postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log

17  main    5442 online postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log

17  main    5443 online postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log

sudo -u postgres psql -h localhost -p 5441
sudo -u postgres psql -h localhost -p 5442
sudo -u postgres psql -h localhost -p 5443

x3
CREATE USER repuser WITH REPLICATION LOGIN PASSWORD 'StrongPassword123';
CREATE DATABASE cluster_db;

x3
Пропишии wal_level = logical в postgresql.conf на ВМ1 (и заодно сделайте это на ВМ2, чтобы подписка со стороны ВМ1 тоже сработала):
sed -i 's/^#*wal_level = .*/wal_level = logical/' /etc/postgresql/*/main/postgresql.conf

## Шаг 1. Настройка ВМ1 

```sql
-- Подключимся к БД cluster_db на ВМ1
\c cluster_db
-- Создадим таблицы, так как DDL не реплицируется автоматически, таблицы должны существовать заранее
CREATE TABLE test (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);
CREATE TABLE test2 (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);
 
-- Выдадим права пользователю репликации на чтение таблицы test (для публикации) и запись в test2 (для будущей подписки)
GRANT USAGE ON SCHEMA public TO repuser;
GRANT SELECT ON TABLE test TO repuser;
GRANT ALL PRIVILEGES ON TABLE test2 TO repuser;
 
-- Создадим публикацию для таблицы test
CREATE PUBLICATION pub_vm1_test FOR TABLE test;
```

## Шаг 2. Настройка ВМ2 

```sql
-- Подключимся к БД cluster_db на ВМ2
\c cluster_db
-- Создадим таблицы с идентичной структурой
CREATE TABLE test (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);
CREATE TABLE test2 (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);
 
-- Выдадим права пользователю repuser
GRANT USAGE ON SCHEMA public TO repuser;
GRANT SELECT ON TABLE test2 TO repuser;
GRANT ALL PRIVILEGES ON TABLE test TO repuser;
 
-- Создадим публикацию для таблицы test2
CREATE PUBLICATION pub_vm2_test2 FOR TABLE test2;
 
-- Создадим подписку на таблицу test с ВМ1
CREATE SUBSCRIPTION sub_vm2_from_vm1
CONNECTION 'host=127.0.0.1 port=5441 dbname=cluster_db user=repuser password=StrongPassword123'
PUBLICATION pub_vm1_test;
``` 

## Шаг 3. Настройка подписки на ВМ1

-- вернемся на ВМ1 
\c cluster_db 

-- Создадим подписку на таблицу test2 с ВМ2
CREATE SUBSCRIPTION sub_vm1_from_vm2
CONNECTION 'host=127.0.0.1 port=5442 dbname=cluster_db user=repuser password=StrongPassword123'
PUBLICATION pub_vm2_test2;


Шаг 4. Настройка ВМ3 (Узел агрегации и бэкапов)

--ВМ3
\c cluster_db
-- Создадим таблицы с идентичной структурой
CREATE TABLE test (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);

CREATE TABLE test2 (
    id serial PRIMARY KEY,
    payload text,
    created_at timestamp DEFAULT now()
);

-- Выдадим права repuser на запись в обе таблицы
GRANT USAGE ON SCHEMA public TO repuser;
GRANT ALL PRIVILEGES ON TABLE test, test2 TO repuser;

-- Создадим две подписки (на ВМ1 и на ВМ2):
-- Подписка на test с ВМ1
CREATE SUBSCRIPTION sub_vm3_from_vm1
CONNECTION 'host=127.0.0.1 port=5441 dbname=cluster_db user=repuser password=StrongPassword123'
PUBLICATION pub_vm1_test;

-- Подписка на test2 с ВМ2
CREATE SUBSCRIPTION sub_vm3_from_vm2
CONNECTION 'host=127.0.0.1 port=5442 dbname=cluster_db user=repuser password=StrongPassword123'
PUBLICATION pub_vm2_test2;

-- Пример резервного копирование на ВМ3 через снятие дампа агрегированных данных 
pg_dump -U postgres -Fc cluster_db > /var/lib/postgresql/backups/cluster_backup.dump



## Проверка работы системы

1. Вставка в test на ВМ1

-- На ВМ1
INSERT INTO test (payload) VALUES ('Запись с ВМ1');

-- Проверим, что строка появилась на ВМ2
SELECT * FROM test;

-- Проверим, что строка появилась на ВМ3
SELECT * FROM test;


2. Вставка в test2 на ВМ2

-- На ВМ2
INSERT INTO test2 (payload) VALUES ('Запись с ВМ2');

-- Проверим, что строка появилась на ВМ1
SELECT * FROM test2;

-- Проверим, что строка появилась на ВМ3
SELECT * FROM test2;

3. Контроль статуса репликации (полезно для отладки и отчета):

На издателях (ВМ1, ВМ2): 
-- На ВМ1
SELECT * FROM pg_stat_replication;

  pid  | usesysid | usename | application_name | client_addr | client_hostname | client_port |         backend_start         | backend_xmin |   state   |  sent_lsn  | write_lsn  | flush_lsn  | replay_lsn | write_lag | flush_lag | replay_lag | sync_priority | sync_state |          reply_time
-------+----------+---------+------------------+-------------+-----------------+-------------+-------------------------------+--------------+-----------+------------+------------+------------+------------+-----------+-----------+------------+---------------+------------+-------------------------------
   484 |    41122 | repuser | sub_vm2_from_vm1 | 127.0.0.1   |                 |       49292 | 2026-12-17 17:00:09.48952+05  |              | streaming | 5/604596C8 | 5/604596C8 | 5/604596C8 | 5/604596C8 |           |           |            |             0 | async      | 2026-12-22 09:52:33.042287+05
 20785 |    41122 | repuser | sub_vm3_from_vm1 | 127.0.0.1   |                 |       49324 | 2026-12-22 09:39:00.972919+05 |              | streaming | 5/604596C8 | 5/604596C8 | 5/604596C8 | 5/604596C8 |           |           |            |             0 | async      | 2026-12-22 09:52:33.042265+05
(2 rows)

-- На ВМ2
SELECT * FROM pg_stat_replication;

  pid  | usesysid | usename | application_name | client_addr | client_hostname | client_port |         backend_start         | backend_xmin |   state   |  sent_lsn  | write_lsn  | flush_lsn  | replay_lsn | write_lag | flush_lag | replay_lag | sync_priority | sync_state |          reply_time
-------+----------+---------+------------------+-------------+-----------------+-------------+-------------------------------+--------------+-----------+------------+------------+------------+------------+-----------+-----------+------------+---------------+------------+-------------------------------
 20709 |    41122 | repuser | sub_vm1_from_vm2 | 127.0.0.1   |                 |       54232 | 2026-12-22 09:31:37.227553+05 |              | streaming | 5/6042FC48 | 5/6042FC48 | 5/6042FC48 | 5/6042FC48 |           |           |            |             0 | async      | 2026-12-22 09:53:22.993502+05
 20735 |    41122 | repuser | sub_vm3_from_vm2 | 127.0.0.1   |                 |       54250 | 2026-12-22 09:39:04.817445+05 |              | streaming | 5/6042FC48 | 5/6042FC48 | 5/6042FC48 | 5/6042FC48 |           |           |            |             0 | async      | 2026-12-22 09:53:22.993503+05
(2 rows)


На подписчиках (ВМ1, ВМ2, ВМ3): 
-- На ВМ1
SELECT * FROM pg_stat_subscription;

 subid |     subname      | worker_type |  pid  | leader_pid | relid | received_lsn |      last_msg_send_time       |     last_msg_receipt_time     | latest_end_lsn |        latest_end_time
-------+------------------+-------------+-------+------------+-------+--------------+-------------------------------+-------------------------------+----------------+-------------------------------
 41167 | sub_vm1_from_vm2 | apply       | 20760 |            |       | 5/6042FC48   | 2026-12-22 09:54:23.069506+05 | 2026-12-22 09:54:23.069696+05 | 5/6042FC48     | 2026-12-22 09:54:23.069506+05
(1 row)

-- На ВМ2
SELECT * FROM pg_stat_subscription;

 subid |     subname      | worker_type | pid | leader_pid | relid | received_lsn |      last_msg_send_time       |     last_msg_receipt_time     | latest_end_lsn |        latest_end_time
-------+------------------+-------------+-----+------------+-------+--------------+-------------------------------+-------------------------------+----------------+-------------------------------
 41151 | sub_vm2_from_vm1 | apply       | 433 |            |       | 5/604596C8   | 2026-12-22 09:54:53.215674+05 | 2026-12-22 09:54:53.215929+05 | 5/604596C8     | 2026-12-22 09:54:53.215674+05
(1 row)

-- На ВМ3
SELECT * FROM pg_stat_subscription;

 subid |     subname      | worker_type |  pid  | leader_pid | relid | received_lsn |      last_msg_send_time       |     last_msg_receipt_time     | latest_end_lsn |        latest_end_time
-------+------------------+-------------+-------+------------+-------+--------------+-------------------------------+-------------------------------+----------------+-------------------------------
 41144 | sub_vm3_from_vm1 | apply       | 20818 |            |       | 5/604596C8   | 2026-12-22 09:55:23.253277+05 | 2026-12-22 09:55:23.253536+05 | 5/604596C8     | 2026-12-22 09:55:23.253277+05
 41145 | sub_vm3_from_vm2 | apply       | 20820 |            |       | 5/6042FC48   | 2026-12-22 09:55:23.144547+05 | 2026-12-22 09:55:23.144837+05 | 5/6042FC48     | 2026-12-22 09:55:23.144547+05
(2 rows)

Важные нюансы для защиты от случайной записи в Read-Only таблицы:
Поскольку логическая репликация не запрещает локальную запись в таблицу-подписчик, 
на ВМ1 (для test2), ВМ2 (для test) и ВМ3 (для обеих таблиц) необходимо забрать права INSERT, UPDATE, DELETE 
у прикладных ролей или повесить триггер/правило, запрещающее модификацию, чтобы избежать конфликтов первичных ключей.
