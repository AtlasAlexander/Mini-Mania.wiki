# Mini Mania TDD

This is the technical design documentation for our project. This will include:
* diagrams
* chosen engine
* libraries
* Audio & Visual Specifications
* Coding Standards

## Player Movement
[Write about the player movement here - including diagrams & pseudocode]

The player movement has both keyboard & mouse/controller input support and allows the player to move in all directions in a 3D space.
The inputs are managed by Unity’s updated input system that helps to create new bindings to enhance the players movement. The inputs are set up in its own script and the instance of the script is placed in the player controller script to call the input functions needed to move, with the use of Character Controller Component.

[Player Movement Pseudocode](https://uweacuk-my.sharepoint.com/:i:/g/personal/reece2_bellchambers_live_uwe_ac_uk/ERB0U6wgPVVPip7Ok0ko1X4BwmVFdBXnlvLHqfN2v2J__A?e=ek5iIX)

### The Process
To start with, an instance of the Input System is placed in the input manager script to allow the access of bindings that are created in the UI (Any unsaved bindings will not be recognised in the script).

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/8058c181-f63b-4d5a-b14f-82441f6e4d03)

_Figure 1: Instance of the Input System._

Then set up two functions that are built in the input system that allow the enabling and disabling of input bindings in the script.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/9bab9a16-2e46-4637-a49e-2391918ad277)

_Figure 2: Enabling and Disabling the Input System._

Then set up the input function needed to create the movement. This would return a value of Vector2 as this will determine the direction the player is facing.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/1cbd05e7-a8a8-4a40-be7c-d5779ee2a28d)

_Figure 3: The function of the movement input returning a value of Vector2._

Then create an instance of the input manager into the player controller script that is being used to call the movement function.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/235f7c5e-58f7-4b88-a927-47b8b2728b5e)

_Figure 4: Getting an instance of the Input Manager to the player controller._

Then call the function that was made in the input manager script with the other logic needed.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/a36fca57-bf0d-4fae-8b22-285301fb0223)

_Figure 5: Calling the movement input function._

Then Finally call the function into the update function to get the input every frame.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/8bf907c2-0dce-4bfc-a39f-76fb6d8ff0cf)

_Figure 6: Calling the function to the update._

**Player Movement UML Diagram**

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/27692ff0-5d95-4cb6-ad89-12c17c5b2016)

### Updated Movement System
A few changes have been made to the movement system, adding sprint, crouch and head bob functionality, in efforts to create a more realistic feel to the movement. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92034254/b98ed44a-a1f8-4d7e-9ac0-76da8448f3df)

_Figure 7: Showing new functions called in update._

The sprinting was done by checking if an input was pressed which would toggle a Boolean variable for if the player should be sprinting or not, which would change the value multiplied by the move value, resulting in the player moving faster. This same logic is used for if the player is crouching, resulting in the player being slower. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92034254/bb996860-38a6-47a3-baa7-47caca568403)

_Figure 8: Showing new HandlMovementInput function and how isSprinting can change._

The crouch function makes use of a coroutine called CrouchStand. The purpose of this coroutine was to change the perspective that the player could see from when they were crouched, instead of them just moving slower. A lot of the variables in this routine are all able to be changed in the inspector to fit what feels best for the game, considering that the player can already shrink by using the shrink ray. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92034254/ec830e4b-be62-480f-acd5-bc81c573cd04)

_Figure 9: CrouchStand coroutine._

It was important to change the centre of the character controller as well as the height, since if the height was just decreased when the player crouched, it would result in the character controller component just floating in the middle instead of touching the ground as it should, which would not allow the player to crouch under objects due to collisions.

The head bob functionality was to create that realistic human walk, with the camera very slightly moving up and down as the player moves around. However, the amount the camera moves does change based on what action the player is doing. For example, when the player sprints the camera will move faster, whilst when they are crouched it will be almost unnoticeable. The variables used for this can be changed in the inspector to fit what feels best.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92034254/423fbf88-83e9-43c9-a9c0-28a50034a032)

