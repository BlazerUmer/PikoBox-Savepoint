# PikoBox

> ## 🎮 Inspired by Pico Park

A small 2D pixel-art platformer made with **Godot 4**, built around one central theme: you are a little guy, and your size changes what you can do.

**Play it:**((https://mrblxze.itch.io/piko-box))

<img width="1917" height="1078" alt="Screenshot 2026-11-03 223423" src="https://github.com/user-attachments/assets/1ecd6f1f-586f-4645-82cf-2fe2e5db5cc3" />





## About

Alter your character's size.Different sizes allow different speeds, and heights (and power to push things). And whilst there are many different sizes, each is useful in some way. Shrink down and get through a small space. Then enlarge yourself to climb up to higher areas. You can create your own stepping blocks. For each level there are restrictions on what you can do, so you need to decide when to use each of your skills.

To complete each level you must reach a flag. If you ‘fall into the sea' the game restarts. Both the number of times you play each level and how long it takes to complete them is recorded.

## Controls

|Action|Keys|
|-|-|
|Move|**A / D** or **← / →**|
|Jump|**Space/W**|
|Small size|**1**|
|Medium size (default)|**2**|
|Large size|**3**|
|Place a box|**E/R**|
|Pause|*esc/P/R*|

## Mechanics

* **Three sizes.** Smaller is faster with a lower jump. Larger is slower with a higher jump and a stronger push.
* **Size limits.** You can't grow where there isnt enough space, and the character glows yellow when a size change is refused.levels also limit how many times you can change size.
* **Boxes.** At the mdium size you can place boxes in front of you. They can be pushed and climbed. Each level has its own box size, and bigger boxes give a slightly stronger jump to match.
* **Level limits.** Every level can set which sizes are allowed, how many size changes you get, and how many boxes you can place. A counter in the bottom-left corner shows what's left/limit.
* **Stats.** The completion screen shows how many attempts the level took and how long it took along with your score.

## Built with

* [Godot Engine](https://godotengine.org/) 4.7 and GDScript
* Art drawn in [Piskel](https://www.piskelapp.com/), using the **JAME GAM** palette
* Font: [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) (SIL Open Font License)

## Running the project

1. Install [Godot 4.7](https://godotengine.org/download).
2. Clone this repository:

```
   git clone https://github.com/Blazerumer/PikoBox-Savepoint.git
   ```

3. Open Godot, click **Import**, and select the `project.godot` file.
4. Press **F5** to play.

## Project layout

```
scene/      levels, menus and the player scene
scripts/    GDScript files (player, box, level goal, world border, stats)
jame gam/   sprites and tile sheets
fonts/       Pixelify Sans
```

## Credits

* Game design, art and levels: **Blazerumer**
* Inspired by **Pico Park** by TECOPARK
* Music: "Chill" by leberch, from [Pixabay](https://pixabay.com/) (Pixabay Content License)
* Font: Pixelify Sans (SIL Open Font License 1.1)

## AI disclosure

All art, levels and game design are my own. Less than 20 percent of the game code was written with help from Claude(an AI assistant).
Help was taken for the player movement script logic.



