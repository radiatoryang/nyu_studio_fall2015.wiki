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
Concept: Balancing work, friends, and school before time runs out. 
User stories:
I want to control my character with WASD
1) model a character
2)create basic character rigidbody controller
I want to "delete" my "schoolwork" with spacebar
1) model schoolwork
3)write script: timer
4) when player presses space near schoolwork, it disappears
4)new homework forms
5) timer resets
6) reset the player to original position after interacting
7) when player has completed 3 homeworks, the school lane is won
I want to interact with my friends with spacebar
1) model a group of friends
2) write script: friends move down lane continuously
3) when player presses space near friends, they reset to their original location
4) if the player doesn't press space in time, they fall off the lane and the player loses their friends
5) reset the player to original position after interacting
6) the player must interact with their friends three times to win the friend lane
I want to earn money by pressing space near "jobs" 
1) model "jobs"
2) write script: when player presses space, money is collected
3) the further away the job is down the lane, the more money the player earns
4) if the player runs out of money, the work lane is lost
5) the player must complete 3 jobs to win the job lane
I want the player to get a score dependent on how many lanes they won
1) if they won all three, they get the best score
2) if they won 2, they get a good score
3) if they won 1, they get an ok score
4) if they lose all 3 lanes, the game ends (Lucy Ungaro)
(1) I want to make my character projectile vomit ON COMMAND
a. Prototype particle system for vomit color and particle consistency
b. Align particle system with character's mouth and attach it to parent
c. Prototype getkey trigger to turn particle system on and off. 
(2) I want to be able to see my bullets when I shoot a gun
a. Prototype vector3 to subtract distance of gun from target
b. attach to cube
c. Prototype to make cube visible on getkey and be destroyed on collision
d. Model bullet and replace the cube
(3) I want my character to have lethal farts
a. prototype command to duplicate transparent green box behind character
b. Prototype trigger to destroy anything that passes through fart
c. Add times to make fart death boxes disappear after 10 seconds.
Sincerely, Rameen Shafiee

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

CONCEPT: “Tutorial” 
STORY: “As a player, I want to learn how to play the game” 
DEV TASKS: 
-Prototype dialogue instructing the player on proper controls
-Create script that initiates text on game start indicating which keys need to be pressed in order to control the player, and what the rules of the game are. 
-Make sure to use text color that allows the instructions to be clearly visible.

CONCEPT: “Enemy visibility”
STORY: “As a player, I want to be able to see the line of sight of the enemy” 
DEV TASKS: 
-Model a cone in Maya and import into Unity
-Create new material and change color of cone to yellow to imitate flashlight
-Rotate it and connect it to the enemy AI cube so that it looks like the enemy’s line of sight

CONCEPT: “Enemy movement”
STORY: “As a player, I want to be challenged in obtaining my goal” 
DEV TASKS:
-Create 3D Object symbolizing enemy 
-Model four walls around the plane to create an enclosed space
-Create script to ensure that when enemy AI moves and hits a wall, they turn and continue moving
-Model a cat in Maya and import it, replacing the prior 3D Object

(Mila Mikhitarova)

***

Concept: Player interaction with key items | Story: As a player, I want to find packaging boxes/wooden crates for climbing. | Tasks:
1. Create a block out of the basic layout of the supermarket (aisles and shelves)
2. Create cubes of different sizes in Unity
3. Place cubes in different (somewhat hidden) places
4. Model more realistic crates in Maya
5. Replace cubes with models

Concept: Stacking crates | Story: As a player, I want to stack boxes on top of each other. | Tasks:
1. Create a player object
2. Write a script that allows the player to pick up an object
3. Place script on player
4. ALSO,
4a. Figure out weight of boxes and balancing
4b. Some boxes are heavier and can’t be picked up and need to be pushed

Concept: Overarching goal to achieve | Story: As a player, I want to reach the item on the top shelf before time runs out | Tasks:
1. Create a textbox
2. Write a script that counts down the seconds (about 2 minutes, give or take)
3. Place script in game
4. Win/Lose conditions:
4a. Win
4a1. Write script that displays a winning message
4b. Lose
4b1. Write script that displays a losing message

(Fay Koh)

***

Concept: “Musical volume feedback based on movement.” When the player moves closer to a sound, the other sounds decrease in volume, while it increases in volume.
Tasks:
-create music
-add audio source and tweak it correctly so it works the way I mentioned
-find correct distance for optimal volume fluctuation

Concept: “Create subway ‘gate’”
Tasks:
-make a metrocard model into some kind of trigger access thing
-create trigger by gate
-find good way to get metrocard there (probably just pushing bc scripting this stuff could get too tricky since I a spending a lot of time with sound)

Concept: “Create subway performer interaction”
Tasks:
 -make a script for a button to be pushed and cause all other sounds to stop and start playing sound tied to model from the beginning
-add a text box to have the model say something as the song starts (Aaron Keeth)

***

CONCEPT Sinkhole 
STORY Player descends through 'water' tunnel
TASKS Prototype sinking platform, simulate bubbles?, add glow to underwater things, figure out how to transition to next 'scene'

CONCEPT Pushed forwards in swarm
STORY Player is pushed forward by multiple NPCs
TASKS Make lots of said NPCs, figure out how to give them random-but-still-forward-moving motion, prototype script to have them activated when player is in their midst. 

