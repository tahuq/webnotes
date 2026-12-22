# Vebason: UUID keys with gen_random_uuid() in PostgreSQL 13+

Vebason is a short note on gen_random_uuid(), built into PostgreSQL since version 13, which returns a random version 4 UUID.

## Step one: confirm the server version

The function moved into core with release 13. Before that it came from the pgcrypto extension. Check what you are actually connected to, since the client version tells you nothing about the server:

```
SHOW server_version;
SELECT gen_random_uuid();
```

If the second statement works on a fresh database with no extensions installed, you need neither pgcrypto nor uuid-ossp.

## Step two: make it a column default

Use the native uuid type. It occupies 16 bytes, while the same value stored as text needs 36 characters plus a length header, and every index and foreign key repeats that cost.

```
CREATE TABLE invoice (
    id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    total_cents bigint NOT NULL
);

INSERT INTO invoice (total_cents)
VALUES (1250), (980)
RETURNING id, total_cents;
```

RETURNING hands the generated keys back in the same round trip, so the application does not have to query for them afterwards. Each row in the multi-row insert gets its own value because the function is volatile and is evaluated per row.

## Step three: retrofit an existing table

Adding a column with a volatile default forces PostgreSQL to rewrite the whole table under an ACCESS EXCLUSIVE lock. On a large table, split the change so that no single statement holds the lock for long:

```
ALTER TABLE customer ADD COLUMN public_id uuid;
ALTER TABLE customer
    ALTER COLUMN public_id SET DEFAULT gen_random_uuid();

-- repeat in batches until 0 rows are updated
UPDATE customer SET public_id = gen_random_uuid()
WHERE ctid IN (
    SELECT ctid FROM customer
    WHERE public_id IS NULL LIMIT 5000);

CREATE UNIQUE INDEX CONCURRENTLY customer_public_id_key
    ON customer (public_id);
```

Setting the default first means rows inserted during the backfill are already populated. CREATE INDEX CONCURRENTLY cannot run inside a transaction block, so migration tools that wrap each file in one need that wrapper switched off. If the build fails, it leaves an invalid index behind that you must drop before retrying.

## What random keys cost

Version 4 values arrive in no particular order. Inserts therefore land all over the B-tree rather than at its right edge, which dirties more pages, produces more full-page images in the write-ahead log, and hurts cache hit rates once the index outgrows memory. For small tables this is irrelevant. For heavy append workloads, consider a bigint identity as the primary key with a UUID as a separate public identifier, or a time-ordered UUID. PostgreSQL 18 adds uuidv7() for the latter.

## Two things it does not do

- It offers no name-based UUIDs. If you need version 3 or 5, derived from a namespace and a string, that is still the job of uuid-ossp.

- It is not a secret-management scheme. A hard-to-guess identifier in a URL does not replace an authorization check on the row.

Old schemas calling uuid_generate_v4() can switch defaults with ALTER COLUMN ... SET DEFAULT. Existing values stay valid and need no conversion, and the extension can be dropped once nothing depends on it.
