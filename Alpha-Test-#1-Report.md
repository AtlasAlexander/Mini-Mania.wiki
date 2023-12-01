# Mini Mania 1st Alpha Test

On 30/11/23 we ran our first alpha test at a public event hosted by a group of developers in Bristol. This allowed us to identify some major issues which need to be fixed before our second Alpha on 05/12/23. This following is a MoSCoW priority list of what need to be fixed by the next test:

## Must

### Puzzle Readability 
 Often players struggled to understand what to do in the puzzle. This mostly came down to poor level design however some puzzle just had to much going on and became confusing and overwhelming to the player. 

### Cube Logic Consistency 
 A major contributor to the puzzles being confusing to players was the cubes worked differently in every room. For example, in the first level when cube was large it could not be picked up by the player but when you shrunk it the player was able to pick up the cube. We need one consistent logic between all rooms for the cube.

### Ray-gun Casting Methods
 Although the ray-cast has be switched to a small sphere-cast, the game is still far to difficult. The sphere-cast should be enlarged and logic should be added so that the sphere-cast will only stop moving if it collides with a cube.

## Should

### Reduced Player Controls
 Players often squeezed into placed the needed to be small for by just crouching rather than shrinking themselves. To fix this we should just removed crouching. Also, sprinting was hardly ever used so it adds no value and should just be removed for movement consistency. Player controller slope setting needs to be adjusted to stop players climbing up steep angles.

### Mirror Reflections
 Mirrors should better telegraph what the player is looking at

### Collisions
 While against an object/wall, the player can shoot/grab through it. Additionally, while being carried, the cube can be forced through other objects and walls. 

### Visual Feedback
Alot of the time the player was confused what could be picked up or what could shrunk or enlarged. Having the inclusion of UI to visually show what button the player needs to press to pick up or shrink/enlarge can help with this. Also brining back the outline shader or giving objects certain colours to indicate that they can be used.

## Could

### Level Flow
Switching puzzles 2 & 3 should help with the confusion on how the mirrors work and reducing the amount of mechanics in puzzle 2 to just shrinking your self should also help.

### Bottle Jump
The jump into the bottle in the 2nd level is very difficult for new players. Adding a small step before will help.

### Control instructions 
 Players often ignored the instructions on the wall because they were drawn to look at the object/puzzle or the giant grandad. Placing the instruction on the wall behind the puzzle should fix this as they'll be drawn to look at the puzzle and be forced to see the instructions in the process.

### Ceiling Logic
 While being carried, the cube can be thrown over the wall making it soft-locking the puzzle. Adding an invisible collider should fix this.

### Adjustable Settings
 Players often complained about the sensitivity being too high so changing it to be a float which the player can just from a settings menu should improve playability. Also possible smoother camera to make it less rigid when using mouse delta. Adding a volume slider and music disable option should help.

### Guns on a different layer
One player noticed that the guns go through the walls, and suggested having the guns on another layer to prevent this from happening. This is also the case for cubes can prevent the guns from shrinking and enlarging the cubes.

### Having a laser beam shoot from the gun
More visual feeback to show the player that it has been fired and going in the direction it has been shot from.

## Wont

### Additional Levels or mechanics
 Adding more levels and mechanics will just lead to more issues which will need to be fixed and we don't have the time for that right now.


