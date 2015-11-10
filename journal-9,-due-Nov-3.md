### read http://www.citylab.com/tech/2014/04/first-look-how-googles-self-driving-car-handles-city-streets/8977/

* google's driving algorithm has 6 steps -- which step uses "raycasting", and why?
* in general, what is the self-driving car GOOD at? what is it BAD at?
* what are the car's limitations (in 2014) ?

***
add journal entries below

***

The car uses raycasting when it “collects sensor data from its radar, lasers, and cameras”. This step helps build the car’s vision of the world around it. The first step, locating itself via GPS, builds the general world map, but that doesn’t account for miscellaneous objects, pedestrians, bicyclists, etc. So the car has to sense if there are other objects around it, and where they are, and if they are moving, and that uses raycasting. The car is good at “failing gracefully”—if there’s some doubt as to whether it can successfully perform the thing it needs to perform, it will err on the conservative side and stop, allowing the human driver to take over. This is really important for safety. However, sometimes because it’s making the conservative choice, it’ll stop in a situation where it really doesn’t need to. It needs to be able to account for an almost infinite number of situations, which is possible, but the car still gets tripped up by situations it doesn’t know how to handle. One of the limitations is that in order to traverse a city, the car needs much more detail than what Google maps will give it. Also, the car would not do so well in more chaotic situations than what you’d find in a small college town like Mountain View.  (Lucy Ungaro)

***

The second step uses raycasting as its many cameras to scan its environments and determine the most likely paths and obstacles it will have to deal with. The car seems great at adapting to what seem like unpredictable events, but their level of realistic simulation takes it beyond adaptation. Its like it already knows. It is bad, however, at making clearly logical decisions like diverting from orange cones, because it cant comprehend it. So far it is only mapped to Mountain View in California, so a lot more mapping has to be done to take it anywhere. Furthermore, it can't analyze cultural and social cues. (Rameen Shafiee)

***

Step two uses raycasting because the car needs to collect information on its surroundings and the "moving parts of the city" to determine the best course of action. The self-driving car is good at evaluating situations and determining the best action to keep everyone involved safe. In general, the car is bad at predicting the behaviors of humans and their unpredictable actions in tightly packed metro areas. The need for precise maps of areas to be mapped out before the car takes a drive in the areas limit its range currently. The car also cannot comprehend subtle social cues and honks. (Nick Zheng)

***
The second step, after the car locates itself with maps, it sends out signals that it uses to collect data about its surroundings. This is like raycasting because the car is sending out "rays" that bounce back and are interpreted by the car, and have an effect on the car's behavior. The self driving car is good at classifying other objects on the road, making skillful maneuvers, and reacting to real-time cues. The self driving car is not able to read subtle human gestures, however. The car is limited by the fact that it needs to have an area mapped out in detail before it can drive there, and the fact that it can still not do some basic things like turn right on red. (Madeline Falacci)

***

The step that uses raycasting is the second step of Google’s driving algorithm. This is because in the second step, the car collects data on its surroundings (including information about other cars, construction, and moving objects) so that it can calculate the trajectory of such objects as cyclists and pedestrians, and determine the safest course of action. For example, the self-driving car is able to react to real-time situations by accelerating or changing lanes, as needed. 

This car is generally good at being the ideal model for drivers, in the sense that it obeys traffic laws, speed limits, and pays special attention to cyclists, pedestrians, and construction zones – which many actual drivers tend to overlook. It is also good at quickly evaluating situations. However, it is lacking in its ability to prepare for unpredictable situations due to its lack of being able to read social cues (such as honking) and human gestures. Another limitation is that the area the car is driving in must be fully mapped out before it can function, which greatly restricts the car’s range of operations. (Mila Mikhitarova)

***

The car uses raycasting during the second step of the algorithm, to visualize its near vicinity and make decisions depending on the current situation. Raycasting keeps it informed of the position in space and time of everything around, especially the objects that are moving.
This process is something that the car is very good at. It is now also very capable of distinguishing cyclists from pedestrians and other vehicles, and is much better at spotting them when they come from the right side, where most drivers usually don’t look that often. It’s not as good when it comes to the many unpredictable situations that are bound to arise (like blocked lanes due to construction). The car is very defensive, and it can be a bit of a problem in a bigger city with intense traffic and very aggressive drivers.
One limitation is that the car relies a lot on very precise and detailed maps (more so than Google Maps) which restricts its areas of operation considerably, at least for the moment. Moreover, there are still a lot of social cues (like waving or eye contact) that the car cannot pick up, and it still does not quite know how to interpret honking.
(Léa Talbot)

***

The second (continuing through the fourth) step of Google’s driving algorithm uses “raycasting” because the car collects data about other cars on the road, pedestrians, road construction, etc., through radar, lasers, and cameras. In a process that is similar to raycasting, the car uses these tools to estimate various data such as the speed, size, and trajectory of these objects; after doing so, the car calculates its next move which could be anything from changing lanes, accelerating, decelerating, or turning the wheel.

The self-driving car is good at being a model conservative driver on surface streets and obeying traffic rules. It follows the speed limit to a T; doesn't turn on a red light; doesn't immediately go on a green light; pays attention to pedestrians, bikers, and biker signals; and understands how to drive around construction zones. It is bad at being a human driver. Essentially, it doesn't make any movements that it is one hundred percent confident in. This is less of a concern in situations where there is a human monitoring the car, but it could be detrimental if the car was driving sans human and was forced to make a decision in a split-second, life-or-death situation that required quick-thinking and calculated risk-taking.

