# Test Plan
## Table of Contents
1. Test Plan Identifier  
2 Introduction  
2.1 Version Control   
2.2 Overview  
2.3 Scope  
2.4 Terminology  
3. Features To Be Tested  
3.1 Graphical User Interface (GUI)  
&nbsp;3.1.1 Menu Page (MP)   
&nbsp;3.1.2 Game Page (GP)   
4. Features Not To Be Tested  
5. Item Pass/Fail Criteria  
5.1 Exit Criteria  
6 Environmental Needs  
7. Schedule  
8. Test Design Specifications  
8.1 Graphical User Interface (GUI)  
&nbsp;8.1.1 Subfeatures To Be Tested for User   
* &emsp;8.1.1.1 Play (GUI.PLY_BTN)   
* &emsp;8.1.1.2 Supporter (GUI.SUP_BTN)  
* &emsp;8.1.1.3 Goblin(GUI.GBLN_BTN)  
* &emsp;8.1.1.4 Assasin(GUI.ASS_BTN) 
* &emsp;8.1.1.5 Hawkeye(GUI.HAW_BTN)  
* &emsp;8.1.1.6 Healer (GUI.HEAL_BTN)  
* &emsp;8.1.1.7 Paladin (GUI.PAL_BTN) 
* &emsp;8.1.1.8 Mutant (GUI.MUT_BTN)  
* &emsp;8.1.1.9 Witch (GUI.WITCH_BTN)  
* &emsp;8.1.1.10 Ready(GUI.RDY_BTN)  
* &emsp;8.1.1.11 MAP 1 (GUI.MAP1_BTN) 
* &emsp;8.1.1.12 MAP 2(GUI.MAP2_BTN)  
* &emsp;8.1.1.13 Tutorial(GUI.TUT_BTN) 
* &emsp;8.1.1.14 Exit(GUI.EXT_BTN)  
* &emsp;8.1.1.15 Tutorial(GUI.TUT_BTN)    
* &emsp;8.1.1.16 Exit(GUI.EXT_BTN) 
* &emsp;8.1.1.17 (-> (GUI.YTOI_BTN) 
* &emsp;8.1.1.18 Sound On/Off  (GUI.MOF_BTN) 
* &emsp;8.1.1.19 Credits (GUI.CR_BTN) 
* &emsp;8.1.1.20 Scoreboard (SPM.SB_BTN)  
* &emsp;8.1.1.21 Resume (SPM.RES_BTN)
* &emsp;8.1.1.22 Return Main Menu(SPM.RMM_BTN) 
* &emsp;8.1.1.23 Move (SPM.MOVE_BTN) 
* &emsp;8.1.1.24 Attack (SPM.ATTCK_BTN)
* &emsp;8.1.1.25 Defence(SPM.DEF_BTN) 
 &nbsp;8.1.2 Subfeatures Not To Be Tested   
 &nbsp;8.1.3 Approach   
&nbsp;8.1.4 Item Pass/Fail Criteria   
&nbsp;8.1.5 Test Case   
&nbsp;8.1.6 Single Player   
&emsp;8.1.6.1 Subfeatures to be tested  
&emsp;8.1.6.2 Test Cases  
9. Detailed Test  
* 9.1 GUI.PLY_BTN  
* 9.2 GUI.SUP_BTN  
* 9.3 GUI.GBLN_BTN  
* 9.4 GUI.ASS_BTN 
* 9.5 GUI.HAW_BTN 
* 9.6 GUI.HEAL_BTN 
* 9.7 GUI.PAL_BTN 
* 9.8 GUI.MUT_BTN  
* 9.9 GUI.WITCH_BTN
* 9.10 GUI.MAP1_BTN  
* 9.11 GUI.MAP2_BTN  
* 9.12 GUI.SB_BTN  
* 9.13 GUI.TUT_BTN  
* 9.14 GUI.EXT_BTN  
* 9.15 GUI.MOF_BTN 
* 9.16 GUI.CR_BTN 
* 9.17 GUI. OPT_BTN 
* 9.18 GUI.SB _BTN
* 9.19 SPM.RES_BTN
* 9.20 SPM.RMM_BTN  
* 9.21 SPM.MOVE_BTN  
* 9.22 SPM.ATTCK_BTN  
* 9.23 SPM.DEF_BTN  
* 9.24 SPM.SB_BTN  

## 1. Test Plan Identifier
Ceng408.TP.2021
## 2. Introduction
### 2.1 Version Control
<table role="version_table">
<thead>
<tr>
<th>Version No</th>
<th>Description of Changes</th>
<th>Date</th>
</tr>
</thead>
<tbody>
<tr>
<td>1.1</td>
<td>Second Version</td>
<td>June 2021</td>
</tr>
</tbody>
</table>

### 2.2
Users of Clash of Honor indicated in SRS document will test the game. Buttons,characters and game system features will be tested.
### 2.3 Scope
Test plan, test cases and test design features will be reached in that document.
### 2.4 Definitions, Acronyms and Abbreviations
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
<td>SRS</td>
<td>Software Requirement Specification</td>
</tr>
<tr>
<td>GUI</td>
<td>Graphical User Interface</td>
</tr>
<tr>
<td>MP</td>
<td>Menu Page</td>
</tr>
<tr>
<td>GP</td>
<td>Game Page</td>
</tr>
<tr>
<td>CPU</td>
<td>Central Process Unit</td>
</tr>
<tr>
<td>IEE</td>
<td>Institute of Engineers and Everyone Else</td>
</tr>
<tr>
<td>(-></td>
<td>Resume button</td>
</tr>
</tbody>
</table>

## 3. Features To Be Tested
This section provides a list of all the main features to be tested and a brief explanation. A Test Design Specification for each major feature will be attached at the end of this document.
### 3.1 Graphical User Interface
Graphical User Interface parts used in this Project.Player will see menü with Tutorial, Single Player Mode,Sound On/Off,Credits and Exit. These parts also have some common parts. GUI includes testing of GUI components such as objects,character classes buttons, etc.
### 3.2 Menu Page (MP)
This section includes the test plan’s the Menu Page. In the Menu Page players choose the mode they want to play, also players can learn how to play the game, turn the game sound on and off, select the character, and finally exit the game. The testing of these buttons will be supposed from the participants. The testing of this requirement will make later in this document.
### 3.3 Game Page (GP)
This section contains the test plan’s the Game Page.In the Game Page player can select character classes, and the map. Player can take a break during the match. Then continue or exit the game. Also, the player can change sound settings. The testing of buttons,sounds,maps and character classes is expected.
## 4. Features Not To Be Tested
Every features which was mentioned in SRS will be contained in this test plan.
## 5. Features Pass/Fail Criteria
### 5.1 Exit Criteria
* 100% of the test cases are executed
* 90% of the test cases passed
* All High and Medium Priority test cases passed
## 6. Environmental Needs
Requirements for the test environment:
* The game will be contrived in a genre to running on iOS, iPadOS, and Android operating system, The current OS must be 9 at least for the Apple environments for Android must be 5 at least.
* They will be developed in 64-bit CPU architecture.
* The many devices on the market can run the game.
## 7. Schedule
<table role="table">
<thead>
<tr>
<th>Task</th>
<th>Total Time (Min)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Generate Test Plan</td>
<td>30 Minutes</td>
</tr>
<tr>
<td>Perform The Test</td>
<td>120 Minutes</td>
</tr>
<tr>
<td>Test Report</td>
<td>120 Minutes</td>
</tr>
<tr>
<td>Test Delivery</td>
<td>60 Minutes</td>
</tr>
<tr>
<td>Total Time</td>
<td>330 Minutes</td>
</tr>
</tbody>
</table>

## 8. Test Design Specifitaions
The Test Design Specification will be written for the following top-level functionality.
### 8.1 Subfeatures to be tested for User
#### 8.1.1 Graphical User Face (GUI)&Sıngle Player Mode(SPM)
##### 8.1.1.1 Play (GUI.PLY_BTN)
Player selects PLAY button to move on to game.
##### 8.1.1.2 Supporter (GUI.SUP_BTN)
Player can select the Supporter character type to click SUPPORTER button.
##### 8.1.1.3 Goblin(GUI.GBLN_BTN)
Player can select the Goblin character type to click Goblin button.
##### 8.1.1.4 Assasin(GUI.ASS_BTN)
Player can select the Assasin character type to click Assasin button.
##### 8.1.1.5 Hawkeye(GUI.HAW_BTN)
Player can select the Hawkeye character type to click Hawkeye button
##### 8.1.1.6 Healer (GUI.HEAL_BTN)
Player can select the Healer character type to click Healer button.
##### 8.1.1.7 Paladin (GUI.PAL_BTN)
Player can select the Paladin character type to click Paladin button.
##### 8.1.1.8 Mutant (GUI.MUT_BTN)
Player can select the Mutant character type to click Mutant button.
##### 8.1.1.9 Witch (GUI.WITCH_BTN)
Player can select the Witch character type to click Witch button.
##### 8.1.1.10 Ready(GUI.RDY_BTN)
Users can enter ready button to start the game.
##### 8.1.1.11 MAP 1 (GUI.MAP1_BTN)
Player can select to play map 1 between 2 maps.Then game starts.
##### 8.1.1.12 MAP 2(GUI.MAP2_BTN)
Player can select to play map 2 between 2 maps.Then game starts.
##### 8.1.1.13 Tutorial(GUI.TUT_BTN)
Player selects the Tutorial button and learns about the gameplay.
##### 8.1.1.14 Exit(GUI.EXT_BTN)
Player can close the game with clicking Return to Exit button.
##### 8.1.1.15  (-> (GUI.YTOI_BTN)
Player can continue game with selecting the (-> button.
##### 8.1.1.16 Sound On/Off (GUI.MOF_BTN)
Player selects the Sound On/Off button and turns the music off and on.
##### 8.1.1.17 Credits (GUI.CR_BTN)
Player will see every role in the production of the game.
##### 8.1.1.18 Options (GUI.OPT_BTN)
Player will see Sound ON/OFF AND BACK buttons in the SETTINGS button
##### 8.1.1.19 Scoreboard (SPM.SB_BTN)
Player can see scores in Scoreboard operation.
##### 8.1.1.20 Resume (SPM.RES_BTN)
Player can continue game with selecting Resume button.
##### 8.1.1.9 Return Main Menu(SPM.RMM_BTN)
Player can return to Main Menu.
##### 8.1.1.10 Move (SPM.MOVE_BTN)
Characters change positions on the map for battle.
##### 8.1.1.11 Attack (SPM.ATTCK_BTN)
Characters attack to opponent to win.
##### 8.1.1.12 Defence(SPM.DEF_BTN)
Characters goes into defender mode.
#### 8.1.2 Subfeatures Not To Be Tested
All the subfeatures is to be tested.
#### 8.1.3 Approach
This title has no subfeatures.
#### 8.1.4 Item Pass/Fail Criteria
There is no subfeatures to be tested for Item Pass/Fail Criteria.
#### 8.1.5 Test Cases
<table role="testCases_table">
<thead>
<tr>
<th>TC Case ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>GUI.PLY_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Select “Play” button.After clicking,character types will be displayed.</td>
</tr>
<tr>
<td>GUI.SUP_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects SUPPORTER character.</td>
</tr>
<tr>
<td>GUI.GBLN_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects GOBLIN character.</td>
</tr>
<tr>
<td>GUI.ASS_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects ASSASIN character.</td>
</tr>
<tr>
<td>GUI.HAW_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Players select HAWKEYE character.</td>
</tr>
<tr>
<td>GUI.HEAL_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects HEALER character.</td>
</tr>
<tr>
<td>GUI.PAL_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects PALADIN character.</td>
</tr>
<tr>
<td>GUI.MUT_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects MUTANT character.</td>
</tr>
<tr>
<td>GUI.WITCH_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Player selects WITCH character</td>
</tr>
<tr>
<td>GUI.CR_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Select “Credit” button to see roles in production of the game.</td>
</tr>
<tr>
<td>GUI.RDY_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Player can select ready button after they choose character types.</td>
</tr>
<tr>
<td>GUI.MAP1_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Select “MAP1” button to play in MAP1.</td>
</tr>
<tr>
<td>GUI.MAP2_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Select “MAP2” button to play in MAP2.</td>
</tr>
<tr>
<td>GUI.TUT_BTN</td>
<td>1.1.1</td>
<td>Medium</td>
<td> Player selects the Tutorial button and learn about gameplay.</td>
</tr>
<tr>
<td>GUI.EXT_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player can close the game.</td>
</tr>
<tr>
<td>GUI.MOF_BTN</td>
<td>1.1.1</td>
<td>Medium</td>
<td> Player can close/open the sound.</td>
</tr>
<tr>
<td>GUI.CR_BTN</td>
<td>1.1.1</td>
<td>Medium</td>
<td> Player can see every role in the production of the game.</td>
</tr>
<tr>
<td>GUI.OPT_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player will see Sound on/Off and Back buttons in Options menu.</td>
</tr>
</tbody>
</table>

#### 9.1.6 Single Player
##### 9.1.6.1 Subfeatures to be tested
###### 9.1.6.1.1 Explore Map (SP.EXM)
###### 9.1.6.1.2 Test Cases
<table role="single_table">
<thead>
<tr>
<th>TC Case ID</th>
<th>Requirements</th>
<th>Priority</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>SPM.RES_BTN </td>
<td>1.1.1</td>
<td>High</td>
<td>Player can continue game with selecting Resume button.</td>
</tr>
<tr>
<td>SPM.RMM_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Player can return to Main Menu.</td>
</tr>
<tr>
<td>SPM.MOVE_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Characters change positions on the map for battle.</td>
</tr>
<tr>
<td>SPM.ATTCK_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Characters attack to opponent to win.</td>
</tr>
<tr>
<td>SPM.DEF_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Characters goes into defender mode.</td>
</tr>
<tr>
<td>SPM.SB_BTN</td>
<td>1.1.1</td>
<td>High</td>
<td>Select “Scoreboard” button to see every scores you have.</td>
</tr>
</tbody>
</table>

## 9. Detailed Test Cases
### 9.1 GUI.PLY_BTN
TC ID           :       GUI.PLY_BTN<br>
Purpose         :       Select “Play” button.<br>
Requirements	:       1.1.1<br>
Priority	:       High<br>
Category	:       Acceptance<br>
Est. Time Needed:       1 minutes<br>
Dependency	:        The similation is executed.<br>
Setup           :       The similation need install.<br>
Procedure	:       [A01] 	Select “Play” button from main menu.<br> [V01]  Character Classes will be displayed<br>
Cleanup	        :       Exit.

### 9.2 GUI.SUP_BTN
TC ID : GUI.SUP_BTN<br>
Purpose	: Select “SUPPORTER” button.<br>
Requirements : 1.1.1<br>
Priority : High<br>
Category : Acceptance<br>
Est. Time Needed : 1 minutes<br>
Dependency : The similation is executed.<br>
Setup : The similation need install.<br>
Procedure : [A01] Select “Play" button from main menu.<br> [A02]Select “SUPPORTER” button.<br> [V01]  Character will be displayed.
Cleanup	: Exit.

### 9.3 GUI.GBLN_BTN
TC ID	:	GUI.GBLN_BTN<br>
Purpose	:	Select “GOBLIN” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02]Select “GOBLIN” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.4 GUI.ASS_BTN
TC ID	:	GUI.ASS_BTN<br>
Purpose	:	Select “ASSASIN” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02]Select “ASSASIN” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.5 GUI.HAW_BTN
TC ID	:	GUI.HAW_BTN<br>
Purpose	:	 Select “HAWKEYE” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02] Select “HAWKEYE” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.6 GUI.HEAL_BTN
TC ID	:	.GUI.HEAL_BTN<br>
Purpose	:	Select “HEALER” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02]Select “HEALER” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.7 GUI.PAL_BTN
TC ID	:	GUI.PAL_BTN<br>
Purpose	:	 Select “PALADIN” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02] Select “PALADIN” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.8 GUI.MUT_BTN
TC ID	:	GUI.MUT_BTN<br>
Purpose	:	 Select “MUTANT” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02] Select “MUTANT” button.<br>[V01]Character will be displayed <br>
Cleanup	:	Exit.

