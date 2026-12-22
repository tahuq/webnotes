# Nadedes: reading autovacuum timestamps and n_dead_tup in PostgreSQL

Nadedes is a cheat sheet for pg_stat_user_tables, where last_autovacuum stays NULL until autovacuum has processed that table.

## Column meanings

| Column | What it holds |

| last_autovacuum | When the autovacuum daemon last vacuumed the table. Manual runs go to last_vacuum. |

| last_autoanalyze | When the daemon last analyzed it. Manual ANALYZE is recorded in last_analyze. |

| n_dead_tup | Estimated number of dead row versions. |

| n_live_tup | Estimated number of live rows. |

| n_mod_since_analyze | Estimated rows changed since the last analyze. |

`VACUUM FULL` rewrites the table and does not count toward `last_vacuum`.

## When the numbers move

These are cumulative statistics, not a live read of the heap. A backend accumulates counts and reports them after its transaction ends, when it is idle, at most about once per second. A long-running transaction's inserts, updates and deletes are therefore largely invisible here until it finishes. The timestamps are written when a vacuum or analyze completes, so a worker still running leaves the old value in place. Check `pg_stat_progress_vacuum` to see work in flight.

Within one transaction of your own, repeated reads may return a cached snapshot, governed on PostgreSQL 15 and later by `stats_fetch_consistency`. Call `pg_stat_clear_snapshot()` or start a new transaction when polling.

## A triage query

```
SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(50 + 0.2 * c.reltuples) AS vac_trigger,
       last_autovacuum,
       last_autoanalyze
FROM pg_stat_user_tables s
JOIN pg_class c ON c.oid = s.relid
ORDER BY n_dead_tup DESC
LIMIT 10;
```

The trigger column uses the stock settings: `autovacuum_vacuum_threshold` of 50 plus `autovacuum_vacuum_scale_factor` of 0.2 times the row estimate. A table with 1,000,000 rows becomes eligible once dead tuples exceed 200,050. For analyze the defaults are 50 and 0.1, applied to changed rows, giving 100,050 for the same table. Per-table storage parameters override these, and the query above does not read them; inspect `pg_class.reloptions`.

## Tightening one busy table

```
ALTER TABLE events SET (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_analyze_scale_factor = 0.01
);
```

## Traps

- A crash or immediate shutdown discards cumulative statistics. After recovery, NULL timestamps do not prove the table was never vacuumed.

- A recent `last_autovacuum` with a high `n_dead_tup` often means old snapshots prevent removal. Look for long transactions in `pg_stat_activity`, stale replication slots and forgotten prepared transactions.

- The daemon wakes on `autovacuum_naptime`, one minute by default, and is limited by `autovacuum_max_workers`. Crossing a threshold does not mean immediate processing.

- Autovacuum does not analyze a partitioned parent table. Run `ANALYZE` on the parent yourself if the planner needs statistics for the whole hierarchy.

- Setting `log_autovacuum_min_duration` to 0 logs each autovacuum action, which gives a history that the single timestamp cannot.
