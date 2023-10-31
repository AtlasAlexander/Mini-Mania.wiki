# Untitled Size-Changing Game TDD

This is the technical design documentation for our project. This will include:
* diagrams
* chosen engine
* libraries
* Audio & Visual Specifications
* Coding Standards

## Player Movement
[Write about the player movement here - including diagrams & pseudocode]

The player movement has both keyboard & mouse/controller input support and allows the player to move in all directions in a 3D space.
The inputs are managed by Unity’s updated input system that helps to create new bindings to enhance the players movement.

### Unity New Input System 
Unity’s input system is a package that is downloaded from Unity’s package manager that replaces the old input manager (or can be a hybrid of both). It provides a more flexible system that is easy to navigate and to adjust inputs if needed. The reason why the new input system was chosen over the old input manager is that it will become more industry standard, and it helps keep code much clearer in scripts.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/8a1d8687-c564-4b46-9135-4fa0f4ef8e6c)



[Player Movement Pseudocode](https://uweacuk-my.sharepoint.com/:i:/g/personal/reece2_bellchambers_live_uwe_ac_uk/ERB0U6wgPVVPip7Ok0ko1X4BwmVFdBXnlvLHqfN2v2J__A?e=ek5iIX)

## Shrink/Growth Ray
### Items
[Write about item size change here - including diagrams & pseudocode]

### Player
The player can change their own size by shooting themselves through a mirror with the shrink/grow Ray. 

Players can go bigger to:
* Reach/see higher areas.
* Increase weight (for certain switches and puzzles.
* Increase strength to lift heavy objects.

Players can go small to:
* Enter small areas.
* Decrease weight (to be lifted by fans etc.)
* Avoid obstacles such as lasers.

The player will also move quicker (for their size) when they are smaller, and move more slowly when they are bigger.



## Items & Collectables

### Shrink and Growth Ray
![Shrink and Growth Ray UML Diagram](file:///D:/Year%203/Commercial%20Games%20Development/ShrinkRayUML.html)
![ShrinkRayUML](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/b07a4eb3-50d9-4932-bc93-c63196c6351d)

### Collectables
[Write about collectable items here - including diagrams & pseudocode]\
(Talk about the highlighting system & include the unity library it comes from)

## Mirrors
[Mirror and Shrink/Growth Ray Prototype (17/10/2023)](https://youtu.be/s0hhTySGQ3M)

![Mirror UML Diagram](file:///D:/Year%203/Commercial%20Games%20Development/Mirror.html)
![MirrorUML](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/441cf390-157d-4dc2-9bb2-23162b42a548)

## Fans

Fans can lift up the player and other objects to reach certain heights, but only when the player/item is small enough to lift.

The player is lifted when they enter a collider above the fan. The height that the fan lifts the player/item can  be adjusted by adjusting the height on the collider. 

The players gravity is turned off/on when the player enters/exits the collider.


