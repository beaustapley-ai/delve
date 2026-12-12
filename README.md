# Delve — handoff notes (current: v0.29, 11 Dec 2026)

The files in this project are the latest build (`delve/Index.html` should be v0.29 — check `GAME_VERSION`; written to the project 11 Dec, local_path worked again). **The project copy may lag: GitHub is the source of truth.** Compare first (browser pane: api.github.com/repos/beaustapley-ai/delve/commits?path=index.html, raw.githubusercontent.com/beaustapley-ai/delve/<sha>/index.html, SHA-256 in page JS vs `sha256sum` locally). (19 Nov: `project_write` with `local_path` was refused because the 1.2 MB file can't be Read in full; Beau was asked to upload v0.28 to the project himself.) **Start every new chat from these:**

- `delve/Index.html` — the whole game (HTML/CSS/JS, one file). Same file is `index.html` on GitHub and `Index` in Apps Script. `GAME_VERSION` and the `VERSIONS` changelog live near the "versions" section.
- `delve/Code.gs` — Apps Script back end (leaderboard, keep, accounts, recordings). Unchanged since v0.23. Note: its `topRuns()` is capped at `TOP_N = 50` — the page no longer uses it for the board (see `allRuns` below); it's only the fallback and the return value of `submitRun`.
- `delve/Api.gs` — (v0.25) second Apps Script file: `doPost` JSON API so the GitHub site can call the same functions (allow-list `API_ALLOWED`). v0.26.1 added `allRuns()` — the whole board, every player, no cap.
- `delve/config.js` — (v0.25) GitHub-only: `window.DELVE_API_URL` (the /exec URL, already filled in) and `window.DELVE_GOOGLE_CLIENT_ID`. Updates to the game never overwrite it.
- `delve/manifest.webmanifest` — PWA manifest.

To pick up work: `project_read` the files, make changes, test, deliver, then `project_write` back (replace in place) and update this README. (Large files: `project_read` of the 1.2 MB game lands in a local temp file; `cp` it into the working directory, edit/test there, and `project_write` with `local_path` — worked on 16 Nov, refused on 19 Nov ("read the whole file first"). If refused, ask Beau to upload the file to the project instead.) Editing tip: the file is too big for the Read/Edit tools; patch it with small Python scripts that replace exact unique strings (watch for `·`/`—` escapes in the source vs literal characters), then `node --check` each `<script>` block.

## Hosting (v0.25)
- **Main home: GitHub Pages.** Repo https://github.com/beaustapley-ai/delve (personal, beaustapley@hotmail.com). Game: https://beaustapley-ai.github.io/delve/
  - Repo root: `index.html`, `config.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `music/album1…album5/*.mp3` (Beau uploads songs himself).
  - To update: upload the new `index.html` only (config.js stays).
- **Back end: Apps Script** on the personal account — `Code.gs`, `Api.gs`, HTML file `Index`. Deployment: Execute as Me, access **Anyone**. Sheet `16TZ_HZ0aMCk-kCZYvbEhEDOj1tN2vF84WASOHxgCjQQ` (tabs Leaderboard, Saves, Accounts, Replays).
- Claude can read the repo through the built-in browser pane (github.com and beaustapley-ai.github.io allowed), not from the cloud sandbox. Claude can't push — Beau uploads. The cloud sandbox can't reach script.google.com either (proxy refuses), so the live board can't be queried from there.

## Working agreement
- Beau sends lists of playtest feedback; implement every item, test, then deliver.
- Deliver built files as attachments. **No published artifact.**
- Say which files changed and remind him: upload index.html to GitHub; paste into Apps Script + New version if back end changed.
- Bump `GAME_VERSION` and add a dated `VERSIONS` entry each round.

## Leaderboard rule (Beau, 16 Nov 2026)
**Every run by every player is fetched and visible to everyone.** Never filter or hide board entries by player or account. The table draws the top `REC_SHOW = 100` rows *in the current sort order* (Beau's call), but the whole board is always fetched so each run's # is its place out of all runs and tab counts are right; sorting by another column (Player, When…) reaches every run.
- Page: `DELVE_FETCH_BOARD` calls `allRuns` (falls back to `topRuns` if the back end is older). `recordScreen` re-fetches every time it opens. `boardRows` ranks against the full list, draws the first `REC_SHOW`, and adds a "Showing the first 100 of N" note. `mergeRuns` dedupes only on a non-zero `when`.
- v0.26.2 catch-up sync: `syncRunsUp(board)` sends local `delve.records` the shared board lacks.

## v0.29 (11 Dec 2026) — big playtest round (24 items)
**Back end changed: Code.gs + Api.gs** (Beau must paste both and Deploy → New version; run setUpBoard once to make the Boxes/Remains tabs).
- **Shared strongboxes** (Beau: "shared by every player"): Api.gs `boxFloors/boxList/boxPut/boxTake` on a Boxes tab (Id, Floor, When, Player, Item; cap 40 a floor; take by id under lock). Page: `BOXF` (fetched by `refreshBoxes()` at boot +3s, in `begin`, on load), `boxCount(d)`, `openCache` → `sharedBox(c,list)`; falls back to the old per-browser `openCacheLocal` when `BOXF===null` (no back end / older back end). `boxMigrate()` pushes old local `delve.caches` items up once.
- **Shared remains**: Api.gs `boneFloors/bonePut/boneTake` (Remains tab, keeps 120). `leaveBones` also `bonePut`s and says what stays; `placeBones(d)` places a `shared:1` bones placeholder when `BONEF[d]`; `takeBones` fetches the record on pickup.
- **Score**: new part `talks` (25) — `talkCount()` on each new NPC topic and each service. Code.gs now has HEADERS + Jobs, Vaults, Quick, Talks (cols 27–30) and SCORE_PARTS with jobs/vaults/quick/talks (the server never counted v0.27.1's three before). `addStatColumns_` inserts columns if the sheet is narrower and rescores once.
- **Weapons**: kinds now blade(sword), knife, heavy, axe, reach, staff, bow (+ 'dart' proficiency for darts). WEAPONS appended 14–24 (hatchet, bearded axe, great axe, stiletto, long knife, broadsword, war hammer, quarterstaff, longbow, glaive, javelin); a knife / pair of knives / Nine-Fingers' / Quill-knife → k 'knife'. `pickWeapon(d)` replaces `rnd(WEAPONS.length)` (bows weight 1 at d≤4, 5 at d5, 9 at d≥6). Class hand/poor lists redone. `WK_NAME/WK_ONE/wkList` for display. Mastery: Bladework keys blade+knife; Heavy Arms heavy+axe.
- **Glyphs**: `WEP_GLYPH` in `itemGlyph` — ) sword † knife Ŧ heavy ¬ axe ¦ spear ſ staff } bow; darts ›; food ♣ (was ~, same as water); relic ∆.
- **Darts**: `supplyOf` weight 5 at d≤5, 0 below. Dart/throw damage ×1.15 taught / ×0.6 clumsy.
- **Elemental weapons**: `rec.el={k,n}` rolled in `temper()` via `rollElem` (odds by rarity 2/6/14/26/40/55% + d/2; n=1+d/3+r). `ELEMS`, `elemHit(m,el)`, `meleeElems()`, `shotElems()` (FLY_EL from bow `P.off.el` or thrown weapon). Name suffix "of embers/rime/venom/thorns/sparks". Worth + price include it.
- **Elemental upgrade path**: GENERAL picks Fire in the Arm / Cold Iron (`P.sk.meleeEl`, lv4+, one), Venomed / Barbed Points (`P.sk.shotEl`, lv4+, one), Deep Element (+3, lv7, needs one).
- **Thrown weapon stops on hit**: `doThrow` lands at `FLY_TRACE.hits[0]` when it hit. `mergeGold()` each `endTurn`. `feetCmp(it)` on the at-feet line.
- **Manuals + spells** (SPELLS appended 32–39): `appraise` (mundane naming, `appraiseAll`), martial `dash, whirl, crushb, riposte, swind, sweep, stance` (`martial:1, st:'arms'|'body'`). `scrollIdx()` never gives a martial; `bookSpell` excludes them; `placeManual(d)` ~1 floor in 5; `martialOdds(sp)=22+9·stat+2·(lvl−1)−2·fp`, clamp 12–95; `castSpell` routes martial to `martialCast` (no god 'working', no silence). `P.riposte`, `P.stanceT` tick in `endTurn`; riposte in `monAttack`. BOOK_LOOKS/SCROLL_LOOKS +8 each.
- **NPCs**: `SERVICES[role]={know,want,fix}`, `svcCards(n)` added to the start node and `exhausted()`; `svcKnow` (stairs, water, name, iron, altar, traps, below, monsters, light, seams, god, riddle), `WANT_SAY` + `svcReward`, mending at `fixPrice()` (armourer, digger, deserter). Found NPCs drawn dimmed on the main map when out of sight.
- **Riddles ↔ codex**: `riddleLeaves(r)` (leaf text with the answer as a word, own book first, plus 20 new LORE leaves with `ra:` answer), `riddleKnownLine/riddleMark` use a read leaf, `riddleSeed` pushes an answering leaf to the top of `loreDeck` when a riddle is set; codex tags those leaves.
- **Trap avoidance**: `trapWise(m,K)` (depth ≥6, has hands, not lurker) → `step` refuses a `mine` trap square with chance min(75,(depth−5)·8)%, up to 4 tries.
- **Balance**: weak nodes boosted on all seven classes; new last steps Ringing Iron (bellringer), Charmed Life (idiot, `luck2`), Sentinel (vigil); Worked It Out makes idiot abilities free.
- **Chaos class**: `CHAOS` pushed onto CLASSES; `chaosCl(formId)` = Object.create(form) with chaos skills/branches; `P.chaos=1`, `P.cls` = current form id (so abilities/APT/class checks follow the form). `enterLevel` wrapper → `chaosArrive()` → `chaosShift()` swaps base hp/atk/def/sight/foc deltas. Records use `clsLabel()`/`clsIdOf()` ('Chaos'/'chaos').
- **Relics**: makeItem 2%→1%, shrine 62→30%, room gives 56/58→30%, reliquary second 55→20%.
- **Merchant naming** ~⅓ price (`namePrice`).
- **Full screen / app**: Settings → Display row + title-screen card (`toggleFull`, `INSTALL_EVT` from beforeinstallprompt, `appHowTo()` with iPhone Add-to-Home-Screen steps). Manifest already `display: fullscreen`.
- **Older copy on a device**: `checkUpdate()` fetches the page no-store and compares `GAME_VERSION` (`verCmp`) → "Update to version X" title card (`updateNow` reloads with a cache-busting query). `doLoadState` refuses a save with a newer `P.ver` and offers the update. (A device already stuck on ≤0.28.1 just needs one hard refresh.)
- Tested: glyphs, bow/dart rates, element hit + immunity, thrown kill landing, gold merge, feet compare, dash over water, whirl, riposte, appraise, NPC know/want/score, all 52 riddles have leaves, Chaos start/shift/save/load/record, trap avoidance, shared box put/take + shared bones with a fake back end, newer-save guard, 0.28.1 save loads in 0.29, 8-class bot.

## v0.28.1 (23 Nov 2026) — what stops a shot
Beau: player projectiles were stopped by blood/water and room objects while enemy shots weren't. Rule now: a player shot stops only on something as tall as you, or goes into water/blood only if you aimed at that square.
- `SHOT_STOP` = `OPAQUE` minus soft tiles (smoke, growth, reeds): wall, column, hidden, shelf, statue, machine, crate, loom, tree, shut/locked/warded/barred door, hard, crack, ascend. Tables, braziers, troughs, lecterns, bars → shot passes. (Shut `T_DOOR` used to let player shots through — fixed.) `shotClear(x0,y0,x1,y1)` is the player twin of `lineClear` (enemy shots still use `lineClear`/`OPAQUE`).
- `flyTo0` stops on `SHOT_STOP`; a hidden lurker (`lurkHidden`) on the path is flown over unless it's on `FLY_AIM` (the clicked square, set by the `resolveAimAt` wrapper → `resolveAimAt0`). Direction-only shots never stop on hidden lurkers.
- `volleyLine` uses `SHOT_STOP`; volley precheck uses `shotClear`. `lineEnd` (thrown things/flasks) flies over low SOLID tiles but never lands on one; skips hidden lurkers unless aimed at.
- Tested: 14 tile kinds between shooter and target, lurker in deep water (over / aimed at), throw landing over a table, enemy line unchanged, 7-class bot.

## v0.28 (19 Nov 2026) — gods, and the Village Idiot in numbers
(Built on 0.27.2, then merged with 0.27.3 from GitHub, which was never saved to this project: 0.27.3 (18 Nov) only added the song 'Absolution Apparatus' to the Book III list (`3:[...]` in the soundtrack table, between Red Silhouette and Heartstrings) plus its VERSIONS entry. Check GitHub's latest index.html against the project copy before each round; commit list: api.github.com/repos/beaustapley-ai/delve/commits?path=index.html, readable from the browser pane.)
Beau: the Keeper of Count punished him for "rushing" every time he went down/up a floor to rest. His call: **what each god likes/hates is fixed per god; temperament (humour) and gift tastes stay random per run.** Wants a codex place showing who your god is and what you've learned this run.
- **Fixed likes/hates**: `GODS[i].dl` / `.dh`. count: likes greed, patience / hates thirst · rule: haste, blood / patience · choir: working, thirst / greed · lamp: distance, working / blood · knot: blood, pain / distance, haste · ash: working, pain / thirst, patience. `godMind()` applies them when `f.fixedFor!==P.god` (migrates old saves; drops `godKnow` like/hate/felt clues and `deedSign` entries that are no longer true). Humour still rolled once per run.
- **Haste rework**: `enterLevel` now calls `hasteCheck()` (going down to a fresh floor) and sets `P.arrT=turns` on every arrival. Liked haste → old rule (under 230 turns since `P.floorIn`). Hated haste → only if under 120 turns since arriving (`max(arrT,floorIn)`), `seenShare()<0.34` (seen share of non-wall tiles), HP ≥ 60%, and no awake monster within 8. DEEDS.haste `as` text → "As you hurry on down the stair".
- **Patience**: `rest()` only calls `godDeed('patience')` when at least one turn was rested (refused rests used to count).
- **Cross-run god lore**: `localStorage['delve.godlore']` = `{godId:{like:[],hate:[],runs}}` (per device, not synced). `godLoreAdd(k)` from `godNote` (like:/hate:/felt: keys); `godLoreRun()` from `godTruth()` (morgue reveals all).
- **Codex → "Your god" tab** (`godCodex(live,GL)`): during a run — what the god is, every clue/feeling this run with its floor, and everything known over all runs; plus other gods you know about. From the title-screen codex it's "The gods" (all known lore). Character sheet + prayer text updated ("same every run").
- **Village Idiot text** now mechanical: class blurb (70% more XP, bows/staves −40%, 5% rarity bump), Keep Going, Sit Down, Still Here (one-time +18% max HP, min +20), Lucky (+10 drop / +8 furniture odds), Slow Learner (XP penalty 70%→15%), Picked It Up (removes the clumsy −40% for bows/staves), Odd Jobs. `prayLevelUp` now uses the Slow Learner rate when taken.
- Tested: each god's fixed likes, haste cases (hurt / rushing / explored / Old Rule liking it), old-save migration, save/load, codex in-run and from lore, 7-class random bot — no page errors.

## v0.27.2 (16 Nov 2026)
- Beau: his own traps must never affect him. Player trap trigger in `arrive` now skips `mine` traps; `disarm()` on an own trap lifts it straight back (no roll, no XP, no disarm count). Native traps unchanged.

## v0.27.1 (16 Nov 2026) — reasons to dive, and to come back up
Beau's design calls: hidden quick-descent gifts (yes; no "wanderer" pressure), keys-from-below vaults with loot two floors better, errands + rescues (escort / report back) + trader orders + restocks. Traders before floor 4 are fine — the 4–5 rule is only the maximum gap.
- Most code is one block `/* ═══ v0.27.1 — reasons to go down, and to come back up` just before `$('goBtn').onclick=titleScreen`; `floorExtras27(d)` runs after `floorExtras26(d)` at the end of `genLevel`.
- **Stacked traps**: own (`mine`) traps can share a square (native traps still block). `monTraps(m,x,y,K)` (from `step()` and the ghost-through-door path) fires all of them and marks every one spent even if the monster is already dead/gone. (v0.27.2: the player never sets off own traps.)
- **Arrows**: `arrowsN(n)` = ×2/3 on floor/chest/vault/armoury drops; monster arrow drop chance 11%→7%. Shop arrows unchanged.
- **Vaults**: `makeVault(d)` (36%, floors 2..LAST-4) carves a 3–5×3–4 room into solid `T_WALL` beside reachable ground, ring of `T_HARD`, one `T_LOCKED` door. Stored in `FL.sv` {dx,dy,ox,oy,rx,ry,rw,rh,n,open} and `P.vaults[d]` {n,kf,got,open}. Key = SUPPLY `vaultkey` with `vf:d,en:name`, placed on floor `kf=d+2..d+4` by `placeVaultKeys` (or `injectStored` if that floor already exists from a chart). `isVaultDoor` blocks tryDoor/picks/bust, the unlock spell, break stone, the engine-house lever, and wall-breaking monsters; `vaultGuard()` (top of `endTurn`) puts anyone found inside a shut vault back outside. `vaultDoor()` opens it: loot made at `L=max(kf, deepestWalked())+2` — one gear piece a rarity up, two `makeItem(L)`, maybe a potion, gold.
- **Jobs** (`P.jobs`, `jobById`, `jobLines` on the character sheet): `JOB_ROLES` get `n.offer` 55% in `floorExtras27`. `talk()` → `jobTalk(n)` first, else `talkBase(n)`. `offerFor` picks fetch (55%) or rescue; target floor = deepest walked +1..3. `placeJob` puts the errand item (SUPPLY `errand`), or for a rescue a `strayed` NPC (alive 55%) or a keepsake token. Strayed NPCs follow (`n.follow`, `followStep`), take stairs if within 2 squares (`enterLevel`), `escortArrive()` on the giver's floor. Rewards (`jobReward`): gear / permanent stat (`JOB_STATS`) / skill pick.
- **Orders/restock**: `ORDER_WORDS[kind]`, `orderMenu`, `orderReady(n)`, `restock27(n,kind)`. `deepestWalked()` uses `P.st.fl` (charts don't count — `deepestFloor()` does).
- **Quick-descent gift (hidden)**: `quickStart(d)` stores `P.qk[d]={t,par}`; `quickCheck(from)` on the stair down. Never shown in the UI.
- **Map**: NPCs get `found` when in view; map book draws found people; tap shows `npcInfo(n)`. Legend adds `vaultNote(d)`.
- **Score**: parts `jobs` (150), `vaults` (100), `quick` (60); record fields `r.jobs/r.vaults/r.quick`.

## v0.27 (16 Nov 2026) — playtest round
- **Immunities on direct damage** (`flyTo0` → `flyElem(rider)` → `SPELL_ELEM`; `immuneHit`). `IMM_RX`, `monImmune`, `m.imm`.
- **Player-set traps** (`monTrap`) handle every trap kind; only `mine:1` traps catch monsters.
- **FP food/drink**: `PROV_EFF` bright/brimming/fogging/emptying; 15 SUPPLY entries after `stairkey`.
- **See invisible by depth**: `seeInvOdds(d)=clamp((d-2)*3.2,0,75)`.
- **Merchants**: `marketPlan()` → `P.mkt={gap,odds}`; forced seller when `d-(P.shopD||0)>=gap`; markets.
- **Paid naming**: `NAME_TRADE[kind]`, `nameMenu(n)`, `namePrice`; buying names the item.
- **Village Idiot**: `luck:0.05` → `dumbLuck(i)` in `rollRarity`.
- **Cutpurse Vanish**: 5 FP, 4 turns; Second Shadow 10.

## Brightness (v0.26.3)
**Settings → Display** (`displayPane`): brightness 80–180% (`BRIGHT.b`). CSS `filter` on `<html>` via `DELVE_BRIGHT_FILTER`. Stored per device in `localStorage['delve.bright']`.

## Code conventions worth knowing
- Map tiles packed one char per tile via `tileCh`/`chTile`; ids ≥36 use `TILE_EXTRA`.
- `SUPPLY`, `TRAPS`, `POTIONS`, `SPELLS`, `MONS`, `WANDS` (and other item tables) are indexed in saves — only ever **append**. `progressCompat()` pads `P.potMap`/`pLook`, `bLook`/`sLook`; the load path gives new SUPPLY entries an `fLook`. `BOOK_LOOKS`/`SCROLL_LOOKS` must have at least as many entries as `SPELLS`.
- Monsters are re-skinned per place by `themedKind`; flags carry through. Immunity follows the re-skinned name.
- Weapon slots: `P.wep` = melee, `P.off` = ranged/wand. Class weapon affinity: `hand` (+15%), `poor` (−40%) via `affinity`/`wepBonus`.
- Server calls: `window.DELVE_ACC(method,args,cb)`; GitHub fetch shim fakes `google.script.run`.
- HTML attributes don't interpret JS escapes — use entities.
- Settings tabs: `settingsScreen(tab,back)`. Testing a run: `begin(CLASSES[i], QUESTS[j])`; move with `act(dx,dy)`; `enterLevel(d,'down',0)`; `doSave(0)` needs `setCharName(..)` first; `doLoad(0)`. Codex: `codexHome='game';showCodex('god')`.

## v0.26 systems
- **Prayer (Nethack-like, hidden).** `P.god` per run from 6 `GODS` (`rollGod`: class god 35%, else random); `godMind()` fills likes/hates (fixed per god since v0.28) and humour; hidden `P.standing`, `P.prayT`, `P.godAnger`. `godDeed(id,amt)` hooks; clues from altars and prayer scraps (`godClue`, `godNote`); `pray()`/`prayAsk(Pr)`; morgue shows `godTruth()`.
- **See invisible**: `seesInvis(m)`.
- **Monster statuses**: `m.slowT`, `m.weakT`; `MON_STATUS`/`monMarks`, `drawMonAuras`.
- **Shot FX**: `flyTo` wraps `flyTo0`; `shotFx`/`burstFx`.
- **Spells** ids 24–31 via `castNew()`.
- **Maps**: `placeRiddleGate(d)`, `rewardNooks(d)`, `placeSpellbook` from `floorExtras26(d)`.

## Recent versions
- 0.29 — shared strongboxes + remains (back end), weapon kinds/glyphs/elements, manuals + Dash, appraise, NPC services + talk score, riddles in the codex, smart trap avoidance, class balance, Chaos class, full screen, update check.
- 0.28.1 — player shots fly over low objects, bars, water and blood; shut doors now stop them.
- 0.28 — each god's likes/hates fixed (temper and gifts still random); haste only counts genuinely skipping a floor; Codex "Your god" tab with cross-run lore; Village Idiot text in numbers.
- 0.27.2 — own traps never hurt the player; lifting your own trap back is free.
- 0.27.1 — stacked traps; fewer arrows; vaults; errands, rescues, orders, restocks; quick-descent gifts; people on the map.
- 0.27 — immunities stop direct elemental damage; player traps on monsters; FP food/drink; see-invisible; traders every 4–5 floors; paid naming; Village Idiot dumb luck; Vanish change.
- 0.26.3 — brightness. 0.26.2 — catch-up sync. 0.26.1 — leaderboard fetches every run. 0.26 — prayer rebuilt etc. 0.25 — soundtrack, GitHub Pages. 0.24 — levelling rebuilt.
