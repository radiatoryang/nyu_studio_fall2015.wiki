CLASS SLACK: We will use this INSTEAD OF E-MAIL for all class communications https://nyugamedevfall2015.slack.com/ (sign-up with your NYU.EDU e-mail)

UNITY WEB PLAYER does NOT WORK IN CHROME. Download a second browser for this class. I recommend Firefox.

RESOURCES:
- [10PRINT PDF](http://10print.org/) 
- [Unity Cheat Sheet](http://radiatoryang.github.io/unity-cheat-sheet/)
- [Autodesk Maya, free 3 year student edition](http://www.autodesk.com/education/free-software/maya)
- [SourceTree, free Git client](https://www.sourcetreeapp.com/)

TO TURN IN JOURNALS:
- click the Journal page for the correct journal of that week, and then click "Edit"
- add your response at the bottom, sign it with your name

TO TURN IN UNITY HOMEWORK:
- upload BOTH FILES (unity web player, HTML) to a public web server... if you have nowhere to host it, you can use http://itch.io/
- click the white-ish "Edit" button in the upper-right of this Home Page
- scroll down, add your name and links in the right place
- make sure your web player links to the HTML at a publicly-accessible location!!
- if you have problems with your web player URL, try deleting the S on HTTPS... also make sure you're connected to the internet
     
Maya notes:
- FOR EVERY NEW SCENE, turn on "Backface Culling" (in the Maya camera pane's menu bar under "Shading")
- BEFORE GOING BACK INTO UNITY FROM MAYA, "Edit > Delete by Type > History" and "Modify > Freeze Transforms" to minimize glitches and bugs

***
HEY, DO NOT DELETE YOUR CLASSMATES' HOMEWORK, THANKS!!!
***

# FINAL DELIVERABLE
- the last day of class is 12/15 (no thursday class next week)
- last day of class: informal presentations of your project, demo and discuss
- final deliverable (individual + group) is due a week after the last day of class (12/22)

### (individual) >>> send this as a Slack private message
- document your tasks (at least 1 of each)
- CODE: what did you code?
- DESIGN: what vars did you tune? what did you build in the Unity editor?
- ASSET: 3d model? sounds? images?

- peer assessment, foreach ( group member)... 2 positive things / contributions, 2 things they need improvement on

- let me know if you want to receive personal feedback; if you don't say anything, I won't send you any

### (group) 
- publicly accessible web page (itch.io)... with game title, group members, 1 paragraph description, 1 screenshot, links to download windows and osx standalone builds in separate ZIP files
- group post-partum (post-mortem) >>> a wiki page on your group's Github page... tell us the general story of dev (100-300 words) + say 3 things that went right, 3 things that went wrong (try not to assign blame to a person, just say what happened)

***
ADD LINKS TO YOUR PROJECT ITCH.IO PAGE + GITHUB REPO
***
http://lucyu.itch.io/party-pooper 
https://github.com/neemar/Final-Project
(Aran, Lea, Lucy, Nick, Rameen)
*** 
http://teammilktoast.itch.io/pool-party-pummel |
https://github.com/cutedork/ActualFinalProj |
(Madeline, Aaron, Kong, Jenny)
***
http://runrunrambit.itch.io/run-run-rambit | 
https://github.com/hatsuna/GameDevFinal/wiki/POST-PARTUM-:~)  | 
(Rafael, Matt, Michael, Brandon)
***
  
http://supernaturalsleepover.itch.io/supernatural-sleepover |
https://github.com/SamirMohamedCS/GDSFinal |
(Mila, Fay, Andy, Samir)     

# WEEK 14

### final presentations in 2 weeks! we are going into FEATURE-LOCK and CONTENT-LOCK next week

### JOURNAL 14: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/new:-JOURNAL-14,-due-Dec-8

***

# WEEK 13, continue iterating on final projects

### GOAL: aim for "GAMEPLAY COMPLETE" version, with most of your gameplay systems prototyped and integrated

### COORDINATE FOR ANOTHER PLAYTEST NEXT WEEK
- each person should have an IMPORTANT task! think about what's important!
- try to integrate all your work!... hopefully it'll go better...

### JOURNAL 13: <s>rest of Jagged Alliance 2 book</s> oops totally forgot to put this up, oh well

### REMINDER: NO CLASS ON THURSDAY

***

***

# week 12, integrated prototypes for playtesting

### do what your group talked about, integrate your files, be ready to playtest

### journal 12: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/new:-JOURNAL-12,-due-Nov-24

### no class next thursday

***

***

# week 11, systems prototypes for final project
- development requirements for final project: everyone tries everything!... everyone must document: 

(1) asset task (eg. "made character model, did music")

(2) code task (eg. "coded level gen, coded traps, coded input")

(3) design task (eg. "tuned movement, did level design for map 2")

- coordinate with your group on Slack, and do the task people gave you

### journal 11: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/new:-JOURNAL-11,-due-11-17

### be ready to show your progress to your group / me / the class next week


***



# week 10, begin pivot towards final project...

## journal 10a: brainstorm project ideas https://github.com/radiatoryang/nyu_studio_fall2015/wiki/new-Journal-10A-(finals-brainstorm),-due-nov-10

## journal 10b: play games and think about them https://github.com/radiatoryang/nyu_studio_fall2015/wiki/new-Journal-10B-(finals-research),-due-Nov-10

## develop: PROCEDURAL CAT/MOUSE (basically, combine the last 2 weeks projects)
- let us left-click to instantiate a cat at cursor position, right-click to instantiate a rat
- any cat should detect any mouse, any mouse should detect any cat
- procedurally generate some or all of the maze layout (how? you could randomly instantiate walls; you could make a "WallMaker", etc. )

### suggested workflow:
1) make sure you finished last week's cat/mouse project... if you had problems, take my code on GitHub and use that

2) try to do the cat / rat upgrades first, which will be the hardest part of this
- make a "GameManager" script, have it keep "public static" lists of cats and rats
- change the Cat.cs to check every mouse in the GameManager's list of mouses (hint: use for() to check through the list of mice)
- change the Mouse.cs to check every cat in the GameManager's list of cats (hint: add an "OnDestroy" function that will remove the mouse from the list of mice http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnDestroy.html)
- add cursor-based raycasting to the GameManager... left-click should instantiate a cat AND add cat to the list of cats, etc.

3) build a big empty room with 4 walls; re-purpose the "FloorMaker" script from before into a "WallMaker" script, tune it for shorter runs, etc.

***
add links to procedural cat/mouse sims below
***

Nick Zheng - http://nzheng.itch.io/proceduralcatmouse?secret=lk13ggBgIyufurlJSo3Lh03xE4
https://github.com/xyzheng/GameDevStudio/tree/master/proceduralCatMouse

Matthew Pon - http://tuna.itch.io/procedural-   
https://github.com/hatsuna/Game-Dev/tree/master/week10

Kong Huang - http://konghuang.co/gamedev/week10hw/Builds.html | https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/week09

Jenny Jiao Hsia - http://q_dork.itch.io/evil-bananas-part-2 | https://github.com/cutedork/EvilBananasPart2

Andy Liu - http://azcryte.itch.io/cats-vs-butterflies | https://github.com/Azcryte/Game-dev---AI-simulation

Samir Mohamed - http://igotdembombs.com/GameDevStudio/ProcThings/ProcThings.html
https://github.com/SamirMohamedCS/Week10

Mila Mikhitarova - http://lm2745.itch.io/catandmouse // https://github.com/lm2745/ai-simulation

Rafael Mota - http://photonmoton.itch.io/tim-sherry-procedural | https://github.com/PhotonMoton/Tim-Sherry

Brandon Saunders - https://github.com/bas511/OART1612 bas511.itch.io/hw10

Madeline Falacci - http://flan.itch.io/lab

Fay Koh - http://faykoh.itch.io/mouse-chase-pt-ii | https://github.com/fayyaf/hw07_proceduralcatmouse

Michael Perez - http://duhmichael.itch.io/procedural-cat-and-mouse | https://github.com/duhmichael/ProceduralCat

Aran Atsuo- http://xexexe.itch.io/ttt  https://github.com/xexexe999/CATM.git

Lucy Ungaro- http://lucyu.itch.io/kill-the-bunnies 

Léa Talbot - http://leatalbot.itch.io/procedural-ai-simulation?secret=vXp6I8QGOpKYN5AvwIyfRTi9A8E | https://github.com/LeaTalbot/AI-Simulation


***
# week 9
### JOURNAL: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-9,-due-Nov-3
### LAB: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/week-9-lab,-AI-simulation
### LAB SAMPLE: https://dl.dropboxusercontent.com/u/19887116/AI_lab_sample/AI_lab_sample.html
* MAKE SURE YOU ARE UPLOADING YOUR PROJECTS TO GITHUB! KEEP PRACTICING!
* IF YOU NEED HELP WITH GITHUB, ASK ME OR AARON

***
add links to AI sim webplayers below
***
    
Kong Huang - http://konghuang.co/gamedev/week09hw/Builds.html | https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/week09

Andy Liu - http://azcryte.itch.io/ai-simulation | https://github.com/Azcryte/Game-dev---AI-simulation

Jenny Jiao Hsia - http://q_dork.itch.io/the-banana-killer | https://github.com/cutedork/AISimAssignment

Léa Talbot - http://leatalbot.itch.io/ai-simulation?secret=mroKyVZ0iPjPEtJt8ElnTcTgw | https://github.com/LeaTalbot/AI-Simulation

Madeline Falacci - http://flan.itch.io/cat-and-mouse

Rameen Shafiee - http://neemar.itch.io/tomandjerry | https://github.com/neemar/CatandMouse

Mila Mikhitarova - http://gamejolt.com/games/ai-simulation/106100 // https://github.com/lm2745/ai-simulation

Brandon Saunders - https://github.com/bas511/OART1612 https://bas511.itch.io/hw9

Michael Perez - http://duhmichael.itch.io/cat-and-mouse-alien-birthday
https://github.com/duhmichael/CatAndMouse

Lucy Ungaro - http://lucyu.itch.io/rabbit-vs-missile
https://github.com/lucyUngaro/BunnyVsMissile

Rafael Mota - http://photonmoton.itch.io/tim-sherry

Aaron Keeth - http://aaronconpollo.itch.io/green-arrow | https://github.com/aaronconpollo/CatNMouse

Fay Koh - http://faykoh.itch.io/mouse-chase | https://github.com/fayyaf/hw06_aisimulation

Matthew Pon - http://tuna.itch.io/duck-ai   
https://github.com/hatsuna/Game-Dev/tree/master/week09

Nick Zheng - http://nzheng.itch.io/aisim?secret=4ytyM3oCa4REvS3Iv5fM58cFXwE
https://github.com/xyzheng/GameDevStudio/tree/master/aiSimulator

Samir Mohamed - http://igotdembombs.itch.io/thing1and2
https://github.com/SamirMohamedCS/CatAndMouse

Aran Atsuo- http://xexexe.itch.io/catmouse https://github.com/xexexe999/CATM.git

***
# week 8
- REMEMBER: NO CLASS ON THURSDAY (robert is away in los angeles for Indiecade)

### journal 8: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-8,-due-oct-27

### make a proc gen tech demo: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/week-8-lab,-intro-to-procedural-generation

***
add links to proc gen demos below
***

Nick Zheng - http://nzheng.itch.io/procedural-generation?secret=S9JVAC5XyTkxBEgRv1lMdGCDA
https://github.com/xyzheng/GameDevStudio/tree/master/Procedural
   
Kong Huang - http://konghuang.co/gamedev/week08hw/Builds.html
https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/week08

Brandon Saunders - bas511.itch.io/hw8

Rameen Shafiee - http://neemar.itch.io/lumpspacegenerator | https://github.com/neemar/LumpySpaceGen
   
Léa Talbot - http://leatalbot.itch.io/procedural-generation?secret=YJ6yA07CYd9YdY3bMkOSsSZ27s || https://github.com/LeaTalbot/Procedural-Generation   

Mila Mikhitarova - http://lm2745.itch.io/procedural-generation //  https://github.com/lm2745/ProceduralGeneration 

Andy Liu - http://azcryte.itch.io/procedural-generation-demo
https://github.com/Azcryte/Game-Dev---Procedural-Generation-Demo

Aran Atsuo- http://xexexe.itch.io/proc
https://github.com/xexexe999/proce.git 

Michael Perez- http://duhmichael.itch.io/procedural-generations
https://github.com/duhmichael/proceduralgeneration

Fay Koh - http://faykoh.itch.io/procedural-generator | https://github.com/fayyaf/proceduralgeneration

Jenny Jiao Hsia - http://q_dork.itch.io/proc-gen-picnic-gen | https://github.com/cutedork/ProcGenAssignment

Rafael Mota - http://photonmoton.itch.io/procedural

Lucy Ungaro - http://lucyu.itch.io/horrogen  | https://github.com/lucyUngaro/HorrorGen

Samir Mohamed - http://igotdembombs.itch.io/poofloormaker
https://github.com/SamirMohamedCS/PooFloorMaker

Aaron Keeth - http://aaronconpollo.itch.io/beach-gen

Matthew Pon - http://tuna.itch.io/procedural-levelmaker   
https://github.com/hatsuna/Game-Dev/tree/master/week08
***

### UPDATE, Oct 14: MIDTERM IS NOW DUE NEXT-NEXT WEEK (TUESDAY, 10/20)

### WEEK 6
- your midterm is due next week (Thursday)
- we only have class on Thursday next week (Tuesday runs on a Monday schedule)
- on Thursday: you will present and debrief on your midterm projects via informal presentations (you demoing your game and talking about it, no powerpoint or anything involved)
- FINISH YOUR DARN MIDTERM... remember, "kill your darlings"

### journal 6: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-6,-due-oct-15

***
ADD LINKS TO MIDTERM WEBPLAYERS AND GITHUB REPOS BELOW
***

Mila Mikhitarova: http://lm2745.itch.io/cake-consumer // https://github.com/lm2745/Cake-Consumer

Jenny Jiao Hsia http://q_dork.itch.io/midterm | https://github.com/cutedork/YogaGameMidterm

Rameen Shafiee http://neemar.itch.io/midtermfinal | https://github.com/neemar/MidTerm
       
Kong Huang http://konghuang.co/gamedev/midterm/Builds.html | https://github.com/wheressswaldo/NYU-Game-Dev-Studio

Matthew Pon http://tuna.itch.io/parasomnia   
https://github.com/hatsuna/Game-Dev/tree/master/week05-07

Fay Koh http://faykoh.itch.io/souper-shopper | https://github.com/fayyaf/MidtermPrototype

Michael Perez http://duhmichael.itch.io/bearly-home | still haven't had the courage to set up a new one help plz

Léa Talbot: http://leatalbot.itch.io/midterm?secret=TP6OLiTkxrsryufdPc4zw7qk04E || https://github.com/LeaTalbot/Midterm

Rafael Mota:http://photonmoton.itch.io/spermanencetestbuild || https://github.com/PhotonMoton/Spermanence

Nick Zheng: http://nzheng.itch.io/midterm?secret=zUTcQm9UvjIzVXbGerP0HcZHz7k
https://github.com/xyzheng/GameDevStudio/tree/master/Midterm

Brandon Saunders https://github.com/bas511/OART1612 http://bas511.itch.io/midterm

Aaron Keeth: http://aaronconpollo.itch.io/another-commute | https://github.com/aaronconpollo/midtermProjectMusic

Samir Mohamed: http://igotdembombs.com/WebBuild/WebBuild.html
https://github.com/SamirMohamedCS/GDSMidterm

Andy Liu: http://azcryte.itch.io/drivers-license-test-simulator
https://github.com/Azcryte/Drivers-Test-Simulator

Lucy Ungaro: http://lucyu.itch.io/balance
https://github.com/lucyungaro/balance

Aran Atsuo: http://xexexe.itch.io/shower
https://github.com/xexexe999/MIDTERM

Madeline Falacci: http://flan.itch.io/cats-are-weird
***

### WEEK 5B (homework due 10/6 TUES )
#### DEVELOP:
- have a basic prototype with cubes / spheres / etc. (don't model anything in Maya yet)
- the prototype should have basic character movement and interactions, or attempt to implement them
- try to prototype your "unique interaction" or feature

#### JOURNAL 5B: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/Journal-5b,-due-Oct-6
- finish writing your development plan (3+ user stories, and all associated work tasks)

***
add links to unity webplayers and midterm project repos below
***

Kong Huang - http://konghuang.co/gamedev/week05hw_midtermProto/Builds.html
https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/Midterm

Mila Mikhitarova - http://lm2745.itch.io/autobg-prototype
https://github.com/lm2745/AutoBiographicalGame
       
Jenny Jiao Hsia - http://q_dork.itch.io/midterm-prototype
https://github.com/cutedork/YogaGameMidterm

Léa Talbot - http://leatalbot.itch.io/midterm?secret=TP6OLiTkxrsryufdPc4zw7qk04E
https://github.com/LeaTalbot/Midterm

Rafael Mota - http://photonmoton.itch.io/spermanencetestbuild
https://github.com/PhotonMoton/Spermanence

Rameen Shafiee - http://neemar.itch.io/midtermprototype
https://github.com/neemar/MidTerm

Michael Peresz - http://duhmichael.itch.io/midterm-prototype
(no github cuz I'm a dingus and deleted all my files)

Madeline Falacci- http://flan.itch.io/prototype

Lucy Ungaro- http://lucyu.itch.io/balance
https://github.com/lucyUngaro/Balance

Fay Koh - http://faykoh.itch.io/midterm-prototype | https://github.com/fayyaf/MidtermPrototype

Aaron Keeth - http://aaronconpollo.itch.io/midterm-prototype | https://github.com/aaronconpollo/midtermProjectMusic 

Nick Zheng - http://nzheng.itch.io/midterm?secret=zUTcQm9UvjIzVXbGerP0HcZHz7k
https://github.com/xyzheng/GameDevStudio/tree/master/Midterm

Brandon Saunders - https://github.com/bas511/OART1612/tree/master/midterm http://bas511.itch.io/midtermprototype

Matthew Pon - http://tuna.itch.io/midterm-prototype?secret=gqPo2Q4NEOXGamU5W1goQgHsg  
https://github.com/hatsuna/Game-Dev/tree/master/week05

Samir Mohamed - https://github.com/SamirMohamedCS/GDSMidterm

Aran Atsuo- https://github.com/xexexe999/mmmmm

***

### WEEK 5A (homework due on 10/1 THURS)

#### midterm, conceptual requirements
- make an autobiographical game... starring YOU
- short 2 minute game, small game
- about: you exploring a world, encountering an obstacle / gate, and reaching some kind of ending
- no comics, anime, or fantasy, or sci-fi, no licensed IP
- no terrain tool, no unity water, no Unity controllers

### journal 5A: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-5a,-due-oct-1

***

***

### WEEK 4

RUBE GOLDBERG MACHINE
- 7 phases / stages
- you must model at least 2 objects in Maya, and use them as Mesh Colliders
- Terrain tool is banned forever in this class
- add school appropriate music (Ok GO is not school appropriate anymore)
- no default Unity colors
- camera: **NO USER CONTROL ALLOWED** static camera (zoomed out, sees everything, doesn't move)? parent camera to a physics object? pre-scripted controlled via code and vector math?

JOURNAL: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-4,-due-sept-29

***
add webplayer links and github repo links below here
***
Kong Huang:
http://konghuang.co/gamedev/week04hw/Builds.html
https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/week04

Fay Koh: http://faykoh.itch.io/rube-goldberg || https://github.com/fayyaf/hw04_rubegoldberg

Nick Zheng:
http://nzheng.itch.io/rubegoldbergmachine?secret=oHrKynJaMcZZ5NnZmgQTyNqBQU
https://github.com/xyzheng/GameDevStudio/tree/master/rubeGoldberg/rubeGoldbergMachine

Michael Perez:
http://duhmichael.itch.io/rube-goldberg-machine
https://github.com/duhmichael/RubeGoldbergMachine

Léa Talbot
http://leatalbot.itch.io/rube-goldberg-machine?secret=lzyloazmqhuktPmHmqw9ik1M
https://github.com/LeaTalbot/RubeGoldberg

Jenny Jiao Hsia
http://q_dork.itch.io/homework-4-rube-goldberg-machine
https://github.com/cutedork/RubeGoldbergMachine/commits/master

Aaron Keeth

http://aaronconpollo.itch.io/rube-goldberg-machine
https://github.com/aaronconpollo/rubegoldberg

Samir Mohamed
http://igotdembombs.com/GameDevStudio/HW4/HW4.html
https://github.com/SamirMohamedCS/Gold

Brandon Saunders
http://bas511.itch.io/hw4
https://github.com/bas511/OART1612

Aran Atsuo
http://xexexe.itch.io/rubegoldberg
https://github.com/xexexe999/uuuuuu

Andy Liu
http://azcryte.itch.io/week04
https://github.com/Azcryte/Game-Dev-week-4

Rafael Mota
http://photonmoton.itch.io/rubegold?secret=LGtVH5DHggjLpphRV8qdkDMVReY
https://github.com/PhotonMoton/RubeGold

Lucy Ungaro 
http://lucyu.itch.io/celestial-rube
https://github.com/lucyUngaro/rubegoldberg

Mila Mikhitarova
http://lm2745.itch.io/rube-goldberg-machine

### WEEK 3

### design / develop / code:
- download sourcetree, initialize your github repo before the end of class... **from now on, you must also link to your homework project's github repo in the github wiki**
- do the vector math worksheet, we will correct it ~20 minutes before the end of class
- do the code worksheet #4/#5, we will go over it next week
- start and finish the Treasure Hunt lab dev assignment

### journal 3: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-3,-due-Sept-22

***
LINK TO TREASURE HUNT WEBPLAYERS + GITHUB REPOS BELOW
***
Kong Huang:
http://konghuang.co/gamedev/week03hw/Builds.html
https://github.com/wheressswaldo/NYU-Game-Dev-Studio/tree/master/week03

Rameen Shafiee:
http://neemar.itch.io/trezurehuntadvetnure
https://github.com/neemar/firstrepo.git

Mila Mikhitarova: 
http://lm2745.itch.io/sunken-treasure
https://github.com/lm2745/TreasureHunt
       
Fay Koh: http://faykoh.itch.io/treasure-hunt || https://github.com/fayyaf/hw03_treasurehunt   

Nick Zheng:
http://nzheng.itch.io/treasure
https://github.com/xyzheng/Game-Development       

Brandon Saunders:
http://bas511.itch.io/hw3
https://github.com/bas511/OART1612/

Matthew Pon:
http://tuna.itch.io/sunken-treasure  
https://github.com/hatsuna/Game-Dev/tree/master/Assignment_03

Jenny Jiao Hsia:
http://q_dork.itch.io/homework-3-treasure-hunt
https://github.com/cutedork/fall_2015_team_studio

Rafael Mota
http://photonmoton.itch.io/treasurehunt?secret=4awXS30XHabu3TNTigSCrsaFSU || 
https://github.com/PhotonMoton/TreasureHunt

Léa Talbot
http://leatalbot.itch.io/treasure-hunt?secret=7I4gFZhT5EmugKPGCPxw8b2nBuE || 
https://github.com/LeaTalbot/Fall2015Unity

Aaron Keeth
http://aaronconpollo.itch.io/treasure-hunt
https://github.com/aaronconpollo/treasureHunt

Madeline Falacci
http://flan.itch.io/treasurehunt2
https://github.com/madeline-falacci/treasure-hunt-game

Michael Perez
http://duhmichael.itch.io/treasure-hunt
https://github.com/duhmichael/TreasureHunty

Aran Atsuo
http://xexexe.itch.io/trasure
https://github.com/xexexe999/TREASURE

Lucy Ungaro
http://lucyu.itch.io/treasure-hunt
https://github.com/lucyUngaro/treasurehunt

### WEEK 2

### JOURNAL: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-2,-due-SEPT-15

### DEVELOP: "text adventure lab" due on 9/15
- follow the lab instructions, replace the text descriptions with your own
- at the end of the lab, you'll be asked to mod it; add at least 1 more gate and 2 more rooms
- example from last semester: http://dekay.itch.io/textadventure

***
PASTE LINKS TO TEXT ADVENTURE WEB PLAYERS BELOW HERE
***

Kong Huang - http://konghuang.co/gamedev/week02hw/Builds.html

Andy Liu - http://azcryte.itch.io/hw02

Fay Koh - http://faykoh.itch.io/text-adventure

Nick Zheng - http://nzheng.itch.io/text-adventure

Mila Mikhitarova - http://lm2745.itch.io/text-adventure

Matthew Pon - http://tuna.itch.io/late-to-work    

Michael Perez - http://duhmichael.itch.io/text-adventure-dark-dream  

Jenny Jiao Hsia - http://q_dork.itch.io/homework-2-text-adventure

Aaron Keeth - http://aaronconpollo.itch.io/game-day-text-adventure

Brandon Saunders - http://bas511.itch.io/hw2

Rameen Shafiee - http://neemar.itch.io/textadventureproject

Rafael Mota - http://photonmoton.itch.io/txtadv?secret=Ao3U3E67bfsCcmHRQERyV040Ek

Samir Mohamed - http://igotdembombs.com/GameDevStudio/hw2/hw2.html

Lucy Ungaro - http://lucyu.itch.io/text-luv-adventure?secret=zvIns4QwWwygph7eUJCcw2qVE

Léa Talbot - http://leatalbot.itch.io/text-adventure?secret=UkK36zO6WeHKyskPRrrxjIQHj0
  
Madeline Falacci - http://flan.itch.io/librarianadventure

Aran Atsuo - http://xexexe.itch.io/textadv

### WEEK 1

### JOURNAL: https://github.com/radiatoryang/nyu_studio_fall2015/wiki/journal-1,-due-SEPT-8

### HOMEWORK: "poetic landscape" (due on TUESDAY 9/8) must include:

- a school-appropriate "poem" made of UI Text object(s) in a custom font from dafont.com (http://docs.unity3d.com/Manual/class-Font.html / http://docs.unity3d.com/Manual/script-Text.html)
- accompanying school-appropriate music (http://docs.unity3d.com/Manual/class-AudioSource.html)
- a Unity terrain with 3+ different texture types (http://docs.unity3d.com/Manual/script-Terrain.html) and 1+ grass and 1+ trees... make sure you go to ASSETS > IMPORT PACKAGE > ENVIRONMENT to get grass and tree assets
- add fog, look in the "Lighting" tab (http://docs.unity3d.com/Manual/GlobalIllumination.html)
- use the default STATIC NON-INTERACTIVE CAMERA!... DO NOT use any Unity sample character or vehicle controllers or I will give you an F for this assignment
- post a link to a working Unity web player, hosted on a web server, use Itch.io if you don't have a server
- if you need extra help, first watch Beginner video lessons 1-7 and 10 here: http://unity3d.com/learn/tutorials/modules/beginner/editor

***
post poetic landscape webplayers below here
***

Kong Huang - http://konghuang.co/gamedev/week01hw/Builds.html

Michael Perez - http://duhmichael.itch.io/poetic-landscape-sun-hands

Brandon Saunders - http://bas511.itch.io/hw1

Nick Zheng - http://nzheng.itch.io/hw1

Fay Koh - http://faykoh.itch.io/poetic-landscape

Lucy Ungaro - http://lucyu.itch.io/poetic-landscape

Jenny Jiao Hsia - http://q_dork.itch.io/homework-1-poetic-landscape

Aaron Keeh - http://aaronconpollo.itch.io/poetic-landscape

Abhinav Havaldar - http://havaldar.github.io

Mila Mikhitarova - http://lm2745.itch.io/poetic-landscape-week-01

Samir Mohamed - http://igotdembombs.com/GameDevStudio/HW1/HW1.html

Andy Liu - http://azcryte.itch.io/hw01

Matthew Pon - http://tuna.itch.io/assignment-01

Aran Atsuo- http://xexexe.itch.io/landscape

Léa Talbot - http://leatalbot.itch.io/poetic-landscape

Rafael Mota - http://photonmoton.itch.io/burn?secret=S3UK8PzMwlwqymzEYylSZ6DwU