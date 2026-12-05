# FitQuest (Netlify edition)

Static site (`public/`) + one Netlify Function (`netlify/functions/api.mjs`) + Netlify Database (Postgres).
Staff on one phone and members on other devices all use the same live data.

## Deploy

1. Put this folder in a GitHub repo and, in Netlify, choose **Add new site → Import an existing project**.
   (Settings are read from `netlify.toml`; no build command is needed.)
2. Before the first visit, add these environment variables (Site configuration → Environment variables):

   | Variable | What it does |
   |---|---|
   | `STAFF_PASSWORD` | **Required in practice.** Password for the staff account. If missing, the default `staff123` is used. |
   | `STAFF_EMAIL` | Staff login email. Default `staff@fitquest.demo`. |
   | `APP_TIMEZONE` | The gym's timezone, e.g. `Asia/Manila`. Decides when "today" starts for check-ins, streaks, daily caps and leaderboards. Default `Asia/Manila`. |
   | `SESSION_SECRET` | Optional. If unset, a secret is generated and stored in the database. |

3. Deploy. Installing `@netlify/database` makes Netlify create the database on that deploy. The tables are created
   automatically on the first request, and the staff account plus starter quests/rewards are seeded.
   Netlify Database needs a plan that includes it; check your account if the deploy says the database is unavailable.
4. Open the site URL (HTTPS). Staff log in with `STAFF_EMAIL` / `STAFF_PASSWORD`; members register themselves.

Changing `STAFF_PASSWORD` later and redeploying updates the staff password.

## Local development

    npm install
    npx netlify dev        # needs the Netlify CLI; runs a local database automatically
    npm test               # API + UI tests (uses an in-memory Postgres; no Netlify needed)

## How it is built

* Every action that changes points, statuses or stock runs on the server inside a database transaction
  (`netlify/lib/logic.mjs`). The browser can no longer edit XP/RP/roles.
* Passwords are salted scrypt hashes, checked on the server. Sessions are signed tokens (30 days).
* Members can only read their own records; leaderboards hide members who opted out; staff-only data stays staff-only.
* Membership renewal is now done by staff in person (Members → "Renew +30d"). It extends the membership and adds a loyalty stamp.
* Referrals: a friend types the member's code when registering; the referral then waits in the staff **Verifications** tab. Approving it pays the referrer +100 RP (nothing is paid automatically). A wrong code shows an error at registration.
* Staff can set a member's level and rank (Members → "Level / Rank") and reset the leaderboards (Leaderboard → "Reset leaderboard"). A reset only sets a cut-off time: boards count activity after it and nobody loses XP, levels or RP. It can be undone. Staff can also withdraw a Top-3 award ("Reset award"), optionally taking the RP back, so the period can be awarded again. Every change is written to the Audit Log.
* Numbers use the Jersey 10 pixel font (`public/fonts/`) because the main pixel font draws 5 and 6 like the letter S.
* The app refreshes notifications every 20 s while the tab is visible (each refresh is one function call).

## Quests: workout type, category and difficulty

* Every quest has a **workout type** (At home / At the gym), a **category** (Cardio, Strength, Upper Body, Lower Body, Glutes, Core, Full Body, Flexibility) and a **difficulty**.
* **Points come from the difficulty**, set by the server (staff cannot type a custom payout):

  | Difficulty | XP | RP (gym quests only) |
  |---|---|---|
  | Easy | 5 | 5 |
  | Medium | 10 | 10 |
  | Hard | 15 | 15 |

  Per the FitQuest spec, **at-home quests earn XP only (no RP)**. The table is `DIFFICULTY` at the top of `netlify/lib/logic.mjs`.
* **Daily cap: 30 RP per day** from quests (`DAILY_RP_CAP`). After that, quests still give XP. The cap is checked when staff approve a quest; the last quest before the cap may pay only part of its RP.
* Members pick where they train, a category and a difficulty on the **Quests** tab. Staff create and edit quests under **Quests** (staff). Changing a quest's difficulty or type re-prices it.
* Leaderboards have an **All workouts / At home / At the gym** filter. Home and gym boards count only approved quests done there. Top-3 awards and resets stay on the combined board.
* A submission keeps the quest's title, type, category and difficulty, so history, profile stats and boards still work after a quest is edited or deleted.
* The Seasonal Challenges feature was removed (limited-time quests can be added under Quests later). Old seasonal records in the database are simply ignored.
* Existing sites are upgraded on the first request: old quests become gym quests and are re-priced. New sites get 14 starter quests (8 gym, 6 home).

## Known limits

* Registration is open to anyone with the URL.
* Login throttling is per function instance (best effort).
* No password reset: staff would need to edit the database, or you can add a reset flow later.
