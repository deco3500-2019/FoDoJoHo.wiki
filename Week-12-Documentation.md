# Week 12
## Week Overview
- Implementing changes discovered in [Week 11](https://github.com/deco3500-2019/FoDoJoHo/wiki/Week-11-Documentation)
- Finalising prototypes (Adobe XD: patterns, screen-linking; Web: database formatting, styling)
- Lobby interaction process testing
***
## Overview Breakdown
Week 12 saw FoDoJoHo continuing development on both prototypes - this week specifically had a focus on implementing the design changes uncovered from the combination of academic research and cultural probe findings highlighted in last week's documentation. These changes have been explained in depth below in the 'Prototype Status' section of this documentation.

During last week's standup, one of the biggest pieces of feedback the team received regarded the lobby system - more specifically the fact that it had not currently been tested. Tutor Maddie mentioned that some of the terminology used in the application as well as the general process of a BHBR match could be confusing to some users and advised us to try and test this. Since our web application prototype was not 100% ready for testing, the team decided to take a quick and dirty approach to test this by using a paper prototype. This prototype took the form of a paper flow-diagram in which participants were asked to order cards to best represent how they would expect the lobby system to work. There was a total of 10 possible cards to choose from with only 5 placable positions. An example of one of the user responses has been included below:

![Lobby Testing](https://i.imgur.com/CDtGcWV.jpg)

The [results](https://drive.google.com/open?id=1cWDdDLiyFgoMjHeLM6MYoDlLRTOZCI8F) from this testing session shared the following insights about the BHBR lobby system:
* The term 'check-in' has connotations of something that happens before an activity starts: BHBR will need to make sure that this term is thoroughly explained to users to make sure they understand how check-ins fit into the lobby system
* Need for UI to assist with process: when testing the process without a user-interface, it becomes very clear how important it will be to guide users through the lobby process to avoid confusion. From the 4 user responses, none show to be identical; BHBR will need to ensure that users can be seamlessly guided through the application via the UI flow alone

These insights will be incorporated into the BHBR prototypes in the coming week.

***

## Prototype status:
### Clickthrough Prototype
Changes were made after feedback from the team. This included:
* Edited the design patterns for the click-through prototype to unify the modal, form and battle buttons (they now use the pill buttons).
* Moved away from the "circle" (also known as Floating Button Action) buttons in the lower right of the battle screens. This was found to be difficult to find as a button, and is not common in iOS apps. The content of the button also seemed out of place. FAB buttons are usually used for primary actions [1], which would have only applied for the battle screen, and not the "Quit" or "Join" screens. As this pattern does not have enough screens to be established, it was removed in favour for the "pill" buttons.
* Built-out the "journal", "profile" and "win" screens.
* Re-evaluated the contrast of many pages - particularly the battle creation
* Split question creation form into two separate areas - "question" and "elaboration". 
* Made use of microtext (low contrast, smaller help text) and help buttons.
* Changed the design and position of the "back" and "forward" buttons. The "back" button in the upper left was kept as a redundancy, as it is a commonly used mobile design pattern. All other forms had the buttons shifted to the bottom, to keep with eye flow. The design of these functions were also changed to be more visible.

Design changes made to project:
* Changed from "bad habits" to "better habits", implementing research from Week 11. This has no functional changes - the framing change is predominantly achieved through wording.
* Added profile capabilities in response to accountable anonymity research.
* Changed point system away from money to use "royale points" instead, due to cultural probe feedback.

#### Prototype at the end of Week 12:
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/74184902_569385223601708_2233847477453193216_n.png?_nc_cat=100&_nc_oc=AQlCmUWV7R9OfcPq3i4H-hqbYueMCYa39enVWaAA8TzKXGmGRDyjPaWWGL6hPGFpf8k&_nc_ht=scontent.fbne3-1.fna&oh=dcc525ba1b40098a409c6c6efb41b470&oe=5E566D5A)

![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/74604672_977562152592142_9149202336814465024_n.png?_nc_cat=109&_nc_oc=AQlx3X8T5zvj2lzInkmvximKCcSMJM6jMjIB0xiZSeG7rU2oTFK_KkrficljxUaZ7AU&_nc_ht=scontent.fbne3-1.fna&oh=52b061dbf95689770bf0ab4979f61681&oe=5E622B5A)

#### Battle pages with updated buttons, new profile page
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/74187465_1155638587967458_2935608600627773440_n.png?_nc_cat=109&_nc_oc=AQnOhI8B-Ve64f6DbEewnPGMDPsVz6m4EFX-Dt956MtR2jbTj_OjIIk9YsEu585Fxxc&_nc_ht=scontent.fbne3-1.fna&oh=b121ff61983dcfb5fa84effd9124edcf&oe=5E608689)

### Lobby Interaction Prototype:
Changes made after finalisation of XD prototype:
* CSS Implementation
* Added existing user check (checks whether or not a user has registered before)
* User profile
* Navigation and initial feature implementation

#### Database Changes
New tables and columns were added to the database to store new information:
* Battle royale duration
* Battle royale participant limit
* Battle royale Description
* Battle royale Checkin Questions 
* Battle royale Checkin interval
* Another table called lobby join was created to allow for players to join multiple matches
* Relation view is organised to allow for simple SQL queries

![Database](https://github.com/deco3500-2019/FoDoJoHo/blob/master/images/Database%20ER%20Diagram.png)

#### Prototype at the end of Week 12
Below a prototype walkthrough has been included to represent the state of BHBR at the end of week 12:

![Database](https://github.com/deco3500-2019/FoDoJoHo/blob/master/images/V1.gif)

***
## Week Actions 
- Address user-testing feedback from lobby interaction testing session
- Begin work on the promotional materials (Poster - Fardeen, Website - Joseph)
- Clickthrough prototype finalisation (Justin)
- Clickthrough heuristics testing (Howard)
- Lobby interaction prototype finalisation and zone deployment (Fardeen)
- Begin formalising team documentation (Joseph)

***
## References
[1] Buttons: Floating Action Button, Material Design. Available at: https://material.io/components/buttons-floating-action-button/