_Figure 10: Showing the HandleHeadbob function._

***

### Unity New Input System 
Unity’s input system is a package that is downloaded from Unity’s package manager that replaces the old input manager (or can be a hybrid of both). It provides a more flexible system that is easy to navigate and to adjust inputs if needed. The reason why the new input system was chosen over the old input manager is that it will become more industry standard, and it helps keep code much clearer in scripts.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/8a1d8687-c564-4b46-9135-4fa0f4ef8e6c)

_Figure 7: Using Unity's new input system UI to create bindings for the game._

* **Action Maps:** Allows to differentiate control schemes that are used in games. For example, A player control scheme will be different to how a menu control scheme is implemented.

* **Actions:** These are your inputs that is bind to the control scheme and allows the choosing of what input support is needed. For example, in Figure 7 there is WASD that contains all the keyboard inputs and Left Stick for a controller that both achieve the same thing in an appropriate location.

* **Binding Properties:** These are properties to help define the specific input binding in more detail.

> * **Binding:** Gives the path of the input and the assignment of its control scheme.

> * **Interactions:** Helps give the input a characteristic in the way of the player interacting with it. For example, If the player holds down the Left Stick button of the controller without releasing the player will sprint.

> * **Processors:** Takes a value and return a processed result. For example, Invert will process the result of the playing moving in the opposite direction using the Left Stick of the controller.

## Shrink/Growth Ray
### Items
The size of items can be manipulated by the player through the shrink and growth ray respectively.

Items size can be changed to:
* Fit in new places
* Increase and decrease weight for puzzles and for the player to be able to pick them up
* Help the player reach/discover areas

How it works:


![SizeChangeSnippet1](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/954ed859-c00a-46b0-afbc-648cd7ce7e18)

When an object that can have it's size manipulated is shot, the ChangeSize function is called and the ammo type it was shot with is passed in to determine whether the object should be shrunk or grown. Depending on what this is, ShrinkObject or GrowObject is then called.

![SizeChangeGrow](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/f2b5c13c-6ece-487d-b83b-4b4f3c0b8b5a)

![SizeChangeShrink](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/6968dd62-b908-435d-9721-eeff338c92af)

ShrinkObject and GrowObject then check if the object's currentSize is already at the smallestSize or maxSize it can be, and if it is not then the object is either shrunk or grown through starting a coroutine, and the shrunk status is either set to true or false respectively.

![SizeChangeLerp](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/8ff32d29-87b9-4acb-9ee0-330ca4e5c33b)

There is also a function that allows for easy access to the Shrunk boolean for if another system needs to know whether the player is shrunk or not.

![SizeChnageStatus](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/01578503-84c2-456e-8499-60532d40e87f)

### Shrink and Growth Ray UML Diagrams - implementation planning
Initial implementation plan:

![ShrinkRayUML](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/b07a4eb3-50d9-4932-bc93-c63196c6351d)

Updated implementation:

![RayNewUML](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/bbc3b351-8fc0-4cf4-8172-f5f1cbc98e9d)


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


### Over-Rides
There are 2 main reasons why we would want to forcibly override the size of objects/player in our game.

The first applying more to the puzzles themselves, having gates that force something to become a certain size could lead to some interesting puzzles.

