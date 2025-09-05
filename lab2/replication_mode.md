## Physical replication and WALs
### Open new terminal windows
### Check Replication status
```console
watch -n 1 "docker exec -u postgres primary-db psql -U myuser -d mydatabase -c \"SELECT
  application_name AS standby,
  client_addr,
  state,
  sync_state,
  sent_lsn, write_lsn, flush_lsn, replay_lsn,
  pg_size_pretty(sent_lsn - replay_lsn) AS backlog_to_apply,
  write_lag, flush_lag, replay_lag
FROM pg_stat_replication
ORDER BY standby;\""
```

## Asynchronous Replication
### Terminal 1:
```console
docker exec --user postgres -it primary-db bash
echo "synchronous_commit = off" >> /var/lib/postgresql/data/postgresql.conf;
cat /var/lib/postgresql/data/postgresql.conf;
exit;
docker restart primary-db;
docker exec --user postgres -it primary-db bash
psql -U myuser -d mydatabase
SELECT COUNT(*) FROM customers;
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers;
```
### Terminal 2:
```console
watch -n 1 "docker exec -u postgres primary-db psql -U myuser -d mydatabase -c \"SELECT
  application_name AS standby,
  client_addr,
  state,
  sync_state,
  sent_lsn, write_lsn, flush_lsn, replay_lsn
FROM pg_stat_replication
ORDER BY standby;\""
```
### Terminal 3:
```console
docker exec -it standby-db psql -U myuser -d mydatabase;
SELECT COUNT(*) FROM customers;
exit;
docker network disconnect replication-network standby-db
```
### Terminal 1:
```console
docker exec -it primary-db psql -U myuser -d mydatabase;
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers;
SELECT COUNT(*) FROM customers;
```
### Terminal 3:
```console
docker network connect replication-network standby-db
docker exec -it standby-db psql -U myuser -d mydatabase;
SELECT COUNT(*) FROM customers;
```



## Synchronous write replication
### Standby-db: edit file /var/lib/postgresql/data/postgresql.conf
```console
primary_conninfo = 'host=primary-db port=5432 user=myuser password=mypassword application_name=standby_node_1'
docker restart standby-db;
docker exec --user postgres -it standby-db bash
cat /var/lib/postgresql/data/postgresql.conf;
exit;
```
### Primary-db edit file /var/lib/postgresql/data/postgresql.conf
```console
synchronous_commit = remote_write
synchronous_standby_names = 'standby_node_1'
```
## Terminal 1: Primary-db 
```console
docker restart primary-db;
docker exec --user postgres -it primary-db bash
cat /var/lib/postgresql/data/postgresql.conf;
psql -U myuser -d mydatabase
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers;
SELECT COUNT(*) FROM customers;
```
## Terminal 2: Standby-db
```console
psql -U myuser -d mydatabase
SELECT COUNT(*) FROM customers;
```
### Simulate failure of standby
### Terminal 3:
```console
docker pause standby-db; sleep 20; docker unpause standby-db
```
## Terminal 1: Primary-db 
```console
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers; 
--- wait until standby-db is back to resume
``` 

  
## Synchronous apply replication
### Primary-db edit file /var/lib/postgresql/data/postgresql.conf
```console
synchronous_commit = remote_apply
synchronous_standby_names = 'standby_node_1'"
```
### Terminal 1:
```console
docker restart primary-db;
docker exec --user postgres -it primary-db bash
cat /var/lib/postgresql/data/postgresql.conf;
psql -U myuser -d mydatabase
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers;
SELECT COUNT(*) FROM customers;
```
## Terminal 2: Standby-db
```console
psql -U myuser -d mydatabase
SELECT COUNT(*) FROM customers;
--- should show record equal to primary-db
```

### Simulate failure of standby
### Terminal 3:
```console
docker pause standby-db; sleep 20; docker unpause standby-db
```
## Terminal 1: Primary-db 
```console
INSERT INTO customers (name) SELECT 'Customer ' || (COUNT(*) + 1)::text FROM customers; 
--- wait until standby-db is back to resume
``` 