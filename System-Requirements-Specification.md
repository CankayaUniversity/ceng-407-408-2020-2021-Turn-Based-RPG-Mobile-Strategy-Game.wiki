# System Requirements Specification
## Table of Contents
1. Introduction  
1.1 Purpose  
1.2 Scope of Project  
1.3 Definitions, Acronyms and Abbreviations  
1.4 Overview  
2. Overall Description  
2.1 Product Perspective  
2.2 Memory Constraint  
2.3 Operations  
2.4 Product Function   
2.5 User Characteristics  
2.6 Constraints  
2.7 Assumptions and Dependencies  
3. Specific Requirements  
3.1 External Interface Requirements  
&emsp;3.1.1 User Interfaces  
&emsp;3.1.2 Hardware Interfaces  
&emsp;3.1.3 Software Interfaces  
&emsp;3.1.4 Communication Interfaces  
&emsp;3.1.5 Performance Requirements  
3.2 Software System Attributes  
&emsp;3.2.1 Portability  
&emsp;3.2.2 Performance  
&emsp;3.2.3 Usability  
&emsp;3.2.4 Safety Requirements
## 1 Introduction  
The subsequent subdivisions are a conspectus of the overall Software Requirements Specification (SRS) document. The subsequent subdivisions are a conspectus of the overall Software Requirements Specification (SRS) document.
### 1.1 Purpose  
This document contains a software requirement specification for the Turn-Based RPG Mobile Strategy Game project which will be run on Android, iOS. The master aim of this testimonial is to grant elaborated knowledge regarding the functionalities, limitations, and software requirements of the project. The goal of this document is defining the game project what is named Clash of Honor. The leading objective of the project is to develop a superior standard Turn-Based RPG Strategy game, which available on Android, iOS platforms. The game has one singleplayer mode.
### 1.2 Scope of Project
Clash of Honor is a turn-based RPG mobile strategy game available on Android and iOS platforms. The scope of this project is to create a high-quality game that consists of singleplayer game mode, which are controlled on a touchscreen. Clash of Honor includes many features where the objectives of gameplay include characters armed with primitive weapons such as swords, maces, arrows, horsemen, and other weapons, trying to beat characters controlled by opposing players. There are plenty of kinds of layouts in this game in which every layout has its own diversity of hassle, and game themes such as sunlit, snowy, and rainy, etc. Players are trying to beat rivals by handling the in-game characters while clashing. There are withal numerous obstructions in the dissimilar layouts, each layout has its own and specialized hurdle such as rocks (for hiding) and swamps (if the character sink into it will die) be possible has in jungle-themed layout. Since the number of rounds enhancement playing time and event, the player with which lose all characters loses the game. The rivaleries intend to connect to the same layout and play at the in-rem time and server so that they complete each other.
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
<td>SRS</td>
<td>Software Requirements Specification</td>
</tr>
<tr>
<td>Player / User</td>
<td>The person who plays the game.</td>
</tr>
<tr>
<td>Unity 3D</td>
<td>A game engine developed by Unity Technologies.</td>
</tr>
<tr>
<td>Singleplayer</td>
<td>One person can play in the same game environment at the same time</td>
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

### 1.4 Overview
This document has 3 main parts. The first portion, “Introduction” usually clarifies the primary aim, content, and definitions, Acronyms, and Abbreviations of this project. The second portion, “Overall Description” demonstrates the tract surrounding and all-duty requirements on together use case diagrams. The third portion, “Specification of Requirements” has an overelaborate clarification of necessities, nonfunctional necessities with use cases and interfaces.
## 2 Overall Description
### 2.1 Product Perspective
Clash of Honor is a smartphone that will be made in Unity Game Engine. The has an only a singleplayer mode. When the player launches the game, the main menu will be displayed. Players can select singleplayer, options, and exit. When the player selects singleplayer mode, players will see the choosing character classes menu. Each player can choose only 4-character classes out of 8 main character classes. Each character class has different characteristics, characters are determined to complement each other, and players try to beat enemy. The aim of the singleplayer mode is to win the game by determining a better strategy than the opponent.
### 2.2 Memory Constraints
Because of the Unity Game Engine, a lot of data will be used. The mobile devices should give at least 250 MB internal storage and 2 GB RAM.
### 2.3 Operations
Players will see some operations like tutorial, singleplayer, and countdown.

