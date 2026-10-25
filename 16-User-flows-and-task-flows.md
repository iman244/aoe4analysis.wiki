**Step:** [3. Ideate](Step-3-Ideate) · **Status:** `In review` (tasks and Flows 7–9 added 2026-10-25; check against #3 and #4) · **Owner:** iman244 · **Last updated:** 2026-10-25

> **Goal:** Define the steps a user takes to finish key tasks.

## Inputs

Check each input is done and linked before you start.

- [ ] **[#4 Field study observations](04-Field-study-observations)**
  - **Why it's needed:** Flows should follow the real order and shortcuts users take.
  - **How it's used:** Observed task steps inform user flows.
  - **Reference:** [Contextual Inquiry](https://www.nngroup.com/articles/contextual-inquiry/)
  - **This cycle:** Not done yet. The flows use iman244's own account of how the squad reviews games ([#1](01-Stakeholder-interview-notes)). Check them against a real review session.
- [x] **[#9 Personas](09-Personas)**
  - **Why it's needed:** Flows need a user goal to start from and a context to design for.
  - **How it's used:** Flows are designed around persona goals and scenarios.
  - **Reference:** [Personas: Study Guide](https://www.nngroup.com/articles/personas-study-guide/) (NN/g states this)
- [x] **[#11 Customer journey map](11-Customer-journey-map)**
  - **Why it's needed:** Flows are zoomed-in views of steps inside journey stages.
  - **How it's used:** Journey stages are broken into detailed user flows.
  - **Reference:** [User Journeys vs. User Flows](https://www.nngroup.com/articles/user-journeys-vs-user-flows/) (NN/g states this)

## Template

NN/g template: **Partial**

- [Storyboard Template (PDF)](https://media.nngroup.com/media/articles/attachments/Storyboard-Template.pdf)

## Content

> **Reviewed by iman244 on 2026-10-23.** Built from the proto-personas ([#9](09-Personas)), the Squad Reviewer journey ([#11](11-Customer-journey-map)) and the Version 1 ideas in [#20](20-Prioritized-concepts). Idea numbers in brackets, like (#23), refer to [#14](14-Brainstorm-ideas). Choices marked _(Claude's call)_ are open to change.

> **Updated on 2026-10-25.** Added the **task list** below and **Flows 7–9** for the 1v1 board, which was built after this page was first reviewed (the sandbox board at `/sandbox/[game]`).
>
> **Scope decided by iman244 on 2026-10-25:** for now nobody can create dashboards, and the Game page is the board that's already built. **Flows 1–5 (dashboards) and Flow 9 (map) move to a later phase** and aren't being developed now. They are kept below, marked **(Later)**. **Now** means Flows 0, 6, 7 and 8.

### Tasks

What people come to the app to do, in their own words. Each task belongs to a persona ([#9](09-Personas)), is about one thing in the app (an _object_, see [#17](17-Information-architecture-sitemap#objects)), and is done through one of the flows below. **Top tasks are in bold**: Home and the navigation must make these the quickest. _(The list and the top tasks are Claude's call, from [#1](01-Stakeholder-interview-notes), [#9](09-Personas), [#11](11-Customer-journey-map) and what's built.)_

| # | Task | Persona | How often | About | Flow | When |
|---|---|---|---|---|---|---|
| T1 | **Look at the game I just played** | 1v1 Climber (Squad Reviewer later) | After most games | Game | 7 | Now |
| T2 | **See what each of us had at one moment**: buildings, units, upgrades, landmarks | 1v1 Climber | Every review | Game (board) | 7 | Now (built) |
| T3 | **Find where I fell behind**: age, upgrades, buildings, units, resources left in the bank | 1v1 Climber | Every review | Game (board) | 7 | Built |
| T4 | Check whether my buildings kept producing or sat idle | 1v1 Climber | Often | Game (board) | 7, 8 | Now (built; needs the replay) |
| T5 | Answer one question with a chart over time, such as army DPS | Squad Reviewer | Every review | Dashboard on a game | 1 | Later |
| T6 | **Show someone the same game**: a link to the board | 1v1 Climber, Squad Reviewer | Often | Link | 7 | Now (dashboard links later, Flows 1–2) |
| T7 | Open a link someone shared | Lens Borrower | Often | Game | 7 | Now (shared dashboards later, Flow 2) |
| T8 | Open any player's game: a friend's, a pro's, the opponent's | Analyst Creator, anyone | Weekly | Player, then Game | 6 | Now |
| T9 | Add the replay file so production shows | 1v1 Climber | When the app can't get it | Game | 8 | Now _(Claude's call: the board needs the replay for production)_ |
| T10 | Build a dashboard and publish it | Analyst Creator | Now and then | Dashboard | 3 | Later |
| T11 | Find a good dashboard and use it on my game | Lens Borrower | Now and then | Dashboard | 4 | Later |
| T12 | Copy someone's dashboard and change it | Lens Borrower becoming a builder | Rarely | Dashboard | 5 | Later |
| T13 | See where things were built on the map | 1v1 Climber, Analyst Creator | Sometimes | Game (map) | 9 | Later |
| T14 | Sign up | Anyone | Once | Account | 0 | Now |

**Now (built)** = already in the app. **Now** = being developed in this phase. **Later** = a later phase, not being developed now (iman244, 2026-10-25).

### Flow 0: Sign up (used inside other flows)

- **Persona:** Any.
- **Entry point:** The first time someone does something that needs an account: opening "my last game" (later also saving, sharing a changed dashboard or publishing).
- **Steps:**
  1. They pick a **username** (any name they like).
  2. They fill in a **Steam ID or Steam name**. This is the AoE4 player whose games "my last game" shows.
  3. Done. The app trusts what they typed and does not check it (iman244, 2026-10-23).
- **Decision points:** None.
- **Success end state:** They have an account, and "my last game" works.
- **Error paths:** The Steam ID or name doesn't match any AoE4 player: "my last game" says so, and they can change the field in their account.
- **Left to the build:** whether there is a password; what happens if a Steam name matches several players.

```mermaid
flowchart LR
  A["Needs an account"] --> B["Pick a username"]
  B --> C["Steam ID or Steam name"]
  C --> D["Done"]
```

### Flow 1: Review my last game with the squad (Later)

- **Persona:** The Squad Reviewer.
- **Entry point:** The game just ended; they open the app's home page.
- **Steps:**
  1. Home shows **"My last game"** with map, mode, result and each player's civilization (#1). The first time, they sign up (Flow 0).
  2. They open it. The game appears in a **starter dashboard**, "Match overview" (#11), or they pick a **question template** such as "Did trade pay off?" (#18).
  3. They look into a specific question. They move the **time cursor**, and every chart shows the same moment (#21).
  4. They need a chart that isn't there. They open the **data menu** (Economy, Military, Tech and upgrades, Ages and landmarks, Events) (#6), read the one-line explanation (#9), and pick a measure such as "Army DPS" (#14, #15).
  5. The chart **appears at once**: a line over game time for every player, with age-ups marked (#10).
  6. They click **Share** and copy the link, which holds the dashboard and the game (#23). They paste it into the squad's Discord.
- **Decision points:**
  - Starter dashboard or a question template?
  - Is the needed chart already there, or does it need adding?
  - Save the changed dashboard before sharing? Sharing a changed dashboard saves it under their name _(Claude's call)_.
- **Success end state:** The squad is looking at the same game, in the same dashboard, through one link.
- **Error paths:**
  - The game isn't available yet (still in progress, or aoe4world hasn't processed it): say so, offer the previous game, and offer to try again in a minute.
  - The summary can't be loaded (a private match history, or aoe4world refused the request): explain plainly, and offer other games.
  - Someone looks for map control: the data menu says "Map control: not in the data" with a short reason (a minimal form of #37).

```mermaid
flowchart LR
  A["Home"] --> B{"Signed up?"}
  B -- "No" --> C["Flow 0"]
  B -- "Yes" --> D["My last game"]
  C --> D
  D --> E{"Summary ready?"}
  E -- "No" --> F["Explain, offer previous game"]
  E -- "Yes" --> G{"Starter or question template?"}
  G --> H["Game in dashboard"]
  H --> I["Move time cursor"]
  I --> J{"Chart missing?"}
  J -- "Yes" --> K["Data menu, pick measure"]
  K --> L["Chart appears"]
  L --> I
  J -- "No" --> M["Share link"]
  M --> N["Squad opens the same view"]
```

### Flow 2: Open a link someone shared (Later)

- **Persona:** The Lens Borrower (and the rest of the squad in Flow 1).
- **Entry point:** A link in Discord, Reddit or Twitch.
- **Steps:**
  1. The link opens the dashboard on the shared game, in **view mode**. No account is needed.
  2. They explore: move the time cursor and hover over charts.
  3. Optional: **"Open on my game"** shows the same dashboard on their own last game (Flow 0 runs if needed), or **"Open on another game"** lets them pick any player's game (Flow 6).
  4. Optional: **"Make a copy"** to change it (Flow 5).
- **Decision points:** Just look, use it on my game, or copy it?
- **Success end state:** They see the shared view, or the same dashboard on their own game.
- **Error paths:**
  - The dashboard was deleted: say so, and link to the gallery.
  - They try to edit: the app explains it's someone else's dashboard and offers "Make a copy".
  - The dashboard was built on a 1v1 and their game is a 4v4: charts show every player in the game. A dashboard refers to "the players", never to particular people _(Claude's call, from Grafana's empty data slots in [#7](07-Competitive-analysis))_.

```mermaid
flowchart LR
  A["Shared link"] --> B{"Dashboard exists?"}
  B -- "No" --> C["Deleted, go to gallery"]
  B -- "Yes" --> D["View mode: shared game"]
  D --> E{"What next?"}
  E -- "Explore" --> F["Time cursor, hover"]
  E -- "My game" --> G["Same dashboard on my last game"]
  E -- "Change it" --> H["Flow 5: make a copy"]
```

### Flow 3: Build a dashboard and publish it to the gallery (Later)

- **Persona:** The Analyst Creator (anyone can do this).
- **Entry point:** "New dashboard" on the home page or in the gallery.
- **Steps:**
  1. A new dashboard opens on **their last game**, so they build with real data (Flow 0 runs if needed).
  2. They add charts from the **data menu**. Each appears straight away (#6, #9, #10, #14, #15).
  3. They arrange charts on a grid: drag to move, drag a corner to resize.
  4. They **name** the dashboard and add a short description, such as the question it answers.
  5. They **save** it. It's saved under their name.
  6. They **publish** it to the gallery (#29). Before publishing, the app shows how it looks on a different game, so they can check that it works on any game _(Claude's call)_.
- **Decision points:** Keep it private (link only) or publish to the gallery?
- **Success end state:** The dashboard is in the gallery under their name, and it opens any game.
- **Error paths:**
  - Saving without a name: suggest a name, such as the question it answers.
  - Publishing an empty dashboard: not allowed; it needs at least one chart.

```mermaid
flowchart LR
  A["New dashboard"] --> B["Opens on my last game"]
  B --> C["Add charts from data menu"]
  C --> D["Arrange on grid"]
  D --> E["Name and describe"]
  E --> F["Save"]
  F --> G{"Publish?"}
  G -- "Link only" --> H["Share link"]
  G -- "Gallery" --> I["Check on another game"]
  I --> J["In the gallery"]
```

### Flow 4: Find a dashboard in the gallery and use it on my game (Later)

- **Persona:** The Lens Borrower.
- **Entry point:** "Gallery" from the home page.
- **Steps:**
  1. The gallery lists dashboards with Trending, New and Top tabs (#29). Each card shows the name, author, description and a preview picture.
  2. They open one. It opens on **their last game** if they are signed up; otherwise on an example game, with "Open on my game" _(Claude's call)_.
  3. They read it, or share it, or make a copy.
- **Decision points:** Which dashboard? Use it as it is, or copy it?
- **Success end state:** Their own game, seen through someone else's dashboard.
- **Error paths:** The gallery is empty at launch: show the starter dashboards and question templates as the first entries.

```mermaid
flowchart LR
  A["Gallery"] --> B["Pick a dashboard"]
  B --> C{"Signed up?"}
  C -- "Yes" --> D["Opens on my last game"]
  C -- "No" --> E["Opens on an example game"]
  E --> F["Open on my game: Flow 0"]
  F --> D
  D --> G{"Next?"}
  G -- "Read" --> H["Done"]
  G -- "Change" --> I["Flow 5"]
  G -- "Share" --> J["Share link"]
```

### Flow 5: Copy someone's dashboard and change it (Later)

- **Persona:** Any; usually a Lens Borrower becoming a builder.
- **Entry point:** "Make a copy" on a dashboard someone else made (#27).
- **Steps:**
  1. The app makes a copy under their name (Flow 0 runs if needed), marked **"Based on [author]'s dashboard"**.
  2. The copy opens in edit mode on the same game.
  3. They change it as in Flow 3 (add, remove, arrange charts), then save, share or publish.
- **Decision points:** Keep it private or publish it?
- **Success end state:** Their own version, with credit to the original author. The original is unchanged.
- **Error paths:** None special. The original can't be changed by anyone but its author.

```mermaid
flowchart LR
  A["Someone's dashboard"] --> B["Make a copy"]
  B --> C["Copy under my name, credit kept"]
  C --> D["Edit as in Flow 3"]
  D --> E["Save, share or publish"]
```

### Flow 6: Open another player's game

- **Persona:** The Analyst Creator (also anyone curious about a friend's or a pro's game).
- **Entry point:** "Open a game" on Home or on the Game page (later also "Open on another game" on a dashboard).
- **Steps:**
  1. The **Pick a game** dialog opens, showing my last game and my recent games.
  2. They type a player's name in **Search a player**. Names are suggested as they type (#40).
  3. They pick the player and see that player's recent games (map, mode, result, date).
  4. They pick a 1v1 game. It opens on the Game page (the board). Team games are shown but can't be opened yet _(Claude's call)_.
- **Decision points:** Which player? Which game?
- **Success end state:** Another player's game, on the board.
- **Error paths:**
  - No player matches: say so and keep the search open.
  - The player's match history is private, or a game's summary can't be loaded: say so, and let them pick another game.
- **No account needed** to search and view.

```mermaid
flowchart LR
  A["Open a game / Open on another game"] --> B["Pick a game dialog"]
  B --> C{"Whose game?"}
  C -- "Mine" --> D["My last or recent games"]
  C -- "Someone else" --> E["Search a player"]
  E --> F["Their recent games"]
  D --> G["Game opens in the dashboard"]
  F --> G
```

### Flow 7: Review a 1v1 game on the board

- **Persona:** The 1v1 Climber ([#9](09-Personas)).
- **Entry point:** "My last game" on Home when it was a 1v1, a link someone shared, or a game picked in Pick a game (Flow 6).
- **Steps:**
  1. The **board** opens: both players side by side, the time at **0:00**, paused, speed **5×**.
  2. They press **Space** (or Play) to watch the game build up, or drag the **timeline** to a moment they remember, such as a lost fight.
  3. They read the **Advantage strip** at the top: who's ahead in age and relics, upgrades, buildings and units, split into economy and military.
  4. They jump to a section with the **section bar** on the right (Landmarks, Economy, Technologies, Religion, Army, Navy), or fold the sections they don't need. A folded section shows a one-line summary; clicking it opens the section.
  5. They **hover** for details:
     - a building card's bar: what was spent there, against the opponent's same building;
     - the resources: gathered and banked over the game, for both players;
     - the assets number: how it splits into buildings, units and upgrades, and how much sits unspent in the bank.
  6. They find the moment it went wrong and talk it over, or share the link (as in Flow 1, step 6).
- **Decision points:** Watch it play, or jump to a moment? Which section answers their question?
- **Success end state:** They can say what the opponent had that they didn't, and when.
- **Error paths:**
  - **It's a team game:** the board compares two players, so it says the board is for 1v1 games and offers to pick another game. Team games come later, with dashboards _(Claude's call)_.
  - **No replay file:** the board works from the aoe4world summary alone, but production queues don't show. A note says "Add the replay to see production" (Flow 8).

```mermaid
flowchart LR
  A["My last game / shared link / Pick a game"] --> B{"1v1?"}
  B -- "No" --> C["Board is for 1v1: pick another game"]
  B -- "Yes" --> D["Board at 0:00, paused"]
  D --> E{"Replay found?"}
  E -- "No" --> F["Board without production, note"]
  F -.-> G["Flow 8"]
  E -- "Yes" --> H["Play, or drag to a moment"]
  F --> H
  H --> I["Advantage strip: who's ahead"]
  I --> J["Section bar, fold or open"]
  J --> K["Hover for details"]
  K --> H
  K --> L["Share link"]
```

### Flow 8: Add the replay file

- **Persona:** The 1v1 Climber.
- **Entry point:** The "Add the replay" note on the board (or on the Map tab).
- **Steps:**
  1. The app first tries to get the replay by itself, while the game servers still keep it _(to check: how long replays are kept, and whether aoe4world allows this, see [#2](02-Business-goals-and-constraints))_.
  2. If it can't, the **Add replay** dialog shows where the file is on their PC, in the game's `playback` folder under `Documents\My Games\Age of Empires IV` _(to check)_.
  3. They drop the file in. The app checks it's the same game by matching the players.
  4. The board reloads with production queues on the building icons.
- **Decision points:** Find the file now, or carry on without production?
- **Success end state:** Production queues show on the board.
- **Error paths:**
  - The file is from another game: say which game it is, and offer to open that one instead.
  - The file can't be read (for example, after a game update): say so plainly; the board stays as it was.
- **Left to the build:** whether an added replay is kept, so the next person opening the same game gets production too.

```mermaid
flowchart LR
  A["Add the replay note"] --> B{"App can get it?"}
  B -- "Yes" --> E["Board with production"]
  B -- "No" --> C["Add replay dialog: where the file is"]
  C --> D{"Same game?"}
  D -- "Yes" --> E
  D -- "No" --> F["Say which game, offer to open it"]
```

### Flow 9: See the game on the map (Later)

- **Persona:** The 1v1 Climber, the Analyst Creator.
- **Entry point:** The **Map** tab on the game page.
- **Steps:**
  1. The map shows where each player placed buildings over time, drawn from the replay. The terrain isn't drawn (decided by iman244, 2026-10-24).
  2. It uses the same timeline and Space key as the board. Switching between Board and Map keeps the moment _(Claude's call)_.
  3. They hover a building to see what it is.
- **Success end state:** They see where expansions, walls and towers went, and when.
- **Error paths:** No replay: the tab says the map needs it, and offers Flow 8.

### Screens these flows need (input for [#17 Sitemap](17-Information-architecture-sitemap))

**Now**

| Screen | Used in flows | What it holds |
|---|---|---|
| **Home** | 6, 7 | My last game, "Open a game" |
| **Game page** (the board) | 7, 8 | Advantage strip, both players' landmarks, economy, technologies, religion, army and navy at one moment, timeline, section bar, Share |
| **Account** | 0 | Username, Steam ID or Steam name |
| **Sign-up dialog** | 0 | Username, Steam ID or Steam name |
| **Pick a game** (dialog) | 6 | My last game, my recent games, **search a player** and their recent games (#40) |
| **Add replay** (dialog) | 8 | Where the file is, a drop zone, the same-game check |
| **Share dialog** | 7 | Copy link |

**Later** (not being developed now)

| Screen | Used in flows | What it holds |
|---|---|---|
| **Game page: Dashboard tab** (view mode) | 1, 2, 4 | Charts, time cursor, Open on my game, Open on another game, Make a copy |
| **Game page: Dashboard tab** (edit mode) | 1, 3, 5 | Same, plus the data menu, adding and arranging charts, name and save |
| **Game page: Map tab** | 9 | Building placements over time, from the replay |
| **Publish dialog** | 3, 5 | Description, check on another game, publish |
| **Gallery** | 2, 4 | Tabs, dashboard cards |
| **My dashboards** | 3, 5 | The dashboards I saved or copied |

## Feeds into

When this output is done, tell the owners of these outputs.

- **[#17 Information architecture / sitemap](17-Information-architecture-sitemap)**
  - **Why it needs this result:** Without flows, the IA may miss pages users need to finish tasks.
  - **How it's used:** Flows show which content and pages the IA must hold.
- **[#22 Wireframes](22-Wireframes)**
  - **Why it needs this result:** Without flows, wireframes are disconnected screens with no task logic.
  - **How it's used:** Flows define which screens are needed and their order (wireflows).
- **[#25 Usability test tasks](25-Usability-test-tasks)**
  - **Why it needs this result:** Without flows, test tasks may miss critical paths.
  - **How it's used:** Test tasks come from the key flows.

## Definition of done

- [ ] All inputs above are done and linked
- [x] Every section under Content is filled in, with evidence links
- [ ] Reviewed by at least one other team member (iman244 reviewed the first version on 2026-10-23; the 2026-10-25 update is waiting)
- [ ] Status set to `Done` here and in the [tracker](Tracker)
- [ ] Owners of the outputs under "Feeds into" are told

## References

- [User Journeys vs. User Flows](https://www.nngroup.com/articles/user-journeys-vs-user-flows/)