The second being upon entering new rooms, for consistency with setting up new puzzles, we have discussed using the bigger size as more of a "default" size, having all of the puzzles set up for a full sized player to enter (so they can't walk under a laser at the start of the next room, potentially skipping significant sections of the game.) So having these gates for the player to walk through and reset their size would resolve the effect of one puzzle carrying into the next.

### Cluster Cast
To allow for some leniency in how accurate the player must be when shooting the grow/shrink ray, the gun actually shoots 9 SphereCasts in a cluster. This approach worked better than simply using RayCasts, SphereCasts or SphereCastAll in isolation. It allows the player to be a bit less accurate and still hit their target, and also allows the other SphereCasts to continue towards their target, even if one of them is blocked.

## Items & Collectables
Some items can be collected by the player, this will enable the player to upgrade their growth/shrink rays. Whether or not they can upgrade their weapons will depend on how many parts have been collected. Whether or not an item can be collected is simply due to the objects tag. All items with the "Material" tag are able to be collected and contribute to the number of "Materials Collected". 

There is a material pickup script attached to the player with the following code: 
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/71651731/07abb342-5d72-4b71-8edd-8c5d9ebc8eb7)

The number of materials that need to be collected can be set by changing the "Materials Needed" variable. Once the player has collected enough materials they are able to upgrade their growth ray. This is achieved with the following code: 
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/71651731/6b3cdd17-7392-4f0c-b319-9ac3434324fd)

Items and collectables will no longer be in the game as the team felt that they did not fit our current game loop. Being able to upgrade you growth/shrink rays added an unnecessary complexity to the game. We faced issues with creating interesting level design that the player cannot cheat with the ability to upgrade your gun.

Collectables may be used at a later date as another goal per level, optional collectables spread across the levels.

### Movable objects
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92063383/bafc8932-ca8e-4e45-ab9c-fdd189720dba)

Moving the objects, used a script to check conditions, a figurative "weight" value that can be used to determine if the player can lift an object or not - used a script over rigid body to avoid potential problems with players character controller.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92063383/5dc1699e-55df-4170-a56c-63e967effc9b)

^Above code is attached to the moveable object, comments explain reasoning behind the methods used for carrying the objects.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92063383/144700d1-078b-429e-890f-a7fc37d1fcd0)

The Object MUST be LIGHTER than the player (both with stats scripts applied) in order to be picked up.



### Collectables
[Write about collectable items here - including diagrams & pseudocode]\
(Talk about the highlighting system & include the unity library it comes from)

## Pressure Plates And Doors
In order to complete each level the player must find a way to open the door and get out of the current puzzle room they are in. To open the door the player must put an object on the required pressure plate which meets the weight requirements. Alternatively if the player weighs enough they can stand on the pressure plate themselves, however the door will close again when the player steps off.

Each switch has the "SwitchController" script attached to it. Which has the following functions:
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/71651731/2857a495-5af1-4f05-bca6-99a8c986ef1c)

The switch has a trigger attached to it. When an object collides with this trigger, we check the weight of the object through the "stats" script. If the object meets the required weight then the linked door is accessed and the open door function is called. The revesrse happens when an object leaves the trigger. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/71651731/c49d0bf4-819e-423d-8726-5f3ab7fe5954)

The door is controlled through animation. When the open door function is called the animation is to open the door is run and vis-versa. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/71651731/a55c5ac3-c930-4757-8ae2-d811220cca15)

The door starts in the "DoorClosed" state. When called upon the open door animation is called which has a set time. When this time runs out the door enters the "OpenDoor" state. It will stay here until the "CloseDoor" state is called, which also has a set time, followed up by the "DoorClosed" state. This state machine can loop round infinitely. 

## Mirrors
[Mirror and Shrink/Growth Ray Prototype (17/10/2023)](https://youtu.be/s0hhTySGQ3M)

![MirrorUML](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/441cf390-157d-4dc2-9bb2-23162b42a548)


Updated Mirror UML for reflecting shots

![MirrorUMLNew](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/32a73acd-d088-444e-a25b-b50d880e9ea1)


## Fans

Fans can lift up the player and other objects to reach certain heights, but only when the player/item is small enough to lift.

The player is lifted when they enter a collider above the fan. The height that the fan lifts the player/item can  be adjusted by adjusting the height on the collider. 

The players gravity is turned off/on when the player enters/exits the collider.

The Fan script lifts the player using the players character controller component, and lifts objects by adding a velocity to the rigidbody.

A small liftable object will only be lifted if it is not in the players hands, to stop the item being ripped out of the players hands. Code Below:

<img width="673" alt="image" src="https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92159221/02aa3e04-1c1b-4be2-af89-27de6bd6ff9a">


## Jump Pad

Jump Pads or "Trampoline" / "Jelly" can be used to reach different heights, and the type of jump pad will depend on the size of the player.

The difference from the Fan is the Jump Pad allows for a continuous jumping motion.

The jump code was taken from the first person controller and used in a separate script to make the player jump every time they enter the Jump Pad collider which is a component of a 3D scene object.

To use a custom object as a jump pad: Drag it into the scene, set collider to be a trigger, add the jump pad script to the object.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/b37ad1a5-3ba6-468f-9018-8c88f669064a)

