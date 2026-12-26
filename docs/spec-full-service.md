# Fantasy Hoops: full-service spec

Draft, 2026-12-26. Turns the standings page into a site where every point can be traced to a game, every team has a page, and the season can finish without the spreadsheet.

This repo is public: use first names only here, and never commit the league workbook.

## Where it stands

Working today: standings, team search, today's games, betting lines, AP ranks, buy-game losses, and a scoring ledger with one row per team per scoring game (`team_game_points`).

Missing:

| Gap | Detail |
|---|---|
| No history in the UI | The ledger has every game since opening day; the page only shows today and totals. |
| No schedule | Only days that have been synced are stored. A date range stops at today. |
| **No postseason scoring** | The league's postseason points, conference titles and awards aren't in the code. See section 3. |
| No links between things | One page, three tabs. A team or manager can't be opened or shared. |
| No admin screen | Corrections are typed as SQL. |

**The deadline is the postseason.** Last season's first conference tournament game was March 2. Section 3 should be live by **2027-02-26**.

## 1. Team pages (`/teams/[slug]`)

Any team name on the site links here.

- **Header:** team, AP rank, conference and tier, manager, draft round, record, season points, rank among all drafted teams.
- **Results:** every finished game, newest first: date, home or away, opponent with its rank, score, points earned, running total. A win worth 0 and a loss both show 0, so nothing looks missing.
- **Why:** each row says where the points came from, e.g. "Road conference win 5 + top-10 opponent 5".
- **Adjustments:** buy-game losses and corrections appear in the same list by date, with their note. The rows must add up to the season total.
- **Schedule:** every remaining game: date, time or "Time TBA", opponent, points for a win. Label those points as provisional, because ranks change.
- **Undrafted teams** return not found in the first version, since their games aren't stored.

### Data

- `teams.slug`: generated from the name, unique (`miami-fl` and `miami-oh` must differ).
- `rosters.draft_round`: filled by `import_league.py`, which already reads picks in order.
- `team_game_points.breakdown` (jsonb): the parts of the score, written by `scoreGame` when it scores. Store it, because tiers can change later. Backfill by re-running the sync.
- `team_schedule` view: one row per drafted team per stored game in the season, left-joined to its points.
- Supabase returns at most 1,000 rows per request by default, and a season's ledger is likely to pass that. Query one team at a time, or use views that aggregate.

### Loading the schedule

The NCAA feed already lists future games. Checked 12/26: 50 games on 12/30, 157 on 2/13, 63 on 3/6.

- Let `sync-scores` accept `{"upcoming": true}`: tomorrow to season end, in the existing 31-day chunks and 300 ms spacing. Run it nightly.
- `apply_day_sync` already handles moved games: it updates the date, and deletes games that leave a day.
- **Time TBA trap:** the feed sends `startTime: "TBA"` with a timestamp of midnight Eastern, which would show as 11 PM Central the day before. Store `start_time` as null when it's TBA.
- An empty response is skipped, so a day whose only game is cancelled keeps a stale row. Report those days in the sync output.

## 2. Managers, dates and matchups

- **Manager page (`/managers/[id]`):** roster by points, points by week, best and worst day, upcoming games. Use the id in the URL and first names only, as the site does now.
- **Any date (`/games?date=YYYY-MM-DD`):** the Games tab with previous/next day and a date picker. Finished games show points earned per manager; future ones show what's at stake.
- **Head-to-head games:** mark games where both teams are drafted by different managers.
- **My team:** pick your manager once; it's saved in the browser, and your rows are highlighted. No account needed.
- Existing `?tab=` links keep working.

## 3. Postseason scoring

### What happens if nothing changes

I replayed all of 2025-26 through the current rules and compared 40 teams with the league sheet:

- **NCAA tournament games score as ordinary games.** Kansas reached the round of 32: the app would show 84, the sheet says 97.5.
- **Conference tournament wins score as home or road conference wins plus a ranked bonus.** The rule is a flat 3 with no ranked bonus.
- **NIT-style wins would score.** The sheet gave Creighton nothing for one that the app would score as 2.

With the rules below, 14 of the 40 match exactly. Most of the others are under the sheet, by amounts that fit conference titles and awards, which the replay didn't include. I haven't checked those one by one.

### Rules

| Item | Points |
|---|---|
| Conference tournament win | 3 each, no ranked bonus |
| NCAA Opening Round (was First Four) / round of 64 / round of 32 / Sweet 16 | 4 / 6 / 14 / 20 |
| Elite 8 / Final Four / runner-up / champion | 30 / 45 / 55 / 85 |
| Regular-season conference champion (high major / high mid / true mid / low) | 20 / 15 / 10 / 7.5 |
| Regular-season conference runner-up (same order) | 15 / 10 / 7.5 / 5 |
| Wooden Award; AP 1st / 2nd / 3rd team; conference player of the year | 4; 2.5 / 1.5 / 1; 1 |
| Other postseason games (NIT and similar) | 0 |

