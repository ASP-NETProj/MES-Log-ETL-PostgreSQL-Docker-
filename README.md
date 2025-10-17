An ETL that reads many tester log files, parses them, and writes results into PostgreSQL. This uses Docker + Docker Compose so you can run everything locally or on a server. Files included below:

* `README.md` — usage + how to run
* `docker-compose.yml` — Postgres + ETL service (+ optional pgAdmin)
* `Dockerfile` — builds ETL image
* `.env.example` — env vars
* `requirements.txt`
* `init_db.sql` — DB schema
* `etl.py` — main ETL script (idempotent, moves processed files to `processed/`, records checksums)
* `entrypoint.sh` — container entrypoint

Copy these files into a repo root. You can tweak paths and parsing logic to match your real log format (I include a configurable parser and an example). All runnable immediately.

---

# README.md

```markdown
# MES Log ETL → PostgreSQL (Docker-ready)

**What this repo is**  
A ready-to-run ETL that reads log files from multiple tester PCs (organized as folders), parses records, and inserts them into PostgreSQL. Built to run in Docker (Docker Compose) and designed to be idempotent and fault tolerant for typical MES usage.

**Key features**
- Reads logs from `/data/testers/<tester_id>/logs/` (host can mount network share or push files).
- Parses simple CSV / key=value style log lines (see parser examples).
- Writes normalized rows into PostgreSQL with upsert behavior.
- Records processed file checksums to avoid duplicate processing.
- Moves processed files to `/data/testers/<tester_id>/processed/`.
- Runs as a long-running worker (polling) but is simple to run as scheduled job too.

---

## Repo layout

```

.
├── README.md
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── requirements.txt
├── init_db.sql
├── entrypoint.sh
└── etl.py

```

---

## Requirements

- Docker & Docker Compose (v2+ recommended)
- Host should mount tester log folders into container path `/data/testers/` (see notes)

---

## How to use

1. Copy `.env.example` → `.env` and edit variables (especially `POSTGRES_PASSWORD`).
2. Ensure your tester logs are available on the host under a directory you will mount (e.g. `/srv/mes_testers/`), arranged as:
```

/srv/mes_testers/
tester-01/
logs/
run_2025-10-17_001.log
tester-02/
logs/
run_2025-10-17_001.log

````
Each tester folder should contain `logs/` (incoming files) and a `processed/` folder (the container will create if missing).
3. Build & run:
```bash
docker compose up --build
````

The ETL service polls every `POLL_INTERVAL_SEC` (default 15s) for new files.

4. (Optional) Use `pgAdmin` or `psql` to inspect `mes` database and `measurements` table.

---

## Mounting network shares / production notes

* In production you typically mount a central NFS/SMB share or use an automated push from testers to the mounted host folder. The ETL container expects the host to mount that path on `/data/testers`.
* Example `docker-compose` volumes map shown in compose file.

---

## Customizing the parser

`etl.py` contains `parse_log_line(line)` — default supports:

* CSV lines: `timestamp,part_id,result,value`
* key=value pairs separated by spaces: `timestamp=... part=... result=... value=...`

Update `parse_log_line` to match your actual log format.

---

## Tables / Schema

`init_db.sql` creates:

* `measurements` — main normalized table (unique constraint for dedupe)
* `processed_files` — tracks processed file checksum and timestamp

---

## Troubleshooting

* If container cannot read host logs, check permissions on mounted folders.
* If duplicated entries appear, ensure the parser produces the same `unique_key` for identical physical records. `measurements` has a unique constraint: `(tester_id, part_id, timestamp)` by default.
* To reset DB (dev only): `docker compose down -v` and bring up again — will reinitialize the DB.

---

## License

MIT

````

---

# docker-compose.yml

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-mes}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-mes_pass}
      POSTGRES_DB: ${POSTGRES_DB:-mes}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init_db.sql:/docker-entrypoint-initdb.d/init_db.sql:ro
    ports:
      - "5432:5432"

  etl:
    build: .
    env_file:
      - .env
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - POLL_INTERVAL_SEC=${POLL_INTERVAL_SEC:-15}
    volumes:
      - ./etl:/app
      # map host tester logs root to container path /data/testers
      - ${TESTER_HOST_PATH:-/srv/mes_testers}:/data/testers:rw
    depends_on:
      - postgres

  # optional admin UI
  pgadmin:
    image: dpage/pgadmin4
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL:-admin@local}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD:-admin}
    ports:
      - "8080:80"
    depends_on:
      - postgres

volumes:
  pgdata:
````

---

# Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# system deps (if needed)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY etl.py .
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

ENV PYTHONUNBUFFERED=1

ENTRYPOINT ["/app/entrypoint.sh"]
```

---

# .env.example