## Lasers
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92035943/28ad5b98-ba3e-4344-9450-bc50d3438d3f)

_First Laser design using ray-cast and line renderer._



![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92035943/ab83dd64-57c0-4dc8-8a05-1c9bf3758b22)

_Second Laser Design using particle effects._


Lasers are used to obstruct/kill the player on collision.

The player can shrink themselves to manoeuvre under lasers or can block the laser with objects.

Lasers may also be activated via pressure plates.

## Turrets
Similarly to the lasers, turrets are used as an obstruction to the player. The projectile nature of the turrets creates a different dynamic and challenge for players to overcome. Turrets are stylised to fit a medieval aesthetic for medieval style levels to be build around them, for a fresh visual approach. 

![Turret1](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/084a86ab-76bb-4e0b-a346-ada316bb3b6e)

Turrets are made up of 2 main components, the top mesh and the base mesh. These are separated within the prefab to allow the base mesh to stay stationary with a collider on to prevent objects passing through, but without disrupting the particle system attached to the top mesh. The top mesh contains a particle system shaped like a bolt, that shoots the player stunning them and if shot again while stunned it resets them to the nearest checkpoint. The top mesh is also separate within the prefab from the bottom mesh, as the top mesh tracks and always looks at the player, only firing the bolt particle when the player is within a certain range, this range is demonstrated with a line renderer attached to the top mesh that appears when the player is in range of the turret, showing where the turret is about to shoot. 

![Turret2](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/fb2ded0e-339a-4120-a51e-8efefb4141be)



## Weighing Scale
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/91a16595-f9a3-49ef-bb97-3372a885bd0c)

_Model of a scale in Unity._

The weighing scale is used to weight/mass to solve puzzles in the levels. For example, to reach to places that is required to progress.

### Hinge Joint
The hinge joint is a component that is found in the Unity Engine that are connects together two game objects that have rigidbodies that create movements like a hinge on a door.
Taking on the concept on the door this can be allowed to create other similar physical movements such as the weighing scale where it tilts from one side to the other based on the weight placed on the scale shown in figure A in the diagram below. Figure B points towards where the hinge joint can be placed to create the tilting for the weighing scale. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/b846f1c5-334f-410b-9a65-1fd033642354)

_Weighing scale diagram._

### Scale Scripting Component
The weighing Scale script is placed as components to the platform objects on either side that holds the weight. A trigger box is used to get feedback if the player is on the platform to adjust the weight of the platform to tilt in favour. This was done due to the player control we are using is a character controller that does not allow physics to be used, so the script is accomodating to put weight on the player when on the platform.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/43c32e3c-728f-4e67-bf02-9c8a143ffcdb)

### Jittering Issue on the Scale
If the player is having jittering issues when on the platform, adjust the Skin Width in the character controller to 0.0001 to solve this issue.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/021c84c5-19b6-4505-a61c-c38c0d066be9)

## Audio

### FMOD Audio Manager

To easily add and play sounds across the project there should be an Audio Manager in each scene.
![FMOD](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92380601/8418a5b5-ee40-4f2b-919a-5683752d396c)

