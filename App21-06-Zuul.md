# App21-06: Zuul Game - Console Application

## Description (10 Marks)
*The student should replace description below with a full description of their specific game, including how the game can be won or lost*     
*The student should replace the general user requirements with a full set of specific user requirements of their specific game* 
   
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
| 01 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 02 | West from Valley | "Go West" from valley | No exit message |  | |    
| 03 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 04 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 05 | West from Valley | "Go West" from valley | No exit message |  | |    
| 06 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 07 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 08 | West from Valley | "Go West" from valley | No exit message |  | |    
| 09 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 10 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 11 | West from Valley | "Go West" from valley | No exit message |  | |    
| 12 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 13 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 14 | West from Valley | "Go West" from valley | No exit message |  | |    
| 15 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 16 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 17 | West from Valley | "Go West" from valley | No exit message |  | |    
| 18 | Wrong Direction | "Go Home" from valley | Go where? message |  | |  
| 19 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 20 | West from Valley | "Go West" from valley | No exit message |  | |      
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