## Basic Setup

### Create Postgres network
```console
docker network create replication-network
```
### Terminal 1:
### Start primary Postgres database container
```console
docker run -d --name primary-db \
--network=replication-network \
-e POSTGRES_USER=myuser \
-e POSTGRES_PASSWORD=mypassword \
-e POSTGRES_DB=mydatabase \
-v "$(pwd)"/lab2/primary-data:/var/lib/postgresql/data \
-p 5432:5432 \
postgres:17.5
```
### Config Postgres for streaming replication
Edit Postgres configuration files
```console
docker exec --user postgres -it primary-db bash
echo "wal_level = replica" >> /var/lib/postgresql/data/postgresql.conf;
echo "max_wal_senders = 10" >> /var/lib/postgresql/data/postgresql.conf;
echo "wal_keep_size = 64MB" >> /var/lib/postgresql/data/postgresql.conf;
cat /var/lib/postgresql/data/postgresql.conf;
echo "host replication all 0.0.0.0/0 md5" >> /var/lib/postgresql/data/pg_hba.conf;
cat /var/lib/postgresql/data/pg_hba.conf;
exit;
docker restart primary-db
```
### Insert data into primary database
Insert some data into `primary-db`
```console
docker exec -it primary-db psql -U myuser -d mydatabase bash
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50)
);
INSERT INTO customers (name) VALUES ('customer1');
INSERT INTO customers (name) VALUES ('customer2');
SELECT * FROM customers;
```
### Terminal 2:
### Start standby Postgres database container
### Replicate data from `primary-db`
#### Start temp container to initialize `standby-db` data
```console
docker run -it --user postgres --rm --name standby-db-init \
--network=replication-network \
-e POSTGRES_USER=myuser \
-e POSTGRES_PASSWORD=mypassword \
-e POSTGRES_DB=mydatabase \
-v "$(pwd)"/standby-data:/var/lib/postgresql/data \
-p 5433:5432 \
--entrypoint /bin/bash \
postgres:17.5;
```
# Replicate data from `primary-db`
```console
/usr/lib/postgresql/17/bin/pg_basebackup -h primary-db -D /var/lib/postgresql/data -U myuser -v -P --wal-method=stream
```
# Config `primary-db` info as replication host
```console
echo "primary_conninfo = 'host=primary-db port=5432 user=myuser password=mypassword'" >> /var/lib/postgresql/data/postgresql.conf;
touch /var/lib/postgresql/data/standby.signal;
exit;
```
### Start `standby-db` container
```console
docker run -d --name standby-db \
--network=replication-network \
-e POSTGRES_USER=myuser \
-e POSTGRES_PASSWORD=mypassword \
-e POSTGRES_DB=mydatabase \
-v "$(pwd)"/lab2/standby-data:/var/lib/postgresql/data \
-p 5433:5432 \
postgres:17.5;
docker logs standby-db -f;
exit;
docker exec -it standby-db psql -U myuser -d mydatabase;
SELECT * FROM customers;
```
### Terminal 3:
### Check replication status
```console
docker exec -u postgres primary-db psql -U myuser -d mydatabase;
SELECT * from pg_stat_replication;
``` 
### Terminal 1:
### Insert data into primary database
Insert some data into `primary-db`
```console
INSERT INTO customers (name) VALUES ('customer3');
INSERT INTO customers (name) VALUES ('customer4');
SELECT * FROM customers;
```
### Terminal 2:
### Check data in replicas
```console
SELECT * FROM customers;
```
### Test hot standby mode should not allow write operations
Try to insert data into `standby-db`
```console
INSERT INTO customers (name) VALUES ('customerX');
```
### Terminal 1:
### Create Customer 1000000 records for testing 
```console
INSERT INTO customers (name)
SELECT 'Customer ' || i FROM generate_series(5, 1000000) i;
SELECT COUNT(*) FROM customers;
```
### Terminal 2:
### Check data in replicas
```console
SELECT COUNT(*) FROM customers;
```

### Terminal 1:
```console
docker stop primary-db
```

### Manual Failover Process
```console
# Promote standby-db to primary manually
docker exec --user postgres -it standby-db bash
pg_ctl promote -D /var/lib/postgresql/data
psql -U myuser -d mydatabase;
exit
```