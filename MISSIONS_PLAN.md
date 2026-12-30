# Six missions
Order and ramp (player can pick any freely). Codenames, people and places are fictional; no real countries, brands, religious buildings or readable writing.
| # | id | name | terrain | clock | length | new this mission | friendly lead key / name |
|---|---|---|---|---|---|---|---|
| 1 | salt | Salt Line | coast_harbor | 10:30, bright day | 4:00-4:45 | the basics: infantry, landing boats, one gun truck late. No AA, no civilians. Hold the lighthouse. | GANNET / Gannet |
| 2 | ferry | Green Ferry | jungle_river | 16:45 into golden dusk 18:15 | 4:15-5:00 | moving escort under canopy (thermal pays off), rocket teams, river boats, a few civilians in the hamlet. Walk a downed aircrew to the dock. | HERON / Heron |
| 3 | torch | Black Torch | refinery | 22:30, night, gas flares | 4:15-5:00 | trucks, first APC, one ZU-23, one or two missile men, exploding fuel tanks near your own people. Sabotage team in and out. | MASON / Mason |
| 4 | dust | Dust Lantern | desert_village | existing | ~9 min | existing | LANTERN |
| 5 | cold | Cold Anvil | snow_valley | existing | ~9 min | existing, must be harder than 4 | ANVIL |
| 6 | glass | Glass Canyon | high_city | 19:20 dusk into neon night 21:00 | 8:30-10:00 | the hardest: civilian cars and buses, pedestrians, shooters and missile men on roofs, tanks on the avenues, streets hidden behind towers until the orbit opens them. Get embassy staff in a small convoy and on foot to the helicopter in the park. | MARLIN / Marlin |

Ramp target, rookie bot (tools/autoplay.mjs) on veteran, 8 runs each: wins about 100%, 100%, 85-95%, 60-75%, 50-65%, 30-45%. The normal bot should win all. Idle player loses every mission, later in 1 (after ~2:30) than in 6. Also ramp the number of simultaneous enemies, vehicles and threats to the aircraft.

# New contracts
world: every map module exports `theme` {snow, ...}, `height`, `build`. Anchors in src/world/anchors.js are fixed; anchors on water are marked there.
- `world.lanes`: directed traffic lanes [{pts:Vector3[], next:number[], speed}] (city; empty elsewhere). Right-hand traffic, junction connectors are lanes too.
- `world.perches`: [{pos:Vector3 (roof surface), building, height}] flat roof spots, 1 m from an edge, usable by shooters (city, some on refinery).
- `world.waterAt(x,z)` -> boolean open water deep enough for boats. Boats never use nav.
units:
- types `car`, `taxi`, `bus`, (side civilian, occupants 1-3 / 10) and `boat` (enemy, open motor launch, cargo 6-8, light gun, wake, sinks burning; lands its men at the shore nearest `order.to`).
- `units.startTraffic({cars, buses})`, `units.stopTraffic()`: ambient traffic on world.lanes with following distance and junction yielding; cars brake and swerve near shells, drivers sometimes abandon the car and run; recycled out of view at map edges.
- spawn option `perch: <perch>`: a man who fights from a roof, stays there, takes cover behind the parapet, is thrown off by blasts (ragdoll falls to the street), dies when the building goes.
- 'unit:killed' for a civilian vehicle carries `occupants`.
missions/ui: menu for six missions, difficulty hint per mission, per-mission `civLimit` override.
Voices: every line is recorded in advance by the architect. Lines must be static strings in the mission files or lines.js or go through the composed location calls; keep the number of new lines reasonable (about 45-60 per new mission) and landmark names short.

# Mission 7 and vehicle damage (second expansion)
| 7 | tide | Neon Tide | miami_beach | 18:40 golden sun, sunset, into neon night 20:20 | 8:30-10:00 | beach landings, harbour, a boat chase across the bay | CORAL / Coral |
The setting is openly Miami Beach (the user asked for it); no real hotel names, brands, logos, police or military units, landmarks copied one to one, or real events. The enemy is the same fictional Varga column, landing from the sea. The finale: Coral and the people they protect cross the bay in a boat while armed launches chase them and gun trucks shoot from the causeway; the player protects a moving boat.
Difficulty: at least as hard as 6. Final ramp targets, rookie bot on veteran: 100, 100, 85-95, 75, 60, 45, 35-45 percent; normal bot 90+ percent in 1 to 5 and 75+ in 6 and 7.

Vehicle damage, the user's words: "make boats and vehicles take more damage, and only explode 3 times out of 10 at first. first disable the vehicle, then explode when all health is gone."
- Two stages for every ground vehicle and boat (enemy, friendly, civilian, and the parked vehicles and moored boats of the world): total health clearly higher than before (about 1.6 times). At about 45% left the vehicle is DISABLED: it stops, smokes, burns a little, its crew bails out or keeps firing briefly from a stopped vehicle where that makes sense, boats lose power, drift and list. In 3 of 10 cases (random at that moment) it explodes right then instead. Further hits take the rest, then it EXPLODES (existing explosion, thrown wreck, turret toss).
- A disabled vehicle counts as beaten for missions: 'unit:killed' with `disabled: true` at that moment, alive = false, no longer a threat. The later explosion emits 'unit:destroyed'{unit, weapon} once; it is worth extra points and its own radio comments.
- A direct 105 hit with enough damage may take a light vehicle through both stages at once; that is fine, but then the 3 in 10 rule decides between blowing up and being thrown as a dead, burning hulk with hull health left.
