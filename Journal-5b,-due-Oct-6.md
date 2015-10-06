### JOURNAL 5B
### finish writing your development plan
- 3+ user stories
- all associated work tasks

***

example concept: "learning to drive"
example story: "As a player, I want to steer the car with my mouse."
example dev tasks: 
- prototype basic car rigidbody controller
- prototype mouseX rotate a cylinder (steering)
- connect steering to car rigidbody controller
- model a steering wheel, replace the cylinder

***
add your development plan below
***

CONCEPT: “Controlling character’s body” (unique interaction) 
STORY: “As a player, I want to control my character’s limbs so I can create a lot of different yoga poses. 
DEV TASKS: 
prototype character body (left leg, right leg, left arm, right arm) and map each limb to a key (make sure limb pose changes when key is pressed)
prototype different poses for each limb (ex. outstretched, down, up, forward, bent) 
add sound effects when limbs move
model individual limbs (2 legs, 2 arms), head, neck, and body 
decide whether or not to use joints or just parent limbs together ( ex. upper arm and lower arm)


CONCEPT: “Visual feedback for health” 
STORY: “As a player, I want to know how much health is remaining” 
DEV TASKS: 
prototype health remaining (display as numbers on screen) 
model / draw facial expressions which corresponds to health state (ex. 3 health = peaceful expression, 2 health = neutral expression,1 health = stressed out / exhausted expression) 
maybe add sound effects when health state changes? (like a grunt, mmmm, etc.) 
IF THERE’S TIME: add subtle animation to models (ex. have character’s chest move in and out to simulate breathing)... maybe use blendshapes?  

CONCEPT: “Tutorial” 
STORY: “As a player, I want to learn how to play the game” 
DEV TASKS: 
create a new scene and prototype basic dialogue and instructions 
create script that runs player through basic movements (which key corresponds to which limb)  
make sure UI displays properly on screen 

(Jenny Jiao Hsia)

*** 

Concept: "Picking up characters/items"
Story: "As a player, I want to pick up objects with a key press"
Tasks:
- Prototype object positional change
- Prototype indicator for which objects can be picked up
- Add different sounds for picking up and dropping

Concept: "Driving"
Story: "As a player, I want to be able to drive a vehicle"
Tasks:
- Prototype car rigidbody controller
- Prototype movement for controller
- Model vehicles

Concept: "Indication for when an event should happen"
Story: "As a player, I want to know when I should proceed to drive the vehicle"
Tasks:	
- Prototype indicator
- Prototype camera angle change when player gets into vehicle
- Connect indicator with vehicle rigidbody

(Nick Zheng)

***
concept: energy meter
story: as a player, I want to know how much energy I have left
tasks: Create an energy meter system and display onscreen. Figure out the timing of the energy depletion, and figure out how much energy should be replenished by each cat.

concept: random cat movement
story: as a player I want a challenging goal
tasks: the player's targets, the cats, should move randomly. Figure out and create a script for this movement. Use vector math to replenish the player's energy when they do catch a cat, as well as show some sort of indication or message.  

concept: doors
story: as a player, I want to face each challenge with full energy
tasks: when the player crosses through a door, their energy restores. Create doors and make them triggers that fill up the player's energy when the trigger is activated.
(Madeline Falacci)


***
Concept: "Minimap"

Story: As a player, I want to be able to know where I am in the city.

Tasks: Create an orthographic camera of appropriate size. Place said camera at a reasonable location on the screen. Create tracking markers for player/npcs/stations. Create scripts to enable/disable markers.

Concept: "NPC Interaction"

Story: As a player, I want to be able to talk to NPCs for hints and other information.

Tasks: Create a script to create a chat box above NPCs when you press space nearby. Create a custom canvas the size of the chat box to put text in. Use a custom font. Create a script to mark relevant locations on the minimap after talking to NPCs. EXTRA: Animation when chat box appears.

Concept: "Win Conditions/Red Herrings"

Story: As a player, I want to be able to win the game.

Tasks: Create trigger box colliders for stations around the map. Create scripts that determine if the station is the correct station, if not, mark stations as invalid (NPCs can give false information). If the station is correct, end the game with a winning message.

(Kong Huang)

***