### 9.9 GUI.WITCH_BTN
TC ID	:	GUI.WITCH_BTN<br>
Purpose	:	 Select “WITCH” button<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Play” button from main menu.<br>[A02]Select “WITCH” button. <br>[V01]Character will be displayed .<br>
Cleanup	:	Exit.

### 9.10 GUI.RDY_BTN
TC ID	:	GUI.RDY_BTN<br>
Purpose	:	Select “Ready” button.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category :	Acceptance<br>
Est. Time Needed : 1 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “PLAY” button from main menu.<br>
[A02] Select character types.<br>[A03]Select “Ready” button.<br>
Cleanup	:	Exit.

### 9.11 GUI.MAP1_BTN
TC ID	:	GUI.MAP1_BTN<br>
Purpose	:	Select “MAP1” button.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	4 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “PLAY” button from main menu.<br> [A02] Select character types<br> [A03] Select “Ready” button.<br>[A04]Select “MAP 1” button. <br>[VO1]Game starts. <br>
Cleanup	:	Exit.

### 9.12 GUI.MAP2_BTN
TC ID	:	GUI.MAP2_BTN<br>
Purpose	:	Select “MAP2” button.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	4 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “PLAY” button from main menu.<br> [A02] Select character types<br> [A03] Select “Ready” button.<br>[A04]Select “MAP 2” button. <br>[V01]Game starts. <br>
Cleanup	:	Exit.

