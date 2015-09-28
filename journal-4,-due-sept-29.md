JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

100-ish words, sign your name

***
add journals below here
***


A good port strives to be as accurate a representation as possible, and to capture qualities and reveal nuances of the original code that might otherwise be overlooked. Different ports highlight constraints and affordances because what you choose to focus on affects the outcome in often unexpected ways. 


For the Color Computer, the RND parameter has to be made 0 because of the way random works on this computer. It selects a number from between 1 and the parameter passed to the RND function, so if the number were 1, it would select a number from between 1 and 1 and that wouldn’t be random at all. The number has to be 0 so the computer will select from 0 to 1, and the result will be what they need to get as close as possible to the original function. 

Esoteric programming languages reject the values of efficiency and simplicity in order to test the boundaries of programming design, to create weird looking languages with different aesthetics. For example, syntactic minimalism strives to create languages with the least amount of human words as commands. The point is often to confuse or amuse. (Lucy Ungaro)