**NCAA points are for the furthest round, not a running sum.** Stacking would have given Michigan 385 against the sheet's 243.5. The exception is the opening round: its 4 is added on top of later rounds (confirmed 12/26). Texas's 2025-26 total only works that way, and the old app never used its postseason values, so that total didn't come from it.

**The 2027 tournament has 76 teams.** The feed's 2027 bracket replaces the First Four (4 games) with an Opening Round of 12 games on 3/16 and 3/17, so 24 teams start there instead of 8. This spec carries the 4 points over to all of them; see the questions.

### Design

- **Selection Sunday** (2027-03-14): every drafted team in the field gets its first points that day: 6 if it's straight into the round of 64, 4 if it's in the Opening Round.
- **After that, only NCAA wins add points**, on the day of the game: Opening Round win +6, then +8, +6, +10, +15, +10, +30. A team that skips the Opening Round and wins the title totals 85; one that starts there totals 89.
- **Where bids are stored:** `point_adjustments` with a new kind, `ncaa_bid`, dated Selection Sunday, at most one per team per season. They can't go in the game ledger, because syncing a day rewrites that day's rows.
- **Where bids come from:** a new `sync-bracket` function reading the feed's `/brackets/basketball-men/d1/<year>`, which lists each game's round and teams. It runs from Selection Sunday until every slot is filled, and is safe to re-run. If the feed is late, bids still get Selection Sunday's date.
- **Today's points:** the standings views leave adjustments out of "today" and rank movement. Count adjustments dated today, or Selection Sunday will show no change.
- Keep Selection Sunday's date with the season, not in code.
- **NCAA games:** use the feed's `championshipGame.round.roundNumber` (1 = Opening Round, 7 = final). Also check `championshipId` is the Division I men's one: last season's feed included a Division II tournament game.
- **Conference tournament games:** same conference plus a `seed` on either side catches most, but at least two America East tournament games had no seed. Add a per-conference tournament start date to cover those.
- Keep the point values in a table, like the tiers.
- New ledger reasons: `conference_tournament`, `ncaa_tournament`. New adjustment kinds: `conference_finish`, `award`.
- Conference titles and awards are entered by hand. The tiebreak is conference tournament seeding, which the standings feed doesn't give.
- **Test:** keep a small set of last season's games and expected totals in the repo. Kansas 97.5, Wisconsin 91.5, Clemson 76, Dayton 58 and Texas 76 should match exactly.

## 4. League history and stats

Most of these are already tabs in the workbook:

- **Season chart:** each manager's total by week, plus the weekly standings table.
- **Big Dawgs:** top 25 teams by points, and each manager's count of ranked and top-10 teams.
- **Draft board:** every pick by round with points so far, and the best and worst pick per round.
- **Weekly recap:** biggest gain, best win, worst loss, rank changes. Built from the data, with no AI needed.
- **Past seasons:** 2025-26 final standings, weekly totals and rosters, imported from the workbook as totals only.

## 5. Accounts and commissioner tools

- **Commissioner page:** add or undo adjustments, conference finishes and awards; see the last sync and any unknown conferences. Every change records who and when.
- **Commissioners:** Aidan and Jackson. Both can do everything on the commissioner page, and the log shows which of them made each change.
- **Sign-in:** Supabase Auth, called only from the Next.js server so Supabase stays off the internet. The commissioner creates accounts, so no email server is needed. The public pages stay public.
- The service role key never goes in the web app. Writes use the signed-in user's token, with database rules that allow only a commissioner.

## 6. Later

- **Live draft room** for 2027-28, enforcing the draft rules: at most 6 high majors, and at least 1 each from the high-mid, true-mid and low tiers.
- **Notifications:** a daily summary to the league's group chat.
- **Projections:** expected points from betting lines for the current day.
- **Trades or waivers:** only if the league wants them. Rosters are fixed today, and the ledger assumes one manager per team per season.

Not planned: several leagues, payments, native apps.

## Order

| Phase | Contents | When |
|---|---|---|
| 1 | Schedule loading, score breakdown, team pages | First |
| 2 | Postseason scoring | Live by 2027-02-26 |
| 3 | Manager pages, date browsing, my team | After phase 1 |
| 4 | Chart, Big Dawgs, draft board, recap | After phase 1 |
| 5 | Sign-in and commissioner page | Ideally before March, so finishes and awards don't need SQL |
| 6 | Draft room and the rest | Summer 2027 |

## Decisions (Aidan, 2026-12-26)

1. The opening round's 4 points add to later rounds.
2. In regular-season conference games at neutral sites, the listed home team counts as home. Aidan believes this is the rule; it's also how the app works now.
3. Points for making the field land on Selection Sunday.
4. Jackson is also a commissioner.

## Questions for the league

1. The Opening Round now has 24 teams instead of 8. Do they all still get 4, added to later rounds? *Assumed yes.*
