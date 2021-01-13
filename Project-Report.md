# Project Report
## Table of Contents
1. LR  
1.1 Introduction  
1.2 Game Engines  
1.3 Choosing The Right Game Engine  
1.4 Turn-Based Games  
1.5 Conclusion  
2. SRS  
2.1 Introduction  
&emsp;2.1.1 Purpose  
&emsp;2.1.2 Scope of Project  
&emsp;2.1.3 Definitions, Acronyms and Abbrevations
&emsp;2.1.4 Overview  
2.2 Overall Description  
&emsp;2.2.1 Product Perpective 
&emsp;2.2.2 Memory Constraints  
&emsp;2.2.3 Operations  
&emsp;2.2.4 Product Functions  
&emsp;2.2.5 User Characteristics  
&emsp;2.2.6 Constariants  
&emsp;2.2.7 Assumptions and Dependencies  
2.3 Specific Requierements  
&emsp;2.3.1 External Interface Requirements  
&emsp;&emsp;2.3.1.1 User Interfaces  
&emsp;&emsp;2.3.1.2 Hardware Interfaces  
&emsp;&emsp;2.3.1.3 Software Interfaces  
&emsp;&emsp;2.3.1.4 Communication Interfaces  
&emsp;&emsp;2.3.1.5 Performance Reqiurements  
&emsp;2.3.2 Software System Attributes  
&emsp;&emsp;2.3.2.1 Portability
&emsp;&emsp;2.3.2.2 Performance  
&emsp;&emsp;2.3.2.3 Usability  
&emsp;&emsp;2.3.2.4 Safety Requirements  
3. SDD
3.1 Introduction  
&emsp;3.1.1 Scope  
&emsp;3.1.2 Purpose  
&emsp;3.1.3 Definitions, Acronyms and Abbrevations  
&emsp;3.1.4 Motivation  
&emsp;3.1.5 Overview  
3.2 Design Overview  
&emsp;3.2.1 System Design Approach  
&emsp;3.2.2 Used Tools  
&emsp;3.2.3 Architecture Design of Simulation 
&emsp;&emsp;3.2.3.1 Class Diagram  
&emsp;&emsp;3.2.3.2 Activity Diagram
&emsp;3.2.4 Play Menu  
3.4 Use Case Realizations  
&emsp;3.4.1 Brief Description of Figure  
&emsp;3.4.2 Graphical User Interface (GUI)  
&emsp;3.4.3 Data Source  
&emsp;3.4.4 User  
3.5 Environment  
## 1.1 Introduction  
The turn-based strategy game is a strategy game that players play in turn (usually a sort of war game, especially a strategic-level war game). Before computer games came out, people were able to play turn-based games such as chess and checkers on board. This trend continued with games such as battleship and monopoly after computer games came out, and these games are now being played on computers. This is different from real-time strategy in which all players play at the same time, just like chess, players can think for a certain amount of time before making their moves. While turn-based games prefer more strategic and transparent play, it can be a bit boring for players who are used to action-oriented games. The moves made in turn-based games can cause trade-offs and thus the game can go to different stages.  
## 1.2 Game Engines  
The game engine ensures game originators withal the obligatory characteristics to construct games rapidly, influentially, and yieldingly. Game engines are too momentous for developing video games and muster numerous primaries structs. It is kind of a spine for game development.  
## 1.3 Choosing the Right Game Engine  
For a game developer, this part is the most crucial decision. Game engine choice is able to repulse the standard of the game advanced or back in whichever facet. The most important familiar game engines own their own ways and characteristics. There are any inquiries and responses your necessity to do your selection any of them the size of your squad, your warrant on the game engine, the structure of your project, your license the estimates, your choice of many details, such as 2D, 3D, mobile, console, and PC.  
#### Some Popular Game Engines:
* Unity
* Euphoria
* Blender
* MonoGame/XNA
* Unreal Engine

## Why Unity 3D?
Unity 3D is accepted as one of the best game engines. The interface of the game engine includes more means and specifications compared to others. Unity game engine supports the Web player and Google native platforms alongside PC, MAC, Linux, Android, iOS, Windows phone, Xbox. The most important reason we have selected Unity is that it provides many components as advanced shader software, physical engine, animation engine, occlusion culling freely.

