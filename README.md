# Demonic Flame

A browser-based HTML5 canvas platformer. Move through a moonlit forest overlooking a city, fight off imps, and manage your life flask as you push east through connected stages.

## Stages

Stages are linked metroidvania style: walk off an edge or drop down a shaft to reach the next area. Imps you've killed stay dead when you return.

```
 Shadow Cliffs (J) = Ruined Cathedral (K, finish)
       | climb up
 Haunted Graves (H)   <- reached only through the Frozen Den's secret portal

 Moonlit Ridge = Ember Hollow = Ashen Woods = Cinder Cliffs
                      | shaft                     | shaft
 Frozen Den     = Molten Core /              The Chute
                  Frozen Spire                    | shaft
                                             Obsidian Gate (Frost Wyrm)
```

The route: Ember Hollow, down into the golem's room, beat it, climb the Frozen Spire back up into Ember Hollow, then east through Ashen Woods (needs the double jump) and Cinder Cliffs, down The Chute to the Obsidian Gate, where the Frost Wyrm's heart gives you the dash. Climb back out, return to the Frozen Den and double-jump and dash up to its secret ledge: the portal there throws you into the shadow realm, up through Haunted Graves and Shadow Cliffs to the Ruined Cathedral.

0. **Burning Village** (prologue, where every run starts): the hero's home village, burning under a violet sky. A long, quiet walk east down its cobbled street: no enemies, no pits and no ledges, only the skeletons of the villagers who didn't make it, scattered along the street. At the east end a swirling vortex opens as you come near: walk into it and it pulls you through to Moonlit Ridge, where it hangs behind you a moment and then shrinks away to nothing (one way: there's no walking back).
1. **Moonlit Ridge**: solid ground and scattered rock ledges. You arrive here through the village's vortex. Exit east to Ember Hollow. Once you have the double jump, a high ledge under a beam of light opens a way up: double jump from the ledge below it up onto it, then double jump again straight up off the top of the screen into the Infernal Forge.
   - **Infernal Forge**: above Moonlit Ridge, a great forge in a volcanic cavern, with lava pouring from a pipe into a pool. Its painting is the level: the furnace's iron deck and the steps up to its glowing mouth on the left, the wooden scaffolds climbing high on the right, and the stone stairs up to a barred gate. You pop up beside the lava gap in the middle of the floor; drop back down it to land on the Ridge's high ledge. Climb the scaffolds on the right up to the top one (beam of light) and double jump straight up off the top of the screen into the Burning Citadel. Empty for now.
   - **Burning Citadel**: above the Infernal Forge, the courtyard of a burning citadel, its spired towers black against the smoke and lava running down the rocks. Its painting is the level: a stone plaza, with the gatehouse roof on the left (double jump), a low rubble wall, a broken pillar and a rubble heap to stand on. You pop up beside a dark shaft in the plaza; drop back down it to land on the forge's top scaffold. Walk west into the Rune Ramparts. Empty for now.
   - **Rune Ramparts**: west of the Burning Citadel, its outer walls: towers carved with glowing runes, chains slung from the walls and lava pouring down the rocks. Its painting is the level: the plaza floor, a cracked slab jutting out on the left, a rock shelf in the middle and stone stairs up to a ledge on the right. Walk east to go back. Climb onto the cracked slab and walk west off its end into the Molten Harbor (along the floor below it, the west end is a wall). Empty for now.
   - **Molten Harbor**: west of the Rune Ramparts, a ruined harbour on a sea of lava, with rusty cranes, burning shipwrecks and a volcano pouring lava into the bay. Its painting is the level: you arrive on the landing at the top of the stone stairs on the right, walk down them (one smooth slope) to the wooden pier along the front, and can climb the crates and broken wall on the left or hop onto the two broken jetties over the lava. Walk back up the stairs and east off the landing to return to the ramparts' slab. Walk west off the pier into the Burning Library. Empty for now.
   - **Burning Library**: west of the Molten Harbor, a burning cathedral library: stained glass aflame, books smouldering on the floor and lava spilling off the shelves. Its painting is the level: the stone floor (a lava fall cuts a gap through the middle, so jump it; falling in costs a hit and puts you back at the entrance), the bottom steps of the spiral stair and the book piles on the left, a balcony between two winged statues, and the bookshelf floor and the wooden gallery above it on the right. Walk east to go back. It's the lair of the **Inferno Lord** (24 hits): a crowned demon in armour and a tattered cloak, with spider legs tipped with tridents. He waits by the spiral stair until you come in, roars, then floats after you (the lava fall's gap is nothing to him) and picks from three moves: a fiery claw **slash** (he crouches with his claws drawn back as the tell, then lunges: keep out of reach, then hit him while he straightens up); a **fire breath** (he rears back with his mouth glowing, then breathes a gout of flame in front of him: get behind him or far away, and hit him while he stands there smoking); and a **dive** (he rises into the air, drifts over you with his shadow marking the spot, then drops claws first and sends a wave of fire each way along the floor: jump them). Below half health he's quicker and his breath reaches further and also spits embers along the floor (jump or swat them). Beaten, he staggers, collapses and lies in a heap of armour and broken legs. His fight has its own track, **The Final Confrontation** (`lord_music.mp3`): it starts when he comes into view and hands back to the stage music once he's beaten.
