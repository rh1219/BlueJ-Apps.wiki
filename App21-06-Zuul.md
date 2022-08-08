# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)

My game is based in an old, abandoned mining facility. You must to go through the locations until you can find the key that can open the vault. Once you open the vault you win the game. If you don't find the key before you run out of time you lose the game.

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
![](https://github.com/rh1219/BlueJ-Apps/blob/master/app216-zuul/images/Game%20Rooms.PNG)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game.  
This can be reversed engineered or created from scratch before coding is completed.* 

![](https://github.com/rh1219/BlueJ-Apps/blob/master/app216-zuul/images/diagram1.PNG)

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App21-06%20Classes.jpg)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Outside  | "Go South" from outside | Enter miner's building | Enter miner's building | |    
| 02 | North from Outside | "Go West" from outside | Enter Campsite | Enter campsite | |    
| 03 | South from Office | "Go South" from office| Enter vault | Enter vault | |
| 04 | North from Cave Entrance | "Go North" from cave entrance | Enter cave entrance | Enter cave entrance | |
| 05 | East from Cave Entrance | "Go East" cave entrance | Enter underground lake | Enter underground lake | |
| 06 | East from Miner's Building | "Go East" from miner's building | Enter office | Enter office | |
| 07 | Wrong Direction | "Go North" from outside| No exit message | No exit message | |
| 08 | Wrong Direction | "Go to vault"| Incorrect direction message | Incorrect direction message | |
| 09 | Wrong Direction | "Go S" from outside| Incorrect direction message | Incorrect direction message | |
| 10 | The player can pick up the key | "Take key" from underground lake | Key is placed in inventory | Error | |
| 11 | The player can pick up the flashlight | "Take flashlight" from campsite | Flashlight is placed in inventory | Error | |
| 12 | The player can use the key | "Use key" in vault | Vault opens | Error | |
| 13 | The player can use the flashlight | "Use flashlight" in mining area | Player can see in the mining area | Error | |
| 14 | The player can use the snorkel | "Use snorkel" in underground lake | Player can enter lake | Error | |
| 15 | Game ends after 20 minutes if you don't win | Player inputs "help" | Game outputs "Game over, you have lost!" | Error | |
| 16 | Game gives an option to try again | Player inputs "try again" | Game restarts | Error | |
| 17 | Game ends after you open the vault | Player uses key in vault | Game outputs "You have found the treasure, well done!" | Error | |
| 18 | Player can view inventory | Player inputs "inventory" | Game outputs items in inventory | Error | |
| 19 | Player can choose to restart game | Player inputs "restart game" | Game restarts | Error | |
| 20 | Player can exit game | Player inputs "exit game" | Application ends | Error | |
                
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Losing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 5 issues and a total of 10 issues*

## Application Evaluation (10 Marks for 5 improvements)

I could add more rooms, this would extend the time the game can be played for.

I could add more items that are available to pick up, this can improve the gaming experience and help players beat the game easier.

I could add enemies to the game, this would add a level of difficulty to the game which would make gameplay last longer.

I could add NPCs to the game, this adds more story to the game also making gameplay last longer.

I could add puzzles to the game, this also adds a level of difficulty to the game.