### 9.13 GUI.TUT_BTN
TC ID :	GUI.TUT_BTN<br>
Purpose	:  Select “Tutorial” button<br>
Requirements : 1.1.1<br>
Priority : Medium<br>
Category : Acceptance<br>
Est. Time Needed : 3 minutes<br>
Dependency : The similation is executed.<br>
Setup :	The similation need install.<br>
Procedure : [A01] Select “Tutorial” button in the Main Menu<br> [V01] Players will see how to play Clash of Honor.<br>
Cleanup	: Exit.

### 9.14 GUI.EXT_BTN 
TC ID :  GUI.EXT_BTN<br>
Purpose	:  Select “Exit” button<br>
Requirements : 1.1.1<br>
Priority : High<br>
Category : Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency : The similation is executed.<br>
Setup : The similation need install.<br>
Procedure : [A01]Select “Exit” button in Main Menu.<br>[V01] Game will close. <br>[A02]Select “Exit” button in Game Mode.<br>[V01] Game will close. <br>
Cleanup	: Exit.

### 9.15 GUI.MOF_BTN
TC ID : GUI.MOF_BTN<br>
Purpose	: Select “Sound ON/OFF” button.<br>
Requirements : 1.1.1<br>
Priority : Low<br>
Category : Acceptance<br>
Est. Time Needed : 2 minutes<br>
Dependency : The similation is executed.<br>
Setup : The similation need install.<br>
Procedure : [A01] Select “Sound On/OFF” button in the Main Menu.<br> [V01] Sound open/close. <br>[A02] Select “Sound On/OFF” button in the Game mode to select Pause button.<br> [V02] Sound open/close.<br>
Cleanup	: Exit/Continue