2. **Ember Hollow**: lava pits in the ground (falling in costs one flask hit and sends you back to the stage entrance), a high staircase route and more, faster imps. The last pit is a dark shaft instead of lava: drop into it to reach the Molten Core. Exit east to Ashen Woods.
3. **Molten Core**: a volcanic cavern arena with the **Magma Golem** boss (14 hits). It throws fireballs (swat them with your attack), leaps at you and sends ground shockwaves (jump them), and breathes fire. Below half health it speeds up and throws three fireballs at once. Beating it shatters the golem, flings out its still-pumping **heart** (grab it to fill your flask and unlock the **double jump**: press jump again in mid-air; once the frost settles a card with a looping demo shows how, and stays up until you've tried it) and a wave of frost turns the cavern into ice for good. In fire form you take no damage and touching the golem hurts it.
4. **Frozen Spire**: the frozen cavern becomes the bottom of a tall ice shaft. Climb about 40 ice ledges (you can jump up through them from below) past winged imps that hover over the ledges, fly between them and swoop at you when you get close. Jump up from the glowing summit to climb back out into Ember Hollow. Its west side opens into the Smoldering Den and its east end leads to Glacier Falls once you've broken through Glacier Falls' ice crystals.
5. **Ashen Woods**: grey forest east of Ember Hollow. Its last lava gap is too wide for one jump: you need the golem's double jump to reach Cinder Cliffs.
6. **Cinder Cliffs**: red-lit cliffs with winged imps; the last pit is a shaft down into The Chute. A gnarled old tree closes off the east end: you stop at its trunk (it's trimmed back so nothing hangs over the shaft). Two ledges climb up beside it: from the top one, double-jump over the top of the trunk to find Agam's squishy forest.
7. **The Chute**: a narrow, tall shaft. Work your way down the ledges past winged imps; the pit at the bottom drops into the Obsidian Gate. Double-jump up out of the top to go back to Cinder Cliffs.
8. **Obsidian Gate**: frozen wastes with frost golems and wisps, then the **Frost Wyrm**. When it wakes, a wall of ice rises out of the last pit behind you so you can't run; once the wyrm is dead the wall cracks apart (the same crack frames as the Frozen Den's wall) and melts away. When the wyrm bursts apart it flings out its still-beating **frozen heart**: touch it to fill your flask and unlock the **dash** (a card with a looping demo shows how, and stays up until you've dashed twice): press **Shift** (or **C**, or tap the DASH button) for a fast, flat burst the way you're facing. You pass straight through enemies and their attacks while it lasts; on the ground it recharges in about half a second, and in the air you get one dash per jump. A high ice ledge near the start, under a beam of light, leads back: jump up off it to climb into The Chute.
- **Glacier Falls**: west of the Obsidian Gate (walk off its west edge). A single frozen screen whose ledges are the ones painted in its backdrop: the art is drawn 1:1 with the world, so standing on a painted shelf means standing on a real ledge. The shelves at the left and right are ledges, reached with a double jump from the ground; the snowy ice arch in the middle is far in the background, so it isn't one. A hole in the ground under the ice arch drops into the Sunken River. On the low left shelf a cluster of ice crystals seals a passage west: the first sword hit cracks it, the second shatters it, and it fades away, opening the way (for good, both ways) into the fire boss's room, the Frozen Spire, arriving at its east end. Behind the crystals hides a **max-life flask**: it only comes into view as the broken crystals fade, floating over the shelf; hop up into it for +1 max life.
- **Sunken River**: below Glacier Falls' hole, a root-choked cave with an underground river (it used to be called the Frozen Depths, but there's no ice in it). Like Glacier Falls, its painting is the level: you drop onto the top-left shelf under the light, and every ledge is a painted one (the shelves down the left side, a little stepping stone, the root-tangled shelf over the river, the river bank on the right, one smooth curved slope you walk up and down and a high mossy ledge at the top right, which needs a double jump). Falling into the river drops you down into the Root Hollow. The way back is where you dropped in: jump straight up off the top-left shelf, through the beam of light, and you pop back up beside the hole in Glacier Falls. Walk east off the top of the curved river bank to reach the Hidden Grotto (a secret: no arrow points the way).
- **Hidden Grotto** (secret): east off the top of the Sunken River's bank, a tiny cave only half a screen wide (solid rock fills the rest of the screen). It's almost pitch black: you see only a faint glow around yourself, and the **max-life flask** hanging near the back wall is barely a red glimmer in the dark. It hangs way up near the roof: walk all the way to the back wall, turn round, double jump and, at the top of the jump, dash west into it. Walk west to go back out onto the river bank.
- **Root Hollow**: below the Sunken River's water, a deep root hollow over a chasm. Its painting is the level too: the mossy arch on the left is one curved slope you walk along, the stone stairs in the middle step down to the right, a tunnel floor with glowing mushrooms runs underneath, and rocks float over the chasm up to a mossy ledge on the far right. You drop in onto the big floating rock; the way back is to jump straight up off it, through the beam of light, and you pop up beside the river in the Sunken River. Dropping into the chasm on the right takes you down the Sewer Shaft. On the tunnel floor, the big black cave mouth is a doorway: stand in front of it (a pulsing ▼ marks it, and a "↓ ENTER" prompt pops up over your head) and press **Down** to go into the Dark Burrow. A **burrower** haunts the tunnel floor (see the Dark Burrow).
- **Sewer Shaft**: under the Root Hollow's chasm, a sewer over three screens tall. You fall in through the top and drop a long way down the middle, between broken catwalks, onto a crumbling arch. Hop off either end of it onto the low catwalks and down to the grates over the slime. Falling into the slime costs a hit, here and in the next two stages. Exit east. To climb back out (double jump needed), go up the ledges on the left to the hanging tray at the top right, then double jump up through the grating, by the beam of light. Six **bloaters** drift about the walls: round, toothy sewer things that seal their mouths and swell up when they see you (the warning), then spit a ball of acid at you, which you can swat away. They take two hits (a hit while one is swelling stops the spit), then drop out of the air and burst into a heap. They keep out of the middle, so nothing is in the way of your fall. The big round tunnel on the right, on the balcony just above the arch, is a doorway: stand in front of it (a pulsing ▼ marks it) and press **Down** to go into the Drain Tunnel.
- **Drain Tunnel**: through the Sewer Shaft's round tunnel, a flooded vault with goo from wall to wall. The goo here is shallow and does no harm: drop in and you wade about in it, half submerged, and can jump back out onto the dock or the stone block. Catwalks run along both walls. You come out of the big tunnel on the right; press **Down** in its mouth to go back. Two **oozers** live in the goo: sunk, one is just ripples and a pair of glowing eyes following you about, and it can't be hit. Near you it boils up (the warning), rises, and leaps onto the ledge you're on. There it oozes after you, and up close it raises its arms (the warning), then slams down and splashes goo to both sides (the globs can be swatted). If you're in the goo yourself it swims at you and slams. They take three hits, and only one comes out at a time.
- **Toxic Sewers**: east of the shaft, a vaulted sewer with a broken bridge over the slime (jump the gap) and catwalks along both walls. Exit east.
- **Sludge Works**: a great hall of walkways, balconies, a hanging gantry and trays over the slime, with a short gap in the bridge. Exit east.
- **Pump Room**: the end of the sewers, with an unbroken floor in front of a giant turbine. Here sits the **Sludge King** (26 hits), a huge rotting king who never leaves his throne. He sits in the middle of the room, turns to whichever side you're on, and has three attacks. He **throws** garbage off his heap in arcs (he reaches out first; swat the pieces or keep moving). He **bounces**: he shudders, heaves himself up and drops, which flattens anyone right beside him and sends a wave of slime each way along the floor (back off, then jump the wave). And he lets off **stink ghosts** that drift after you (one swing pops each). Stand beside him swinging and he soon bounces, whatever he had in mind. At half health his crown jumps and he loses his temper: he's quicker, throws five pieces instead of three, lets off three ghosts instead of two, and each bounce shakes slime off the pipes (a drip and a glow on the floor mark each spot before it falls). Beaten, his crown flies off and he slumps dazed on his throne. His fight has no track of its own yet. Walk west to go back.
- **Dark Burrow**: through the Root Hollow's cave mouth, with a packed-earth floor. Two **burrowers** live here: hooded earth wraiths that drift about until they spot you, then sink into the ground. Buried, a burrower is a mound of churned dirt that tunnels along the floor after you, kicking up dust (you can't hit it, and it can't hurt you). Once it's right under you the mound shakes and glows (the tell: move!), then it bursts out and leaps up claws first. After landing it stays out for a couple of seconds, drifting toward you: that's your chance. It takes two hits; the first sends it straight back underground. Press Down at the doorway you came in by to go back out, or walk east into the Deep Tunnels.
- **Deep Tunnels**: east of the Dark Burrow, the **Earth Golem**'s lair (18 hits). He starts buried: at the far end there's just a heap of rubble and roots on the tunnel floor that looks like part of the cave. Walk up close and the ground shakes as he heaves himself out. Then he walks you down and either slams the floor (the raised fist is the tell; a shockwave runs each way along the floor, so jump it, then hit him while he straightens up) or wrenches a boulder out of the ground and hurls it at you in an arc (swat it to shatter it, or dodge). Below half health he's quicker, slams twice and throws two boulders. Beaten, he slumps and crumbles back into a heap, and his **heart** of roots, moss and stone tumbles out, bounces, rolls across the floor and settles there beating with an amber glow: touch it to fill your flask. Walk west to go back.
9. **Frozen Den**: an icy side cave west of the golem's room, closed off on its west side by a wall of icicled cliff. Its lower part is already cracked, a hint that it can be broken: each sword hit cracks it further, and after the third it shatters, pauses a moment and fades away, opening the way west into Itay's Secret Lab. Climb its ice ledges to the top left to find the **world map**: once you have it, press **M** (or tap the map button) to open a map of the stages you've visited, with a marker showing where you are. The game pauses while it's open.
10. **Haunted Graves** (H): you step out of the portal into a violet graveyard of floating islands over a bottomless void. At the far end the islands climb to a beam of light: jump up out of the top into Shadow Cliffs. Its enemies are **scythe wraiths** (hooded reapers that float over their patch of ground, raise their scythe as a warning, then glide forward and swing) and **wailing ghosts** (they drift between spots, scream, then spit a cursed soul you can swat away); both take two hits. The shadow realm sits far off in the top-right corner of the world map, cut off from the rest of the world.
11. **Shadow Cliffs** (J): you pop up out of a shaft (drop back down it to return to the graves). Cross broken cliffs over the void, with a high road above, and exit east. Scythe wraiths and wailing ghosts guard the way here too.
12. **Ruined Cathedral** (K, finish): the **Wraith Knight** (14 hits). It raises its burning sword and lunges (only the sword hurts: jump it or back off, then hit it while it hangs still), gathers lost souls and flings them at you (swat them out of the air), and blinks out to reappear behind you. You can walk through its ghostly body. Once it's destroyed, the ending cinematic plays (skip with the SKIP button, Esc, Enter or Space), then the violet glow lifts (the ruins fade to plain moonlight), the curse on the hero breaks (dark wisps swirl in, a white flash, and he's a young man again) and the portal behind it opens: step through to win.
- **Agam's squishy forest** (secret): past Cinder Cliffs' east end, over the top of the old tree. A pastel wood of cushion paths, candy trees and poodles, with floating cushion islands to jump up through. Walk in and the **Squishy Queen** (20 hits) takes you on, her pink poodle beside her. She walks you down and picks from three moves: she throws a bouncy rainbow heart at you (swat it, jump or dash past it; three in a fan below half health); she crouches, leaps high and lands on you with a squish that sends a heart rolling out each way along the ground (jump them, then hit her while she catches her breath); or she clasps her hands and her **Squishy Shield**, a rainbow bubble, wraps her: hits bounce off and bounce you back, so wait it out. Below half health she's quicker and glows pink. Beaten, she sits down in a heap, then smiles and waves, and her squishy candy **heart** pops out, bounces, rolls across the floor and settles there beating with a pink glow: touch it to fill your flask and gain **Sweet Heal** (a card with a looping demo shows how, and stays up until it has healed you once): from then on every 5th sword hit you land on an enemy or a boss heals you by 1, with a pink "+1" over your head. Five pink pips under the flask count your hits toward the next heal; if your flask is already full when the 5th hit lands, that heal is lost and the count starts over. Her fight plays **Forest Boss Battle**. Walk west to go back (you arrive on the top ledge beside the tree).
- **Itay's Secret Lab** (secret): behind the Frozen Den's ice wall, reached by breaking the wall's lower part and walking west: a machine works buried in the cave, with a steel deck floor and three floating decks (two low, one high between them) that you can jump up through from below. Walk in and the lab's east door slides shut behind you (you can't leave until he's beaten; it slides open again once he's gone), and **Itay** takes you on: the hardest fight in the game (30 hits). A kid in a powered battle suit, he walks you down and picks from four moves: a palm blaster (the palm glows, then a stream of plasma bolts: swat, jump or dash through them); an energy shield (hits bounce off, and he answers each with a punch and a fan of bolts: wait it out); a jet slam (he crouches, rockets up over you, dives and sends shockwaves both ways: jump them, then hit him while he gets up); and a flying barrage (jet boots on, he rains bolts down from above: climb the decks to reach him). Below half health his suit runs hot: everything is faster, the blaster fires five bolts, the slam comes twice and the barrage fires in pairs. Touching him hurts too. Beaten, he drops to one knee, his suit sparking, and teleports away, leaving his clockwork **heart** behind: it clanks down, rolls across the floor and settles there beating with an electric glow. Touch it to fill your flask and gain the **force field** (a card with a looping demo shows how, and stays up until the field has gone up once): from then on every third kill throws a crackling violet force field around you for 5 seconds (three pips under the flask count your kills toward the next one). Anything that touches the field gets a purple shock that costs it one hit (an imp dies, a frost golem cracks, a boss loses a hit), then a second's grace before it can be shocked again, flickering purple and white the whole time. Kills made by the field count toward the next one too. His fight has its own track, **Machine Pulse** (`itay_music.mp3`): it starts when he comes into view and hands back to the main theme once he's beaten. Walk east to go back.

**Max-life flasks**: two small corked bottles are hidden on secret ledges. Each adds a hit to your life flask (it stretches taller) and fills it. One sits at the top right of the very first screen and needs the double jump; the other is at the top right of the Frozen Den and needs a double jump off the highest right-hand ledge followed by a mid-air dash (fire form's speed doesn't carry into the air, so it can't stand in for the dash). The portal into the shadow realm stands on that same ledge, right beside it.

Stages are defined in the `STAGES` list in `index.html`; add another entry to add a stage.


## Sound

Background music, the evil laugh, the cracking ice of the Frozen Den's breakable wall and the secret lab's metal door are recorded files. The laugh plays only after you come through a portal: when the village vortex closes behind you, and when each realm's arrival portal bursts. The main theme (`bgmusic.mp3`) plays on the title screen and in most stages. The Burning Village has its own quieter track (`village_music.mp3`), which hands over to the main theme once you step through the vortex. The Magma Golem has its own track, **Volcanous Fury** (`golem_music.mp3`): it starts as soon as the golem is on screen and hands back to the main theme the moment it dies. The Frost Wyrm does the same with its own track (`wyrm_music.mp3`), and so does Itay in the secret lab with **Machine Pulse** (`itay_music.mp3`), the Squishy Queen with **Forest Boss Battle** (`queen_music.mp3`), and the Inferno Lord in the Burning Library with **The Final Confrontation** (`lord_music.mp3`). The Wraith Knight has his own track, **Final Stand** (`boss_music.mp3`): it takes over the moment the knight comes into view, pauses with the game, and hands back to the main theme when you leave the cathedral or the ending plays. All other sound effects are synthesized in the browser (Web Audio API), so they need no files: sword swings, imp deaths, getting hurt, lava, jumps and the icy double jump, fire form, stage changes, the golem's roar, fireballs, leap, ground slam, flame breath, stone-crack hits, death and explosion, the heart's splat and distance-based heartbeat, the frost wave, the ability chime, the winged imps' screech, game over and the victory fanfare.

The golem's roar and death can use recorded files instead: set their paths in `SFX_FILES` in `index.html` and they replace the synthesized versions once loaded.

Press **N** or tap the speaker button to mute; the choice is remembered on that device. Sound starts after the first tap or key press (browsers require a user gesture).

Press **P** or **Esc** (or tap the pause button) to pause. The pause menu has music and sound-effect volume sliders, a vibration switch (Android phones; iPhones don't support web vibration) and a restart button. The game also pauses itself when you switch away from it.

## Running it

No build step — it's a static page. Either:

- Open `index.html` directly in a browser, or
- Serve the folder locally (recommended, avoids any `file://` quirks):

  ```bash
  python3 -m http.server 8000
  ```

  then visit `http://localhost:8000/index.html`.

## Controls

- **Arrow keys / A, D** — move left and right
- **Arrow Up** — jump
- **Space** — attack
- **X** — once you've defeated 4+ imps, ignite into the fire-elemental form for 8 seconds (runs much faster on the ground, though in mid-air you move at normal speed unless you dash; simply touching an enemy kills it instantly with no damage taken). A flame bar over your head burns down as it goes; in the last 2 seconds it turns red and blinks, you flicker and it sizzles, faster in the final second. When the timer runs out you revert to normal and the imp counter resets to 0.
- **R** — restart after game over or a win
- **Arrow Down / S** (or the ▼ button that appears on touch screens) — go through a doorway, like the cave mouth in the Root Hollow; a pulsing ▼ and a "↓ ENTER" prompt show where you can
- **F** (or the corner button at the top right) — full screen on a computer: just the game fills the screen, keeping its shape with black bars if needed; F or Esc goes back. Phones go full screen by themselves when the game starts.
- **Phones / tablets** — on-screen buttons appear automatically on touch screens

## Project structure

```
index.html       game code (HTML/CSS/JS, no build tools needed)
assets/          all sprite sheets, art, and audio referenced by index.html
```

### Assets

| File(s) | Used for |
| --- | --- |
| `background.jpg` | Parallax backdrop |
| `player_*.png` | Base player (shadow-creature) animation states: walk, idle, jump, attack, hurt, death |
| `fire_*.png` | Fire-elemental "ignited" form, same animation states, unlocked at 4+ kills |
| `imp_*.png` | Enemy sprites |
| `boss_*.png` | Magma Golem boss poses (walk, idle, roar, throw, jump, hover, slam, breath, smoke, plus the 4-frame death sequence die0–die3), cut from sprite sheets; all face right |
| `stage3_background.jpg` | Molten Core cavern backdrop |
| `stage4_background.jpg` | Frozen Spire ice-cave backdrop (tall, scrolls as you climb) |
| `ice_platform.png` | Ice ledge art for the Frozen Spire |
| `heart_*.png` | The golem's heart: beating, dripping, spinning, landing and bursting frames |
| `flyer_*.png` | Winged imp frames (hover, fly, dive; 4 each), cut from a sprite sheet; all face right |
| `graves_background.jpg`, `cliffs_background.jpg`, `cathedral_background.jpg` | Shadow realm backdrops (stages H, J, K) |
| `plat_*.png` | Shadow realm ledges and ground: floating grave islands (H), cliff chunks (J), cathedral slabs (K) |
| `wraith_*.png` | Wraith Knight poses (float, raise, slash, glide, hurt, death, remains); all face right |
| `human_*.png` | The hero's human form after the ending (idle, three run frames, jump, two attacks, hurt, death, dash, and two catch-his-breath frames for the change); all face right |
| `cathedral_dawn.jpg` | The Ruined Cathedral in plain moonlight, faded in after the ending |
| `vortex_0.png`–`vortex_5.png` | The village's vortex: 0-3 open it up, 4/5 alternate while it spins |
| `skel_*.png` | Burning Village scenery: ten skeletons and remains placed along the street (`props` in the stage data) |
| `ice_wall_1.webp`–`ice_wall_5.webp` | Frozen Den west wall: icicled cliff stacked up the stage's left edge (`leftWall` in the stage data). 1 is the intact wall (the upper part); the lower section starts at 2, already cracked, and goes 3, 4, 5 with each hit |
| `itay_*.webp` | Itay, the secret boss: `idle0-2`, `shield`, `charge`, `fist` (facing you), `walk0-4`, `blast0-4` (flying and shooting; cut off at the thighs, so they're drawn over jet flames), `jet0-4` (crouch, launch, flying), all facing right |
| `itay_heart_beat0-4.webp`, `itay_heart_roll0-5.webp` | Itay's clockwork heart: the beating loop (sitting on the floor) and the rolling loop |
| `force_field.jpg` | The force field's violet ring: its glow on black, drawn with additive blending around the hero |
| `lab_background.jpg`, `lab_door_mid.jpg`, `lab_door_closed.jpg` | Itay's Secret Lab (secret) backdrop: machine works in a cave, with its east door open, half shut and shut (crossfaded as the door moves) |
| `plat_lab_long.png` | Itay's Secret Lab floor: railed steel deck, tiled for the ground |
| `plat_lab_deck.png` | Itay's Secret Lab floating decks |
| `tree_wall.webp` | Cinder Cliffs' east wall: a gnarled old tree, its right edge on the stage's edge |
| `squishy_background.jpg` | Agam's squishy forest (secret) backdrop |
| `plat_squishy.webp` | Agam's squishy forest: a floating cushion island (ledges whole, ground repeats its middle) |
| `queen_*.webp` | The Squishy Queen: `idle0-1`, `walk0-2`, `jump0-3` (crouch, rise, land, fall), `throw0-2`, `shield0`, `defeat0-1`, all facing right, plus her thrown `heart`. Her shield bubble is drawn in code (the sheet's bubble was see-through over the checkerboard) |
| `queen_heart_beat0-4.webp`, `queen_heart_roll0-5.webp` | The Squishy Queen's candy heart: the beating loop (resting on the floor) and the rolling loop |
| `queen_music.mp3` | **Forest Boss Battle**, the Squishy Queen's fight |
| `glacier_background.jpg` | Glacier Falls backdrop, which is also the level: its painted shelves are the ledges |
| `lord_*.webp` | The Inferno Lord: `idle0-1`, `float`, `slash0-3`, `breath0-2`, `defeat0-2`, all facing right |
| `oozer_*.webp` | The Drain Tunnel's goo monsters: `idle0-2`, `hop0-2`, `raise`, `swing`, `splash`, `die0-2` |
| `bloater_*.webp` | The sewers' flying bloaters: `hover0-3`, `swell0-1`, `spit`, `open`, `die0-2`, and their acid `ball` |
| `king_*.webp` | The Sludge King on his throne (`sit`, `wind`, `throw`, `hurt`, `daze`), the garbage he throws (`junk`, `bone`, `bone2`, `fish`) and his stink ghosts (`ghost0-1`) |
| `sewer_*_background.jpg` | The sewers' backdrops, which are also the levels: `shaft` (a tall painting), `bridge` (Toxic Sewers), `hall` (Sludge Works), `pump` (Pump Room) and `drain` (Drain Tunnel) |
| `library_background.jpg` | Burning Library backdrop, which is also the level: its painted floor, stair, balcony, shelves and gallery are the ledges |
| `harbor_background.jpg` | Molten Harbor backdrop, which is also the level: its painted pier, jetties, wall and stairs are the ledges |
| `ramparts_background.jpg` | Rune Ramparts backdrop, which is also the level: its painted slab, shelf and stairs are the ledges |
| `citadel_background.jpg` | Burning Citadel backdrop, which is also the level: its painted plaza, gatehouse roof and rubble are the ledges |
| `forge_background.jpg` | Infernal Forge backdrop, which is also the level: its painted deck, steps, scaffolds and stairs are the ledges |
| `depths_background.jpg` | Sunken River backdrop, which is also the level: its painted shelves are the ledges |
| `hollow_background.jpg` | Root Hollow backdrop, which is also the level: its painted shelves, stairs and arch are the ledges |
| `earth_*.webp` | The Earth Golem: `idle0-1`, `walk0-2`, `slam0-3`, `throw0-2`, `defeat0-1` (`defeat1`, the heap, is also how he lies buried before the fight), all facing right, plus his thrown `rock` |
| `glacier_crystal_0-2.webp` | Glacier Falls' breakable ice crystals: intact, cracked (after one hit), shattered (after two). The cluster that was painted in the backdrop at that spot has been painted out |
| `village_background.jpg` | Burning Village (prologue) backdrop |
| `plat_village_floor.png` | Burning Village cobbled street: tiled for the ground |
| `title_poster.jpg` | Title-screen poster (shadow form / human form), with the Enter the Void button low so it doesn't cover the faces |
| `intro.mp4` | Opening cinematic, played after "Enter the Void" and the four-line story (on black, line by line; tap or a key moves on, SKIP or Esc skips it) before the game starts (skip with SKIP, Esc, Enter or Space; `?stage=` test links skip it) |
| `ending.mp4` | Ending cinematic, played once the Wraith Knight finishes dying |
| `iceheart_0.png`–`iceheart_7.png` | The Frost Wyrm's frozen heart, 8 pulsing frames |
| `earth_heart_*.webp` | The Earth Golem's heart: five beating and six rolling frames |
| `burrower_*.webp` | Burrower enemy of the underground stages: idle, bury, ambush (burst and leap) and defeated frames |
| `reaper_*.png`, `ghost_*.png` | Scythe wraith (float, raise, slash, strike, hurt, burst) and wailing ghost (float, scream, spit, hurt, burst) enemies of stages H and J |
| `player_dash.png` | The player's dash pose (the afterimages and speed lines are drawn in code) |
| `item_flask.png` | The max-life flask pickup |
| `soul_*.png` | The knight's lost-soul projectiles: gather, fly and burst frames |
| `rock.png` | Tiled platform/lava-rock art |
| `flask_0.png`–`flask_4.png` | Life flask HUD, indexed by hits remaining (0 = empty, 4 = full). After the heart, the taller 5-hit flask is built in code from `flask_0` and `flask_4` |
| `torch_0.png`–`torch_5.png` | Imp-kill-count HUD torch, indexed by progressive ignition state (score 0 already shows the first ember) |
| `bgmusic.mp3` | Background music, starts on load |
| `sfx_laugh.mp3` | Evil-laugh sound effect, played after passing through a portal |
| `sfx_ice_break.mp3` | Cracking-ice sound effect, played on every hit to the Frozen Den's breakable wall |
| `itay_music.mp3` | **Machine Pulse**, Itay's boss music in the secret lab |
| `sfx_door.mp3` | Metallic door sound, played as the secret lab's door shuts and opens |

## Testing shortcuts (remove before going live)

These are for testing only. **Before the final release, remove both** (they're marked `TESTING ONLY` in `index.html`):

- **Stage links**: add `?stage=` to the address to start in any stage, with the abilities, flasks and beaten bosses you'd have by then. Use the stage number from the in-game banner (`?stage=0` for the Burning Village, `?stage=1` to `?stage=9`), `H`, `J` or `K`, or part of the name (`?stage=den`, `?stage=cathedral`). Add `&god` to switch on god mode for that visit, e.g. `index.html?stage=K&god`.
- **God mode**: the GOD button (or the G key) makes you impossible to hurt.

## Notes

All art assets were extracted and cleaned (background removed, cropped, retina-scaled) from hand-drawn reference sprite sheets.
