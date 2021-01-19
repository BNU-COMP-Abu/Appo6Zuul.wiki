## Welcome to App 06. The Zuul Game.
## Introduction
This wiki page will outline all aspects of our version of the Zuul Game. Both of us will be working through the many issues that may arise and make sure to maintain and outline each update/changes that are made. This project is from a game called The Zuul Game which is a game from around 1975. We have been tasked to use and apply our coding knowledge to re create this game in a team with some requirements that are listed clearly in this wiki. We have tried to keep the game original but there are also some of our own modern twists in it.

*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)
You start with 100% health outside the Bucks New Uni Office but on entry to a room you will lose 1% of your health and every move is counted. There are 12 rooms to explore and each room is completely different from the other. The main objective of the game is to Find BORIS! IF FOUND you win :) but there are also other ways in which you can win. On your journey you will come in contact with many different items depending on the route that you take, some items may be worth 10,20 or 50 points. All you have to do is find multiple items and reach 100 points to win but there is also a catch! If you reach 0% health before finding BORIS or any of the items..... you lose :(
   
This game is based on the classic console-based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose, your game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two, and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognized command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*This is our UML Case Diagram that we have created using Visual Paradigm* 

![Use Case Diagram](https://github.com/BNU-COMP-Abu/Appo6Zuul/blob/main/BlueJ-App06/Use%20Case%20Diagram.vpp) 
### UML Class Diagram (20 marks for 10 classes)   
*This is our Classes diagram that shows all of our classes on Blue J*

![Basic Class Design](https://github.com/BNU-COMP-Abu/Appo6Zuul/blob/main/BlueJ-App06/Appo6.jpg) 
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must produce at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | East from Outside  | "go east" | "You are in the theatre, you have missed the movies go to bed now!" | Entered the theatre | WORKED |    
| 02 | West from Theatre | "go west" | "You are outside the University entrance, your here but your late..." | Back in front of Uni| WORKED| 
| 03 | South from Main Entrance | "go south"| "You are now in a Computing Lab, stop playing games and learn something" | entered the Computing Lab | WORKED|      
| 04 | North from Computing Lab | "go North" |"You are outside the University entrance, your here but your late..." | In front of Campus |WORKED |    
| 05 | northEast from Uni Entrance | "go northEast" | " You are now in parliament, Boris is not here try harder!. | In Parliament | WORKED |   
| 06 | left from Parliament | "go left" | " You are in the gym, there is a boxing ring, learn to punch and come back please..." | In the Boxing Gym | WORKED |   
| 07 | fireExit from Boxing Gym | "go fireExit" |"You are now at the back door of the gym and there is a drunkie" | fire exit of the gym |WORKED |  
| 08 |inside from fireExit | "go inside" |" You are in the gym, there is a boxing ring, learn to punch and come back please..." | in the Boxing Gym | WORKED |   
| 09 | south from boxing gym | "go south"| "You are outside the University entrance, your here but your late..." | Main Entrance | WORKED|   
| 10 | northwest from Uni Entrance | "go northwest" |"You are now in the kitchen, Well done you cooked chicken" | in the kitchen |WORKED |  
| 11 | inside uni from Main Entrance | "go insideUni" |"Your are now at reception, they cannot answer any questions at this time" | inside uni |WORKED | 
| 12 |  |  | |  |WORKED |   
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Losing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-COMP-Abu/Appo6Zuul/blob/main/BlueJ-App06/testing.png)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues. **These issues are also available to see on the Github Issues section***
1. Problems with pulling data and cloning the creator's repository (Z)
2. Issues with creating new rooms that led to another location (A)
3. Coder updated their git but team member's work was not 100% copied (Z)
4. Classes were not linked in the diagram but were linked via code (Z)
5. Issues with code to pick up items - syntax error (A)
6. Could not get initial base code game to start (A)
7. 

## Application Evaluation (10 Marks for 5 improvements)
1. Running 2 players at once - both from different teams
2. Game would work better for creators if software updated clearly and accurately every time.
3. If there were possibilities for levels then the game would be more complicated and enjoyable to play
4. Another extension that would be effective is if a player was able to go from 1 map to another map to complete a task.
5. Command words would be easier if the word "go" wasn't required to make a move, instead of writing "go east" writing "east" would be much easier and effective.
6. An improvement on our game could be on opening of the game by a player they are greeted and handed a set of instructions and something along the lines of a difficulty level.
7. 