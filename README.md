# agent-memory-files

[![PyPI version](https://img.shields.io/pypi/v/trysac-agent-memory-files)](https://pypi.org/project/trysac-agent-memory-files/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-agent-memory-files)](LICENSE)
[![CI](https://github.com/Trysac/u027-agent-memory-files/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u027-agent-memory-files/actions/workflows/ci.yml)

Agent memory stored as Markdown files with JSON-valued frontmatter, ranked keyword search, an index file and deterministic compaction

## Problem

Coding agents and assistants often keep long-lived notes between sessions, and teams who build
them usually end up with an ad-hoc folder of text files or an extra database. A loose folder has no
schema, no search ranking and grows without bound; a database hides the notes from people who want
to read or edit them by hand. This package stores each memory as one Markdown file with a small
JSON-valued frontmatter, ranks keyword searches over titles, tags and bodies, writes an `INDEX.md`
and merges old memories into per-tag summaries with a pluggable summarizer. It is a single-writer,
local-folder store: there are no cross-process locks, no embeddings and no network access.

## Install

```sh
pip install trysac-agent-memory-files
# or
uv add trysac-agent-memory-files
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

```python
import tempfile
from datetime import datetime, timedelta, timezone
from pathlib import Path

from agent_memory_files import ConcatSummarizer, Memory, MemoryStore, compact

now = datetime(2026, 11, 1, tzinfo=timezone.utc)
old = now - timedelta(days=60)

with tempfile.TemporaryDirectory() as tmp:
    store = MemoryStore(Path(tmp), clock=lambda: now)
    for i, title in enumerate(
        ["Deploys are blue-green", "Deploys need approval", "Deploy on Tuesday"]
    ):
        store.save(Memory(f"deploy-{i}", title, "Team rule.", ("deploy",), old, old))
    store.save(Memory("db-host", "Database host", "Primary is db1.", ("infra",), now, now))

    memory, score = store.search("database")[0]
    print(f"{memory.id}={score}")  # db-host=3

    report = compact(store, ConcatSummarizer(), max_age=timedelta(days=30))
    print(",".join(report.created_ids))  # compacted-deploy-20261101
    print(",".join(m.id for m in store.list()))  # compacted-deploy-20261101,db-host
    print(store.write_index().name)  # INDEX.md
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
