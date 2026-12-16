# Origin · Action RPG

Leave Emerald Town for the Emerald Plains. Defeat the Forest Guardian to open the route to Gloomy Cavern, where crystal light cuts through the dark and the Skeleton King guards the next stage of your journey.

[Play locally](#play-locally) · [Boss gallery](#boss-gallery) · [Performance recordings](#performance-recordings)

![Emerald Town, the starting hub, with the town square and player HUD visible](evidence/screenshots/Origin_2026-11-02T11-13-11-206Z.png)

## Play locally

Download and extract the repository. For the exact build shown in the screenshots, open [origin.html](evidence/original/origin.html) in a desktop browser. Choose a character, walk to the town portal, press **F**, and select **Emerald Plains**.

| Action | Controls |
| --- | --- |
| Move and dash | WASD or arrow keys to move. Space to dash. |
| Use equipped skills | Left click, right click, Q or E |
| Open a chest, use a portal or talk in town | F (even if an older prompt shows E) |
| Drink a health or mana potion | 1 for health, 2 for mana |
| Manage your character | I for inventory, C for attributes, K for the skill tree |
| View controls or pause | H for help, Esc for the menu |

## Boss gallery

| Rotting Heart · Close-range encounter | Sand Tyrant · Ground-attack warning |
| :---: | :---: |
| ![Rotting Heart at close range](evidence/screenshots/Origin_2026-11-02T11-44-27-763Z.png) | ![Sand Tyrant signals a ground attack](evidence/screenshots/Origin_2026-11-02T11-46-24-533Z.png) |
| **Frostfang · Whispering Snowfield** | **Flame Demon Lord · Inferno Abyss** |
| ![Frostfang in the Whispering Snowfield](evidence/screenshots/Origin_2026-11-02T11-46-56-951Z.png) | ![Flame Demon Lord in the Inferno Abyss](evidence/screenshots/Origin_2026-11-02T11-49-04-778Z.png) |

[Explore all 21 screenshots, including the travel map and boss rewards →](evidence/screenshots/README.md)

## Performance recordings

The test PC capped gameplay at **60 FPS**. Each CSV entry reports one second of play. In the longer run, the median reached the cap, while 16 samples fell below 30 FPS.

| Recording | Duration | Mean FPS | Median FPS | Lowest sampled FPS |
| --- | ---: | ---: | ---: | ---: |
| [Short capture](evidence/logs/Origin_Perf_Log_1793618280158.csv) | 4 s | 60.0 | 60.0 | 60.0 |
| [Extended capture](evidence/logs/Origin_Perf_Log_1793620173806.csv) | 242 s | 57.1 | 60.0 | 10.8 |

[Recording summary](evidence/results/original-log-summary.txt) · [Game logic checks](evidence/results/logic-checks.txt)

## About the project

Origin is an English-language adaptation of a browser action RPG, maintained by **Abhishek Kumar** as an independent project at CSVTU, Bhilai. The evidence archive pairs the recorded game build with its screenshots and performance logs so readers can explore the same encounters themselves.
