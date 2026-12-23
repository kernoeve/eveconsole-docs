# Storage & PostgreSQL

EVE Console keeps everything it knows in a database. By default that's a single **SQLite** file on your machine, and nothing you do is required to keep it that way. From 0.9.13 you can instead point the app at a **PostgreSQL** server — which is what lets several clients, on several machines, share one set of data, and what makes the [background worker](background-processing.md) able to run on its own.

!!! info "Opt-in — nothing moves on its own"

    Existing installations keep opening the same SQLite file they always have. You switch engines deliberately, in Settings, and the app offers to copy your existing data across before anything changes.

<details class="tip" open>
<summary>Video walkthrough — Database Setup: backups, retention and PostgreSQL (9 min)</summary>
<div class="video-embed">
<iframe src="https://www.youtube-nocookie.com/embed/YP62Ys5Hb9w" title="EVE Console: Database Setup" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
</details>

## SQLite vs. PostgreSQL

| | **SQLite** (default) | **PostgreSQL** |
|---|---|---|
| Setup | none — a local file | you run (or rent) a server |
| Data location | `EveConsole.db` on this machine | on the server |
| Multiple clients | one at a time (the file is held exclusively) | many at once, sharing one dataset (one desktop app per user on each machine) |
| Headless [background worker](background-processing.md) | not alongside a desktop client on the same machine | yes — that's the point |
| Backups | file copy / built-in backup | built-in backup, using `pg_dump` from PostgreSQL's client tools |

If you only ever run one client on one machine, SQLite is the simpler choice and there's no reason to change. Reach for PostgreSQL when you want more than one client on the same data, or a background process that keeps polling after the app is closed.

## What you need

A PostgreSQL server EVE Console can reach, and a database it can create its tables in. The simplest arrangement is a database owned by the connecting user, which grants everything needed without any further permissions:

```sql
CREATE DATABASE eveconsole OWNER myuser;
```

The server can be on the same machine, on your LAN, or anywhere you can reach it over the network.

