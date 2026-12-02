# PostgreSQL & SQL Server: Practical Tips for Application Developers

I've worked with both **PostgreSQL** and **Microsoft SQL Server** in production. Most database performance problems come from a few common mistakes.

## 1. Index for your queries, not your tables

~~~sql
-- Frequent query: unpaid invoices for a vendor, newest first
SELECT id, amount, due_date
FROM invoices
WHERE vendor_id = 42 AND status = 'PENDING'
ORDER BY due_date DESC;

-- Matching composite index
CREATE INDEX idx_invoices_vendor_status_due
    ON invoices (vendor_id, status, due_date DESC);
~~~

Column order matters: equality filters first, then sort columns.

## 2. Read the query plan

~~~sql
-- PostgreSQL
EXPLAIN ANALYZE SELECT ...;
~~~

In SQL Server, enable **Include Actual Execution Plan** in SSMS. Look for full table scans on large tables.

## 3. Paginate properly

~~~sql
-- OFFSET gets slower as pages grow
SELECT * FROM events ORDER BY id LIMIT 50 OFFSET 100000;

-- Keyset pagination stays fast
SELECT * FROM events WHERE id > 100050 ORDER BY id LIMIT 50;
~~~

## 4. Always use parameterized queries

~~~python
# ❌ SQL injection risk
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")

# ✅ Safe
cursor.execute("SELECT * FROM users WHERE email = %s", [email])
~~~

ORMs like Django and SQLAlchemy do this for you — avoid raw string formatting.

## 5. Keep transactions short

Long transactions hold locks and block other users. Do slow work (API calls, file processing) **outside** the transaction.

## 6. PostgreSQL vs SQL Server quick reference

| Task | PostgreSQL | SQL Server |
|------|------------|------------|
| Limit rows | LIMIT 10 | TOP 10 / OFFSET FETCH |
| Auto ID | GENERATED ALWAYS AS IDENTITY | IDENTITY(1,1) |
| JSON | jsonb (indexable) | NVARCHAR + JSON functions |
| Upsert | INSERT ... ON CONFLICT | MERGE |
| Current time | now() | GETDATE() / SYSDATETIME() |

## 7. Operational basics

- Use **connection pooling** (PgBouncer, or the ORM's pool)
- Automate backups and **test restores**
- Run migrations through code (Django migrations / Alembic), never by hand in production
- Monitor slow queries (pg_stat_statements in PostgreSQL, Query Store in SQL Server)

---
*Part of my [Backend Engineering Notes](./README.md) series.*