### 9.16 GUI.CR_BTN
TC ID :	GUI.CR_BTN<br>
Purpose : Select “Credits” button.<br>
Requirements : 1.1.1<br>
Priority : Low<br>
Category : Acceptance<br>
Est. Time Needed : 1 minutes<br>
Dependency : The similation is executed.<br>
Setup : The similation need install.<br>
Procedure : [A01] Select “Credits” button in the Main Menu.<br> [V01] Player will see every role in the production of the game.<br>
Cleanup : Exit.

### 9.17 GUI.OPT_BTN
TC ID	:	GUI.OPT_BTN<br>
Purpose	:	Select “Options” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	:	[A01] Select “Options” button. <br>[V01]  Player can take a break during the match.Then continue or exit.<br>
Cleanup	:	Exit.

### 9.18 GUI.SB_BTN
TC ID	:	GUI.SB_BTN<br>
Purpose	:	Select “Scoreboard” button.<br>
Requirements	:	1.1.1<br>
Priority	:	Medium<br>
Category	:	Acceptance<br>
Est. Time Needed	:	2 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Scoreboard” button.<br> [V01]  Player can see every scores.<br>
Cleanup	:	Exit.

### 9.19 SPM.EXM.01
TC ID	:	SPM.RES_BTN<br>
Purpose	:	 Player can continue to the game.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04] When player stop the game,click Resume button. <br>[A05]Game continue. <br>
Cleanup	:	Exit.