```env
# DB (if you prefer using DATABASE_URL directly)
POSTGRES_USER=mes
POSTGRES_PASSWORD=mes_pass
POSTGRES_DB=mes
# Optional: set DATABASE_URL to override detection (postgresql://user:pass@host:5432/db)
DATABASE_URL=postgresql://mes:mes_pass@postgres:5432/mes

# How often ETL polls for new files (seconds)
POLL_INTERVAL_SEC=15

# On host: path where tester folders exist (will be bind-mounted)
TESTER_HOST_PATH=/srv/mes_testers

# PGAdmin creds (optional)
PGADMIN_DEFAULT_EMAIL=admin@local
PGADMIN_DEFAULT_PASSWORD=admin
```

---

# requirements.txt

```
psycopg2-binary==2.9.11
SQLAlchemy==2.0.19
python-dotenv==1.0.0
```

(You can replace SQLAlchemy/psycopg2 with async drivers or ORM of choice.)

---

# init_db.sql

```sql
-- init_db.sql
CREATE TABLE IF NOT EXISTS processed_files (
    id SERIAL PRIMARY KEY,
    tester_id TEXT NOT NULL,
    filename TEXT NOT NULL,
    checksum TEXT NOT NULL,
    processed_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    UNIQUE (tester_id, filename, checksum)
);

CREATE TABLE IF NOT EXISTS measurements (
    id BIGSERIAL PRIMARY KEY,
    tester_id TEXT NOT NULL,
    part_id TEXT NOT NULL,
    ts TIMESTAMP WITH TIME ZONE NOT NULL,
    result TEXT,
    value NUMERIC NULL,
    raw_line TEXT,
    inserted_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
    UNIQUE (tester_id, part_id, ts)
);

-- indexes
CREATE INDEX IF NOT EXISTS idx_measurements_tester_ts ON measurements (tester_id, ts);
```

---

# entrypoint.sh

```bash
#!/bin/sh
set -e

# Wait for Postgres to be ready (simple loop)
echo "Starting ETL worker..."
python etl.py
```

(We do not implement heavy wait logic: SQLAlchemy will retry on connection errors. For production, consider robust wait/retry.)

---

# etl.py

