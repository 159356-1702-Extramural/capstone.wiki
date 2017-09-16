Parameters have been added to the url to aid testing while we continue our 2 player development.

# Fixed Dice Rolls

_{url}/?fixedDice=true_  
  * i.e. localhost:3000/?fixedDice=true
  * i.e. http://capstone-settlers.herokuapp.com/?fixedDice=true

Dice rolls are derived from the turn number.  The first turn after setup is turn 3 so the result of turn 3 dice roll is 8 which is worked out as __dice1 = dice1Array[3]__ _where dice1Array = [1,2,3,4,5,6]_ and __dice2 = 4__

# 4 players game state

_{url}/?players=4_  
  * i.e. localhost:3000/?players=4
  * i.e. http://capstone-settlers.herokuapp.com/?players=4

players=4 sets max_players to 4 in game.js and the setupSequence to [0,1,2,3,3,2,1,0] in state_machine.js

# Skip setup phase

_{url}/?setup=skip_  
  * i.e. localhost:3000/?setup=skip
  * i.e. http://capstone-settlers.herokuapp.com/?setup=skip

Lets testers skip the setup phase and have settlements setup with roads (can combine with players=4)

# Combining parameters

Parameters can be combined such as {url}/?fixedDice=true&players=4&setup=skip