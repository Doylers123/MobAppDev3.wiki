# Entry 1 - week3 - September 25th, 2019
Received Game Design Doc From Darren Regan. Had a look through it with him and discussed changes with him. Sprites will be done at a later date. 

Started project that night messing around with unity's 2D features to get familiar with them.

# Entry 2 - week 5 - October 11th, 2019

Looked up tutorials on how to make a Main Menu and also how to do a pause menu and found two simple and easy to understand videos on the subject. Got the main menu done and will do the Pause at a later date. The Main Menu contains a 'Play', 'Options' and 'Quit' button that all work.

# Entry 3 - week 6 - October 15th, 2019

Created A pause menu that will appear when the user hits the escape button on there keyboard which gives the options to either Resume the game or quit to the main menu. Added a small animation that fades the color a bit to black so you know your in the pause screen.

I also started my tutorial screen where the user can get used to the games functions. In this scene i will have some text on the background screen explaining the controls and another text above a heart to say pick this up for health. Currently there is just a background image and some text.

# Entry 4 - week 6 - October 19th, 2019

Continued with tutorial level today. Used sample sprites that I quickly made using Gimp while I was waiting for my sprites so that i could make a rough example of what the level would look like. Added platforms and a ground and a Castle entry also. 

Firstly I had to get the camera to follow my character as he moves and i found a [tutorial](https://www.youtube.com/watch?v=2jTY11Am0Ig&t=219s) which smoothly follows the player. After this I added in an enemy Sprite to act as a practice enemy. I used a [tutorial](https://www.youtube.com/watch?v=jvtFUfJ6CP8&t=76s) to enable the enemy to seek the player and move towards the player. I have yet to make the enemy damage the player. I found it very helpful to us A*Pathfinder as it comes preloaded with scripts that make using AI in unity very simple

From a [tutorial](https://www.youtube.com/watch?v=3uyolYVsiWc&t=277s),I also added a health system using simple heart sprites so that if the player got hit he would lose one heart. As of now the player has three lives but I may change that to more, will think over again.

Next I will look into the enemy damaging the player.

# Entry 5 - week 7 - October 25th, 2019

Continued With tutorial level today, added an enemy attack from a [tutorial](https://www.youtube.com/watch?v=BePP-jtrs9U&t=197s) online where if the players collider hits the enemies collider then it will damage the player by one and he will then lose a heart. Also created music for the games Background music using an Software called BoscaCeoil and added it into the game.

Next I will be adding a shoot button for the player to kill enemies.

# Entry 6 - week 8 - November 1st, 2019

Found a [Tutorial](https://www.youtube.com/watch?v=wkKsl1Mfp5M&t=823s) on how to add shooting to the game so from there a made it so that my character can shoot enemies. I gave the enemies some health and then made them disappear if they get hit by bullets and run out of health, i plan on maybe adding a kind of blood splat when they disappear sometime in the future.
I also added a function to the main menu that when you press start it brings you to the beginning of the tutorial level. I was pretty sure i had this done but when i went to test it it was gone so it's possible i forgot to save.

Next i hope to add a Game over screen with a button to restart the level.

# Entry 7 - week 9 November 6th, 2019

A game over screen will now pop up when the players health reaches 0 which also has a button below it that will restart the level when pressed. Ran into an issue where if you start game from Main menu, the game over screen will appear as the next screen loads and you have to press the restart button so it will play, will look into this over the next few days.

# Entry 8 week 10 November 12th, 2019

Attempted to fix issue where game over screen displays when you start gem from menu but was stuck so I turned it off so i could work on other parts. I added a box collider to the door of the castle and put a script on it so that when the player touched it it switch to a new scene i created where the second level will be. Spent most of the day designing the layout for the level and i also added pikes that wll kill you if the layer touches them.

Next i will add in enemies, gold coins with a score system and another door to go to the boss level.

# Entry 9 - week 12 - November 24th, 2019

Received sprites and met up with the designer to discuss some changes like the boss level being 3 stages and changing it so that its only one phase instead but there will be other enemies around him and instead of a puzzle make it so that you need a key to open a door to the boss.

Many things have been done since the last entry 

* Added in enemies such as two levels of slime and 2 levels of skeleton's each with their own script to determine how much health they have and damage they give.
* Added in heart, gold coins and a score system that keeps count of how many coins you've collected.
* Added in a text to appear on screen saying "Key Needed" when the player didn't have the key when they touched the door and also added a way for the player to get the key which would then be destroyed which allowed me to write a script so that when the key was destroyed the collider on the door would know to open the final scene.

Next I will start making the boss level.

# Entry 9 - week 13 - December 1st, 2019

