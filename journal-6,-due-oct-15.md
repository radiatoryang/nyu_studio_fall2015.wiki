# JOURNAL 6: midterm post-partum

in software development, it is common to write a "postmortem" -- a report on the project after you finish it, and it is "dead" ("mortem")... but in games, releasing your project is actually just the first step, so really the development process is more like pregnancy and giving birth to something -- so our reports will be called "post-partums"

write 100-150 words that TELL THE STORY OF YOUR GAME'S DEVELOPMENT

- talk about what your initial concept was
- what difficulties did you face? how did you solve them, or did you never solve them?
- how did your project change over time? what design decisions did you make?
- if you had more time, what else would you do?

***

My initial concept was to create a game in which I, the protagonist, would be on a quest to obtain cake from the fridge, but in order to get cake, I would need to avoid my wandering cat and mother. This concept carried over into my final work, but with a few changes. Initially, I planned to have the game set at night in the living room, with several lit areas and obstacles that would trigger noises. These lit areas and obstacles would need to be avoided, or else result in a game over. However, while doing a test playthrough of my game, I realized that the game was fairly difficult as it was without needing to stay away from furniture and light, so I took out the concept of needing to stay cloaked in darkness out of the game. I kept the sound effect that triggers when the protagonist bumps into a piece of furniture to make the game feel more realistic, but it no longer results in a game over. In the initial stages of the game, the plane was small, but I made it larger in order to generate more space for the AI and protagonist to move around, because otherwise, due to the AI’s long line of sight, it was too challenging to avoid being spotted. However, when I made the plane bigger, the game was too easy because due to my coding, the AI would walk in a straight line until they hit a wall, which would then make them rotate and continue in a different direction. This is why the game was too difficult with a small room: The AI would reach the wall too quickly, meaning they were constantly turning and their line of sight was hard to avoid. Making the plane bigger meant it took too long for them to reach a wall, so I added in large bookshelves and other furniture, and coded them so that the AI would read them as walls again, and any time either the cat or the mother walked into them, they would rotate as well. Another difference from my initial stage was the camera. In the beginning, I had it zoomed in closely on the protagonist, but had to play around with this because it was hard to see where the AI was coming from, and thus avoiding their line of sight was trickier than it needed to be, but zooming out too far made the game too easy. Another major difference was that I had the coding set to destroyobject, but I decided to change it so that it would show a “Game Over” screen instead. If I had more time, I might add a health bar and more furniture, so that every time the protagonist bumps into a piece of furniture their health would lower until it reached zero and resulted in a game over. I could also reinstall the lit areas, so that every time the protagonist walked into a lit area their health would lower as well. (Mila Mikhitarova) 

***

My initial concept was a small, challenging game with weird controls. Since we learned how to change rotation and direction in the treasure hunt HW assignment, I thought it might be cool to make a game around those same exact controls--except instead of controlling only one entity, you would be controlling many different entities in tandem. I felt like the silly mechanics could translate well to performing an activity like yoga where you have to use your limbs to contort your body into weird poses. From the beginning, I wanted to keep the scope tiny. The original design was definitely too ambitious when I first thought of the idea: I wanted players to be able to make the character bend over, crouch, swivel their hips but I realized that was too difficult for me to implement those things in the time I had for the project. I also felt more comfortable prototyping my idea with 2d assets so that's what I did. Later on, I modified my scripts to accommodate 3D models. I guess the change that really took place for my project was transitioning from 2D to 3D. I added smaller components to the game later on such as a countdown timer (that turned into a countdown meter), a random pose generator, win screen / lose screen, etc. If I had more time, I would remodel everything and incorporate more poses (like bent limbs). I'd also like to add facial expressions to the characters that mirror their 'health' state. (Jenny Jiao Hsia)

*** 

My initial concept was about a game about exploration in a city, where you had to talk to people and find a way to go home. The primary difficulty I faced was that I made the city too big, so the player got bored trying to search for the way to end the game. I solved this by scaling the city down by 30%, so the player has less space to explore. As I created the game, I realized that the NPCs would say something like "Oh, check the southwest corner of the city" but the player would have no idea which way is southwest. This made me create a minimap to help the player navigate the city via the NPC tips, rather than walking around until they found it. The first version of the minimap showed all the NPCs and stations on it, which made it so that the player looked more at the minimap rather than at the game. The latest version only contains a marker for the player. In addition, I realized that moving around the city took way too long, so I added a sprint button to help players move faster around the city. Another feature I added was that the city felt too empty, so I added some NPCs whose only function was to walk around the city. If I had more time, I would make the wandering AI a bit better, as well as making an actual subway station model. (Kong Huang)

***

My initial concept was a game where the player could move the character and would be able to control another object if an event occurred. One of the problems I encountered was that when the colliders of my rigidbody objects overlapped, one object would get pushed back constantly by another object. I didn't solve the problem but I could have just used only colliders on one object instead of rigidbodies on both. I was too far into the project to change the code though. At first, I wanted to model a bunch of different houses but as the project progressed, I discovered that I cannot, for the life of me, do anything properly or quick enough on Maya. I decided to create only one model of a house and duplicated it across the field. If I had more time, I would create better intro and outro screens and probably solve some of the problems I had. (Nick Zheng)

