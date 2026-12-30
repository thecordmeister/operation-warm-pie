# Operation Warm Pie

A cozy, top-down pixel-art stealth game in the shape of the original Metal Gear Solid. Bramble, a retired fox spy, sneaks past sleepy dogs, guided by Nana Hedge on the radio. It runs in the browser, phone first, and is hosted on GitHub Pages.

The full story, characters, secrets, levels, lore items and endings are in `STORY.md`. Read it before writing any dialogue or designing a level. It is the source of truth; if a request conflicts with it, ask.

## Working with me

- I'm the designer, not a programmer. Describe changes in terms of what the player sees and feels, not code.
- I give notes like "the dogs move too fast" or "the tickling should be more obvious". Make the change, test it, and tell me in plain words what changed and what to try.
- When a note is ambiguous or touches the story, ask one short question first.
- After a change, tell me how to see it (which level and stage, or which debug shortcut).

## Tech

- Plain HTML, CSS and JavaScript. No build step, no frameworks, no npm dependencies. Everything must keep working when the files are served as static files by GitHub Pages.
- `index.html` is the whole game today: Level 0 (the snowy cabin), the Level 1 briefing, the loading dock and the hostage stage. All art is drawn in code (pixel sprites from string arrays, the map from an ASCII grid), and all sound is generated with the Web Audio API. Keep it that way: no image or audio files unless I ask.
- The only outside resource is the Pixelify Sans font from Google Fonts, with a monospace fallback.
- Target: a phone in portrait, touch controls (drag anywhere for a virtual stick, on-screen buttons), and also desktop keyboard.

### Code map of `index.html`

The script is one block, split by `/* ---------- name ---------- */` comments, in this order: sprites, tail (rope physics), the photo in the study, map (ASCII grid `M`, legend in `solid`/`opaque`/`walk`), sound, game state (`G` game, `P` player, dog routes), input, mouse, update (all dog AI), draw, title poster, loop. Between update and draw sit the cabin's ending, then `levels, stages and checkpoints`, then the Level 1 briefing (its lines and the `SLIDES` pictures).

Dog AI is a state machine per dog: `patrol`, `look`, `check`, `sniffing`, `trail`, `chase`, `search`, `back`, `sleep`, `drowsy`, `waver`. The shared alert (`G.hunt`, 10-second `CALM` countdown) makes the other dogs search after a delay.

Maps: everything that differs between maps lives on a level object (`LV0` for the cabin, `DOCK` for the loading dock, `MILL` for the hostage stage): its ASCII map, which letters are solid and which block sight, lights, dog routes and sprite sets, start point, warm spots, and optional hooks (`build`, `reset`, `tick`, `under`, `over`, `status`, `goal`, `caughtLine`, `radarMark`). `useLevel(L)` switches to it. Cabin-only systems (hearth sound, mouse, pie, photo, Dumpling) check `LV.id=='cabin'`.

Levels: `LEVELS` lists every stage with an id such as `1-2` and a `go()` that starts it. A finished stage calls `checkpoint(id)`, which saves to `pie-save` in localStorage (and in memory, if storage is blocked) and unlocks the next one. Getting caught restarts the current stage. The loading dock (`1-2`), the hostage (`1-3`) allies (`1-4`, the offices, level object `OFFICE`) and the cat (`1-5`, the granary, level object `CATLV`, the boss that ends Level 1) are built. Level 2 is the gardens and the vaults: the orchard (`2-1`, `ORCH`), the glasshouses (`2-2`, `GLASS`), Psyched Mantis in the middle (`2-M`, `MANLV`; saves that said `2-5` are moved to `2-M`), then the cellars (`2-3`, `CELLAR`) and the owl, Hushwing, in the sugar vault (`2-4`, `OWLLV`), the boss that ends Level 2. Level 3 is the kitchens: the spice store (`3-1`, `SPICE`), the kitchens (`3-2`, `KITCH`), then the honey larder (`3-3`, `LARD`) and the bear, Grumble (`3-4`, `BEARLV`), the boss that ends Level 3. Level 4 is the Great Whisk: the ovens (`4-1`, `OVEN`), the assembly hall (`4-2`, `WORKS`), captured (`4-3`, `CHAMBER` then `HOLD`) and the Great Whisk (`4-4`, `WHISKLV`), the boss that ends Level 4. Level 5 is the finale: the control room (`5-1`, `KEYLV`), the gantry (`5-2`, `GANTLV`), old frequencies (`5-3`, `BALLV`, a cutscene), Meringue in the Great Whisk (`5-4`, `MERLV`) and the end (`5-5`, `ENDLV`, the ending choice, saved as `pie-ending-loyal`, `-rev`, `-walk`, `-expose`). One boss ends each level: the cat, the owl, the bear; Psyched Mantis is an extra boss mid-Level 2.

