I will have many variables, functions, arrays and constants to make this program, these are:
- enemySize - var
- enemyXpos - array for selecting a random place for the enemies to spawn on a road
- enemyYpos - array containing the positions of the roads on the canvas
- enemySpeed - var
- enemyYposChooser - array for choosing a random road for the enemies to spawn on
- playerSize - var
- playerXpos - var
- playerYpos - var
- playerSpeed - var
- W_KEY - const
- D_KEY - const
- A_KEY - const
- S_KEY - const
- wKeyPressed - var
- dKeyPressed - var
- aKeyPressed - var
- sKeyPressed - var
- lives - var
- level - var
- difficultySpeed - var
- score - var
- enemyMax - var
- ROAD_HEIGHT - const
- gameStarting - var
- oneClick - var

Functions:

//Loop Runs Code 50 Times Per Second

            mainloop 
                 //Sets Startup Positions And Variables
                 if gameStarting == true then set the difficulty variables, start position and set gameStarting to false
                     setDifficulty();
                     startPos();
                     gameStarting = false;
                 
                 //Runs The Code For The Entire Game If The Player Has More Than 0 Lives
                 if lives > 0 run all functions inside it to play the game
                     
                 //Ends The Game If The Player Does Not Have More Than 0 Lives
                 else the game will display game over and the player's score, as well as giving an option to restart by pushing space

             //Function To Draw Coloured Rectangles On Canvas
             colorRect(x, y, w, h, c) 
             //draws rectangles using x, y, w, h and colour

             //Function To Draw The Grey Roads On The Canvas
             drawBackground
                 //draws grey rectangles every 2 "squares" on the canvas

             //Function To Draw Multiple Enemies On The Canvas
             drawEnemy
                 //for loop to make multiple enemies at randomised locations across the canvas
                 //draws a certain amount of enemies (depending on the enemyMax variable) using the enemy variables and an image

             //Function To Make The Enemies On The Canvas Move
             enemyMove
                 //enemySpeed variable is determined by level number, difficultySpeed
                 //for loop making each of the enemies move across the canvas at enemySpeed      

             //Function To Draw The  Player On The Canvas
             drawPlayer
                 //draws player on canvas using a certain image (which depends on the value of rotateDirection variable)
                 //draws the player using the other player variables as well
               
             //Function To Set Where The Player Is To Start The Game
             startPos
                 //sets playerXpos and playerYpos in relation to the canvas size
                 //sets targetDestination variables to player's current position

             //Function To Make The Player Slide To The Next Square Up From Their Current Location
             playerSlideUp
                 //moves player to specified "target destination" at a slow "glide" due to the setInterval code which triggers this function

             //Function To Make The Player Slide To The Next Square Down From Their Current Location
             playerSlideDown
                 //moves player to specified "target destination" at a slow "glide" due to the setInterval code which triggers this function

             //Function To Make The Player Slide To The Next Square Left From Their Current Location
             playerSlideLeft
                 //moves player to specified "target destination" at a slow "glide" due to the setInterval code which triggers this function

             //Function To Make The Player Slide To The Next Square Right From Their Current Location
             playerSlideRight
                 //moves player to specified "target destination" at a slow "glide" due to the setInterval code which triggers this function

             //Function To Let The Player Move When They Push The WASD Keys
             playerMove
                 //if directional key pressed and oneClick == true
                     //set rotateDirection to number corresponding to which direction the player is moving
                     //sets targetDestination based off of current player position and wanting to move one "square"
                     //window.setInterval triggers the actual movement function once every 3 milliseconds
                     //sets oneClick to false
                
             //Function To Make The Enemies Reappear At The Beginning of The Screen After They Go Off The End
             enemyTeleport
                 //for loop to make this happen to ALL the enemies
                 //if enemyXpos > canvas.width then set enemyXpos to 0 - enemyWidth

             //Function To Put Player Back To Their Start Position And Take A Life Off Them When They Touch An Enemy
             enemyHit
                 //for loop to make this apply to ALL enemies
                 //if any overlap of player and enemy then initiate startPos function, take one life off of the player and set the rotateDirection to up (1)
                 //the overlap of player and enemy will be done using their positions and sizes

             //Function That Uses The Difficulty Prompt To Dictate How Hard The Game Is To Be
             setDifficulty
                 //if difficulty prompt returns "easy", "medium" or "hard, then accomodate their request with a difficulty based number of lives, enemySpeed and enemyMax (enemy count)

             //Function To Draw Text On Canvas
             textRender(text, c, x, y, font) 
                 //writes text on canvas using, colour, x, y and font

             //Function To Allow The Player To Progress To The Next Level After They Go Out The Top of The Canvas
             nextLevel
                 //if playerYpos < 0 then:
                     //initiate startPos function
                     //add 10 to the score variable
                     //adds 3 to enemyMax
                     //respawns the enemies at new, random positions

             //Function That Lets The Player Press The Space Bar From The Game Over Screen To Restart The Game
             restart
                 //if spaceKeyPressed == true on the game over screen then effectively restart the game other than the origin prompts


             //Registers When A Specified Key Is Pressed Down
             keyPressed(evt) 
                 //registers when specified keys (WASD and space) are pressed and changes their ?KeyPressed variable to true

             //Registers When A Specified Key Is Released
             keyReleased(evt)
                 //registers when specified keys (WASD and space) are released and changes their ?KeyPressed variable to true

Object:
- Enemy:
* Enemy Variables:
1. enemyWidth
2. enemyHeight
3. enemyXpos
4. enemyYpos
5. enemySpeed
6. enemyYposChooser
- Player:
* Player Variables:
1. playerXpos
2. playerYpos
3. playerSize
4. playerSpeed
5. rotateDirection

Events:
- keyDown //runs keyPressed Function
- keyUp // runs keyReleased Function