The Audio Manager uses a list of Sound objects that is modified from the inspector, these sounds are defined within FMOD Studio
![FMOD2](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92380601/b446c94b-c27f-4048-a72c-1f3f522da080)
This allows for far greater control over the sound in the game than if we were to use the built-in Unity sound engine.

To add sounds to the game, add them to the GameSoundEffects folder in FMOD Studio, then add the sound to the FmodAudioManager "Gameplay Sounds" list in the inspector
![FMOD4](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92380601/2e495787-0f03-4f7d-908e-67fe0ffad438)


Then, to play a sound effect from any script in the Unity project, simply use a single line: 
![FMOD3](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92380601/69a955fd-74ee-4b0b-8ea2-3db9a95718e7)

If the passed in string matches with the name of a sound within the Gameplay Sounds list, the sound will be played with the properties set within FMOD Studio.

### Gameplay Sounds
There needs to be sounds for every action in game to provide audio feedback to the player. 
* Footsteps
* Player and Object shrink/grow
* Shoot shrink/growth ray
* Landing from jump or fall
* Laser on/off
* Boost from fan
* Damage from laser
* Changing Weapons
* Doors opening/closing
* Player death
* Click button

### User Interface Sounds
* Pause/unpause
* Navigate menu
* Menu Selection
* New Objective

### Music
* Specific tracks provided by Dan Hazel with the band "Plastic Circus"
* Looking to create a grainy radio static to match the casual, grandpa's office in garage feel

### VoiceLines


# Feedback
## Visual
UI elements such as a gun reticule is used to show the player where they are aiming. We utilise particle systems to visually show the player that they are shooting, have hit something, and for if they have hit something they can manipulate. \
When the player shoots, a muzzle flash particle effect is played: \
![MuzzleFlash](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/06eed0cb-a999-4156-9000-744477269e6e) \
When the player hits something they cannot manipulate, a default hit effect is instantiated at the hit point to show the player where their shot landed within the game world. When the player hits something they can manipulate, for example, size-changeable objects and at mirrors, a different hit effect is instantiated at the hit point to visually inform the player their shot has an in game effect. \
![HitEffects](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/c6808e61-7857-4f4a-a125-eb62d29adaec) 
### Trajectory Line
The trajectory line is a toggleable line renderer that can be used to show the player where their shot will go. This helps with puzzles, particularly those involving mirrors as it allows players to visually see where their shot will hit within the game world, assisting in streamlining the flow of puzzles and removing player frustration at not knowing where their shot will land. It can be toggled on and off by the player on the growth and shrink rays through the 'F' key on a keyboard, or Up on the d-pad of a controller. \
The line renderer follows a ray cast forward from the player camera similarly to shooting, but the origin of where it will appear to come from is an empty GameObject placed at the end of the barrel of the shrink and growth rays respectively, creating the illusion of it coming from there. Placed in a for loop, the line renderer is able to create multiple points to follow itself from, allowing it to be accurately reflected in the mirrors.
![TrajectoryLine1](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/e80628b0-2890-4029-8cb8-06ab72728579) <br />
This is togglable to allow players to choose if they need visual aid to make the shot or not.\
![TrajectoryLine2](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/b8c71e21-bbf4-4f0f-bcd2-19935f84bbb7)
## Physical 
Physical feedback can be added through controller rumble, imoroving the feel and adding depth to actions. Controller rumble can be added to:
* Shooting
* Growing and Shrinking
* Picking up / dropping objects
* Doors opening