## Turn-Based Games
#### How does it work?

In a turn-based game, the flow of the game is divided into sections called turns, moves or games. Players in turn-based games have time to think before or during the game, which can lead to better choices. When each player's turn ends, this round ends and rights pass to other players. Each player tries to win by completing the game within the specified rules.

#### Popular Turn-Based Strategy Games for Android Platform
We started playing strategy games long before we had computers. In human history, turn-based strategy is one of the oldest game types. The introduction of Android has changed the entire scenario of strategy games, but these turn-based strategy games for Android require careful planning and patience. Generally, turn-based strategy games are much longer. The basic purpose of the game is to let the player feel the real power when completing the goal. In these types of games, players tend to focus more on grand strategies. The turn-based strategy game has a rich story and the game speed is faster.

* UniWar
* Clash of Clans (Real Time Online Turn-Based Strategy Game)
* The Battle of Polytopia

## Conclusion
The game engines contain the necessary materials for game developers. Game engines are the skeleton of the game. The software you need is supported by game engines. This software connects to scenes, color, sound, physics, and animation. Today's modern game engines provide realistic graphics. Game engine selection can push the quality of the game forward or backward in any aspect. All known game engines have their own methods and features. We will design and develop the game via Unity.  
## 2. SRS  
## 2.1 Introduction  
The subsequent subdivisions are a conspectus of the overall Software Requirements Specification (SRS) document. The subsequent subdivisions are a conspectus of the overall Software Requirements Specification (SRS) document.
### 2.1.1 Purpose  
This document contains a software requirement specification for the Turn-Based RPG Mobile Strategy Game project which will be run on Android, iOS. The master aim of this testimonial is to grant elaborated knowledge regarding the functionalities, limitations, and software requirements of the project. The goal of this document is defining the game project what is named -GAME NAME-. The leading objective of the project is to develop a superior standard Turn-Based RPG Strategy game, which available on Android, iOS platforms. The game has one multiplayer mode.
### 2.1.2 Scope of Project
-GAME NAME- is a turn-based RPG mobile strategy game available on Android and iOS platforms. The scope of this project is to create a high-quality game that consists of multiplayer game modes, which are controlled on a touchscreen. -GAME NAME- includes many features where the objectives of gameplay include characters armed with primitive weapons such as swords, maces, arrows, horsemen, and other weapons, trying to beat characters controlled by opposing players. There are plenty of kinds of layouts in this game in which every layout has its own diversity of hassle, and game themes such as sunlit, snowy, and rainy, etc. Players are trying to beat rivals by handling the in-game characters while clashing. There are withal numerous obstructions in the dissimilar layouts, each layout has its own and specialized hurdle such as rocks (for hiding) and swamps (if the character sink into it will die) be possible has in jungle-themed layout. Since the number of rounds enhancement playing time and event, the player with which lose all characters loses the game. The rivaleries intend to connect to the same layout and play at the in-rem time and server so that they complete each other.
### 2.1.3 Definitions, Acronyms and Abbreviations
<table role="table">
<thead>
<tr>
<th>Term</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>SRS</td>
<td>Software Requirements Specification</td>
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
<td>Multiplayer</td>
<td>More than one person can play in the same game environment at the same time</td>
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

### 2.1.4 Overview
This document has 3 main parts. The first portion, “Introduction” usually clarifies the primary aim, content, and definitions, Acronyms, and Abbreviations of this project. The second portion, “Overall Description” demonstrates the tract surrounding and all-duty requirements on together use case diagrams. The third portion, “Specification of Requirements” has an overelaborate clarification of necessities, nonfunctional necessities with use cases and interfaces.
## 2.2 Overall Description
### 2.2.1 Product Perspective
-GAME NAME- is a smartphone that will be made in Unity Game Engine. The has an only a multiplayer mode. When the player launches the game, the main menu will be displayed. Players can select multiplayer, options, and exit. When the player selects multiplayer mode, it starts the game’s matching engine until the player matches with another player. After that, players will see the choosing character classes menu. Each player can choose only 4-character classes out of 8 main character classes. Each character class has different characteristics, characters are determined to complement each other, and players try to beat each other. The aim of the multiplayer mode is to win the game by determining a better strategy than the opponent.
### 2.2.2 Memory Constraints
Because of the Unity Game Engine, a lot of data will be used. The mobile devices should give at least 250 MB internal storage and 2 GB RAM.
### 2.2.3 Operations
Players will see some operations like tutorial, multiplayer, and countdown.