CONCEPT Eating 
STORY Player has to eat a mound of meat
TASKS Prototype script that deletes parts of meat upon keypress... or just progressively delete parts when oncollision.

CONCEPT Sinkhole (2)
STORY Same as first but with 'blood' fog
TASKS Prototype script to increase fog levels & change colour when in sinkhole

CONCEPT Finish game
STORY Pressing SPACE at a specific place causes platform to rise into sky
TASKS Alter script from treasure hunt game, have time paused when game ends.
(Aran Atsuo)

***
CONCEPT: Player Movement
STORY: "As a player, I want to make my way to the goal"
TASKS:
*  -Make character model
*    -Script basic WASD movement for character

CONCEPT: Enemy collision
STORY: "As a player, I want an obstacle/enemy to avoid"
TASKS:
*  -Make bear model
*    -Script automatic movement for the bear (back and forth/side to side)
*    -Make a trigger box for bear, game over if entered
*    -Script respawn for player
  
CONCEPT: Lighting
STORY: "As a player, I want to be able to walk in the light and avoid the darkness"
TASKS:
*  -Block out the basic path/maze area
*  -Tinker with spotlight and skybox settings
*  -Block off areas that aren't lit (colliding invisible blocks?)

CONCEPT: End State
STORY: "As a player, I want to be able to complete the game"
TASKS:
*  -Script a 'You Won" text thing upon reaching the house

(Michael Perez)
 


***
Concept: Sperm Movement
As a player I want to steer a sperm with my keyboard and mouse.
(1) prototype rigid body sphere controller
(2) model sperm head and tail
(3) rotate tail in update()

Concept: Timed context sensitive MiniGame
As a player I want to fuse with an egg in a time limit
(1) prototype egg trigger
(2) model egg
(3) implement button mash timer

Concept: Sperm Obstacles
As a player I want to dodge other sperm
(1) prototype enemy sperm controller
(2) implempent collision physics

-Rafael Mota

***

Concept: "Immersion"
Story: As a player, I want to feel like I'm actually driving a car.
Tasks: 
-place cameras to simulate rear and side view mirrors
-allow movement of main camera to simulate looking left/right
-implement signal lights
-give players directions as though they are coming from a proctor

Concept: "Obstacles"
Story: As a player, I want to be challenged by obstacles during the game.
Tasks:
-prototype NPC rigidbodies
-prototype simple directives for NPC rigidbodies to move around the map

Concept: "Score"
Story: AS a player, I want to be able to keep track of how well, or bad, I'm doing.
Tasks:
-implement score on UI that updates accordingly
-score should be updated positively when tasks are performed successfully
-score should be updated negatively when player collides or fails tasks

(Andy Liu)

***

As a player I want to be both in a dream and wandering my room simultaneously  
- The player is controlling two separate rigidbodies simultaneously  
- the two separate camera views must be attached to each rigid body  
- the player must have a way to switch between bodies, either voluntarily or involuntarily

As a player, I must be able to both fail and win  
- Various objects in the real world may be hazardous to interact with  
- walking out of the window  
- falling into the tub  
- falling down the stairs  
- There must be an objective that the player can reach or accomplish

As a player, I want to be able to interact with the world(s)  
- on collision give UI hint that player can interact with object  
- The player then presses a button to pick up the object that is in range  
- the player should have some idea about what objects are in inventory, or have been interacted with.

(Matthew Pon)

*****************
You are trying to get home. Along the way, control schemes will change. You will start being able to control how far your avatar tilts even though that will make it harder to move. The camera view will change. Objects will hit you and mess up your sense of direction. It will get progressively harder to see. The game starts at sunset and gets darker and darker.

User stories
I start up the game. I want to know how to start moving. I start moving. I realize where to go. I want to jump over obstacles. I check if I can go all the way to the left or right of the screen. I check if I can go backwards.
1)	WASD Keyboard interface
2)	Buildings on the left and right
3)	Jump button
4)	3rd person camera
I want a challenge
	I don’t want to get used to a control scheme
		Implement many control schemes
i.	Tank controls
ii.	Control angle you are facing with mouse – unfreeze rotation
iii.	Trigger the control scheme changes after distance traveled
iv.	Change the skybox color gradually
	I want to get lost in a crowd
		1)Nice people
			Detects player and stops when you are close
		2)People in a rush
			Stops after bumping into you
		3)Rude
			People keep walking
I want to feel like I’m on a sidewalk
	Simple buildings on one side
	Parked cars on another side
I want to have confirmation that I won.
1)	Create an end house model
2)	Create trigger than ends game


(Samir Mohamed)

***

Concept: “Parental vision.” Story: “As a player, I want to avoid being noticed by my parents.”
Create basic player controller;
create trigger cone (for the parents’ vision) that will send player back to their room;
Create parents and player models;
OPTIONAL Create mini-dialogue with script Text (“What are you doing here!?”);

Concept: “Hints and objects” Story: “As a player I want to pick up stuff and find hints”
Create particle effect to indicate object possible location;
Set particle effect to disappear with script, when trigger box to which it is parented collide with the player;
Create a text script that appears when colliding with the player (“You found X!” “X is not there! It might be in the kitchen though…”)

Concept: “Unlocking.” Story: “As a player I want to open closed doors and furniture.”
Create doors that can be opened with a boolean scripted key;
Steps of previous concept; associate keys with a different particle effect;
Create text script that indicates at all time what keys and objects you have collected.

(Léa Talbot)

***