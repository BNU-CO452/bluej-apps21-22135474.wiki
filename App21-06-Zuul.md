# App21-06: Zuul Game - Console Application

## Description (10 Marks)
*The student should replace description below with a full description of their specific game, including how the game can be won or lost*     
*The student should replace the general user requirements with a full set of specific user requirements of their specific game* 

The game is called the preditor and the goal of the game is to get outside of the building before getting killed and losing the game to the preditor, The game consists of 8 rooms where the user can go between each room, there will be a different item that the user can pick and used to try and escape the building to get the win, in the game you have to pick up specific items and if you don't get those items before you finish the game that's how you lose as you don't have enough protection or strength to be able to beat the preditor.

Rooms:
Classroom,
hallway,
preditor,
study area,
Staircase,
Libary,
Hallway, 
Groundfloor, 
Outside 

Items:
Torch,
Foam Battle Axe,
Pen,
Coat,
Notepad,
Dojigiri Katana,
Diary,
Rusty Key,
Heavy Coat,
Bugatti La Voiture Noire

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)

## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Example Zuul Locations
*Replaced by a simple diagram showing how all the locations connect*

*![](https://github.com/BNU-CO452/bluej-apps21-22135474/blob/master/Predator/Test/Screenshot%202022-01-15%20221101.png)*

## Software Design

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-22135474/blob/master/Predator/Test/Screenshot%202022-01-24%20132255.png)  

### UML Class Diagram (20 marks for 10 classes)
The student should replace this class diagram with a class diagram of their completed game

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-22135474/blob/master/Predator/Test/unknown.png) 

## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Forwards from starting | move forward | Enter hallway | hallway entered  | User entered hallway |    
| 02 | Search at starting | find items | items picked up | items picked up | Correct items picked up  |    
| 03 | Backwards from Hallway | move backwards | back to start | back at start  | Back to start room | 
| 04 | Search at Hallway | find items | items picked up | items picked up | correct items picked up |    
| 05 | Forwards from hallway | move right | enter study area | entered study | User entered Study |  
| 06 | Backwards from study area | go back | back to hallway | back at hallway  | Back to hallway | 
| 07 | Search at study area | search items | items picked up | Items picked up | Correct items picked up | 
| 08 | Forward from study area | go right | enter staircase | Entered staircase | User entered staircase | 
| 09 | Backwards from staircase | go backwards | back to study area | Back to study  | back to study | 
| 10 | Search at staircase | pickup items | items picked up | items picked up | correct items picked up |   
| 11 | Forwards at staircase | go down and left | enter Libary | entered Libary | User entered library |  
| 12 | Backwards at library | turn backwards | back to staircase | Back at staircase | back to staircase | 
| 13 | Search at library | pickup items | items picked up | items picked up | correct items picked up |    
| 14 | Forwards at library | go left | enter hallway | hallway entered  | User entered hallway entered | 
| 15 | Backwards at hallway | go back | back to library | back to library  | back to library  | 
| 16 | Search at hallway | pickup items | items picked up | items picked up | correct items picked up | 
| 17 | Forwards at hallway | move left | enter ground floor | entered ground floor | User entered ground floor |    
| 18 | Backwards at Ground Floor | move back | back to hallway | Back at hallway | back to hallway | 
| 19 | Search at Ground Floor | pickup items | items picked up | items picked up | correct items picked up | 
| 20 | Forwards at Ground Floor | game won escaped preditor | enter outside game won | outside game won | Game won and user left the building  |   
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

[Transcript](https://github.com/BNU-CO452/bluej-apps21-22135474/commit/434a7ad5da9e24940be369565da3dae8edbdd184)


## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

Stefan:
1. Wrong java package
2. Issue with preditor doing damage 
3. Protection stat wasn't adding health   

Mo:
1. issue with installing IntelliJ 
2. Error picking up items 
3. Experience with the programming Language 

Ben:
1. Version differences with missing features  
2. Health was set to high 
3. issue with going between room's

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with a list of at least 5 ways the game can be improved or extended.*

Stefan:
1. Adding a time-based element
2. The game could have more items 

Mo:
1. Adding more rooms to the map 
2. Having an alternate way to flee from the predator/multiple ending 

Ben:
1. Could build the game in an engine with 3d models bringing it to 3d 
2. Could add a health bar for preditor meaning could be a way to kill it rather than just running