# Project Version Control - GitKraken Tutorials
For version control in this project we are using GitHub, this allows for us to safely ensure we don't lose any work as well as effectively supporting collaboration. GitKraken is a graphical interface for git that we have decided to use to easily navigate git features.
### How to create a branch and merge into main 
[How to create a branch and merge into main](https://youtu.be/3PG-5sPtQRU) <br />
<br />
Creating separate branches is essential to ensure a smooth development process where we can ensure no work is lost. Everyone should create and work off of their own branch or a specific branch for their internal team, ensuring they are regularly fast-forwarding their branches to main in order to keep up to date, as well as regularly merging their branches into main once a feature is complete so that everyone has access to what has been made. This process of frequent merges and fast-forwarding will help ensure there are no conflicts merging to main. <br />
Link to tutorial on how to create a branch and merge it into main - https://youtu.be/3PG-5sPtQRU 


### How to Fast-forward your branch to main 
[How to fast-forward your branch](https://youtu.be/Hixe_rgqXsU) <br />
<br />
Fast-forwarding your branch is a way to gain all the updated features on the main branch without having to merge your branch into the main branch. It is essential to make sure your branch is up to date before implementing a feature on it and before merging it into the main branch, in order to help avoid merge conflicts and to ensure the version of the project you are working off of is up to date with all the implemented features needed. <br />
Link to tutorial on how to fast-forward your branch - https://youtu.be/Hixe_rgqXsU  

# Weighing Scale Tutorial Level
![TopDown WeighingScaleLevel drawio](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/976edcfc-8fea-4849-bf67-2a01bc6244b3)

The diagram above shows the level layout for the tutorial level of the weighing scales to teach the player on how to use the weighing scale. There are different components in the level layout that in theory should should guide the player and figure out the puzzle easily to make the player satisfied with solving the puzzle. These components include; the catwalk, weighing scales, the cubes and the pressure pad.
## The Catwalk
The catwalk will be used as a different viewpoint of the level to give the player a better understaning on how the puzzle should work. A glass window will be used to see into the level and display diagrams onto the glass to explain how the weighing scale works and give hints to player on how to solve the puzzle.

![DiagramsForWeighingPuzzle drawio](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/072a64f3-2152-493c-bf39-0e111f5c725b)

_Diagrams that can be placed in the level to guide the player and give hints._

## Puzzle 2
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/f4e0e02b-c9be-459e-8662-bd88e4df8a30)

1. The high platform which will be used to get across to the other side to get to the exit. The stairs will take you to the high platform.
2. The first cube will be placed on the left side of the weighing scale which will help getting to the second cube which is not reachable until the weighing scale is tilted towards the higher platform where the second cube is.
3. Both cubes will be placed on the right side of the weighing scale to hold the weight of the player to get across the platform to the exit.
## Puzzle 3  
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/cdbb07c2-937c-470d-8cc8-353589351ce0)

1. Two cubes are needed to get across to open the door. The lava surrounding the weighing scale will be taken carefully by the player to not fall into the lava due to the weight of the player and bring the player down. The cubes will respwan back into position at the the start of the level if dropped in the lava.
2. The platform will the player to get across to the exit platform. Will also give the player time to continue the puzzle.
3. Two buttons + Two cubes to get access to the exit door.
## Puzzle 4
![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92160446/755c78c5-6b48-4c67-a5d0-89ee4dd0257a)

1. Player needs to use a cube to get onto the platform with the other cube on it.
2. Player gets the second cube down.
3. Two buttons + Two cubes to get access to the exit door.
## Puzzle 5
![team2 drawio](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/b06ba689-2f98-48ae-9401-83b887ecf210)
1. Put cube 1 on the scales and stand on the other side of the weighing scales; shrink cube 1 to lift the player so the player can get to the platform.
2. Grow cube 2 will activate button 1 to open the door.
3. Grow cube 3 to activate button 2 to turn off the laser. 
4. The player now can get cube2 and cube1 and puts them on the exit buttons to get access to the exit.

## Puzzle 6
![team3 drawio (1)](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92368679/f0f1f576-bdb2-4f49-b330-16e6f87b83cf)
1. One cube is needed to get across to open the door. The lava surrounds the weighing scale. Players need to shrink themselves (with a mirror) and use the weighing scales to go to the other side of the platform.
2. Grow cube 1 to open the door.
3. Grow cube 2 to turn off the laser; players must shrink themselves to get cube 1.
4. Bring cube 1 and put it on the button to get the exit door open by going through the weighing scale and laser2.

