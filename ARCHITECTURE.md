# SPECTRE OVERWATCH - architecture and contracts
18+ browser game. The player is the gunner on an AC-130-style gunship orbiting a battlefield, seen through a stabilised sensor.
In the spirit of classic gunship missions, but every name, line of dialogue, map and mission is ORIGINAL. No real units, countries, brands, logos, or copied lines. Enemies are a fictional militia ("the Varga column"); no ethnic or religious markers.
Stack: three.js 0.188 (WebGL2), plain ES modules, Vite -> ONE self-contained HTML file. **No network, no external assets, fonts or images**: all geometry, textures and audio are generated in code. Must run in a sandboxed iframe (no alert/confirm, storage may throw).

## Rules for every programmer
- Edit ONLY the files you own. If a contract blocks you, work around it and report it; the architect owns `src/core`, `src/main.js`, `index.html`, `src/world/anchors.js`, tools.
- Your folder starts with a STUB marking the public API. Keep that API exactly; you may add to it. Split into several files.
- Other folders are being rewritten at the same time. If the app breaks because of someone else's half-written file, build again a little later; don't fix their code.
- Build to your own dir: `npx vite build --outDir dist-<you>`. Test: `node tools/shot.mjs dist-<you> <you> '<js>'` (read tools/shot.mjs) then LOOK at shots/ with Read. The test browser uses a slow software GPU and the machine has 2 cores shared by 5 programmers: few screenshots, short sims, one browser at a time, never leave processes running.
- Performance: 60 fps on an ordinary laptop. Instancing/merging, pooled objects, no per-frame allocation in hot loops, < 250 draw calls per frame in total, no new materials/lights at runtime (changing light count recompiles shaders).
- Every lit surface uses `makeMaterial` from core/materials.js (thermal + colour). Custom shaders read `sensorUniforms.uThermal`: in thermal output a 0..1 temperature in RGB; in TV output linear HDR colour. Polarity, noise, bloom, tone mapping, colour space are the sensor pass's job.
- Use `ctx.rng` (read it at call time; it is replaced on load) for gameplay. Math.random is fine for cosmetics.
- `load/reset` must fully clean up: missions are replayed many times with no leaks.
- Commit only your own paths: `git add <your paths> && git commit -m ... -- <your paths>` (retry on index.lock). Final report: under 200 words: what exists, API additions, known gaps, tuning knobs. No recap of steps.

## Scale
1 unit = 1 m, Y up, north = -Z, east = +X. Camera is 550 m up, orbit radius 700, slant about 900 m, vertical FOV 26 to 4.2 degrees. At the tightest zoom a soldier is about 25 px tall, at the widest about 4 px: silhouettes, motion, heat contrast and shadows matter; tiny detail does not. People must read as people at 4 degrees.
Gameplay happens inside r = 480 of the origin. Anchors (src/world/anchors.js) are fixed points.

## ctx
three: renderer, scene, camera, canvas; bus, rng, settings{sensitivity,invertY,volume,voice,quality:'low'|'medium'|'high',gore}, clock{hours,rate}, time, state, aircraft{pos,vel,angle,hp,center}, gunner, world, units, weapons, fx, sensor, audio, director, ui, root (DOM), loadMission(def), setState(s).
gunner{aim:Vector3 (ground point under the crosshair), mode:'WHOT'|'BHOT'|'TV', zoomLevel 0|1, slant, heading, active, addShake(a), addKick(x,y) (fractions of FOV/s), project(vec3)->{x,y,on}|null, groundRay(o,d), aimAt(p), lock()}.
Step order: director, world, units, gunner, weapons, fx at fixed dt 1/60; render: sensor, ui, audio with real dt.

## world (programmer WORLD: src/world/** except anchors.js)
load(def{terrain}), update(dt), heightAt(x,z) (very hot: heightfield bilinear lookup incl. craters), surfaceAt -> 'sand'|'dirt'|'road'|'rock'|'snow'|'ice'|'water'|'concrete'|'roof', blocked(x,z,vehicle=false), findPath(a,b,{vehicle}) -> Vector3[] (grid A*, string-pulled, cached/budgeted; vehicles prefer roads), coverNear(x,z,r) -> Vector3[] (spots beside walls/rocks), buildings[{id,pos,half:Vector3,hp,alive,civilian?}], roads[Vector3[]], anchors{}, nightFactor 0..1, applyBlast({pos,radius,damage,weapon}) -> craters/scorch, damaged and collapsing buildings, felled trees, snow/sand burnt off; emits 'building:destroyed'{building,weapon}.
update() drives the sun/moon/sky/fog/exposure from clock.hours (full day and night, with dawn and dusk) and sensorUniforms.uSolarHeat. Exactly 1 shadow-casting DirectionalLight, its box following gunner.aim and sized to the view footprint, plus a hemisphere light.