Tutorial: Most of the turn-based RPG games start with game tutorials. Game tutorial exercises can be a critical part of the game in sight, however again and again they become prominent for experienced players or overpowering for new players. We will provide players with information as they needed. We will design an interactive tutorial for the game.

Multiplayer mode: The type of game in which players interact with each other and play together and try to destroy each other.

Countdown: The competition of player against both player and time forces player even more and leads the player to different strategies. This can improve the player mindset.
### 2.2.4 Product Functions  
Play Multiplayer: In the multiplayer mode, players set critical strategies for each other.  
Tutorial: Explains how the game is played.  
Select Character Classes: Players create their strategies by choosing from different characters.  
Sound On/Off: Game sounds can be turned off and on.  
Credits: Every role in the production of the game.    
Exit: Player can quit the game.  
### 2.2.5 User Characteristics
### 2.2.6 Constraints  
We are planning to get going our product on mobile devices compatible with Android and iOS. We aim to support Android 5.0+ and at least iOS 9. Multiplayer way works on the internet over cellular or Wi-Fi connection.
### 2.2.7 Assumptions and Dependencies  
The Unity game engine intends to be our platform because this is where we make the game and transfer it to mobile devices.
## 2.3 Specific Requirements
### 2.3.1 External Interface Requirements
#### 2.3.1.1 User Interfaces  
The game has a GUI it can be run on iOS and Android devices.  
#### 2.3.1.2 Hardware Interfaces  
The game want, iOS, and Android phone or iPadOS and Android tablet for running the game. The constituents inscribed in this project will be used.  
* iOS Phones or iPadOS iPads
* Android Phones or Androids Tablets
#### 2.3.1.3 Software Interfaces  
Onwards this game is developed for mobile devices, the devices should run on iOS, iPadOS, and Android are the most important requirements. Unity is used for building the user interface and staging in-game vitalizations. -GAME NAME- will use the Unity game engine for controlling object impacting and mutual effects.
#### 2.3.1.4 Communication Interfaces   
Playing the game on iOS, iPadOs, and Android needs an internet connection wireless or cellular to provide a linkage among devices.
#### 2.3.1.5 Performance Requirements  
The frame rate of the game must be 60 per second at least. We anticipate ping inasmuch as the game will be multiplayer but if the players choose the server which is near them the ping will not increase. If the user playing on a phone or tablet user should have at least iOS 9, iPadOS 9, Android 5, and 64-bits architecture processor.
### 2.3.2 Software System Attributes
#### 2.3.2.1 Portability
* The game will be contrived in a genre to running on iOS, iPadOS, and Android operating system, The current OS must be 9 at least for the Apple environments for Android must be 5 at least.
* They will be developed in 64-bit CPU architecture.
* The many devices on the market can run the game.
#### 2.3.2.2 Performance
* The game should give the frame rate at least 60 frames per second.
* Objects must be rendered during they get into the sight of players.
* The specific animations of layouts should be played when the player sees the object.
* The quality of detail of objects must be changed with respect to the distance between the object and the participant, and the mobile device's hardware.
#### 2.3.2.3 Usability
* The game should be playable for every person who able to use mobile devices.
* The game must have good quality, aesthetic design to compete with its opponents, and plenty of characters.
* The application must be easy to install, play.
* While the player in the pause menu, the game must give appropriate audio and visual feedback.
#### 2.3.2.4 Safety Requirements  
The user should be mindful of the cinematics and light effects that may cause photosynthetic epilepsy. Phone screens close the user, it may cause eye damage if used long.