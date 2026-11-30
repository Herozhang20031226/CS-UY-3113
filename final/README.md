# Zombie Farm Battle

A 2D farming and battle game written in C++ with raylib. Grow crops on your farm, spend the gold on an army of zombies, then send them to fight waves of enemies.

![Farm scene](farm.png)
![Battle scene](battle.png)

## How to play
1. Press Enter or Space on the menu to start.
2. On the farm, move with W, A, S, D. Press 1, 2 or 3 to choose a crop (beet, pumpkin or grape), then press E to plant it. Crops grow over time and give gold when harvested.
3. Click a zombie slot in the bar at the bottom of the screen to unlock it. Zombie I to Zombie V cost 50 to 300 gold. After you defeat the first opponent, you can also upgrade your unlocked zombies.
4. Click the attack icon to choose an opponent, Old McDonnell's Farm or the Ninjas, and start a battle.
5. In battle, your zombies line up in a queue and fight waves of enemies, ending with a boss. Health bars show who is winning.
6. Press Q to quit at any time.

## Features
- Farming system with three crop types that grow over time
- Gold economy with unlockable and upgradable zombies
- Wave-based battles against two different opponents, each with a boss
- Tile map, scene switching, fade effects and a GLSL shader for lighting around the campfire

## Build and run
Requires a C++ compiler, raylib and pkg-config. On macOS: `brew install raylib pkg-config`.

```
cd final
make run
```

The makefile has settings for macOS (Apple Silicon), Windows (MinGW) and Linux.

## Project structure
- `main.cpp`: game loop, zombie bar and attack window UI, scene switching
- `CS3113/LevelA.cpp`: the farm
- `CS3113/LevelB.cpp`: the battle
- `CS3113/Menu.cpp`, `Crop.cpp`, `Entity.cpp`, `Map.cpp`, `Effects.cpp`, `ShaderProgram.cpp`: supporting classes
- `shaders/`: vertex and fragment shaders
- `assets/game/`: art and audio

## My contribution
I built this game on my own for CS-UY 3113. The course gave us the starter framework, including the base scene, entity and map classes and the effects and shader code taught in lecture. I wrote the game on top of it: the farming scene with its crop system, the zombie shop with unlockable and upgradable units, and the wave-based battle scene with enemies, bosses and health bars. I also used the course's effects and shader code to add fade transitions and campfire lighting.
