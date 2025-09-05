# PGWatch
### Terminal 1: Run PGWatch
```console
docker run --detach --name pw3 \
--network=replication-network \
-p 5434:5432 -p 3000:3000 -p 8080:8080 -e PW_TESTDB=true \
cybertecpostgresql/pgwatch-demo
```
### Terminal 1: Primary-db 
```console
docker exec --user postgres -it primary-db psql -U myuser -d mydatabase
CREATE ROLE pgwatch WITH LOGIN PASSWORD 'pgwatchadmin';
GRANT pg_monitor TO pgwatch;       
GRANT CONNECT ON DATABASE postgres TO pgwatch;
GRANT EXECUTE ON FUNCTION pg_stat_file(text) to pgwatch;
```
### Open PGWatch UI
Go to  http://localhost:8080 and log in using the default credentials: username: pgwatch password: pgwatchadmin
### Add a new data source
postgresql://pgwatch:pgwatchadmin@primary-db:5432/mydatabase


# Test PgWatch monitoring
### Generate load on primary
```console
docker exec --user postgres -it primary-db psql -U myuser -d mydatabase
# Initialize with 10 scale factor
pgbench -c 10 -j 2 -T 60 -U myuser -d mydatabase;
# Run 60-second test
```
