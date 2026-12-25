# Plan: the dashboard becomes a dashboard for all work

Status: proposed, 25 December 2026. Nothing below is built yet.

The dashboard at http://192.168.1.84:3005 is Firefox's home page. Today it shows
the homelab: service status, the last backup and bookmarks. This plan turns it
into the first page for work. For now that is pic2book only (personalized
books, printed and shipped; K2V Labs' first product), including the K2V
Business board that tracks the company setup. Other projects can be added
later by naming them in the snapshot script. The homelab part stays, made
compact.

Decided:

- The page stays open to anyone on the home network, with no login.
- Scope is pic2book only: the Kan Board workspace `pictubook-app` (its Business
  and Development boards) and the `pic2book-app` repository.

## Where the data is

| What | Where it lives | How the dashboard gets it |
| --- | --- | --- |
| Boards and cards for every project, including the K2V Business board and the pic2book Development board | Kan Board on the Mac: `~/.omp/kan-board/data/board.db` (SQLite, all projects) | Snapshot pushed from the Mac (below) |
| Code and project state (commits, `.agent/current-task.md`, `docs/open-questions.md`) | Repos on the Mac under `~/workspace` | Same snapshot |
| Homelab status, backups, bookmarks | The VM | As today |
| Sales, refunds, disputes (after launch) | Stripe, one account per brand | Stripe API, restricted read-only key |
| Alerts, orders by state, printer delays, AI drawing spend (after launch) | pic2book staff API on Cloudflare, behind Cloudflare Access | A new summary endpoint, Access service token |
| Public site up or down (after launch) | pic2book.com and its API | HTTP check from the VM |

Kan Board listens only on `127.0.0.1` with a random port and a session cookie,
so the VM cannot read it, and it should not be opened to the network: it runs
agents. Instead the Mac pushes a read-only snapshot to the VM.

```mermaid
flowchart LR
  subgraph Mac
    KB[(Kan Board board.db)]
    R[Repos in ~/workspace]
    X[mac/work-snapshot.mjs<br/>launchd, every 5 min]
    KB --> X
    R --> X
  end
  subgraph VM
    J[docker/dashboard/data/work.json]
    D[dashboard server.py]
    J --> D
  end
  X -- rsync over ssh --> J
  S[Stripe API] --> D
  P[pic2book staff summary<br/>Cloudflare Access] --> D
  F[Firefox home page] --> D
```

## The page, top to bottom

1. **Today: needs me**
   - **Waiting on me:** pic2book cards labelled `human-task`, cards in Blocked
     or Review, and Business cards In Progress or Waiting on others.
   - **Next deadlines:** the Business board's Recurring cards by due date
     (annual report, quarterly taxes, ST-1, bookkeeping close, renewals, key
     rotation).
   - **Alerts:** pic2book alerts and Stripe disputes after launch, red homelab
     services, a backup that failed or is late.
2. **K2V Labs · pic2book**
   - **Launch progress:** Done against the total on the Business and
     Development boards; the count of open owner questions from
     `docs/open-questions.md`.
   - **Sales** (after launch): orders and revenue for today, 7 days and 30
     days, refunds and disputes, orders by state, orders with the printer past
     their usual time, AI drawing spend.
   - **Build activity:** the last commits in `pic2book-app`, and the "Next" line
     from its `.agent/current-task.md`.
3. **Homelab (compact):** healthy services on one line, only problems
   expanded; bookmarks as today, with a new K2V group (Stripe, Cloudflare, RPI,
   LLC and tax portals, the repo, the docs site).

## Phases

### Phase 1: Kan Board and the repos (now, no new secrets)

- **The script on the Mac:** `mac/work-snapshot.mjs`.
  - It reads Kan Board through its own `store.mjs` (`listWorkspaces`,
    `listBoards`, `getBoard`), so this repo does not depend on Kan Board's
    tables.
  - It reads only the workspace and repository named at the top of the script
    (`pictubook-app` and `~/workspace/projects/pic2book/pic2book-app`).
  - From the repository it adds the branch, uncommitted changes, the last
    commits, the "Next" line from `.agent/current-task.md` and the count of
    open owner questions.
  - It writes `work.json` and copies it with `rsync` to
    `~/docker/dashboard/data/work.json` on the VM; `rsync` renames the file
    into place, so the dashboard never reads a half-written one.
- **When it runs:** `mac/com.homelab.work-snapshot.plist` runs the script
  every 5 minutes, installed the same way as the pull-backups job.
- **Dashboard server:** `server.py` reads `/data/work.json` and serves it at
  `/api/work`, with its age.
  - Older than 30 minutes: the page greys the work sections and says "from
    the Mac, N minutes ago". The Mac is asleep or off.
- **Dashboard page:** `index.html` gets the Today and K2V sections above
  Services, and Services becomes compact.
- **Kan Board data, by hand, no code:**
  - Give the six Recurring cards due dates.
  - Add the twelve parts of pic2book's `docs/opening.md` as Business cards
    marked owner or developer, so launch progress counts real work.
- **README:** update the dashboard section.

### Phase 2: at launch

- Stripe: a restricted read-only key per brand in a new
  `docker/dashboard/.env`, with `.env.example` and a vault entry.
  `backup.sh` already saves every stack's `.env`.
- pic2book: add `GET /v1/admin/summary` to the staff API (open alerts, orders
  by state, orders with the printer past N days, open support, AI spend today),
  reached with a Cloudflare Access service token. This is a pic2book change
  and gets its own card on that board.
- Public uptime: let `extras` in `services.json` take a full URL, because
  `http_check` only checks a port on the VM today.

## Risks

- The dashboard has no login, by choice. Anyone on the home network sees card
  titles and, after launch, revenue. Keys stay on the server and are read-only,
  and the page must never be exposed to the internet.
- The work sections go stale when the Mac sleeps; the page says so rather
  than showing old numbers as current.
- `board.db` exists only on the Mac. The retired Kan server was backed up
  nightly; Kan Board is not, by this repo. Copying a `sqlite3 .backup` of it to
  the VM's backups is worth adding to phase 1.

## Open decisions

1. Deadlines from Kan Board due dates (proposed), or from a calendar feed (ICS)?
2. A card on the dashboard cannot link into Kan Board, which has a random port
   and a cookie. Give Kan Board a fixed port and a deep link, or show the card
   id only?
3. Kan Board's `pictubook-app` workspace points at the older
   `projects/pictubook/apps/pictubook-app` repository (`korykraft/pictubook-app`),
   not at `pic2book-app`, where the current product work is. Should the
   workspace be re-pointed at `pic2book-app`, or should pic2book get a
   workspace of its own?

## Left out

Email and inbox counts, Cloudflare analytics (pic2book's own alerts cover
errors), ad and social numbers, and replacing the app with Glance or Homepage.
