
Player Variables:
playerXsource, playerYsource, playerXpos, playerYpos, playerXspeed, playerYspeed, 
rightKeyPressed, leftKeyPressed, downKeyPressed, upKeyPressed
PLAYER_WIDTH(const), PLAYER_HEIGHT(const), PLAYERAWIDTH(const), PLAYERAHEIGHT(const), LEFT_KEY(const), UP_KEY(const) RIGHT_KEY(const), DOWN_KEY(const), PLAYER_SPRITES(const),

Enemy variables:
enemyXpos, enemyYpos, enemySize, enemyXspeed, enemyYspeed, enemyCounter, ENEMY_WIDTH(const), ENEMY_HEIGHT(const)

Images/Sprites variables:
imageAssests, background1, enemy1, endscreen1, playerSpiteNum, playerSpriteSheetCols, aniFrameRate

Other variables:
username, difficulty, pass, difficultyname, score, starting, playing, statsXsource, statsYsource, STATS_WIDTH(const), STATS_HEIGHT(const)


Arrays:
Enemies (hold multiple objects for enemy info)
playerSpriteArray (holds the specific sprite the player is currently using)
imgs (holds player sprites)


Events:
Keydown // runs keyPressed function
Keyup // runs keyPressed function


Functions:

starting = true // this is for running game and game over

Mainloop // runs 20times per second basic runs game

//if starting == true then spawn enemies
// if playing == true then start the mainloop, if false then display endgame score, username and difficulty

loadingAssests
// loads the player's sprite sheet

playerAnimation
//runs through the sprites on the spritesheet, going in a constant loop

playerMove
// if keypressed == true (eg down_key)
Then change playerYpos by playerYspeed
// same applies for horizontal movement where playerXpos is changed by the playerXspeed

makeEnemy
// get all enemy variables
// create enemy object that holds variables
// push enemy object into enemies array

drawEnemies
//forEach loop through enemies array and draw using drawSprite function

EnemyMove
//forEach loop through enemies array moving changing x and y pos
// if enemy is past the top of the canvas then move back to the bottom and move up the screen again
// if touching player then set playing to false

drawSprite
// creates a sprite that can have an animation with parameters

drawImg
// creates a sprite with parameters

colorRect
// draws rectangle gets x,y,w,h, color

ColorText
// creates a colored text with parameters 
