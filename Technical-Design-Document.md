# Untitled Size-Changing Game TDD

This is the technical design documentation for our project. This will include:
* diagrams
* chosen engine
* libraries
* Audio & Visual Specifications
* Coding Standards

## Player Movement
[Write about the player movement here - including diagrams & pseudocode]

Player remains idle due to no input.
If player uses keyboard as input.
	If player presses and holds the W key.
		Input is set to -1 in Y-axis.
		Player is now moving forward.
		If player releases key.
			Input is set to 0.
			Exit.
		Else.
			Continue.
	Else if player presses and holds the A key.
		Input is set to -1 in X-axis.
		Player is now moving left.
		If player releases key.
			Input is set to 0.
			Exit.
		Else.
			Continue.
	Else if player presses and holds the S key.
		Input is set to 1 in Y-axis.
		Player is moving backwards.
		If player releases key.
			Input is set to 0.
			Exit.
		Else.
			Continue.
	Else if player presses and holds the D key.
		Input is set to 1 in X-axis
		Player is moving right
		If player releases key.
			Input is set to 0.
			Exit.
		Else.
			Continue. 

## Shrink/Growth Ray
### Items
[Write about item size change here - including diagrams & pseudocode]

### Player
[Write about player size change here - including diagrams & pseudocode]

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


