# writing-sync

Syncs a writer's selected local files to a remote reading copy and brings remote edits
back. The one skill, `skills/writing-sync`, wraps the `drive-sync` CLI for Google
Drive/Docs; the code is in its `scripts/drive_sync/`. A new destination (Royal Road and
similar) is a separate skill in this package, not a mode of this one.
creative-writing-skills ships this skill in its plugin through
`[dependencies.writing-sync]` in its own `mars.toml`.

## Commands

```bash
# unit tests, offline with a fake Drive (~3 min), from skills/writing-sync/
UV_PROJECT_ENVIRONMENT=/tmp/writing-sync-venv PYTHONDONTWRITEBYTECODE=1 \
  uv run --locked python -m unittest discover -s tests
meridian mars check   # package and frontmatter, from the package root
```

Keep the environment out of the skill folder: Mars packages that folder, and a `.venv/`
there fails `mars check` ("authored package entry escapes package root").

`tests/live_*.py` run against production Google services. Ask the user before running
any of them, and follow `skills/writing-sync/tests/TESTING.md`.