## units (programmer UNITS: src/units/**)
Types, enemy: rifleman, mg, rpg, manpad, technical, truck, apc, tank, zu23. Friendly: operator, mrap, heli (rescue helicopter). civilian.
spawn(type,{pos,side?,order?,group?,callsign?}) -> unit{id,type,side,pos,vel,hp,maxHp,alive,radius,height,isVehicle,group,callsign,heading,order,suppressed,setOrder(o)}; list; reset(); update(dt); applyBlast({pos,radius,damage,weapon,armorPen}) (falloff with distance; armour = vehicles scale by armorPen: 25mm shreds trucks/technicals, wears down APCs, barely scratches tanks; 40mm kills APC in ~3, tank in ~6; 105 kills anything close); count({side,alive,group}).
Orders: {type:'move'|'assault'|'hold'|'follow'|'board', to?:Vector3, path?:Vector3[], target?:unit, onArrive?:fn}. 'assault' advances to `to`, fighting targets of opportunity.
Infantry: run/walk/crouch/prone, spread out, use cover, scatter when shells land close, crew bail out of vehicles, ragdoll/thrown bodies that stay and cool in thermal, burning wrecks. Friendlies shoot back and blink an IR strobe (visible in thermal and at night). heli flies in, lands at order.to, 'board' makes operators vanish into it, then flies out.
Emits: 'unit:fire'{unit,from,to,kind:'rifle'|'mg'|'rpg'|'cannon'|'aa'}, 'unit:hit'{unit,weapon}, 'unit:killed'{unit,weapon|by,pos,gib:boolean}, 'unit:arrived'{unit}, 'unit:boarded'{unit}. zu23 fires flak at the aircraft: call ctx.weapons.hitAircraft(dmg,'aa') probabilistically; manpad: calls ctx.weapons.launchMissile(unit) after a visible 3 s wind-up, then a long pause.

## weapons + fx + sensor (programmer WEAPONS: src/weapons/**, src/fx/**)
weapons: WEAPONS in core/constants. current, state[id]{mag,reloading,reloadT,reloadDur,heat,overheated,spin}; setTrigger, select, reload, update, reset(def). All guns reload independently, auto-reload when empty, infinite reserves. m25 is a rotary gun: spin up, hold to fire, overheats after burstOverheat s. Real projectiles with travel time; ballistics are pre-compensated for the aim point at trigger time so the player leads moving targets. Impact -> units.applyBlast, world.applyBlast, fx, bus.
flareCount, flares() (dispense; decoys missiles if well timed, about 12 s cooldown, start 6), incoming[{pos,vel,unit,t,eta}], launchMissile(unit), hitAircraft(dmg,kind) -> aircraft.hp, 'aircraft:hit'{damage,kind,hp}, 'aircraft:down' once at 0.
Emits 'weapon:select'{id}, 'weapon:spin'{on}, 'weapon:fire'{id}, 'weapon:dry'{id}, 'weapon:reload'{id,duration}, 'weapon:ready'{id}, 'weapon:overheat'{id}, 'impact'{id,pos,radius,surface,dist (m to aircraft)}, 'missile:launch'{missile}, 'missile:decoyed', 'missile:hit', 'flares'{left}.
fx (pooled, instanced GPU particles): explosion({pos,kind:'m25'|'m40'|'m105'|'rpg'|'cannon'|'vehicle'|'building'|'aa'}), tracer(from,to,{speed,color,size}), muzzle(pos,dir,size), blood(pos,dir,amount), gibs(pos,vel,count) (hot, cooling in thermal), smoke(pos,{size,life,heat}), fire(pos,{size,life}), dust(pos,size), debris(pos,count,color), flares(), missileTrail(pos), reset(), update(dt). Honour settings.gore.
sensor: setSize(w,h), render(dt): HDR target -> WHOT/BHOT (polarity, soft optics blur, sensor noise, fixed-pattern, slight ghosting, blooming highlights, vignette, subtle auto-gain) or TV (tone-mapped colour; at night grainy desaturated low-light) -> canvas. Flash/glitch on 105 firing and on aircraft hits.

## audio (programmer AUDIO: src/audio/**)
Synthesised with DSP in code into AudioBuffers (at unlock(), async in slices, progress reported) and played through a WebAudio graph. unlock() from a click, setVolume(v), update(dt), play(name,opts). Listens on bus only. See task brief.

## missions (programmer MISSIONS: src/missions/**, src/ui/**)
director{missions[{id,name,codename,terrain,startHour,hoursPerSecond,seed,aimStart{x,z},orbitStart,briefing..}], start(i) (sync: loadMission + state), restart(), abort(), update(dt), objectives[{id,text,status:'active'|'done'|'failed',progress?,marker?:Vector3|unit}], stats{shots,hits,kills,vehicles,civilians,friendliesLost,time,score,bestStreak,byWeapon}}.
Emits 'radio'{speaker,text,priority,dur}, 'objective'{...}, 'mission:start'{index}, 'mission:phase'{name}, 'mission:end'{win,reason,stats,grade}. ui{update(dt)} and listens to 'ui:pause'.
