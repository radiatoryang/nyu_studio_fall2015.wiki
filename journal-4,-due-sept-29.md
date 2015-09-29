JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

100-ish words, sign your name

***
add journals below here
***


A good port is defined by how much of a program's original aspects are preserved in the translation. This varies on what are the most essential factors in a program, be it its aesthetics or accessibility. On Applesoft BASIC the code is changed to accomodate the slight difference of program. PETSCII diagonal-line characters are unavailable on Applesoft. The slash and backlash characters have to be used as the maze walls and a new way to select 0 or 1 is needed. INT (RND(1)*2) is used to produce a floating point greater than 0 and less than 2 which is rounded to 0 or 1. An esoteric programming language is a form of exploring and exploiting current languages to make new experimental outcomes. It provides for a subjectivity normally found only in art, in that one can view code and interpret it and iterate on it in their own unique way that isn't objectively better or worse than another. (Rameen Shafiee)


For the Color Computer, the RND parameter has to be made 0 because of the way random works on this computer. It selects a number from between 1 and the parameter passed to the RND function, so if the number were 1, it would select a number from between 1 and 1 and that wouldn’t be random at all. The number has to be 0 so the computer will select from 0 to 1, and the result will be what they need to get as close as possible to the original function. 

Esoteric programming languages reject the values of efficiency and simplicity in order to test the boundaries of programming design, to create weird looking languages with different aesthetics. For example, syntactic minimalism strives to create languages with the least amount of human words as commands. The point is often to confuse or amuse. (Lucy Ungaro)

***

A good port: adapting a game from one set of hardware to another; needs to mimic the quality of play of the original as closely as possible. This can be achieved by utilizing the constraints and affordances of a specific platform to provide the best possible experience, hopefully mirroring and maybe even surpassing the original experience.

When porting 10PRINT to Perl, the creators of the port were able to use a similar approach to 10PRINT when choosing between characters to print. However, by using the statement: binmode STDOUT, "utf8"; the perl program is able to output characters in Unicode, which correspond in some relative closeness to the character used in 10PRINT. By choosing Unicode over Ascii characters, the programmers were able to recreate, to some degree, the maze-like structure of the original 10PRINT.

Esoteric programming languages exist outside the conventions and values of "traditional" programming languages, instead pressing the limits of programming language design. These languages can exist to express values of minimalism, of two-dimensional flow, and press these constraints upon the programming language itself. Within these limitations, esoteric languages can provide insight about pockets of programming that are often taken for granted.

(Matthew Pon)

***

A good port in game development is one that is as accurate and as close to the original code as possible so that the output reflects the original by being both precise and eye-opening. The most important quality is that the programmer who ports stays as true to the original as possible without letting any personal bias or ego influence him/her from improving on or changing it so that it takes on a completely different form.

The TRS-80 Color Computer port of 10PRINT changed the random function from RND(1) to RND(0) because using RND(1) would result in 1 as the only number to be chosen. Because randomness is the foundation for the maze, by using RND(0), a float between 0 and 1 is chosen instead. However, because the Color Computer’s black and forward slashes are shaped and spaced out differently, the result is a disconnected arrangement of slashes that never connect, and thus, never form a maze.

An esoteric programming language is an invented language that contains aesthetic properties specific to it. They exist as weird languages that programmers use to play with the design of how a programming language is structured as well as make a commentary on these languages. Minimalist languages like Brainfuck, Piet, and PATH take on strange forms using basic symbols to represent text. (Fay Koh)

***

A good port is one that is able to embody all of the elements of the original version of the game, while effectively optimizing it for the hardware which it is being ported to. The player shouldn’t have to think of the how or why of the port, but instead enjoy the greatness of the original game on a new platform in a way that is as similar as possible to the original.

For the TRS-80 Color Computer, the RND function had to be altered for it to work correctly. They changed it from RND(1) to RND(0), because if not, the number 1 would be the result every single time, while RND(1) pics a floating point number between 0 and 1, making it decidedly more random, and match more similar to the original.

Esoteric languages focus more on testing the limits of programming, than solving traditional programming problems or challenges. They are not efficient or optimal and instead focus on aesthetics or weird challenges, just for the fun of it. (Aaron Keeth)

***

A “good” port in game development would be as accurate a representation as possible. The adaptation from one set of hardware to another should not result in a decrease in quality of play. Every platform has its strengths and limitations, and a port should cater specifically to each individual platform to provide a good gaming experience with minimal glitches and issues.

A change the authors made to port 10PRINT to a different platform is the RND parameter for the TRS-80 Color Computer. The parameter for the random function had to be changed from RND(1) to RND(0), because RND(1) would result in only 1 being the number chosen. Using RND(0) instead allows for the computer to select a float between 0 and 1 instead, producing a result that will be as close as possible to the original function. 

An esoteric programming language is not a traditional programming language in the sense that it is neither efficient nor simple; it exists to test the limits of programming. For example, minimalist languages like Piet and PATH use aesthetically strange forms with basic symbols to represent text. (Mila Mikhitarova)  

***

A good port is a port which remains faithful to the original, while adapting it to the platform in question to provide the best experience possible to the player.

When the authors made the port to Apple II, they had to use the slash and backslash characters for the maze walls, since the PETSCII diagonal-line characters are not available. This means that the effect is less visually pleasing, since the characters are not full height (spanning the entire square that bounds a character).  The empty space at the top and another at the bottom makes it so that the result doesn't particularly resemble a maze. In addition, the character codes are not adjacent, so the code needs to be more elaborate.