### 9.20 SPM.RMM_BTN
TC ID	:	 SPM.RMM_BTN<br>
Purpose	:	 Back to Main Menu<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04]When player stop the game,click Return Main Menu button.<br>[A05]Back to Main Menu.<br>
Cleanup	:	Exit.

### 9.21 SPM.MOVE_BTN
TC ID	:	  SPM.MOVE_BTN<br>
Purpose	:	  Characters change positions on the map for battle.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04]Click onto MOVE button.<br>[A05]Character move.<br>
Cleanup	:	Exit.

### 9.22 SPM.ATTCK_BTN
TC ID	:	 SPM.ATTCK_BTN<br>
Purpose	:	 Characters attack to opponent to win.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04]Click onto ATTACK button.<br>[A05]Character attack.<br>
Cleanup	:	Exit.

### 9.23 SPM.DEF_BTN
TC ID	:	 SPM.DEF_BTN<br>
Purpose	:	  Characters goes into defender mode.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04]Click onto DEFENCE button.<br>[A05]Character in defender mode.<br>
Cleanup	:	Exit.

### 9.24 SPM.SB_BTN
TC ID	:	 SPM.SB_BTN<br>
Purpose	:	  Players see every score in the game.<br>
Requirements	:	1.1.1<br>
Priority	:	High<br>
Category	:	Acceptance<br>
Est. Time Needed	:	3 minutes<br>
Dependency	:	The similation is executed.<br>
Setup	:	The similation need install.<br>
Procedure	: [A01] Select “Play” button from main menu.<br> [A02] Select Characters<br> [A03]Select Map.<br> 
[A04]Click onto SCOREBOARD button.<br>[A05]Players see every score.<br>
Cleanup	:	Exit.