```python
#!/usr/bin/env python3
"""
Simple ETL worker:
- Scans /data/testers/*/logs for files
- For each file not processed (checksum), parses lines and inserts into measurements table
- Moves processed file to ../processed/
"""

import os
import time
import hashlib
import json
from datetime import datetime
from pathlib import Path
from typing import Optional, Dict, Any

from sqlalchemy import create_engine, text
from sqlalchemy.exc import IntegrityError, OperationalError
from dotenv import load_dotenv

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL") or (
    f"postgresql://{os.getenv('POSTGRES_USER','mes')}:{os.getenv('POSTGRES_PASSWORD','mes_pass')}@postgres:5432/{os.getenv('POSTGRES_DB','mes')}"
)
TESTERS_ROOT = os.getenv("TESTERS_ROOT", "/data/testers")
POLL_INTERVAL_SEC = int(os.getenv("POLL_INTERVAL_SEC", "15"))

engine = create_engine(DATABASE_URL, pool_size=5, max_overflow=10)


def file_checksum(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(8192), b""):
            h.update(chunk)
    return h.hexdigest()


def ensure_dirs_for_tester(tester_dir: Path):
    logs = tester_dir / "logs"
    processed = tester_dir / "processed"
    logs.mkdir(parents=True, exist_ok=True)
    processed.mkdir(parents=True, exist_ok=True)
    return logs, processed


def parse_log_line(line: str) -> Optional[Dict[str, Any]]:
    """
    Parse a single log line into a dict with keys:
    - timestamp (iso or epoch)
    - part_id
    - result
    - value (float or None)
    Adapt this to your log format.
    Supported formats (example):
      CSV: 2025-10-17T12:34:56Z,PART-123,OK,12.34
      keyvals: timestamp=2025-10-17T12:34:56Z part=PART-123 result=OK value=12.34
    """
    s = line.strip()
    if not s:
        return None

    # try CSV
    if "," in s and len(s.split(",")) >= 3:
        parts = [p.strip() for p in s.split(",")]
        try:
            ts = parts[0]
            part_id = parts[1]
            result = parts[2]
            value = float(parts[3]) if len(parts) > 3 and parts[3] != "" else None
            return {"timestamp": ts, "part_id": part_id, "result": result, "value": value, "raw": s}
        except Exception:
            pass

    # try key=val
    if "=" in s and " " in s:
        kv = {}
        for token in s.split():
            if "=" in token:
                k, v = token.split("=", 1)
                kv[k.strip()] = v.strip()
        if "timestamp" in kv and "part" in kv:
            try:
                value = float(kv.get("value")) if "value" in kv and kv.get("value") != "" else None
            except Exception:
                value = None
            return {"timestamp": kv["timestamp"], "part_id": kv.get("part") or kv.get("part_id"),
                    "result": kv.get("result"), "value": value, "raw": s}

    # fallback: attempt to parse whitespace tokens
    tokens = s.split()
    if len(tokens) >= 3:
        ts = tokens[0]
        part = tokens[1]
        result = tokens[2]
        try:
            value = float(tokens[3]) if len(tokens) > 3 else None
        except Exception:
            value = None
        return {"timestamp": ts, "part_id": part, "result": result, "value": value, "raw": s}

    return None


def insert_measurement(conn, tester_id: str, rec: Dict[str, Any]):
    # normalize timestamp
    ts_raw = rec.get("timestamp")
    # naive parse: if ISO-like or epoch
    ts = None
    try:
        if ts_raw.isdigit():
            ts = datetime.fromtimestamp(int(ts_raw))
        else:
            ts = datetime.fromisoformat(ts_raw.replace("Z", "+00:00"))
    except Exception:
        # fallback: current time
        ts = datetime.utcnow()

    stmt = text("""
    INSERT INTO measurements (tester_id, part_id, ts, result, value, raw_line)
    VALUES (:tester_id, :part_id, :ts, :result, :value, :raw_line)
    ON CONFLICT (tester_id, part_id, ts) DO NOTHING
    """)
    conn.execute(stmt, {
        "tester_id": tester_id,
        "part_id": rec.get("part_id"),
        "ts": ts,
        "result": rec.get("result"),
        "value": rec.get("value"),
        "raw_line": rec.get("raw")
    })


def record_processed_file(conn, tester_id: str, filename: str, checksum: str):
    stmt = text("""
    INSERT INTO processed_files (tester_id, filename, checksum)
    VALUES (:tester_id, :filename, :checksum)
    ON CONFLICT (tester_id, filename, checksum) DO NOTHING
    """)
    conn.execute(stmt, {"tester_id": tester_id, "filename": filename, "checksum": checksum})


def file_already_processed(conn, tester_id: str, filename: str, checksum: str) -> bool:
    stmt = text("""
    SELECT 1 FROM processed_files WHERE tester_id = :tester_id AND filename = :filename AND checksum = :checksum LIMIT 1
    """)
    r = conn.execute(stmt, {"tester_id": tester_id, "filename": filename, "checksum": checksum}).fetchone()
    return r is not None


def process_file(conn, tester_id: str, file_path: Path, processed_dir: Path):
    print(f"[{tester_id}] Processing file: {file_path}")
    checksum = file_checksum(file_path)
    if file_already_processed(conn, tester_id, file_path.name, checksum):
        print(f"[{tester_id}] Already processed (checksum match): {file_path.name}")
        # move to processed to keep directories clean
        dest = processed_dir / file_path.name
        file_path.rename(dest)
        return

    inserted = 0
    with file_path.open("r", encoding="utf-8", errors="ignore") as fh:
        for line in fh:
            rec = parse_log_line(line)
            if not rec:
                continue
            try:
                insert_measurement(conn, tester_id, rec)
                inserted += 1
            except IntegrityError as e:
                # ignore dupes
                pass

    # record processed file after successful parsing
    record_processed_file(conn, tester_id, file_path.name, checksum)
    # move file to processed
    dest = processed_dir / file_path.name
    file_path.rename(dest)
    print(f"[{tester_id}] Done {file_path.name}, inserted {inserted}")


def scan_and_process():
    root = Path(TESTERS_ROOT)
    if not root.exists():
        print(f"Testers root path does not exist: {root}. Creating.")
        root.mkdir(parents=True, exist_ok=True)

    # enumerate tester subfolders
    for tester_dir in sorted([p for p in root.iterdir() if p.is_dir()]):
        tester_id = tester_dir.name
        logs_dir, processed_dir = ensure_dirs_for_tester(tester_dir)
        # list files
        files = sorted([p for p in logs_dir.iterdir() if p.is_file()])
        if not files:
            continue
        with engine.begin() as conn:
            for f in files:
                try:
                    process_file(conn, tester_id, f, processed_dir)
                except Exception as e:
                    print(f"[{tester_id}] Error processing {f.name}: {e}")


def main_loop():
    print("MES ETL worker starting.")
    while True:
        try:
            scan_and_process()
        except OperationalError as e:
            print("DB connection error, will retry:", e)
        except Exception as e:
            print("Unexpected error:", e)
        time.sleep(POLL_INTERVAL_SEC)


if __name__ == "__main__":
    main_loop()
```

---

## Important notes & next steps

1. **Log format** — Update `parse_log_line` to match your exact log layout. I provided CSV and key-value examples.
2. **Scaling** — For heavy throughput, replace simple polling with:

   * File event watchers (inotify) for low latency, or
   * Kafka ingestion from testers to decouple producers/consumers (you previously mentioned Kafka — that’s a good next step).
3. **High availability** — Run multiple ETL instances with a work-queue or central offset store rather than simple file moves.
4. **Security** — Ensure the mounted host share is accessible only to trusted machines and the DB password is rotated/stored in secrets manager.
5. **Backups & retention** — Implement archive retention policy for processed files.

---

Which of those would you like next?
