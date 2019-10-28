# Week 11
## Week Overview
- Mid-Semester break prototype development
- Design decisions made
- Continuing further academic research & anaylsis
***
## Week Breakdown
The mid-semester break and week 11 revolved around developing the two distinct BHBR prototypes. Fardeen and Joseph started work on the lobby interaction prototype (web environment) while Justin and Howard looked into prototyping the vertical walkthrough of the system in Adobe XD. The prototype work conducted for this week has been discussed in greater detail below in the 'Prototype Status' section of this documentation wiki.

In addition to this prototype development, further academic research was conducted and added to FoDoJoHo's previously created [research document](https://drive.google.com/open?id=1U2ie3CklDC6Lk-bbt1jonsDp5QlGjDf1KyMFUsWyWTE). Concerns from the tutors had been raised regarding how the system currently is too focused on 'bad habits' - this gave the team the idea to re-frame the application to look into 'bettering' habits instead. To confirm our idea, research into framing was conducted and the derived insights have been included in the research document linked above. Research was also expanded to the idea of competition - how this can be facilitated, encouraged and created. This research in combination with previous proposal and user research gave FoDoJoHo the following design directions moving forward:

* Change from "bad habits battle royale" to "better habits battle royale" decided from probe analysis and research. Benefits include increased emotional investment, more positive relationship with application. This may also promote positive affect when reporting on a good habit, rather than negative affect when reporting on a bad one. (seen in cultural probes when players relapse/achieve).
* Remove monetary input feature - don't want to make players have a negative relationship with the app.
* Add a friend function: previous research emphasises the importance of a lasting bond (Alcoholics anonymous, group therapy). Probe participants also stated that they may be more competitive against people that they know - the friend function solves both anonymity and competitiveness problems with this, as you can be paired with people that you "semi-know". The "smart pairing" of location + degrees of separation from friends should ensure that people are both unfamiliar with some people and familiar with others.

It is hoped that these design changes will allow for Better Habits Battle Royale to match the mental model users have of this system while also generally improving user-experience across the application.
***

## Prototype Status
### Clickthrough Prototype 
Built out the "hero" screens for logon, check-in, battle, elimination, browse and join screens over the mid-semester break. 

#### The work after the mid-semester break:
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/72161173_3026260377598388_5070316078131838976_n.png?_nc_cat=103&_nc_oc=AQl14KrHf0_iQxBPbOZ1mxcht5zpG0dKd0cGWdV92oPTsIZPZ20NVGJxiflHfIAF60s&_nc_ht=scontent.fbne3-1.fna&oh=6ca76e49c8119d4b2cb071bdce7aa314&oe=5E624179)

#### The prototype at the end of Week 11:
* Added links and the structure for all of the main screens
* Added forms for creating a battle royale
* Created icons
* Created forward and backward navigation for forms

#### Notes about the process
* Pushed for the use of design patterns to signpost actions - this includes the forward/backward navigation, the appearance of buttons.
* Pushed for linking as many and pages as possible, making navigation as non-linear as possible - when conducting UI testing, this should mean that testing recovery from errors is more simple.
* Lots of back-and-forth about the appearance of buttons - should they be large, small, boxy, round or pill-shaped?
* Lots of discussion around colour and contrast, especially the red on "elimination" screens
* Discussion on if a user should be able to quit a battle - decided to allow this in case a user accidentally joined a battle, but then discussed if this should be visible or not - how can dissuade the average user from quitting? Decided to make the button red, like the elimination screens, as there is not enough navigation within a battle page to hide the "quit" button.

![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/74179552_420629238649811_9160129682803261440_n.png?_nc_cat=101&_nc_oc=AQn_sEHyGAPgMacIlzrj_kacVW20seCWaT0qlaGPF4JguLjtuNiBZ6G7l0AfQuEI1gY&_nc_ht=scontent.fbne3-1.fna&oh=365bceb570aa6d9e9aea6702361152c4&oe=5E2799FD)

#### Battle Creation forms:
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/73364098_409587119994795_816966014502699008_n.png?_nc_cat=111&_nc_oc=AQkn-ZuA0CQ3ZHt4LgrN4Toq5nkT4pMPWOmsfl0WtQrtieMcWvAIVgM0gLhUBmYmQMs&_nc_ht=scontent.fbne3-1.fna&oh=0b47ca4faf4afaba9f2bb4d22a5accf9&oe=5E20B29A)

#### Changes to the battle pages:
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/72977283_2462365510686705_4298456591855779840_n.png?_nc_cat=106&_nc_oc=AQmQSbv2UkjfGKOdMpc7UMmKFKoVz0XgBXzOxA-Ge6oqht-BgvftWmRGgrG-Rfv4YKY&_nc_ht=scontent.fbne3-1.fna&oh=2947ef56eb462cc5618d89c997868713&oe=5E259EFF)

***
### Lobby Interaction Prototype
Created basic lobby functionalities including adding a lobby, joining, starting a match. Used session variables to mock logging in/having a unique user identification.

#### The prototype at end of Week 11
* Unique login (mocked with session variables)
* Create lobbies
* Join lobbies
* View lobby player list

<img src="https://i.imgur.com/rjH0MVF.png" alt="BHBR Web Iteration 1" height="400">

#### Notes about the process
* Functionality prioritised over styling (waiting on confirmed UI scheme from Adobe XD prototype)
* Database restructuring required - lobbies need their own table with a foreign key linking to players (will help simplify queries in the future)
* Playing match functionality to be added
***

### Week Actions
- Test the lobby system/process against potential users in some form (Joseph)
- Test the UI/UX provided by the Adobe XD prototype against users (Howard, Justin)
- Continue work on the web application lobby prototype (Fardeen)