Tutorial: Most of the turn-based RPG games start with game tutorials. Game tutorial exercises can be a critical part of the game in sight, however again and again they become prominent for experienced players or overpowering for new players. We will provide players with information as they needed. We will design an interactive tutorial for the game.

Singleplayer mode: The type of game in which players interact with NPC and play together and try to destroy each other.

Countdown: The competition of player against both player and time forces player even more and leads the player to different strategies. This can improve the player mindset.
### 2.4 Product Functions<br> 
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim1.png" width="253" height="126"><br>  
Play Singleplayer: In the singleplayer mode, players set critical strategies for enemy.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim2.png"><br>
Tutorial: Explains how the game is played.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim3.png"><br>  
Select Character Classes: Players create their strategies by choosing from different characters.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim4.png"><br>  
Sound On/Off: Game sounds can be turned off and on.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim5.png"><br>  
Credits: Every role in the production of the game.<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2020-2021-Turn-Based-RPG-Mobile-Strategy-Game/blob/main/Resim6.png"><br>      
Exit: Player can quit the game.<br>  
### 2.5 User Characteristics
The player must be acquainted with iOS, and Android platforms. Players also ought to comprehend to recognize English.
### 2.6 Constraints  
We are planning to get going our product on mobile devices compatible with Android and iOS. We aim to support Android 5.0+ and at least iOS 9. Singleplayer way works without internet.
### 2.7 Assumptions and Dependencies  
The Unity game engine intends to be our platform because this is where we make the game and transfer it to mobile devices.
## 3 Specific Requirements
### 3.1 External Interface Requirements
#### 3.1.1 User Interfaces  
The game has a GUI it can be run on iOS and Android devices.  
#### 3.1.2 Hardware Interfaces  
The game want, iOS, and Android phone or iPadOS and Android tablet for running the game. The constituents inscribed in this project will be used.  
* iOS Phones or iPadOS iPads
* Android Phones or Androids Tablets
#### 3.1.3 Software Interfaces  
Onwards this game is developed for mobile devices, the devices should run on iOS, iPadOS, and Android are the most important requirements. Unity is used for building the user interface and staging in-game vitalizations. Clash of Honor will use the Unity game engine for controlling object impacting and mutual effects.
#### 3.1.4 Communication Interfaces   
Playing the game on iOS, iPadOs, and Android needs an internet connection wireless or cellular to provide a linkage among devices.
#### 3.1.5 Performance Requirements  
The frame rate of the game must be 60 per second at least. If the user playing on a phones or tablets user should have at least iOS 9, iPadOS 9, Android 5, and 64-bits architecture processor.
### 3.2 Software System Attributes
#### 3.2.1 Portability
* The game will be contrived in a genre to running on iOS, iPadOS, and Android operating system, The current OS must be 9 at least for the Apple environments for Android must be 5 at least.
* They will be developed in 64-bit CPU architecture.
* The many devices on the market can run the game.
#### 3.2.2 Performance
* The game should give the frame rate at least 60 frames per second.
* Objects must be rendered during they get into the sight of players.
* The specific animations of layouts should be played when the player sees the object.
* The quality of detail of objects must be changed with respect to the distance between the object and the participant, and the mobile device's hardware.
#### 3.2.3 Usability
* The game should be playable for every person who able to use mobile devices.
* The game must have good quality, aesthetic design to compete with its opponents, and plenty of characters.
* The application must be easy to install, play.
* While the player in the pause menu, the game must give appropriate audio and visual feedback.
#### 3.2.4 Safety Requirements  
The user should be mindful with the cinematics and light effects these may cause the photosynthetic epilepsy. Phone screens close the user, it may cause eye damage if used long.
