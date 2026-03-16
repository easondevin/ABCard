## Cursor Cloud specific instructions

### Project overview

ABCard is a Python/Streamlit automation tool. See `README.md` for full details. Key modules are all in the repo root (`ui.py`, `browser_payment.py`, `auth_flow.py`, etc.).

### Running the app

1. Start Xvfb (required for headed Chromium, `--headless=new` is detected by Stripe):
   ```
   Xvfb :99 -screen 0 1920x1080x24 -ac -nolisten tcp &
   export DISPLAY=:99
   ```
2. Start the Streamlit UI:
   ```
   streamlit run ui.py --server.address 0.0.0.0 --server.port 8503 --server.headless true
   ```
3. Dev mode (shows logs/advanced settings): append `-- --dev` to the streamlit command.

### Tests

```
python3 -m unittest test_all -v
```

All 23 tests run with mocks — no external services needed.

### Linting

No project-level linter config exists. `ruff check .` can be used; expect ~50 pre-existing warnings in the codebase.

### Gotchas

- `playwright` is **not** in `requirements.txt` — install it separately (`pip install playwright && playwright install chromium`).
- `config.json` must exist (copy from `config.example.json`). The app reads it at import time; missing file won't crash but some defaults differ.
- The `~/.local/bin` directory must be on `PATH` for `streamlit` and `playwright` CLI commands to be found.
- SQLite DB (`data.db`) auto-initializes on first import of `database.py`.