If you have Docker, the compose file in the source tree sets up both at once: a PostgreSQL server with the `eveconsole` database, and a [background worker](background-processing.md) beside it. See [Running in Docker](running-on-linux.md#running-in-docker).

## Switching to PostgreSQL

Open **Settings** (the **⚙** gear, top-right) ▸ **Database**.

1. Under **Database Type**, choose **PostgreSQL**.
2. In the **PostgreSQL Server** panel, fill in **Host**, **Port**, **Database**, **Username** and **Password**.
3. Click **Test Connection**. The app connects and reports what it found.
4. If the server answers and you still have a SQLite database to bring over, a copy offer appears:
    - **Bring your existing data across** — the destination is empty; your current data is copied in.
    - **Replace what is on the server** — the destination already holds tables; the panel turns red, because the copy **erases first**. Read the message before you confirm.
5. Click **Save and Restart**. Unlike the rest of Settings, which saves as you go, the engine choice waits for this button, because it takes effect only on a restart. The title bar then shows which database is open.

!!! warning "The copy is one-off, and the confirmation matters"

    Copying is a snapshot taken when you click, not ongoing replication. And copying into a database that already holds data **overwrites it** — the app says so and turns the panel red first, but there is no undo once you confirm.

### Where the password is stored

The connection password isn't kept readable in `config.json`. Where it goes depends on your system, and a short line next to the password field in Settings says which applies:

- **Windows** — encrypted by Windows for your account on this machine.
- **Linux** — in your desktop keyring, with only a reference in `config.json`. With no keyring to use, it's stored in `config.json` as typed; install `libsecret-tools` (`secret-tool`) to have it kept in the keyring.
- **macOS** — in your Keychain, with only a reference in `config.json`.

Kept any of these ways it's per-user, so a copied `config.json` doesn't carry a usable password, and you type it once on the new machine.

### When the password can't be read

If the saved password can't be read at start, EVE Console says why and asks for it: no keyring is running in this session, the keyring is locked or refused, or the password was saved by another account or on another computer.

- **Try again** asks the keyring once more, after you've started or unlocked it.
- **Use this password** connects with the one you type and saves it.
- **Quit** closes the app and changes nothing.

!!! note "Headless workers can't read the keyring"

    Because a saved password in a keyring or Keychain lives behind a login session, a [background worker](background-processing.md) running as a service has no way to read it. For those, supply the connection string through an environment variable instead — see [Background processing](background-processing.md) and [Running on Linux](running-on-linux.md).

## Keeping a shared database fast

From 0.9.20, the client doing the [background work](background-processing.md) looks after a PostgreSQL server's own cleanup. Every ten minutes it checks that nothing is holding that cleanup back, and gives the space back from a table that has filled up with old rows: one at least 80 % empty, with 256 MB or more to win back. It does one table at a time and there's nothing to set.

A database that grew for months can shrink a lot on the first day. While a table is being compacted, anything reading it waits, for seconds or up to a few minutes on a large one, and the server needs free disk space for a second copy of what the table really holds.

A session that has held cleanup back for more than 30 minutes is named in the [Error Log](tools/error-log.md) with its address. If it isn't EVE Console's, close it yourself.

Versions before 0.9.20 could hold cleanup back while they waited for their turn at the background work. The new version stops them doing it, but update every computer all the same.

## Backups

Backups and restores work on both engines, from **Settings ▸ Database**:

- On **SQLite**, a backup is a copy of the database file.
- On **PostgreSQL**, backups and restores run through **`pg_dump`** / `pg_restore`, which come with PostgreSQL's client tools: `postgresql-client` on Debian or Ubuntu, `postgresql` on Arch, the command line tools in the Windows installer, or on a Mac [Homebrew, Postgres.app or the EDB installer](running-on-macos.md#backups-on-postgresql-pg_dump). EVE Console looks for them on the system path and in the usual install folders, and **Check for pg_dump** shows which it found. The [Docker](running-on-linux.md#running-in-docker) image carries its own.

You can enable scheduled backups, choose an interval, set how many to keep, and take a manual backup on demand. The storage breakdown (what's taking up space) works the same way on both engines.

## Data retention

**Settings ▸ Data Retention** sets how long EVE Console keeps data it can afford to forget. Each kind of data has its own rule: tick **Purge … older than**, set the number of days, and the rule runs once a day. **Purge Now** runs it straight away, and each rule shows when it last ran.

**Agent Activity**, **Direct Messages** and **Group Chat** are on by default. Every other rule is off until you turn it on.

| Rule | Removes | Default | Shortest |
| --- | --- | --- | --- |
| **Error Log** | entries in the [Error Log](tools/error-log.md) | 30 days | 7 days |
| **Kill Mails ▸ Characters / Corps** | kills and losses of your own characters and corporations | 365 days | 30 days |
| **Kill Mails ▸ Others** | everyone else's kills | 7 days | 7 days |
| **Price History** | daily market history, and the price snapshots built from it | 90 days | 30 days |
| **Game Log** | parsed game-log events | 365 days | 30 days |
| **Chat Messages** | stored chat messages (intel sightings already parsed are kept) | 90 days | 30 days |
| **Intel history** | [intel](tools/intel.md) reports, the pilots named in them, and where each pilot was last seen | 90 days | 7 days |
| **Direct Messages** | saved direct messages from [Jabber](jabber.md), [Mumble](mumble.md) and [IRC](irc.md); unread ones are never removed | 30 days | 1 day |
| **Group Chat** | saved messages from Jabber rooms and IRC channels; unread ones are never removed, and Mumble channel chat is never saved | 30 days | 1 day |
| **Agent Activity** | the record of past [AI Agent](ai-agent-eden.md) exchanges, which the usage and cost figures are built from | 90 days | 7 days |

### Kill mails

Kill mails are usually the largest thing in the database, so these two rules are the ones that free the most space. A purge removes the kill and everything attached to it: attackers, items, references and zKillboard flags.

- **Characters / Corps** — a kill counts as yours when one of your characters, or any corporation you have added, is the victim or among the attackers. That includes every corporation you have added, not only the ones marked personal, and it doesn't matter whether its token still works.
- **Others** — everything else: the [zKillboard](zkillboard.md) feed and fights you only watched. On a database that captures all kills, this is nearly all of them.

The two windows let you keep your own history for a year while keeping only a week of everyone else's.

!!! warning "Purged kills are gone"

    To get deleted kills back you have to fetch them again from ESI or zKillboard, and ESI only serves recent ones.

If you had the older single kill-mail rule turned on, both rules start from its setting and window.

### Game and chat logs

Purging game-log events or chat messages leaves the `.log` files on disk alone. As long as those files exist, you can load the data again with **Import Past Logs** or **Import Past Chat** — see [Logs & Map Data](logs-and-map-data.md).

!!! note "The file doesn't shrink by itself"

    Purging removes rows, but SQLite reuses the freed space rather than giving it back, so the file only gets smaller after **Settings ▸ Database ▸ Shrink Database**. The **Storage Breakdown** on the same tab shows where the space went.

## Notes for the SQL-minded

Moving from SQLite to PostgreSQL meant reconciling roughly sixty places where the two dialects disagree — `LIKE` is case-sensitive on PostgreSQL, booleans aren't integers, `COUNT` returns `bigint`, dates aren't strings, and `REAL` is 32-bit (which had been quietly truncating large ISK figures on the way in). This is all handled inside the app; it's noted here only so that, if you inspect the database directly, you know the schema is written to satisfy PostgreSQL's stricter type checking.

---

*Postgres, PostgreSQL and the Slonik Logo are trademarks or registered trademarks of the PostgreSQL Community Association of Canada, and used with their permission.*
