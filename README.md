# When the Mountain Calls — an ASCII roguelike

An original desktop-browser roguelike drawn in ASCII. A seeded mountain pass of
nine connected regions, one @ adventurer on keyboard turns (arrows/WASD), and
exactly one quest per seed: recover a relic, break a curse, or drive out a
beast — with a true clue in the side panel.

Gear gates danger: the Rope crosses the chasm, the Lantern makes the dark cave
safe, the Ward Charm repels shades and the beast and breaks curses safely.
Ordinary encounters offer a tactical choice — strike, feint past, use gear, or
retreat — each with a stated price. Finishing the quest changes the pass for
the return journey (rockfall, fresh snow, a sealed detour, new hunters);
death ends the run, and the outcome panel reports seed, quest, turns and gear.

Play: `node serve.ts`, then open http://localhost:8080 (`?seed=N` for a new
pass). Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

Credits: original ASCII art and code; no external assets or libraries.
