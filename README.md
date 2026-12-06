# ProjectBladeARPG

A real-time action RPG in Unreal Engine 5, built around enemies that read the fight and react to it.

> **Status:** early development. Everything in the roadmap is planned unless it's ticked.

## About

ProjectBladeARPG is the real-time rebuild of Project Blade, which started life as a turn-based JRPG. The focus now is smart enemy AI and live-reaction combat: enemies that perceive the player, pick their position and respond in the moment (blocking, parrying, interrupting) instead of trading hits on a timer.

It builds on the enemy AI architecture from my MSc dissertation (Smart Enemy AI, UE5).

## Tech

| Area | Approach |
|---|---|
| Engine | Unreal Engine 5 |
| Gameplay | Blueprints |
| Stats & abilities | Gameplay Ability System: AttributeSets in C++, abilities and effects in Blueprint |
| Enemy AI | AI Controllers, Behaviour Trees, Blackboards, AI Perception, EQS |
| VFX | Niagara |

## Roadmap

**Player**
- [ ] Melee combat (light / heavy)
- [ ] Dodge, block, parry
- [ ] Lock-on

**Enemy AI**
- [ ] AI Controller + Blackboard per enemy type
- [ ] Behaviour Tree loop: patrol → detect → chase → attack → react
- [ ] AI Perception (sight, hearing, damage)
- [ ] EQS positioning (flank, strafe, keep distance)
- [ ] Reaction layer: block, parry, interrupt, stagger, hit-react
- [ ] Boss encounter

**Systems**
- [ ] GAS: AttributeSet (C++), abilities and effects (Blueprint)
- [ ] Game feel: hit-stop, camera shake, knockback, Niagara impacts

## Getting started

**Requirements:** Unreal Engine 5, Visual Studio with the "Game development with C++" workload (or Rider).

```bash
git clone https://github.com/RahulVyas97/ProjectBladeARPG.git
```

1. Right-click `ProjectBladeARPG.uproject` → **Generate Visual Studio project files**.
2. Open the `.sln` and build **Development Editor | Win64**.
3. Open `ProjectBladeARPG.uproject`.

## Author

**Rahul Vyas**, gameplay programmer & systems designer

- Portfolio: [rahulvyas287.wixsite.com/rahulvyasgames](https://rahulvyas287.wixsite.com/rahulvyasgames)
- itch.io: [rahulvyasart.itch.io](https://rahulvyasart.itch.io)
