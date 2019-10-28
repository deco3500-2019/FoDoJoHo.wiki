# Week 11
## Week Overview
- Mid-Semester break prototype development
- Design decisions made
- Continuing further academic research & anaylsis
***
## Week Breakdown

***

## Prototype status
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
There were no css on the website at this stage, only the functionalities mentioned above. This was because the XD prototype was still getting refined. Joseph and Fardeen iterated through different versions of database structures which would match the requirement of the XD prototype. Initially there were no table for participant information, but then Fardeen added that and normalised the database to avoid storing redundant and duplicate data. this increasing the efficiency and simplifying the querying process. 

***

### Week Actions
- Test the lobby system/process against potential users in some form (Joseph)
- Test the UI/UX provided by the Adobe XD prototype against users (Howard, Justin)
- Continue work on the web application lobby prototype (Fardeen)
