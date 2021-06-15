# System Design Document
## [Click here to download System Design Document](https://drive.google.com/file/d/1uVYE7rheYqS5luScRkCNTjTp4m5GfZbr/view?usp=sharing)
## Table of Contents
1 Introduction  
1.1 Scope  
1.2 Purpose  
1.3 Definitions, Acronyms, and Abbreviations  
1.4 Motivation
<br>1.5 Overview  
2 Design Overview  
2.1 System Design Approach  
2.2 Used Tools  
2.3 Architecture Design of Simulation  
&emsp;2.3.1 Class Diagram  
&emsp;2.3.2 Activity Diagram  
&emsp;2.3.3 Play Menu  
&emsp;2.3.4 Options Menu  
3 Use Case Realizations  
3.1 Brief Description of Figure  
&emsp;3.1.1 Graphical User InterFace (GUI)   
&emsp;3.1.2 Data Source  
&emsp;3.1.3 User  
4 Environment
## 1 Introduction
The Software Design Document contains instructions about how the software should be bodied. Elaborations of the system contain some graphical demonstrations like class diagrams, use case models, etc. This document aims to conduct a scheme that can be with ease understood by any relevant user heading this paper.
### 1.1 Scope  
Sketched on the areas of map and objects in it,Clash of Honor aims to develop a computer game by Unity and Mixamo for graphics.In the Software Design Document, all constituents and planning of the system are clarified for each model. This documentation can be used as a guide for implementation.
### 1.2 Purpose  
The theme of Clash of Honor provides experience based on RPG games and some types of a turn-based game. The goal of this document is leading to users throughout the development phase of the Clash of Honor the other objective is to identify the software system designed to fulfill the requirements of the Software Requirements Specifications document.
### 1.3 Definitions, Acronyms and Abbreviations
<table role="table">
<thead>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>SDD</td>
<td>Software Design Document</td>
</tr>
<tr>
<td>Player / User</td>
<td>The person who plays the game.</td>
</tr>
<tr>
<td>Unity 3D</td>
<td>A cross-platform game engine developed by Unity Technologies.</td>
</tr>
<tr>
<td>Single Player</td>
<td>One person can play in the  game environment</td>
</tr>
<tr>
<td>Game Engine</td>
<td>Software framework designed for the development of video games.</td>
</tr>
<tr>
<td>iOS</td>
<td>iPhone Operating System which is used by Apple’s phones</td>
</tr>
<tr>
<td>Android</td>
<td>The operating system developed by Google is used by Samsung, Huawei, Xiaomi, etc. phone brands</td>
</tr>
</tbody>
</table>  
  
### 1.4 Motivation
We are students in the senior year of the computer engineering department and we are interested in the game. As a crew, our aim in this project to make a turn-based RPG game. We intention to it run on smartphones and tablets. We also use unity and mixamo. We need to use C# programming language for unity.
### 1.5 Overview
This part ensures to us that get knowledge regarding the substances of the rest of the document as follows: First, Part 1 acquaints us to get common information about The Software Design Document and grants information about how the software is bodied. Secondly, Part 2 describes the problems and shows the elaborations of the construction of protection alongside class architecture. Thirdly, Part 3 symbolizes and clarifies the use-case diagram of the system that is designed with situations in the SRS document. Finally, Part 4 provides information about how we do modeling and mentions which modeling we used.
## 2 Design Overview
### 2.1 System Design Approach  
In our game project, we decided to use SCRUM to build a successful project plan. SCRUM is used to administrate complicated software processes. It ensures us to succeed in the aim with regular feedback and planning. In this sense, it has a need-oriented and elastic structure. Since it is shaped according to the needs of the game, it also provides us with structuring according to the feedback. Our communication and teamwork are important. In this way, we have online meetings every week, and with those meetings, we improve ourselves to get fewer errors and more efficiency from our project. Thus, it motivates our project team to make continuous improvements by resolving the problems that arise.
### 2.2 Used Tools  
Our game will be developed with Unity. Our game will be released on Android, iOS, and iPadOS platforms. We will develop our game mostly with C# programming language.
### 2.3 Architecture Design of Simulation
Players will see “Single player”, “Options”, “Credits”, “Tutorial”, “Scoreboard” operations in the game.
### 2.3.1 Class Diagram
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/ClassDiagram.png" alt="Class_Diagram"><br>
### 2.3.2 Activity Diagram
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Activity_Last.png" alt="Activity_Diagram"><br>
Figure 2 shows how we created the game scenario as an activity diagram. The player enters the game, sees the character class selection screen. If the player tries to move to the next stage without selecting character classes, he/she sees the character class selection screen again. After the player has chosen the character classes, he/she must select the map. Then game starts.
### 2.3.3 Play Menu  
**Summary:** This game system is used by players. The players can select character classes and the map.  
**Actor:** Player  
**Precondition:** Player must launch the game  
  
BASIC SEQUENCE:  
1. The player clicks on the “Singleplayer Mode” button.
2. The player can choose character classes.
3. The player can choose the map.
4. The player can return to the game’s main menu before clicks the “Ready” button.  
**Exception:**  

**Post Conditions:** None  
**Priority:** High
### 2.3.4 Options Menu  
**Summary:** The player can take a break for 1-minute during the match. Then continue or exit the game. Also, the player can change sound settings.  
**Actor:** Player  
**Preconditions:** The user must start the game
1. The user can take a 1-minute break in the game by selecting the options menu.
2. The user can continue the game by selecting the return button from the options menu.
3. The user can change the volume of sound by selecting the options menu.
4. The user can quit the game by selecting the exit button from the options menu.  
**Exception:**  
-None.  
**Post Conditions:** None  
**Priority:** Medium
## 3 Use Case Realizations
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Use%20Case%20Realizations.png" alt="Use_Case_Realizations"><br>  
### 3.1 Brief Description of Figure  
The figure shows the Clash of Honor with its information. The system we designed is shown in the diagram above. The system consists of 3 main topics and their sub-topics.
#### 3.1.1 Graphical User Interface (GUI)  
GUI module shows the common design of the system. It controls and manages the interaction of users. Main Menu is only one sub-module of the system. Main Menu has five submodules. These are iPlay single player, options, iQuit, Tutorial, and Credits. iPlay single player model has an elections module. That has some submodules. These are Select Map, Select Characters. Finally, the Main Menu guides the user in the system.
#### 3.1.2 Data Source   
The data source module includes the data that the system receives from server to use in the system. This has Clash of Honor Data.
#### 3.1.3 User  
The user module is listed according to what the user can do. Users could get information regarding the game and the system.
## 4 Environment  
In our game project, we will use Mixamo, Unity Engine tools, and the Unity Asset Store. We will get characters and their animations from Mixamo. We will use Particle System that is a Unity Engine tool for creating effects to increase the feeling of gameplay. We will also get the environment designs from the asset store. These ready-made models we will buy will speed up our development of the project. The most important details when choosing these models are that the game is suitable for the era and high poly.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/characters.jpg" alt="Character"><img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/map2.png" alt="Map2"><br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/ChessBoardMAP.jpg" alt="Map2"><br>