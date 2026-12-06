# Superintelligence 2077: my contributions

> This is a fork of [UQcsse3200/2025-studio-2](https://github.com/UQcsse3200/2025-studio-2), a side-scrolling 2D pixel-art action platformer. It was built by 32 contributors across multiple teams in UQ's CSSE3200 Software Engineering Studio (Jul–Oct 2025).
> **Russell (Hongda) Tan**, Studio 2 / Team 5 (Enemies & Final Boss)

**Stack:** Java · libGDX · JUnit · JaCoCo · SonarCloud · GitHub Actions

### What I built
- **Bomber Drone enemy AI.** I wrote the component-based tasks `BombPatrolTask`, `BombChaseTask` and `BombDropTask`, added light-cone player detection, and built an auto-bomber variant that the boss spawns.
- **Final boss combat.** I wrote `BossLaserAttack` (a laser shower with cooldowns), `BossTouchKillComponent` and the drone-spawning attack.
- **Projectile and explosion systems.** I built factories for bombs and laser pulses that handle collisions, damage and disposal.
- **Animation and art pipeline.** All drone, boss, projectile and particle animations (including a black-hole effect) are mine. I drew them in Piskel, packed them into TexturePacker atlases and integrated them into the game.
- **Quality and integration.** I wrote `ProjectileFactoryTest`, `ExplosionFactoryTest` and other JUnit tests, checked JaCoCo coverage before every PR, and cleaned up SonarCloud code smells. I also resolved cross-team merge conflicts and added a GitHub Actions workflow for macOS builds.

### Links
- [My commits in the team repository](https://github.com/UQcsse3200/2025-studio-2/commits?author=Russel1lTan)
- [Playable release](https://github.com/UQcsse3200/2025-studio-2/releases/tag/latest)
- [JavaDoc](https://uqcsse3200.github.io/2025-studio-2/) · [SonarCloud](https://sonarcloud.io/project/overview?id=UQcsse3200_2025-studio-2)

---

# UQ 2025 Studio 2

## Description

This game engine was developed to support studio-based project courses at the [University of Queensland](https://uq.edu.au/ "UQ Home Page"). It provides a fun environment in which students can develop a real game over the duration of the semester. It is based on the [libGDX](https://libgdx.com/ "libGDX Information") framework and is developed in Java.

You are welcome to use the game engine for your own purposes. It is released under the [MIT license](https://opensource.org/licenses/MIT "MIT License Description"). Acknowledgment of the source of the game engine is required.

## Documentation and Reports

- [JavaDoc](https://uqcsse3200.github.io/2025-studio-2/)
- [SonarCloud](https://sonarcloud.io/project/overview?id=UQcsse3200_2025-studio-2)
