Welcome to the L2Game wiki!

What is the game: Budget Flappy Bird, is an endless runner type game where you are a Blue bird trying to maneuver around pipes flying upwards at you.

How do you win / lose: the objective is to accumulate points after enemies leave the screen and you try to achieve a higher score by surviving longer. You lose by hitting one of the pipes which ends the game and displays a death screen with the player's name, score and difficulty played on.
You move your player using the arrow keys.

Variables

playerXpos, playerYpos, playerXspeed, playerYspeed, jumppower, superjump, fallpower, fallrate,

player_size (const), left_key(const), up_key(const) right_key(const), down_key(const), space_key(const)

starting = true // this is for running game and game over

Array

Enemies (hold multiple objects for enemy info)

Object

enemy

Enemy variables

enemyXpos, enemyYpos, enemySize, enemyXspeed, enemyYspeed


Events

Keydown // runs keyPressed function

Keyup // runs keyPressed function

Functions

Mainloop // runs 20times per second basic runs game

//if starting == true then run all functions inside it

// if gameRun is false then display endgame score and username

playerMove

// if keypressed == true (eg down_key)

Then change playerYpos by playerYspeed

// same applies for horizontal movement where playerXpos is changed by the playerXspeed

makeEnemy

// get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

drawEnemies

//forEach loop through enemies array and draw using colorRect function

moveEnemies

//forEach loop through enemies array moving changing x and y pos

// if enemy is past the top of the canvas then move back to the bottom and move up the screen again

// if touching player then set gamerun to false

colorRect

// draws rectangle gets x,y,w,h, color

ColorText

// creates a colored text with parameters 

Describe 2 relevant implications Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.
aesthetic = ensuring the program doesn't look terrible and is easy on the user's eyes.

explaining 2 relevant implications Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.
aesthetic = this is to ensure the user can play the game properly without the looks ruining the experience


Feedback - 
Mrs Sales told me to make it so you can use numbers to choose a difficulty


Isaac told me to add brackets around telling the player to "not to have more than 10 characters for their username"