Esoteric languages are languages that tests the limits of programming design, focusing more on aesthetics or minimalism rather than efficiency or practicality. (Kong Huang)

***

A good port would take into account what to preserve when a program is carried to a new platform. They must strike a balance in keeping the interface, usability, gameplay, aesthetic design, and other values in essence of the original. A programmer working on a port should also refrain from making changes due to emotions, ego, or personal bias which can lead to the product being very different from the original.
The random function of RND(1) was changed to RND(0) in the TRS-80 Color Computer port. This was done because randomness is very important to the maze, and using RND(1) would only make the number 1 result in being chosen. RND(0) generates a float between 0 and 1. The Color Computer has different back/forward slashes however, so the maze doesn’t look quite right. In the CC, the \ and / occupy a 5 x 7 region on a larger 8 x 12 grid, which leaves space between all of the characters. It’s more of a pattern than a maze.
Languages that reject clarity and efficiency in programming in favor of other values, instead of relying on the exploitation of conventions in existing, ‘normal’ languages they invent entirely new ones with their own aesthetic purposes. These languages exist to  test the limits of programming language design and comment on programming languages themselves.   (Michael Perez)

***

As the author explains, it is not that easy to determine what makes a “good” port, as there are many different factors to take into account (not unlike translating foreign poetry.) Ideally, it would be as performant as the original version, and as faithful as it can be despite the languages’ differences: it should preserve the essential properties of the ported code.

The Apple II with its own standard BASIC implementation is very similar to the Commodore 64, yet when trying to translate 10PRINT, it yields some interesting variations and end result. For one, the diagonal lines of the C64 are not available, and the ASCII numbers for “/” and “\”, 47 and 92, are not adjacent. A first random selection must be made of either 1 or 0 with a simple RND function, rounded with INT. Then the selected number must be multiplied by 45 and added 47. This version of 10PRINT makes the oneliner longer than its C64 counterpart. The result is also not as pleasing visually as on the Commodore, as the characters are too short to create an actual maze pattern: the “walls” don’t connect.

Esoteric languages (also called “weird” languages) like PATH go purposefully against norms, expectations and often utility as they try to fulfil different aesthetic goals (like writing the shortest possible code, or using only a limited set of characters, etc.) They are never simple or efficient, as their names sometimes imply--- “Brainfuck” is one of them. (Léa Talbot)

***

Like a good translation of a work of literature or movie, one of the most important things to keep in mind when porting the game, or any code, is to maintain the original structure, intent, and function of the thing being ported. Sometimes, things such as hardware limitations should be considered when deciding to port a game, as external (non-software) related problems may arise.
The Apple II port of 10PRINT is a good example of this concept. Though the structure remains the same, the forward- and backslash characters are not the 45 degree, full height characters that produce a visually pleasing maze like on the Commodore.
Esoteric languages are basically programming languages for the sake of programming languages. Though (as the name implies) they don’t see much usage in the mainstream, they can excel on some less-widely-used practices, like code golfing. (Brandon Saunders)

***

Porting is always the act of translation and adaptation. A “good port” needs to be accurate and capture the essential qualities of the original code as well as its output and nuances when it is carried across to a new platform.

Javascript presents a graphical (or typographical) problem. The default font on a Web page, viewed in a graphical user interface browser, is proportion--different letterforms have different widths. While slash and backslash are the same width, differences in kerning mean that the pair “/\” is wider than either “//” or “\\”. So the two symbols do not line up in a grid and the result is even less like a maze. The “\” character (the backslash) is used in combination with another character in Perl to print special characters such as the newline, which is indicated as “\n”. (The same is true in JavaScript.) Because of this, it is necessary to use “\\” to print a single backslash character. 

Esoteric programming languages (also known as “weird languages”) test the limits of programming language design and comment on programming languages themselves. Examples include PATH, Piet, and Brainfuck. The point of these programming languages is to confuse and amuse. We don’t need to understand the details of how the program works in order to appreciate its intriguing properties. (Jenny Jiao Hsia)

***

A “good” port mimics the original as accurately as possible taking into account the purpose and qualities of the original. What the porter prioritizes affects the quality of the port. The authors changed the numbers the RND function selected to generate a number between 0 and 2 to port 10PRINT to Applesoft BASIC. The slash and backslash ASCII values are 47 and 92 instead of the PETSCII values available in the Commodore 64 machine making the change necessary for the port. Esoteric languages are impractical programming languages designed to test limits of language design, concepts, or sometimes as a joke. (Nick Zheng)

****************
 A good port of a game is one that captures all the things the original creators wanted to get across. The examples in the book are all examples of the port getting worse. For example in the apple port (and most of the other ports) backslashes and forward slashes had to be used in place of the commodores diagonal lines. These lines don't connect with each other from one line to the next. This makes it look less like a maze because of all the holes.

But ports can also be better than the original. 10 print is unique in that people care how the code looks in the ports. In any game, people would not care. If they did not care, the could have made a fine port in JavaScript by adding some sprites.

Esoteric languages are meant to be simple, cool, and confusing. They exist as both efforts to simplify code and to entertain since they can end up as really hard to use. (Samir Mohamed)