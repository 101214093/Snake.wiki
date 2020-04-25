**Team Members:** 
1. Abraham Tan Chiun Wu 101213825
2. Didier Luther Ho Chih-Yuan 101214093
3. Diana Lim Khai Hwai 101214129

**Tutorial:**
Group 2, 4pm-6pm



**Introduction**

The Snake game is a game originated in the 1976 and numerous versions have been implemented into multiple platforms. Player of this game controls a line that behaves like a snake that increase in length as it moves while avoiding to bump into its "body" and other obstacles (if present). 


**Issues Discovered**

There are multiple bugs/issues found within the program code given. The issues are being listed below:

    1. The score displayed on the screen does not reflect any changes
    2. Some of the compiler such as Xamarin cannot run the program as it will shows some errors, however some (Microsoft 
       Visual Studio) will not. 


**Changes Made**

Some comments are added to the program source code. This is to further help others to have a better and clearer understanding on the code written. 

Comments added are listed below: 

    1. Comments of directions (right, left, up and down) at the codes that updates the position of the "snake"
    2. Comment "position of obstacles" is added at the top of a block of codes that creates obstacles within the game via
       sets of coordinates 
    3. Comment "colour and symbol for obstacle" added to the block of codes that determine the appearance of obstacles
    4. Comment "update snake position" is added to the code that controls the display of the updated position of the snake 
       on the game screen
    5. Comment "generate food" and comment "colour and symbol for food" are added at the top of codes that creates the 
       "food" at random positions for the former and on top of the block of codes that controls the appearance of "food" 
       created
    6. Comment "key pressed" on the code block that binds the keyboard key to the functions that moves the "snake"
    7. Comment "game over" is added to the block of codes that controls the condition of game over for the game as well as 
       the text to be displayed when the end (game over) condition is met
    8. Comment "feeding the snake" is added to the codes that shows the main process of the game where player moves the 
       "snake" to eat the "food" and initialize the "food" when it is eaten. 
    9. Comment "moving..." is added to the codes that updates and displayed the updated "snake" position
    10. Comment "generate new food when timer expired" is added to the codes that initialize the "food" by deleting it and 
       recreate it to another random position on the screen when the preset timer expired


**Missing code**

    1. Add length when the snake eat the food.
    2. Check collision with obstacles.


**List of Extension Ideas**
1. Input user name, keep track of the score 
2. Compute the ranking 
3. Display scoreboard after the end of the game
4. Different levels to the game
5. Instruction window 