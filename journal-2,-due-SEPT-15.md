### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in 100-150 words:

- what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
- summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
- what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

***
add your responses below
***

The 10 is the line number. Back then the numbers started from ten and increment in 10s because it allows developers to easily add more code between the lines later in development. Nowadays, we don't use similar coding practices because modern IDEs and editors let us add new lines and keep track of everything easily. The 10 PRINT code prints either a backslash or a forward slash randomly with each run. The random function generates a random number between 0 and 1 to add to the float 205.5, which is then converted by BASIC to an integer since CHR$ is used. Any number between 205 and 206 gets converted to 205, corresponding to the forward slash character, and any number greater than 206 gets converted to 206, corresponding to the back slash character.

Platform studies is more focused on the hardware and how the software will run on that hardware while software studies is about the creating the software, understanding the code and the the different programming languages. This is relevant to games because you have to account for all sorts of hardware that the game will run on, especially if you want to port a PC game to consoles/mobile (one game off the top of my head is Terraria). (Kong Huang)


The “10” in the 10PRINT code functions as a placeholder for numbering the line that the code is written. Instead of using single digit increments, increments such as 10, 20, 30, etc., were used so that if more lines of code were written in between, there would be no need to re-number the number that the line of code appeared on every single time. We don’t have to use a practice like that today because in basically every computing language, the lines of code that we write are already pre-numbered; if another line of code needs to be inserted in between two lines, we can just hit enter and all the other lines after it will automatically renumber themselves.

The 10PRINT line of code prints out a single character (“\” or “/”) which creates a maze on-screen infinitely until it is interrupted. The random function returns a 0 or a 1 which is then added to 205.5; the number, 205.5, is then either rounded up or down as an integer. The number 205.5 is a float that, when converted to an integer, becomes associated with either the “\” or the “/” character (based on the ASCII table), which creates the maze.

Software studies focuses on understanding code at an abstract level that lends itself to research that is more than simply about the act of coding itself; it takes into account culture, society, form, and function to develop theories about software processes. On the other hand, platform studies emphasizes code at its fundamental level taking into consideration the hardware, operating system, and platform used to create and run it; by viewing code in a more concrete way, platform studies paves the way for innovation and creativity in terms of a system’s code and software. These studies are relevant to game development because they can be viewed as representations of the theoretical and pragmatic sides that function hand in hand in order for a game to be developed. Essentially, the theory of what makes a game good and what makes it work is the backbone behind all of the new improvements and fancy updates that are put in the forefront and advertised when a game is developed. (Fay Koh)

The 10 in the 10PRINT line of code is the line number, which used to have to be put in manually. Today, the line numbers are created for us usually, and when the coder adds or removes lines, the line numbers change automatically. Back then they often used increments of 10 as line numbers so that they could add in more lines later without having to renumber everything.

The 10PRINT code generates a maze made out of / and \ characters. It creates the maze by generating either / or\ randomly, repeated forever. The random function adds either 1 or 0 onto the float value 205.5, which is then rounded to the nearest integer. Depending on whether 0 or 1 is added, the float is rounded to a different integer, which determines if a / or a \ is "printed."

Software studies focus on the code itself, how it works on its own, its relationship to its creation (why it was made, by whom and when), as well as the culture surrounding it. Platform studies look at hardware and systems the software runs on. In that way, it looks at code at a more technical level rather than a cultural one. Both of these fields of study are relevant to game design. Software studies is about the code of your game, and how the outside world might factor into that. Platform studies helps you understand how the game would work on different hardware, and how to make it work well on more than one type of hardware. 
(Madeline Falacci)

***

The 10 in the 10Print code is the most common starting line number in basic, allowing for additional lines to be inserted during development. Nowadays though, IDE's handle line re-numbering and such for us.

10 Print takes a pseudo-random floating point number between 0 and 1 and adds it to 205.5. The number is automatically rounded either up or down to the nearest integer (205 or 206), and then compared to ASCII code to print the corresponding characters, either a forward or backwards slash. Because the RND function is provided with the number 1, the deterministic nature of the pseudo-random number generator will always provide the same resulting floating point number. Each character is then printed directly after the previous and the program is endlessly executed until the stop key is pressed or the power is cut.

Software studies look at the function, form, and the cultural context of what the code is trying to achieve, whereas platform studies look at the lower computational levels (hardware, operating system) and how the platform being developed for informs the design and production of code for the system. Both of these approaches are extremely relevant to game development, where cultural context and coding form, as well as the specific hardware being developed for (if there even is one) can have serious consequences on design choices. (Matthew Pon)