# Backlog

Tasks Claude can run unattended, locally or in a cloud session. Read [spec-full-service.md](spec-full-service.md) first.

**To run one:** "Do task F1 from docs/backlog.md".

**Rules for every task**
- Start a new branch from `main`. Push that branch when done, and open a pull request if you can. Never push to `main`, and never merge.
- Never deploy, or touch the home server or its database. Test SQL on a throwaway local Postgres.
- New migrations only; never edit an existing one.
- No last names in the UI, URLs, tests or repo, and never commit the league workbook.
- Before finishing, run in `supabase/functions`: `npx deno task test`, `npx deno task check`, `npx deno lint` and `npx deno fmt --check`. In the root: `npx tsc --noEmit`, `npm run lint` and `npm run build`.
- If the task is already done or its premise is wrong, stop and say so. Finish with what changed, the test output, and anything undecided.
- Tick the task off here in the same branch.

Size: S = one short session, M = one long session, L = split over several.

## Tasks

- [ ] **F0. Add CI** (S)
  The repo has tests but no `.github` folder.
  *Done when:* a workflow runs the Deno tests and checks, `tsc --noEmit`, lint and the Next build, and each command has been run locally.

- [ ] **F1. Load the full schedule** (M)
  Spec section 1, "Loading the schedule". Add `{"upcoming": true}` to `sync-scores` and a nightly job to `schedule.sql`.
  *Done when:* tests cover chunking, TBA times stored as null, and a moved game. Today's sync behaves as before.

- [ ] **F2. Store why each score was earned** (M)
  Add `breakdown` to the ledger, `teams.slug`, `rosters.draft_round` and the `team_schedule` view.
  *Done when:* the breakdown parts always add up to `points`, slugs are unique across all teams, and the importer fills the draft round (test it with made-up rows; the workbook is not in the repo).

- [ ] **F3. Team pages** (M, after F1 and F2)
  `/teams/[slug]` with results by date, points and reasons, adjustments and the remaining schedule. Link every drafted team name to it.
  *Done when:* the rows add up to the season total in a test, and it works at 375px wide in light and dark. Screenshots included.

- [ ] **F4. Postseason scoring** (L, **live by 2027-02-26**)
  Spec section 3. The app currently scores March wrong. Can run before F3.
  Includes `sync-bracket` for Selection Sunday bids (3/14) and the new 76-team bracket.
  *Done when:* saved 2025-26 games reproduce the five exact totals in the spec, a champion totals 85 (89 from the Opening Round), bids show in that day's points, re-running adds nothing twice, and regular-season scores don't change.

- [ ] **F5. Browse any date, and "my team"** (M, after F1)
  Date navigation on the Games tab, head-to-head marks, and a saved manager highlight.
  *Done when:* past, present and future dates work and old `?tab=` links still open the right tab.

- [ ] **F6. Manager pages** (S, after F3)
  *Done when:* `/managers/[id]` shows roster, points by week, best and worst day, and upcoming games.

- [ ] **F7. Season chart, Big Dawgs and draft board** (M, after F2)
  Spec section 4.
  *Done when:* weekly totals match the ledger, and best and worst pick per round are tested, ties included.

- [ ] **F8. Import the 2025-26 season as history** (S, after F7, **local only**: needs the workbook)
  *Done when:* final standings match the workbook for all 10 managers.

- [ ] **F9. Weekly recap page** (S, after F7)
  *Done when:* it's generated from the database with tests for a quiet week and a tie.

- [ ] **F10. Sign-in and commissioner page** (L, plan with you first)
  Spec section 5. Commissioners are Aidan and Jackson. Get the sign-in design approved before building.
  *Done when:* tests show that a visitor and a non-commissioner can't write, and every change is logged.

## Open question

- The 2027 NCAA tournament opens with 24 teams in an Opening Round, not 8 in the First Four. Do they all get the 4 points? F4 assumes yes.
