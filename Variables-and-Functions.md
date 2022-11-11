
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
