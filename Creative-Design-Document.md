# Mini Mania CDD

## High Concept
A first person, single player size changing game.

## Synopsis
You, the player, wake up in a set of poorly cobbled together test chambers your grandfather's lab. You've been shrunk down by your mad scientist grandad and put into these test chambers to test out his new shrink tech. He's been provided you with a shrink and grow ray.
 \
The shrink ray will allow the player to shrink certain objects and even themselves if bounced off a mirror. The same is true for the growth ray. 
 \
Mirrors will be scattered around the map allowing the player to shrink and grow themselves to reach different areas. Placing boxes on top of buttons will open doors and allow the player to progress.

## Inspiration
This game is very much inspired by games like Grounded, It Takes Two & Ratchet & Clank Size Matters. Its gameplay is inspired partly by the Pickle Rick episode of Rick and Morty & Arther and the Invisibles.
### Homework
* The witness
* The messenger - audio systems
* tunic
* Militsioner - giant police officer
* Genesis Noir
* Into The Breach
* Untitled Goose Game
* It Takes Two
* Inside
* Limbo
* Frog Detective - Humour
* The Stanley Parable - Humour
* Half Life - Physics puzzle
\
Level design will emulate that of Doc's Garage from Back to the Future or Rick's Garage from Rick and Morty in aesthetics but play very much like a Portal level.
## MoSCoW:
### Must:
> Player Movement, Shrink Ray, Growth Ray, Visual Indications - Shaders/particles, Audio Indication - Sound Effects & Voice Lines, Mirrors, UI/Menus, Puzzles, Turret obstacle/enemy, Laser obstacle, Fan mechanic, Checkpoint system
### Should:
>  Grandfather model, Assets, Cutscenes and Additional Animations (i.e. level transitions)
### Could:
> Credits, Physics-Based Puzzles
### Wont:
> Uncontrollable Player Size Change,  Complex Story, Combat, Collectables
## The Environment
The environment is designed to look like a mad scientist old man garage like Rick or Doc as mentioned earlier.
\
![Untitled_Artwork (2)](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/91acb055-4448-46b1-a876-838a71360f26)
![image (3)](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/8c894dd7-a61c-4b96-a37c-68026d42cbbe)
## The Levels
The levels were designed around the puzzles. The idea is not only to test the tech but also to test the players problem solving abilities. It's very reminiscent of portal on the sense that the game is essentially put cube on button.
\
![MicrosoftTeams-image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/e3f15e92-389e-40d9-9df4-c17d85e41046)
![MicrosoftTeams-image (2)](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/3cd53a76-e915-4151-9804-afe155480c51)
![MicrosoftTeams-image (1)](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/ed45ae04-1b53-4460-a063-dfc6b37878be)
\

A big part of the first playtests feedback was that the difficulty curve of the puzzles was too steep along with the environment generally being cluttered, for the new levels we took more of a teaching approach, slowly introducing each new mechanic one by one and in isolation, each new puzzle building on ideas from the last.
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92063383/20e70d2e-b481-4af5-ae4e-f3c09cc29a70)

Level 1 looks to teach the player how to use the grow/shrink ray along with cube interaction - Level 2 introduces mirrors - Level 3 tells the player about shrinking/growing themselves - Level 4 build upon the ideas of level 1 and 2, almost as a reintroduction - Level 5 brings the ideas of all previous levels together into one "finale" esc puzzle.


## The Music
<u>Specific</u> Tracks kindly provided by Dan Hazel and the band 'Plastic Circus' for use during the projects assessment window
https://linktr.ee/plasticcircus
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92063383/b2832efb-d710-43be-bf90-83c9a82cb319)
\
## The Scientist
During your run you'll be followed by your granddad (The scientist who shrank you). This npc will act as some form of guidance offering hints and support to the player. However, he will belittle the player if they get things wrong or take too long. This character will act somewhat like GladOS from Portal.
\
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92103265/01c6821e-3fff-4459-8701-34957403ce79)

## UI 👍 
This is the menu and the menu UI. If you click the options button, it will go to the options menu, and you can change the volume in the options menu.
Also, the pause menu will appear when the player presses the key "P" during the gameplay. in the pause menu, there will be a button that can go back to the main menu and options menu

## The Fans
Upturned fans that will propel the player upwards when they are shrunk, allowing them to reach higher areas. Also propel cubes if they are shrunk and placed over them.

## The Lasers
Lasers that will kill the player if touched. They can be blocked by cubes to allow the player to pass.

## The Turrets
Stationary obstacle that tracks the player and fires projectiles at them within a certain range. Examples of puzzles involving the turret is using cubes to block the turrets projectiles and simply finding ways to deny line of sight. Stylised for medieval setting, to vary the visuals between levels

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/3f22882c-5bb1-4b47-9e5b-18ab1afefce2)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/f9f20ad8-6d33-4792-820c-3d0b2c804074)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/1888b266-4a5d-402a-bf15-dce3a701a674)






## Object Properties
1. Large Objects
* Can't be picked up whilst small
* Can activate buttons
2. Small Objects
* Can be picked up whilst small
* Cannot activate buttons

## Cut content and scrapped ideas

Repairing the ray gun:
* Early in development, the idea that the ray gun would be upgraded/evolve over the course of the game was proposed. It was suggested that the player may perhaps only start with the ability to shrink objects and not grow them (or vice versa), and gain the ability after collecting parts to upgrade the gun. This was scrapped as it was deemed too complex and slightly unnecessary. The player now starts the game with the ability to shrink and grow objects, and this remains consistent throughout the entirety of the game.

Trampoline:
* Another scrapped mechanic was the trampoline. This was intended to allow for puzzles in which the player must shrink or grow themselves in order to be propelled upwards the correct distance towards a goal or destination. Again, this was deemed too complex, and has largely been replaced by the fan mechanic.

Three sizes:
* Initial ideas included the player being able to make themselves small, normal size, and large size. This was cut as there was enough scope with just small and normal size for creating puzzles, making the ability to become larger than normal unnecessary and possibly confusing for the player. 

## Current plans before beta

Before the beta and live playtest, 15 more levels are to be created; meaning their will be 20 in total. 5 are to be centred around the turret obstacle, and another 5 are intended to involve the laser obstacle. Lastly, the fan mechanic will feature in the remaining 5 levels. The checkpoint system is to be fully functional, and there should be the ability for the player to return back to the beginning of the game in the menu.

The additional levels and checkpoint system are the top priorities, however other features should be implemented as well. These include recording most if not all the voice lines for the game, and fully implementing them in to the game. The current plan is to use FMOD in order to create events to schedule when the different voice lines are to execute.   

