# Entry 1 - week3 - September 25th, 2019
Received Game Design Doc from Darren Regan. Had a look through it with him and discussed changes with him. Sprites will be done at a later date. 

Started project that night messing around with unity's 2D features to get familiar with them.

# Entry 2 - week 5 - October 11th, 2019

Looked up tutorials on how to make a Main Menu and how to do a pause menu and found two simple and easy to understand videos on the subject. Got the main menu done and will do the Pause at a later date. The Main Menu contains a 'Play', 'Options' and 'Quit' button that all work.

# Entry 3 - week 6 - October 15th, 2019

Created A pause menu that will appear when the user hits the escape button on their keyboard which gives the options to either Resume the game or quit to the main menu. Added a small animation that fades the colour a bit to black, so you know you’re in the pause screen.

I also started my tutorial screen where the user can get used to the game’s functions. In this scene I will have some text on the background screen explaining the controls and another text above a heart to say pick this up for health. Currently there is just a background image and some text.

# Entry 4 - week 6 - October 19th, 2019

Continued with tutorial level today. Used sample sprites that I quickly made using Gimp while I was waiting for my sprites so that I could make a rough example of what the level would look like. Added platforms and a ground and a Castle entry also. 

Firstly, I had to get the camera to follow my character as he moves, and I found a [tutorial](https://www.youtube.com/watch?v=2jTY11Am0Ig&t=219s) which smoothly follows the player. After this I added in an enemy Sprite to act as a practice enemy. I used a [tutorial](https://www.youtube.com/watch?v=jvtFUfJ6CP8&t=76s) to enable the enemy to seek the player and move towards the player. I have yet to make the enemy damage the player. I found it very helpful to us A*Pathfinder as it comes preloaded with scripts that make using AI in unity very simple

From a [tutorial](https://www.youtube.com/watch?v=3uyolYVsiWc&t=277s), I also added a health system using simple heart sprites so that if the player got hit he would lose one heart. As of now the player has three lives but I may change that to more, will think over again.

Next, I will look into the enemy damaging the player.

# Entry 5 - week 7 - October 25th, 2019

Continued With tutorial level today, added an enemy attack from a [tutorial](https://www.youtube.com/watch?v=BePP-jtrs9U&t=197s) online where if the players collider hits the enemy’s collider then it will damage the player by one and he will then lose a heart. Also created music for the games Background music using a Software called BoscaCeoil and added it into the game.

Next, I will be adding a shoot button for the player to kill enemies.

# Entry 6 - week 8 - November 1st, 2019

Found a [Tutorial](https://www.youtube.com/watch?v=wkKsl1Mfp5M&t=823s) on how to add shooting to the game so from there a made it so that my character can shoot enemies. I gave the enemies some health and then made them disappear if they get hit by bullets and run out of health, I plan on maybe adding a kind of blood splat when they disappear sometime in the future.
I also added a function to the main menu that when you press start it brings you to the beginning of the tutorial level. I was pretty sure I had this done but when I went to test it was gone so it's possible, I forgot to save.

Next, I hope to add a Game over screen with a button to restart the level.

# Entry 7 - week 9 November 6th, 2019

A game over screen will now pop up when the players health reaches 0 which also has a button below it that will restart the level when pressed. Ran into an issue where if you start game from Main menu, the game over screen will appear as the next screen loads and you have to press the restart button so it will play, will look into this over the next few days.

# Entry 8-week 10 November 12th, 2019

Attempted to fix issue where game over screen displays when you start gem from menu but was stuck so I turned it off so I could work on other parts. I added a box collider to the door of the castle and put a script on it so that when the player touched it switch to a new scene I created where the second level will be. Spent most of the day designing the layout for the level and I also added pikes that will kill you if the layer touches them.

Next, I will add in enemies, gold coins with a score system and another door to go to the boss level.

# Entry 9 - week 12 - November 24th, 2019

Received sprites and met up with the designer to discuss some changes like the boss level being 3 stages and changing it so that its only one phase instead but there will be other enemies around him and instead of a puzzle make it so that you need a key to open a door to the boss.

Many things have been done since the last entry 

* Added in enemies such as two levels of slime and 2 levels of skeleton's each with their own script to determine how much health they have and damage they give.
* Added in heart, gold coins and a score system that keeps count of how many coins you've collected.
* Added in a text to appear on screen saying "Key Needed" when the player didn't have the key when they touched the door and also added a way for the player to get the key which would then be destroyed which allowed me to write a script so that when the key was destroyed the collider on the door would know to open the final scene.

Next, I will start making the boss level.

# Entry 9 - week 13 - December 1st, 2019

Finished the layout of the final scene where the boss is. Added more enemies to increase difficulty and made it so that you couldn't jump over the boss, so you had to use the platforms below to go either side of him. 
I also added more hearts and coins to this level. Sound was added to enemies, so they made a noise when they were hit by the player's bullets.
Using some sprites I made in Gimp using the brush tool, I made a circle with soft edges to act as a light. I added this to candles I had place in the background and added an animation which scales the circle bigger to give it a Glowing effect and then I changed its colour to orange and lowered its transparency so you could see the candle.
I also did similar animations with the hearts and the coins.

Next, I will be mainly touching up the game and adding a you win screen and to hopefully fix the issue with the game over screen appearing when it shouldn't. 

# Entry 10 - week 14 - December 12th, 2019

Finished Tweaking things in my game and added the following:

* Fixed issue where game over screen appear when you start from main menu, I had it on two separate canvas' when it should have been on one.
* Added sounds to coins and hearts.
* Added a You Won screen.

# Conclusion

In the end, I am personally happy with the quality of my game and I believe it is enjoyable to play. After letting a few people play to test it out I found that they thought it was a bit easy so to fix this I sped up the players movements for a faster gameplay which made it easier to make mistakes, thus raising the difficulty. I made a few changes myself such as the types of enemies and how the boss battle would play out in the end. I had a few issues during development such as carrying the scoring system over levels which I couldn't figure out in the end and adding character animation was an issue as when the animation was added the player would be stuck so I decided against it.

My designer was very helpful. He answered any question I had and was open to most of my ideas when it came to changes, I proposed. He also provided well-made sprites and was helpful throughout.

If I were to continue development of this game there would be several things I would have liked to add such as a touch system so that it could work on mobile devices, more levels with more enemies and more weapons you could cycle through along with ammo restrictions for each weapon. I would of also fix the scoring system so that it would carry over to other levels and a health upgrade system.
