# Mini Mania CDD

## High Concept
A first person, single player size changing game.

## Synopsis
You, the player, wake up in a set of poorly cobbled together test chambers your grandfather's lab. You've been shrunk down by your mad scientist grandad and put into these test chambers to test out his new shrink tech. You've been provided with a shrink and grow ray.
 \
The shrink ray will allow them to shrink certain objects and even themselves if bounced off a mirror. Use the shrink ray to shrink the chair at the table so you can jump onto it and then the table. The growth ray needs a few parts scattered around the lab to be repaired so you can grow to normal size. Explore the lab, shrink objects and solve puzzles to collect all the pieces you need to fix the ray.
 \
Mirrors will be scattered around the map allowing the player to shrink themselves & so will growth pads which will return to the size they were before shrinking. The growth ray will allow the player to grow back to "normal" size so they can activate the pressure plate by the door to leave the lab. Going through the door will lead to a big reveal...
## Inspiration
This game is very much inspired by games like Grounded, It Takes Two & Ratchet & Clank Size Matters. Its gameplay is inspired partly by the Pickle Rick episode of Rick and Morty & Arther and the Invisibles. The concept of struggling but utilizing your new size to return yourself to normal.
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
> Player Movement, Shrink Ray, Growth Ray, Map, Objective, Jiggle Physics, Visual Indications - Shaders/particles, Audio Indication - Sound Effects & Voice Lines, Mirrors, Menus, Puzzles, UI, Weight Difference Based On Size, Auto height controller
### Should:
>  Win State, granpy, Physics-Based Puzzles, Additional Levels, Assets, Animations,
### Could:
> Lose State, Enemy AI, Cutscenes, Credits, 
### Wont:
> Uncontrollable Player Size Change,  Complex Story, Multiple Levels, Combat, Collectables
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

The first level looks to teach the player how to use the grow/shrink ray along with cube interaction - level 2 introduces mirrors - level 3 tells the player about shrinking/growing themselves - level 4 build upon the ideas of level 1 and 2, almost as a reintroduction - level 5 brings the ideas of all previous levels together into one "finale" esc puzzle.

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


![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/3f22882c-5bb1-4b47-9e5b-18ab1afefce2)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/f9f20ad8-6d33-4792-820c-3d0b2c804074)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/1888b266-4a5d-402a-bf15-dce3a701a674)






## Object Properties
1. Large Objects
* Can't be picked up
* Heavy (weight == 69kg)
* Can activate buttons
2. Small Objects
* Can be picked up
* Light (weight == 69/5)
* Cannot activate buttons