# Medieval (Turret) Levels
These levels take place within a medieval castle built by "Grandpa", designed to be visually unique and fresh in it's style, matching the new dynamic gameplay provided by the turrets, the only projectile obstacles.

### Level 1
The left of the image shows the initial concept sketch that was implemented in engine, and the right shows the updated concept sketch after playtesting the implementation of the original design.

Level 1 was adapted to make it necessary for the player to grow the cube to teach the mechanic of growing cubes to block turrets, this was the plan in the original design but when put into practice, it was found too easy to avoid the turret without growing the cube by moving fast, even with turret shot speeds increased. Also the new design allows for the player to more clearly see the threat and have time to think about the solution to the puzzle.


![ML190](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/79e7acaa-dc3c-40fa-b56a-0533abb9fd32)


### Level 2
The left of the image shows the initial concept sketch that was implemented in engine, and the right shows the updated concept sketch after playtesting the implementation of the original design.

Level 2 was adapted to be less like a platformer and more to the core of our game, puzzles. The original design did not give the player time or space to move around to decipher what to do without being hit. It also relied too heavily on players avoiding turret shots through movement, straying away from the theme of the other levels of the game. Both of these issues are resolved within the updated version, where players can see all turrets and have time and space to move, in order to figure out the solution to the puzzle without an over reliance on movement.

![ML290](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/f70eea74-5b96-4aeb-b717-e63e4a946f43)


### Level 3
The left of the image shows the initial concept sketch that was implemented in engine, and the right shows the updated concept sketch after playtesting the implementation of the original design.

Level 3 was adapted to have greater depth, rather than using the mirror to shrink themselves and grow a cube to go through a gutter along the side, avoiding turrets, complexity has been increased for a more engaging level and to further explore the possibilities of being small. The player has to shrink themselves in a mirror to enter a gutter, the ending of the gutter is now blocked with mini turrets meaning that the player must turn left into a tunnel in which they will encounter another mini turret where they have to grow a cube to block it. Players will go under the big turrets above while in the tunnel and come out behind them to complete the level.

![ML390](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/b0d82d05-60ec-443a-b23f-1283039c752c)

### Level 4
After playtesting, it was indicated by multiple players that being able to shrink turrets would be a good addition to the game. This level introduces shrinkable turrets that are visually distinctive. To complete, players must simply shrink the turret in front of them so that it is too small to see out of the hole it is in, allowing the player to simply walk around it and progress to the next level.

![ML3 5](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/8feda30f-2b3f-47c8-98c1-b8ce22d30f99)


### Level 5
The left of the image shows the initial concept sketch that was implemented in engine, and the right shows the updated concept sketch after playtesting the implementation of the original design.

Level 5 was updated for the implementation in engine to accommodate for the mirror implementation. Having 1 mirror on a wall did not produce the correct angle to grow the cube that is on top of the opposite wall, creating the idea of adding multiple mirrors for the shots to bounce between before hitting and growing the cube needed to open the portcullis door. For this implementation to work, the mirrors had to be located where the updated sketch indicates.

The medieval turret levels are designed to be visually distinctive to freshen up gameplay while still fitting with the overall theme as "Grandpa" can theoretically make any environment within his room, because of this, the gameplay of the level was deigned to feel unique, like the setting. this is not only done through the turrets being the only projectile obstacles, but also through moving castle walls, small walls move between visually telegraphed positions with turrets at the end firing. This was updated to include more walls and turrets from the original concept sketch. These walls move slowly, allowing for the player to use them for cover from the turrets without relying too heavily on movement, and with a heavier focus on which walls to follow at the correct timing to solve the puzzle, the turrets were also changed to shrinkable turrets after feedback from playtesting revealed the desire from players for shrinking turrets. Shrinking turrets were added to this level after their introductory level in the previous room as it further reinforces the puzzle element over the movement elements, and reduces the difficulty as once shrunk the turrets cannot hit the player, reducing frustration felt from the level in previous playtests. Barrels' are placed at points for safe spaces, allowing players to calculate their next path, removing the need for constant movement. Playtesting also saw the addition of barrels' to protect the player while preforming the mirror shot needed to open the portcullis door.

