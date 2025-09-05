## Atomicity & Consistency

#### Set up a PostgreSQL container for testing:

```console
docker network create acidlab-network
docker run -d --name acidlab \
--network=acidlab-network \
-e POSTGRES_USER=myuser \
-e POSTGRES_PASSWORD=mypassword \
-e POSTGRES_DB=mydatabase \
-v atomicity_data:/var/lib/postgresql/data \
-p 5432:5432 \
postgres:17.5;
```
#### Create tables

```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
CREATE TABLE accounts(
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner        TEXT NOT NULL,
  balance     BIGINT NOT NULL CHECK (balance >= 0)
);
```
### Seed

```console
INSERT INTO accounts(owner, balance) VALUES
('Alice', 100000), ('Bob', 50000), ('Carol', 0);
SELECT id, owner, balance FROM accounts ORDER BY owner;
```

### Transaction
```console
BEGIN;
UPDATE accounts SET balance = 200000 WHERE owner='Bob';
UPDATE accounts SET balance = 200000 WHERE owner='Alice';
UPDATE accounts SET balance = -200000 WHERE owner='Carol';
COMMIT;
```

## Isolation
### READ COMMITTED (ค่าเริ่มต้นของ Postgres)
### Terminal 1:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM accounts WHERE owner='Bob';
```
### Terminal 2:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
UPDATE accounts SET balance = balance + 1000 WHERE owner='Bob';
SELECT balance FROM accounts WHERE owner='Bob';
COMMIT;
```
### Terminal 1:
```console
SELECT balance FROM accounts WHERE owner='Bob';
COMMIT;
```

### REPEATABLE READ (Snapshot)
### Terminal 1:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE owner='Bob';
```
### Terminal 2:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
UPDATE accounts SET balance = balance + 1000 WHERE owner='Bob';
SELECT balance FROM accounts WHERE owner='Bob';
COMMIT;
```
### Terminal 1:
```console
SELECT balance FROM accounts WHERE owner='Bob';
COMMIT;
```

### SERIALIZABLE
### Terminal 1:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT SUM(balance) FROM accounts;
UPDATE accounts SET balance = balance - 100 WHERE owner='Alice';
```
### Terminal 2:
```console
docker exec  -it acidlab psql -U myuser -d mydatabase sh
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
SELECT SUM(balance) FROM accounts;
UPDATE accounts SET balance = balance - 100 WHERE owner='Bob';
COMMIT;
```
### Terminal 1:
```console
COMMIT;
```
