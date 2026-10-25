**Step:** [3. Ideate](Step-3-Ideate) · **Status:** `In review` (objects, page types and the Game page added 2026-10-25; check with #18 card sorting and #19 tree testing later) · **Owner:** iman244 · **Last updated:** 2026-10-25

> **Goal:** Organize and label content so users can find it.

## Inputs

Check each input is done and linked before you start.

- [ ] **[#4 Field study observations](04-Field-study-observations)**
  - **Why it's needed:** IA should reflect how users group and look for information in their real work.
  - **How it's used:** Contextual inquiry shapes architecture and content strategy.
  - **Reference:** [Contextual Inquiry](https://www.nngroup.com/articles/contextual-inquiry/) (NN/g states this)
- [x] **[#6 Analytics and support-ticket review](06-Analytics-and-support-ticket-review)**
  - **Why it's needed:** IA work needs evidence of where users get lost and what words they search for.
  - **How it's used:** Analytics and search terms reveal IA problems and missing content.
  - **Reference:** [5 IA Warning Signs in Your Analytics Reports](https://www.nngroup.com/articles/ia-warning-signs-analytics/) (NN/g states this)
- [x] **[#7 Competitive analysis](07-Competitive-analysis)**
  - **Why it's needed:** IA should match conventions users learned on other sites (Jakob's Law).
  - **How it's used:** Competitors show the navigation and labels users already expect.
  - **Reference:** [Competitive Usability Evaluations](https://www.nngroup.com/articles/competitive-usability-evaluations/)
- [x] **[#16 User flows and task flows](16-User-flows-and-task-flows)**
  - **Why it's needed:** IA must include every page and item the key flows need.
  - **How it's used:** Flows show which content and pages the IA must hold.
  - **Reference:** [Information Architecture vs. Sitemaps](https://www.nngroup.com/articles/information-architecture-sitemaps/)
- [ ] **[#18 Card sorting results](18-Card-sorting-results)**
  - **Why it's needed:** IA should match how users group and name content.
  - **How it's used:** Card sorting shapes the IA's groups and labels.
  - **Reference:** [Card Sorting vs. Tree Testing](https://www.nngroup.com/articles/card-sorting-tree-testing-differences/) (NN/g states this)
- [ ] **[#19 Tree testing results](19-Tree-testing-results)**
  - **Why it's needed:** IA needs evidence of where users get lost.
  - **How it's used:** Failed paths lead to IA fixes.
  - **Reference:** [Tree Testing](https://www.nngroup.com/articles/tree-testing/)

## Template

NN/g template: **Partial**

- [Menu-Design Checklist (PDF)](https://media.nngroup.com/media/articles/attachments/PDF_Menu-Design-Checklist.pdf)

## Content

> **Reviewed by iman244 on 2026-10-23.** Built from the screens list in [#16](16-User-flows-and-task-flows#screens-these-flows-need-input-for-17-sitemap) and the conventions in [#7](07-Competitive-analysis#conventions-users-will-expect). It covers Version 1 only ([#20](20-Prioritized-concepts#decision)). Groups and labels are first guesses until card sorting ([#18](18-Card-sorting-results)) and tree testing ([#19](19-Tree-testing-results)) are done with survey volunteers. #6 was skipped (no product yet).

> **Updated on 2026-10-25.** Built from the task list and Flows 7–9 in [#16](16-User-flows-and-task-flows#tasks), and the two journeys in [#11](11-Customer-journey-map). It adds the **objects** the app is about and a **page type** for every page.
>
> **Scope decided by iman244 on 2026-10-25:** for now nobody can create dashboards, and the Game page is the 1v1 board that's already built. **Dashboards, the gallery, the Dashboard tab and the Map tab move to a later phase** and aren't being developed now. They stay on this page, marked **Later**, so the sitemap is ready for them. What changed is listed under [What changed on 2026-10-25](#what-changed-on-2026-10-25).

### How the pages were found

1. **Tasks** ([#16](16-User-flows-and-task-flows#tasks)) are what people come to do: verbs, such as "look at my last game".
2. **Objects** are the things those tasks are about: nouns, such as a Game or a Player.
3. Every object people open gets an **object page**. Every task that needs its own steps gets a **task page** or a dialog. Collections of objects get a **list page**. Finding one object by name is a **search**.
4. The **sitemap** puts those pages in a tree, with Home as the hub that leads to the top tasks.

### Objects

| Object | What it is | What it holds | Where people see it | Phase |
|---|---|---|---|---|
| **Game** | One 1v1 match | Map, date, result, the two players, the aoe4world summary, maybe the replay file | **Game page** (the board) | Now |
| **Player** | An AoE4 player | Name, civilization in each game, recent games | Pick a game (search), the Game page header | Now |
| **Account** | The person using the app | Username, the Steam ID or name of their Player | Account page | Now |
| Civilization, unit, building, upgrade, landmark | The game's own reference data | Cost, build time, icon | As tiles on the board, with details on hover. **No pages of their own** _(Claude's call)_ | Now |
| **Dashboard** | A set of charts that opens on any game | Name, author, description, charts, "based on" credit | Game page, Dashboard tab; Gallery; My dashboards | **Later** |
| **Chart** | One stat drawn over game time | One stat from the stats menu | Inside a dashboard | **Later** |

```mermaid
flowchart LR
  Account -- "is linked to" --> Player
  Player -- "plays in" --> Game
  Game -- "shows on the board" --> Ref["Units, buildings, upgrades, landmarks"]
  Dashboard["Dashboard (Later)"] -. "opens on any" .-> Game
  Dashboard -. "holds" .-> Chart["Chart (Later)"]
```

### Page types

| Page type | What it's for | Pages now | Pages later | Tasks it serves now |
|---|---|---|---|---|
| **Hub** | Start here, then go straight to a top task | Home | | T1, T8 |
| **Object page** | Everything about one thing | **Game page** (the board); Account | Game page tabs: Dashboard, Map | T1–T4, T9 |
| **List page** | Many things of one kind, to pick from | | Gallery, My dashboards | |
| **Search** | Find one thing by name | Pick a game (dialog): search a player, then their games | | T8 |
| **Task page or dialog** | Do one job, then go back | Dialogs: Sign up, Share, Add replay | Dashboard edit mode; Publish dialog | T6, T9, T14 |

### Sitemap (tree)

**Now** (page type in brackets)

```
- Home                                   /                               [Hub]
  - My last game (card)                  → Game page
  - Open a game (button)                 → Pick a game dialog
- Game page (one 1v1 game: the board)    /games/[game]                   [Object]
  - Header: map, result, players and civilizations
  - Timeline: play / pause (Space), speed, drag to a moment
  - Advantage strip: age and relics · upgrades · buildings · units (economy | military)
  - Each player: resources, age, assets
    - Landmarks · Economy · Technologies · Religion · Army · Navy (fold / open)
  - Section bar (right side): jump to a section
  - Share (button) · Add the replay (note, when production is missing)
- Account                                /me                             [Object]
  - Username, Steam ID or Steam name
```

**Dialogs now (open on top of a page)**

```
- Sign up          username + Steam ID or Steam name (Flow 0)            [Task]
- Share            copy link                                             [Task]
- Add replay       where the file is, drop zone, same-game check (Flow 8) [Task]
- Pick a game      my last game, my recent games,                        [Search]
                   search a player → their recent games
```

**Later** (not being developed now)

```
- Home
  - Gallery highlights · New dashboard (button)
- Game page
  - Board becomes one tab; the timeline is shared by all tabs
  - Dashboard tab                        /games/[game]/d/[dashboard]
    - View mode: charts + time cursor · Open on my game · Open on another game · Make a copy
    - Edit mode (own dashboards only)                                     [Task]
      - Stats menu (see below) · add, move and resize charts · name, save, publish
  - Map tab                              /games/[game]/map
    - Buildings placed over time, from the replay
- Gallery                                /gallery                        [List]
  - Trending · New · Top (tabs) · dashboard cards
- My dashboards                          /me (next to the account)       [List]
- Publish (dialog)                       description, check on another game, publish
```

**The same tree as a picture** (dotted boxes are Later)

```mermaid
flowchart TD
  Home["Home (hub)"] --> Game["Game page: the board (object)"]
  Home --> Acc["Account (object)"]
  Home -.-> Pick["Pick a game (search dialog)"]
  Pick --> Game
  Game -.-> Replay["Add replay (task dialog)"]
  Game -.-> Share["Share (task dialog)"]
  Game --> Dash["Dashboard tab (Later)"]
  Game --> Map["Map tab (Later)"]
  Home --> Gallery["Gallery (Later)"]
  Home --> Me["My dashboards (Later)"]
  Dash --> Edit["Edit mode (Later)"]
  classDef later stroke-dasharray: 5 5,opacity:0.6
  class Dash,Map,Gallery,Me,Edit later
```

Solid lines are pages; dotted lines open a dialog. Sign up (Flow 0) can open from anywhere an account is needed, so it isn't drawn.

**Stats menu, Later (the data a dashboard chart can show, grouped the way the in-game stats screen groups it)**

```
- Score
  - Total · Military · Economy · Technology · Society     (over time)
- Economy
  - Resources in stock: food, wood, gold, stone, olive oil (over time)
  - Gather rate per minute, per resource                  (over time)
  - Resources gathered, per resource                      (over time, and totals)
  - Resources spent                                       (totals)
  - Villagers                                             (calculated)
  - Unspent resources                                     (calculated)
  - Idle Town Center time                                 (calculated)
- Military
  - Army DPS                                              (calculated)
  - Army HP                                               (calculated)
  - Army value                                            (calculated)
  - Army composition: units alive by type                 (calculated)
  - Units made · Units lost · Units killed                (totals)
- Tech and upgrades
  - Upgrades researched (with times)
  - Upgrade coverage                                      (calculated)
- Ages and landmarks
  - Age-up times · Landmarks chosen
- Build order
  - Units, buildings and upgrades over time · Buildings destroyed
- Player
  - APM · Commands · Idle time
- Not in the data
  - Map control (shown with a short reason)
```

### Labels glossary

| Label | Meaning | Source (card sort / search terms) |
|---|---|---|
| **Dashboard** | A set of charts that can be opened on any game | iman244 ([#1](01-Stakeholder-interview-notes)) |
| **Chart** | One picture of a stat, such as a line over game time | Common term ([#7](07-Competitive-analysis)) |
| **Stat** | One piece of data a chart can show. Used in place of analyst words like "measure" or "field". | Gamer word; [#7](07-Competitive-analysis) warns against analyst jargon |
| **Calculated** | A stat the app works out, such as army DPS, rather than one read straight from the game | [#1](01-Stakeholder-interview-notes) (army DPS) |
| **My last game** | The latest game of the player in your account | [#11](11-Customer-journey-map) |
| **Starter dashboard** | The ready-made "Match overview" every game can open in | [#14](14-Brainstorm-ideas) idea 11 |
| **Question template** | A ready dashboard for one question, such as "Did trade pay off?" | [#14](14-Brainstorm-ideas) idea 18 |
| **Time cursor** | The line that moves across every chart at once | [#14](14-Brainstorm-ideas) idea 21 |
| **Share** | Copy a link that opens this dashboard on this game | [#7](07-Competitive-analysis) (universal) |
| **Publish** | Put a dashboard in the gallery | [#7](07-Competitive-analysis) |
| **Make a copy** | Get your own editable version of someone's dashboard, with credit to them | [#7](07-Competitive-analysis) (Tableau Public) |
| **Gallery** | All published dashboards | [#7](07-Competitive-analysis) |
| Score, Military, Economy, Technology, Society, APM, Villagers, Feudal / Castle / Imperial | The game's own words | In-game stats screen; AoE4World ([#7](07-Competitive-analysis)) |
| **Game page** | Everything about one game, in tabs: Board, Dashboard, Map | Claude's call, 2026-10-25 |
| **Board** | Both players side by side at one moment: buildings, units, upgrades, landmarks | iman244's 1v1 board (2026-10-25) |
| **Timeline** | Play, pause and drag through the game. On the board it's the same thing as the time cursor on charts. | Built board |
| **Advantage strip** | The row at the top of the board that shows who's ahead, and by how much | Built board |
| **Assets** | What everything a player has is worth now: standing buildings, living units, researched upgrades | iman244 (2026-10-25) |
| **Spent** | Everything put into a building so far: assets, lost and queued | iman244 (2026-10-25) |
| **Bank** | Resources collected but not spent yet | Built board |
| **Replay** | The game's own recording file. It adds production queues and the map. | Game term |

### Rationale

- **Now there are only three pages: Home, the Game page (the board) and Account.** Every flow being built now ends on the Game page ([#16](16-User-flows-and-task-flows)). Gallery and My dashboards join the main navigation in the later phase.
- **The Game page is the board that's already built** (decided by iman244, 2026-10-25). It moves from `/sandbox/[game]` to `/games/[game]`, so a shared link always opens the same game (idea 23). The exact address format is decided in the build.
- **Games are 1v1 for now**, because the board compares exactly two players. Team games wait for the Dashboard tab, Later.
- **Later: one object page per game, with tabs.** When dashboards and the map come, they become tabs of the same Game page, sharing its header and timeline, with the dashboard in the address (`/games/[game]/d/[dashboard]`) _(Claude's call)_.
- **Units, buildings and upgrades get no pages of their own.** People look at them inside a game, and the hover details on the board already answer "what is this?". Pages for them would compete with aoe4world, which already has them _(Claude's call)_.
- **Later: view and edit are two modes of the same page**, not two pages. You can only edit your own dashboards; others' show "Make a copy" (idea 27).
- **Finding any player's game lives in the Pick a game dialog** (search a player → their recent games), so it is reachable from Home and from the Game page without adding a page.
- **Dialogs instead of pages** for sign-up, share, adding the replay and picking a game (and publishing, later). They are short steps inside a flow, and opening them shouldn't lose your place.
- **Later: the stats menu follows the in-game stats screen's groups** (Score, Economy, Military, Technology), which every player already knows. Calculated stats sit next to raw ones in the same group (idea 14), marked "calculated".
- **Later: "Not in the data" is a visible group**, so players looking for map control get an answer instead of searching (Flow 1 error path).

### What changed on 2026-10-25

| Before (2026-10-23) | Now | Why |
|---|---|---|
| Dashboard page at `/d/[dashboard]/[game]` | Game page at `/games/[game]`; later the dashboard becomes a tab at `/games/[game]/d/[dashboard]` | The game is the object; the board now, and the dashboard and map later, are views of it |
| Dashboard page, Gallery, My dashboards, Publish in Version 1 | **Later**, not being developed now | iman244, 2026-10-25: nobody can create dashboards for now |
| No board | The Game page **is** the board | The 1v1 board was built (now at `/sandbox/[game]`; it moves to `/games/[game]` in the build) |
| No map | Map tab, **Later** | Flow 9; the 2D map exists as a test on the `feat/replay-2d` branch |
| "New dashboard" on Home | **Later**. The test page at `/dashboards/new` on the `worktree-dashboard-wireframes` branch waits for that phase | No dashboards for now |
| My dashboards page at `/me` holding the account | **Account** page at `/me`, account only; the dashboards list joins it later | The account is still needed for "My last game" |
| Dialogs: Sign up, Share, Publish, Pick a game | Now: Sign up, Share, **Add replay**, Pick a game. Publish is Later | Flow 8; no dashboards to publish |
| No objects or page types | Objects and page types tables | To check that every task has a page and every page has a task |

## Feeds into

When this output is done, tell the owners of these outputs.

- **[#19 Tree testing results](19-Tree-testing-results)**
  - **Why it needs this result:** Without an IA, there is no tree to test.
  - **How it's used:** Tree testing evaluates the proposed IA.
- **[#22 Wireframes](22-Wireframes)**
  - **Why it needs this result:** Without IA, navigation is improvised screen by screen.
  - **How it's used:** IA informs the navigation in the UI.

## Definition of done

- [ ] All inputs above are done and linked
- [x] Every section under Content is filled in, with evidence links
- [ ] Reviewed by at least one other team member (iman244 reviewed the first version on 2026-10-23; the 2026-10-25 update is waiting)
- [ ] Status set to `Done` here and in the [tracker](Tracker)
- [ ] Owners of the outputs under "Feeds into" are told

## References

- [Information Architecture vs. Sitemaps](https://www.nngroup.com/articles/information-architecture-sitemaps/)
- [The Difference Between IA and Navigation](https://www.nngroup.com/articles/ia-vs-navigation/)
