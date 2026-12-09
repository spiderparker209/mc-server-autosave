# mc-server-autosave

local wrapper script to run a private survival server, grab periodic world backups, and keep raw session logs in one place.

## Usage

- Starts the server process and writes stdout/stderr to `logs/`
- Copies region/world snapshots on an interval so I can roll back if something breaks
- Mostly just for personal testing and co-op sessions, nothing fancy

## Notes

Logs are raw server output. If a session ends weird or times out while I'm away, the timestamps in `logs/` might look slightly off.

---

> Co-authored with @trentdm88