![ML490](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92175527/0c6249be-fba1-42c5-b636-560f1398d8fc)



# Cutscenes

## Dialogue

A dialogue cutscene class has been created to change the main camera position and rotation to look at the object which it is told to in the scene. The script uses different functions for viewing the player or the other object, however, they use very similar code. These functions can be called in the dialogue script to change camera angle for whichever character is talking in the scene. 

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/7b460955-d381-4b29-9778-468801d169ce)

A ReturnCamToOrigin() function has been implemented in order for the camera to return back to the player's original view. This is necessary as we are using the player's main camera for all of the custscenes.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/cdf7bf42-0f32-417e-9707-63fda16b75d5)

Coroutine functions can be used in the dialogue script to set a duration of each cutscene, which allows the camera to change once the line of speech has ended. Here is an example of how it could be used:

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/66a5c94b-2a21-48f4-b151-538c6bbfc292)

In the hierarchy you must insert the DialogueCutsceneClass script into an empty game object. There are some game objects that need to be assigned in the editor before the cutscenes work. First, you must drag in the camera positions you want the camera to be at for each character. You must also set a target for the camera to look at. These are all empty game objects in the scene which can be placed to the desired location for the best cutscene.

Next, you add your dialogue script into a new empty game object. Then drag the previous game object with the DialogueCutsceneClass script into the new game object script instance. This will allow the script to know which cutscene you are using, which allows for multiple cutscenes with many characters if needed.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/ca5c3984-07ef-41e1-a2a9-100efd4c8115)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/d525541a-87ea-42d6-8a0b-0fa14d3d4667)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/5090f2d8-5e48-42b2-8476-f52243dd1d11)

## Splines

A spline cutscene system has been created to give the player a view and perspective of a new room or level they have just gained access to. The spline is created using a function which calculates a cubic bezier. This is then rendered in using an editor script so you can create the spline while editing your scene (spline is not visible during runtime).

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/6acb12a5-a91b-4aee-a002-8288d3fa8f22)

Once the spline is created to the desired shape and length, a spline walker and a trigger box can be added to the scene. The spline walker is an empty game object which moves along the spline, and this is what we position our camera to (you could position any object to this and move it along the spline).

Also, for the cutscene there is a gameobject variable lookAtTarget. You can set this to any object in the scene and it will look at this from the spline. This is useful so the spline object can focus on one point while moving around the room so it looks smoother, which is good when a camera is attached.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/a8ae60c3-bea0-480f-80a0-05f8ce5d611e)

A trigger box is used to know when the spline walker should become active. The main functionality of the cutscene is within the SplineTrigger script. When the player enters the trigger box, splinewalker.active is true. This means the progress of the walker will go from 0 gradually up to 1 and the camera moves towards the walker's position on the spline.

When the walker hits a progress of 0.98, the camera will move back towards the camera position target. Having more than 1 spline in the scene at a time breaks the system. On exiting the trigger, the cutscene gameobject with all the spline functionality will be destroyed, and the next cutscene game object in the scene will be enabled.

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/ed700b40-d32a-4ed1-bb91-eb2bcd788f41)

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/415d46fa-c197-4fea-a4cd-aebac8b3b5eb)

Here is the logic for when the spline walker is active or inactive:

![image](https://github.com/AlexAlmuaini/Pixel-Playgroud-Repo/assets/92025667/ad0a956b-b5f6-44c2-a51a-1f81904c9714)

It is mostly just setting game object activity to true or false, to stop the playing from interacting with anything while the cutscene is happening. 