The car's limitations are that in order for the car to function, it must be driving in a city that has been mapped with great precision and minute attention, more so than even Google Maps. It also needs to be able to detect some very human cues or actions, such as drivers that weave through traffic, drivers that communicate through eye contact in order to merge into a lane, and drivers that honk. Lastly, by the end of Summer 2014, Google hopes that the car will roam Mountain View. Driving through this college town is a great accomplishment in and of itself, but it is nothing compared to navigating much denser and traffic-leaden metropolis' like Los Angeles or New York City. (Fay Koh)

***

The second step uses raycasting, in that the car collects sensor data and tracks the moving parts around it, and in the third step it classifies the information to predict possible obstructions. This is useful because the car can constantly react and adapt to shifting environments.
The car is very good at being an ideal defensive driver, and always takes a cautious approach to situations. It can read signs and adapt to new restrictions of the fly, so it doesn't have to rely on pre-determined maps and data, and can even interpret hand signals from bikers. However, due to it's cautious nature, it sometimes will not make any decision whatsoever if it isn't completely sure it's safe. Due to this, manual override might sometimes be necessary, and this brings up the problem of life or death situations, or something like being cut off, where the driver might have to intervene.
The cars limitations are that it needs a lot of pre-determined data to be able to efficiently navigate through an area. For example, an area with no clear and extensive maps, road signs, and data already collected might make for a slower ride due to the cautious nature of the car. More nuanced things like human signals, sounds, honking, also have yet to be analyzed well.

(Michael Perez)

***

The step that uses raycasting is the second step, in which the car collects information about its surroundings-- cars, construction, moving elements, and other elements that could affect its drive-- using cameras, radar, and lasers. The raycasting allows the car to better perform, as better analysis leads to better awareness and performance. 
Defensive driving is the car's speciality. It basically is always in Driver's Ed being a star pupil. It can react pretty quickly to unexpected situations. Also, the car is a big fan of cyclists-- can understand cycle cues and takes note of where they come from. That care isn't great at interpreting nuanced human cues for making decisions. It can't make eye contact with people, and therefore certain road rules, behavior and decisions that are dictated by human-to-human interaction are missed. 
As far as limitations go, while it can make certain decisions by itself, it relies heavily on it's mapping and raycasting to guide it-- even more so than google maps. Also any car that can't understand honking is a lil limited if you ask me. -Aaron Keeth

***

The second step uses “raycasting” because the car collects sensor dating from its radar, lasers, and cameras which help it track all the moving parts of a city that no map can know ahead of time. In general, the car is good at classifying objects around it (it can tell the difference between a car from a pedestrian and determine their travel paths), machine vision (the car not only reacts to signals it expects, such as traffic lights, but those that it doesn’t, such as the SLOW / STOP sign), and lastly, machine learning (the system’s ability to interpret data and resolve a problem on its own). However, there are still some other problems: the car is not very good at dealing with smaller streets  where there is less room to maneuver and more difficult intersections. The car probably won’t do well in any major metro area where traffic is so tightly packed and street behavior so wildly unpredictable because it will suffer paralysis by indecision. Finally, some of the main limiting factors is that any city where the self-driving car can go must first be mapped with a precision far greater than what even Google Maps achieves. Right now, the car can’t detect a driver trying to wave it into a lane or someone requesting a merge through eye contact. It also still can’t understanding honking. 
(Jenny Jiao Hsia)

***

Step 2 uses raycasting in radar, lasers, and cameras. The lasers are used to build a 3d map of the surrounding area. The radar is used to detect more subtle and longer range details of the environment. Cameras are used for specific details such as traffic lights. The camera is the odd one out of the three, because it does not send out a signal, hit an object, and get information back based on where it hits. Instead it’s more like a raycast sensor, sensing whether it is getting rays from a red, yellow, or green light.

The self-driving car is good at making decisions really quickly and noticing small details. It sucks at making decisions that it’s not entirely comfortable with. It will always air on the side of caution which I think is a good thing. It also cannot understand other people. If everyone drives a self-driving car, this shouldn’t matter that much. It also needs google maps. The map provides more detail than just the best route, it also includes things like speed limit and number of lanes. If you wanted to go camping or use apple maps you might die. (Samir Mohamed)

***

The second step of the six described in the article uses raycasting- the lasers emitted and the sensors all use what could be construed as raycasting to sense obstacles, pedestrians, etc. The car is good at general sensing for obstacles and determining what to do procedurally, i.e., anything an AI system would be generally good at. Like all AI, however, sometimes the system can get tripped up if it has information, putting it in a position where it is unsure of what it should do-especially because in this instance, the car will not act if it is not 100% sure. (Brandon Saunders)

***

The car uses raycasting in it's second step, where the spinning bucket on top of the car emits 64 lasers that shoot off and generate 3D information on all the objects around the car. The car also has radar that bounces 150 meters or so in every direction. Due to this, the car is really good at perceiving things that a human driver never could, as it can sense all around itself as well as being able to react at inhuman speeds to anything unexpected. However, one disadvantage Google cars have is blending into the streets with humans properly. Google's car is programmed to follow the law to the letter, which means that in situations like a four-way stop, its sensors would keep waiting for other cars to stop completely and let it go. But if the human drivers keep inching forward, it'll confuse and paralyze the self-driving car. This also ties in with the fact that if a particular area is crowded or really busy, the car would not know what to do. (Kong Huang)
