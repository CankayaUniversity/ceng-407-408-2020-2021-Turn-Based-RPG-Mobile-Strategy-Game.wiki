# Test Plan
## Table of Contents
1. Test Plan Identifier  
2. Introduction  
2.1 Version Control  
2.2 Overview  
2.3 Scope  
2.4 Terminology  
3. Features To Be Tested  
3.1 Graphical User Interface (GUI)  
&emsp;3.1.1 Menu Page (MP)   
&emsp;3.1.2 Game Page (GP)   
4. Features Not To Be Tested  
5. Item Pass/Fail Criteria  
5.1 Exit Criteria  
6. Environmental Needs  
7. Schedule  
8. Test Design Specifications  
8.1 Graphical User Interface (GUI)  
&emsp;8.1.1 Subfeatures To Be Tested for User   
<h4> 8.1.1.1 Play Single</h4>
&emsp;8.1.2 Subfeatures Not To Be Tested   
&emsp;8.1.3 Approach   
&emsp;8.1.4 Item Pass/Fail Criteria   
&emsp;8.1.5 Test Case   
&emsp;8.1.6 Single Player   
9. Detailed Test  
9.1 GUI.SP_BTN  
9.2 GUI.SCC_BTN  
9.3 GUI.SLMAP_BTN  
9.4 GUI.RDY_BTN  
9.5 GUI.TUT_BTN  
9.6 GUI.EXT_BTN  
9.7 GUI.P_BTN  
9.8 GUI.CNT_BTN  
9.9 GUI.SLMAP_BTN  
9.10 GUI.CR_BTN  
9.11 GUI.OPT_BTN  
9.12 GUI.SB_BTN  
9.13 SPM.EXM.01  
9.14 SPM.EXM.01  
9.15 SPM.EXM.01  
9.16 SPM.EXM.01  
9.17 SPM.EXM.04  
10. References
## 1. Test Plan Identifier
Ceng408.TP.2021
## 2. Introduction
### 2.1
<table role="table">
<thead>
<tr>
<th>Version No</th>
<th>Description of Changes</th>
<th>Date</th>
</tr>
</thead>
<tbody>
<tr>
<td>1.0</td>
<td>First Version</td>
<td>April 2021</td>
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
<td>120 Minutes</td>
</tr>
<tr>
<td>Perform The Test</td>
<td>30 Minutes</td>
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
### 8.1 Graphical User Face (GUI)
&emsp; 8.1.1 