Designer shortcuts, added to the end of the address: `?stage=1-1` opens a stage, and `?stage=0-1&pie` starts at the cabin door holding the pie, to see the ending.

`window.pieGame` exposes state and `tick(dt)` for automated tests. Keep it.

### Behaviour already tuned with me (don't change without asking)

- Patrol speed 17 px/s, chase 58, creep up to 36, run 64, tiptoe 10 to 22.
- Wet paws leave prints until Bramble warms at the hearth for 5 seconds. Partway through, the living-room dog catches the scent and follows the prints.
- Basket: the tail must be tucked (1 second still) to hide. A dog that bumps a basket on its path catches you. Dogs leave their route to sniff a basket they see.
- A guard who hears something (a running step, a knock, the bone, a sneeze, a bonk) stops, turns toward it and shows a ? for 0.5 to 1 s before walking over to look. Every stage.
- Stopping dead from a run swishes the tail and can draw a glance. Tiptoeing sweeps prints away.
- Dumpling wakes on the 2nd or 3rd tail tickle, or on creeping or running near him. He is groggy for about 5 seconds, and hesitates half the time before raising the alarm.
- Vision cones show only on the radar, never in the room. The radar jams during a chase.
- Touch stick: 60 px of travel; tiptoe inside the inner ring (under 56%), run past the outer ring (over 90%).
- Guards' footsteps sound different on snow, concrete, wood, ice, metal and bakery floors, and fade with distance (silent past 150 px).
- Two item slots: weapon (bone, flour, cream can, piping bag, rolling pin, cookie cutter) and item (basket, medicine). Tap a slot to use it; press and hold to open the rolling picker. Keyboard: E weapon, Space item, 1 and 2 open the pickers.
- Loading dock: water is fox-only (swim speed 20, hard to spot); ice keeps momentum; snow always keeps footprints (16 s) that guards follow; staying wet out of the water for 19 s gives Bramble a cold (a warning at 13 s; drying at the two steam vents in time prevents it); a cold means sneezes every 6 to 11 s that guards hear, and only medicine cures it (a first-aid box on the sentry hut, honey-lemon drops on the dock; medicine goes in the item slot and is only taken when the player taps it); the searchlight raises the alarm after about 0.4 s in the beam (a tucked basket is safe); knocking (Q) lures guards within 92 px; flour (R, 3 throws) dazes guards and blocks sight; the door's password is "coconut", and a wrong guess buzzes and brings guards. The guard on the dock apron patrols slower (12 px/s). Crates on pallets (by the dock's vent and at the top of the pier) can be crawled under: Bramble is hidden there; a guard following his prints to one says "Huh... that's weird" and leaves, but during a search he checks under it. The wind comes in gusts of 2 to 4.5 s with 4 to 12 s of quiet, and each gust blows puffs of snow off the crates, trucks and huts.
- Hostage stage: cream cans (X, 3 from the shelf by the door) fly at 64 px/s for up to 7 s, steered with the stick while Bramble stands still; a splat dazes a guard for 4 s or, on the oven panel, cools the hot floor for good; the duct makes Bramble yelp (heard 110 px away) after 5.2 s inside; spilled flour keeps prints like snow; the piping bag (V, 3 uses) lays a fake trail of icing prints that guards follow.
- Allies stage (the offices): Nutter hands over the rolling pin at the stairs (F, or the weapon slot). From behind, or at a guard who can't see you (asleep, dazed, yawning), it knocks him out for 20 s with stars and z's; face to face it only makes him jump. A guard who sees a napping friend for 0.6 s raises a search and wakes him within 3 s. Desks can be crawled under to hide. The egg timer (manager's office, by the archives, past a sleeping guard) puts a number by each patrolling guard on the radar: seconds until his next corner. The catwalk has two wall cameras that sweep ±1.45 rad; about 0.4 s in view raises the alarm (a tucked basket or flour cloud is safe). Windows in the catwalk wall let the office guard see out. The calm sound is a ticking clock with soft chords. Ottercon (round glasses, lab coat, messy hair) gives the cookie cutter at the end.
- Orchard (2-1): snow everywhere keeps prints (guards follow them; tiptoe sweeps them); the stone path up the middle keeps none. Beehives buzz (heard 70 px) if Bramble walks past within 22 px without tiptoeing. Frozen apples (crate in the beehive yard, 3, G or the weapon slot) fly up to 80 px and make a noise guards come to look at (90 px). Routes: the middle path past two crossing guards; the beehive yard on the west with the apples; the frozen stream on the east past the bank and bridge guards, the hardest, with the sixth frog. An owl hoots now and then. Calm sound: wind chimes.
- Glasshouses (2-2): glass walls block movement but not sight. Each glasshouse mists for about 4 s in turn every 15 s; mist hides you but soaks your paws, and wet paws leave prints until they dry slowly or at the boiler in the east glasshouse. Routes: the outside path past a guard; crawling under the potting benches in the middle glasshouse; the east glasshouse with the boiler, a guard and more apples; the west glasshouse of plant beds, the hardest, with the seventh frog. Calm sound: a soft marimba with drips.
- Cellars (2-3): guards see Bramble at 30% speed in the dark (`LV.dark()`); lit means within 80% of a candle's or lamp's radius, or within 34 px of a guard, who carries a lantern. Tiptoeing within 13 px of one of the four west candles snuffs it; a patrolling guard who lingers by a snuffed candle for 1 s relights it. Routes: the west wine-rack corridor with candles and alcoves, past a crossing guard (reliable, long); the lit barrel hall in the middle with two guards; the icy store room on the east with two guards and frozen lamps, the hardest, with the eighth frog. A guard paces before the vault door. Calm sound: a low drone with drips.
- Hushwing (end of Level 2): perches on four rafters, moving every 12 s (2 s sooner per bonk). Her gaze, a 20 px circle on the floor, wanders at 38 px/s and races to any noise at 95 px/s; 0.9 s after a noise she dives at it. In her gaze for about 0.4 s and she dives at Bramble; the dive takes 0.9 s and bends toward him. Caught if within 14 px when she lands, unless hidden under shelving or in a tucked basket. A missed dive grounds her for 3 s (2.5, then 2): bonk her from any side. Three bonks, then spare or bonk (`pie-boss-owl`). Two apple crates. The ninth frog is under the top shelving. Calm sound: a slow flute over a low hum.
- Scent (Level 3, `LV.scent`): every 10 px Bramble leaves an invisible scent point (14 s) in `G.prints` (`scent:1`; never swept by the tail), drawn as faint green specks. A guard who passes within 20 px of one follows the trail by nose, as with prints. Standing on a smelly tile (`LV.smelly`) or in steam hides the scent for 2.5 s.
- Spice store (3-1): brushing a pepper sack without tiptoeing puffs pepper (dazes guards inside and blocks sight like flour; Bramble sneezes in it, heard 80 px). The herb room on the east hides scent; a sack of flour (3 throws) sits there. Routes: the middle aisle between the shelves (reliable); the herb room past a crossing guard (reliable, long, the flour); the pepper alley on the west, the hardest, with the tenth frog. Calm sound: a plucked bass with a spice-market drone.
- Kitchens (3-2): the three stoves steam in turn (about 3.4 s every 12 s), hiding sight and scent. Puddles in the scullery soak paws (prints). Running past a pan rack clangs (heard 90 px). Chef dogs wear white hats. Routes: between the stoves in the middle; the scullery on the west (reliable, apples); the pantry on the east past a crossing guard, with the eleventh frog. Calm sound: a busy little kitchen rhythm.
- Honey larder (3-3): spilled honey (`LV.sticky`) halves Bramble's speed and keeps prints (16 s) guards follow. The cinnamon stick (lore item 5, `pie-lore-5`) is in a spice cupboard on the east side; it goes in the item slot, 3 rubs, each hiding the scent for 20 s. Routes: between the jar shelves (reliable); the pantry on the east past a crossing guard, with the cinnamon (reliable); the honey hall on the west, the hardest, with the twelfth frog. Calm sound: a sleepy bass.
- Grumble (end of Level 3): no eyes to speak of; he follows the scent trail point by point at 31 px/s (+6 per bonk), 50 px/s when within 46 px of an unmasked Bramble. Six honey puddles: stepping in one stops him to eat for 4 s (3.2, then 2.4), and only then does a bonk count (from any side). The puddles come back once all are eaten. When the trail runs out (cinnamon, or it fades) he loses Bramble for 3 s, then picks up a nearby whiff. Caught within 13 px (a tucked basket only helps with cinnamon on). Three bonks, then spare or bonk (`pie-boss-bear`). Calm sound: a plodding tuba-like bass.
- Ovens (4-1): bands of floor grates heat in turn (6 s cycle, hot 2.2 s, dull red 0.9 s before; the west lane 4.5 s); standing on a hot one yelps (heard 110 px). Metal doors on the east clank (heard 100 px) unless Bramble has the oven mitt (lore item 6, `pie-lore-6`, in a locker in the east wing's first room). Routes: the middle between the ovens (crossing guards, grate timing); the east rooms and doors with the mitt (reliable, long); the west oven lane, the hardest, with the thirteenth frog. Calm sound: a low roaring pulse with crackles.
- Assembly hall (4-2): belts carry Bramble (20 px/s up and down, 22 sideways); dough presses slam for 0.6 s every 3.6 s, with a shadow 0.7 s before, and squash him for 1.4 s with a thump guards hear (90 px). Crates on legs in the east wing hide him. Routes: ride the middle belt past the crossing guards and presses; the east wing from crate to crate against the down belt (reliable); the west sideways belts with presses, the hardest, with the fourteenth frog. At the top door Velvet nets him (cutscene). Calm sound: a clanking machine rhythm.
- Captured (4-3): three rounds of 8 s; laughter rises at 0.32, 0.4, 0.46 a second and each tap takes off 0.07, so about 5 taps a second holds out. If it fills, Bramble names Nana (`pie-talked`). Tap anywhere, or any key. Then the holding cell and Ottercon with the Kasumi cloak (`pie-cloak`).
- Kasumi cloak (item slot, Level 4 boss onwards, `LV.cloak`): 6 s unseen by guards and the Whisk's lamp, then 12 s to charge (8 if switched off early). Footsteps and noises still carry.
- The Great Whisk (end of Level 4): walks a square at 25 px/s (+3 per phase); its lamp sees 115 px in a ±0.45 rad cone; seen for about 0.5 s and it lobs a pie (1.15 s flight) at where Bramble stands: within 13 px is a catch, unless he's under a crate. It also scoops him if he's within 12 px of it while it walks. Phase 1: every 12 s it kneels to vent for 3.6 s; bonk its knees twice. Phase 2: flour on its lamp blinds it 6 s (3 s in other phases); bonk it while blind. Phase 3: every 11 s it walks to the middle and opens its bowl for 5.5 s; a cream can steered into the bowl ends it. Flour crate on the west wall, cream shelf on the east. Getting caught keeps the phase. Calm sound: a stomping march.
- Control room (5-1): the butter key (on the shift manager's chair) drifts 0.2 a second toward -1 in the freezer (west), +1 by the ovens (east) and 0 in the control room; firm below -0.6, runny above 0.6, soft between. Each lock shows the shape it wants; a wrong shape buzzes (heard 80 px). Locks stay open after a catch. Two crossing guards in the middle, one at the far end of each side room; the fifteenth frog is in the freezer's far corner. Calm sound: a ticking with low notes.
- Gantry (5-2): searchlights from the hangar floor sweep the catwalks (one on the east catwalk, five across the crane rail); about 0.3 s in a beam raises the alarm (crates, a tucked basket or the cloak are safe). Routes: the west catwalk past a guard, crate to crate (reliable, long); the east catwalk under one searchlight; the crane rail over the Whisk, the hardest, with the sixteenth frog. Calm sound: a low drone.
- Meringue in the Great Whisk (5-4): walks a square at 26 px/s (+3 per hit); its lamp sees 120 px, ±0.45 rad, and lobs pies (1 s flight, every 1.4 s). With no sight of him she follows his scent trail, or any piped icing first, or a noise. Vents every 13 s for 3 s and reloads (bowl open) every 16 s for 4 s. A knee bonk while venting, a bonk while its lamp is floured (blind 5 s), or a cream can in the open bowl stuns it 4.5 to 5 s with the hatch open; a bonk then hits Meringue. After a stun she's wary for 6 to 9 s (no vent, reload or flour). Three hits. Flour sacks refill every 10 s; the cream shelf is on a hot oven (1.4 s of yelping without the oven mitt). The found tools come from the save (`pie-lore-1` to `6`). Getting caught keeps the hits. Calm sound: a faster stomping march.
- The end (5-5): Exposure needs all six recipe cards. Spared bosses send a thank-you card in the epilogue.
- Movement: pushing into an object within 6 px of its corner slides Bramble along toward the edge so he slips past; he never passes through.
- The browser's Back button (or Android's back gesture) during play opens the title screen.
- Pip (a wren) keeps the mission log: introduced in the dock's first call; every checkpoint card shows "Pip logged it" and one of her sayings, in turn.
- Boss fights started from the menu or a Next button open with a name splash in the boss's colour (Velvet, Psyched Mantis, Hushwing, Grumble, the Great Whisk, Meringue).
- Glasshouses, cellars and kitchens give 4 safe seconds at the start and after each catch (`G.graceT`).
- Psyched Mantis (middle of Level 2, a hippie mantis, never spooky-creepy): the intro reads the player's save (frogs found, Velvet's fate, total times caught in `pie-caught-all`, sound off). She learns which hand steers after 2 s: the left or right half of the screen, or WASD or the arrow keys. While she reads it she keeps about 70 px away, blinks away if Bramble gets within 34 px or swings, throws a flower pot every 4.5 s (faster per bonk; a hit stops Bramble for 1.2 s), and every 10 s points the nearest crew dog at a spot near him. Steering with the other hand for 1.5 s muddles her: she wobbles away slowly and can be bonked from any side. She re-learns the new hand after 8 s (6.5, then 5 after bonks). After each bonk: an 8 s psychic storm (untouchable, pots every 1.3 s), plus a fake caught screen after the first and a fake blackout after the second. Ottercon radios the trick after her first dodge. Getting caught keeps the bonks. Two hypnotised crew dogs with glowing purple eyes patrol. Calm sound: a mellow drone with hand drum. The fifth frog sits on the fountain, inside the inner dog's loop.
- The cat (Velvet, end of Level 1): nine rooms joined by doorways. She counts every doorway Bramble walks through and picks one to watch, weighted by how often he used it (count squared), sitting two steps past it on the far side for 8 to 12 s (1 s less per bonk), seeing 88 px in a narrow cone. She makes no footstep sound. Three rolling-pin bonks from behind beat her; a swing from the front makes her give chase. After each bonk she is dazed 2.4 s and leaves a bell thread on his most-used doorway (two at most); walking through it rings and brings her. Cracked plaster walls can be cut with the cookie cutter (C, or the weapon slot) to make new doorways; the scrape is heard. Getting caught keeps her bonks and her memory of his habits. A tucked basket hides you unless she comes within 10 px. Calm sound: a sly walking bass. The fourth frog is in a sealed closet behind cracked plaster.

## Where we're going

1. Done: the game has levels, split into stages of 5 to 10 minutes. Every stage ends at a checkpoint that saves progress (localStorage is fine; it must not crash if storage is blocked).
2. Keep the cabin as Level 0, the tutorial. In the story it is a training simulation, so it ends with a short "simulation complete" moment (built).
3. The Level 1 briefing, the loading dock, the hostage stage and allies are built. Build the bosses next. See the Stages table in `STORY.md`.
4. When the code outgrows one file, split it into plain ES modules (`<script type="module">`) and a folder per level. No bundler.

## Level design standard: multiple routes

Every stage must offer at least two, ideally three, different routes to its goal. They should differ in how they play, not just in which corridor you take. For example:

- **Main route:** a direct but exposed way past guards or a searchlight.
- **Sneaky route:** a fox-only gap, a vent or a hole in a fence, with tighter timing or its own hazard.
- **Long route:** slower, with its own cost, such as a hazard or a guard you have to time.

Rules:

- At least one route must be reliably beatable without being seen. The others don't have to be: the hardest route can be genuinely risky.
- The hardest route holds the Easter egg and any bonus items, so taking the risk is rewarded.
- Helpful items (tools like the flour sack) are easier to find than bonus items, but never obvious: put them a little off the quickest route, on a path worth exploring (like the boathouse on the dock), not on the hardest route.
- No route should be so safe that the others feel pointless. Give the easier routes a cost, such as time, wet paws or a guard you have to time.
- Check every route with the automated player before calling a stage done, and report how often each one gets through unseen.
- Where it fits, let the player's tools (knocking, the squeaky bone, flour, the basket) open up a route that would otherwise be too risky.

Already met: the cabin (long way past the photo, or the fox-sized gap past Dumpling) the loading dock (in at the pier or by the boathouse, then through the fence hole, or up the searchlit center road, the hardest route, where the frog sits at the foot of the searchlight tower), and the hostage stage (rocket the oven panel and cross the cooled floor; round through the icy store room past the piping bag; or the scorching duct, the hardest route, with the second frog), the cat (flank her through a doorway she isn't watching, cut a new doorway with the cookie cutter, or lure her with a knock; the sealed closet with the fourth frog needs a cut and makes noise), and allies (straight up the open office between the desks; round the archive shelves on the west, past the manager's office and the egg timer; or the camera-swept catwalk over the bakery, the hardest route, with the third frog).

## Music and sound standard

- **Caution music in every stage:** whenever guards are searching, the music switches to urgent, tense caution music in the spirit of the classic stealth games (driving bass, kick and snare, brass stabs, a rising call), and it plays faster during a chase. Every new stage uses it, through `music()`. Calm music returns when the search ends.
- **Each stage's calm sound fits its place:** the cabin has a light music-box waltz; the loading dock has no tune at all, only wind off the lake and snow crunching underfoot; the bakery keeps its warm bass line. A new stage gets its own calm sound.
- All sound is made in code with the Web Audio API (no audio files).

## Rules for content

- All characters, names, art and music are original. The game nods to Metal Gear Solid's structure, but never copies its characters, names, art, sound or text. The frog Easter egg uses our own frog design.
- No real people or real politics. The Woodland Council is the only government.
- Getting caught is gentle (escorted to the door, a biscuit). The rolling pin knocks out, never kills.
- Conversations in person (Nutter, Ottercon, the head baker) are cutscenes, played in the open: the game fills the top half of the screen and the words the bottom half (`say(lines, done, true)`, framed on `G.cutF`). The radio panel with portraits is only for radio calls; Nana's lines inside a cutscene show as "on the radio" with her portrait.
- Nobody names a new character before Bramble meets them (Ottercon introduces himself). The one exception, Cord's choice: the opening film's credits name the whole cast.
- `STORY.md` holds spoilers. Never put its secrets into player-facing text before the stage where they're revealed.

## Working from a phone or the cloud

I may ask for changes from Claude on my phone, in a cloud session. Everything needed is in this repository; `STORY.md` is included.

- Work on a branch, test it (see Testing below), then open a pull request with a plain-words summary and a screenshot if you can.
- GitHub Pages publishes the `main` branch at https://thecordmeister.github.io/operation-warm-pie/. Merging to `main` makes a change live a minute or so later. Merge only when I say "put this online".
- Every change to the game updates the version label on the title screen (`<small id="ver">` in `index.html`) to the current date and time, so I can check my phone has the latest build. Browsers can keep an old copy for about 10 minutes after it goes live.
- When a change is ready, end your reply with a clickable question card (the AskUserQuestion tool, where it is available) with the options **Put this online** and **Not yet**, so I can tap instead of typing. Choosing **Put this online** counts as saying it. I can also tap **Merge pull request** on GitHub myself.
- Then send me the live link with the matching shortcut, for example `?stage=1-1`, so I can tap straight to what changed.
- Keep replies short: what changed, and what to try.

## Testing

Before telling me something is done:

- Open the game in a headless browser (Playwright, if installed) at a phone size of 390 by 720 and take a screenshot of what changed. Look at it.
- Check the console for errors.
- For AI or difficulty changes, run the game fast through `window.pieGame.tick(1/60)` and report numbers, such as how often a dog notices you, or whether a careful player can still finish without being seen.
- For a new or changed stage, run the automated player along each route and report how many it gets through unseen (see the multiple routes standard).