***


My initial concept came from an experience that at some level or another, I go through every morning. Teetering on the precipice of wakefulness and lucid dreaming, your alarm and real life calls you to wake up, but at an instinctual level, all you want to do is go back to sleep. While being pulled in both of these directions, you need to perform basic functions so that you can choose to either go back to sleep or get up and start your day. All the while being forced to navigate both your dream and your own apartment simultaneously.

The largest difficulty I faced was having the player interacting and picking up objects. Eventually I just settled for a simpler system, and drastically reduced the amount of things the player could pick up.

The project actually was prototyped with the player navigating two worlds relatively quickly. But outside of this feature, I didn't have a really good idea of what I wanted the player to do. Because of this, the game became a relatively simple "find the (not really) hidden objects" game.

If I had more time, I would have liked to develop the dream world more, to make it more surreal and strange. As well as offering objectives to complete in the dream world to allow the player to choose the option to wake up and start their day instead of going back to sleep.

(Matthew Pon)

***

-talk about what your initial concept was
  My initial concept was to make a game about making your way home while avoiding bears. It was supposed to be a very rigid maze, where you could only walk in lit areas to make it home. I eventually abandoned that idea due to my limited knowledge of coding, but found a good middle ground between my original concept and what I was able to make.

-what difficulties did you face? how did you solve them, or did you never solve them?
  The most difficult thing was getting the darn bears to face the right way while walking, and making sure they rotated correctly when turning around. Tweaking the numbers for time moving and movement speed was a lot tougher than i thought it would be. I solved them by getting Robert to help me for the most part...but Google and the Unity ref pages helped a lot too.

-how did your project change over time? what design decisions did you make?
  I originally started with a square area and I was really unhappy with how that looked in the orthographic view. I ended up scrapping my original layout for a rectangular one and I'm really happy with the outcome.

-if you had more time, what else would you do?
  I would have definitely added a lot more sound. I would've also made it so that the character would face whichever direction he's moving in, but I tried to focus on the bigger problems first. I would also make the map bigger, so that it wasn't so clear how to get to the end, as well as adding different kinds of routes for the bears. Making them chase you once you fall into their field of vision would be interesting, but I have no idea how I would even begin to code that, and it would turn into a different kind of game.

Michael Perez

***

My initial concept was a game about stacking objects and jumping on them in order to reach a platform where the goal was. I had a lot of difficulty with the movement controls and fine-tuning of the weight of the boxes and the player’s jump drag. I was able to solve them by changing and tweaking a lot of the numbers until the game felt right. I wasn’t sure about the character’s somewhat floaty movement and I was initially going to fix it, but a lot of my playtestsers liked the movement so I ended up keeping it.

My project didn’t change all that much over time. I was able to implement mostly everything that I wanted. I added an opening scene and two different ending scenes which I hadn’t originally considered in my initial concept. Design-wise, I originally wanted the boxes to look more like crates and also wanted a more realistic look, but I found that it didn’t fit with the more abstract models I made in Maya.

If I had more time, I would make a door that the player would exit through once they grab the goal object (soup). I would also play around with player perspective and see how the game would look and feel from a first person point of view.
(Fay Koh)

***

My initial concept was a subway ride where the scene outside the window kept changing and the player had to choose a song that best fit the scene outside. Immediately after pitching that, I was dissuaded by Robert from doing it because of its difficulty. Robert then suggested I just do something involving triggers, but I wanted to make a game I was proud of—even if Robert said the class wasn’t about making good games. I didn’t wanna just hate what I was doing, so I decided to change my idea to a game in which the player walks through a subway and hears different performers play songs that overlap until you give one of them a dollar and all the other songs stop except the one you want to hear. So, I made the models and the subway turnstile and worked to map different models to different keys and script the turnstile so it only worked if you accessed your metrocard, and then I made the music and added NPCs that stand in the subway station. I managed to accomplish everything that I wanted to in the game and I’m extremely proud of the final project. If I had more time, I might add more performers and make the NPCs move, but overall I’m extremely satisfied with what I accomplished. –Aaron Keeth

***

The concept has not changed too much since the beginning of the project: you play as a kid who has class the day after and has to go to sleep early, but wants to play videogames so she sneaks by her parents to try to find something to play with. I think I was reasonable with my expectations and managed to do everything on time. I went for a treasure hunt type of gameplay with a small twist in that you have to also avoid getting caught by your parents. They originally patrolled but they stand still in the actual game because making them move could have created problems with their line of sight; however, they do look around on a regular pattern so that there is still some challenge to go past them. Setting up the vision cones that send the player back to her room was surprisingly not the hardest part, as I struggled mostly with the controls throughout, which are still pretty wacky. My main problem was that I wanted the player to be able to use the right mouse button to rotate the camera and move around in the house, and by the end it was too late to change the house’s layout so that everything was visible from the camera’s fixed location behind the player, so I found a script on the internet to help me have a basic controllable camera rotation. That’s the only problem I could not solve, but I think in the end it adds an extra challenge and I kinda like it. Also, I would make more Maya models (like chairs, perhaps toilets, a door…) to make my game a little bit more pleasing to look at. Because it’s not really pretty right now. (Léa Talbot)

***