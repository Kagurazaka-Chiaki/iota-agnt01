# Logs

This folder stores detailed run logs, long-form notes, and structured records that are too verbose for `.agent/RUNLOG.md`.

Use `.agent/RUNLOG.md` as the factual index and recent-summary file. Archive older factual runlog summaries in `.agent/history/runlog/`; create shards here only for extra detail.

Suggested names:

```text
YYYY-MM-DD-batch-001.md
YYYYMMDD-HHMM-<run-slug>.md
```

Each shard should include:

- goal
- active batch and tasks
- files changed
- checks run
- checkpoint commits
- blockers
- stop reason
- next recovery point

Keep long-running files under an 800-1000 line soft limit. If a log grows beyond that, split it by date, batch, or run id and leave an index entry in `.agent/RUNLOG.md`.
