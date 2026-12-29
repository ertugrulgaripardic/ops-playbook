# PostgreSQL slow query notes

Notes on investigating a query that suddenly got slower. The table names below (`orders`, `customers`) are made up for the examples. Run these on a replica or a test copy when you can: `EXPLAIN ANALYZE` really executes the query.

## 1. Find the slow statements

```sql
-- needs the pg_stat_statements extension
SELECT calls, round(mean_exec_time::numeric, 2) AS mean_ms,
       round(total_exec_time::numeric) AS total_ms, left(query, 100) AS query
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

## 2. Read the plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.total
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.state = 'pending' AND o.created_at > now() - interval '1 day';
```

What to look at first:

| In the output | What it tells you |
|---|---|
| `Execution Time` | Real run time, not the estimate |
| `rows=` estimated vs `actual rows=` | A big gap means the planner has bad statistics |
| `Seq Scan` on a big table | Missing index, or the planner thinks it is cheaper |
| `Buffers: shared hit / read` | `hit` = from cache, `read` = from disk. Huge numbers for few rows is a warning sign |
| `Rows Removed by Filter` | Many rows read, few kept: the index is not selective enough |

## 3. Statistics and the planner

The planner picks a plan from table statistics. If the statistics are stale, the plan can change for the worse even though the query did not.

```sql
SELECT relname, n_live_tup, n_dead_tup, last_analyze, last_autoanalyze, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;

ANALYZE orders;          -- refresh statistics, cheap and safe
```

## 4. Autovacuum settings per table

Large tables change a lot before the default threshold (a percentage of rows) is reached. One table can be tuned without touching the rest:

```sql
ALTER TABLE orders SET (
  autovacuum_analyze_scale_factor = 0.01,
  autovacuum_vacuum_scale_factor  = 0.02
);
```

## 5. Tables that are updated a lot

- Every update leaves a dead row version behind until vacuum cleans it up.
- Index scans then walk through dead entries and slow down, even if the query returns few rows.
- A partial index (for example `WHERE state = 'pending'`) stays small when most rows are in other states.
- Check `n_dead_tup` and the index size before adding more indexes.

## 6. Checklist

1. Did the plan change? Compare with an older `EXPLAIN`.
2. When was the table last analyzed and vacuumed?
3. Many dead tuples or a bloated index? Consider `VACUUM` or `REINDEX CONCURRENTLY`.
4. Any long-running transaction holding the vacuum back? (`pg_stat_activity`, look at `xact_start`)
5. Did the data volume or distribution change?
