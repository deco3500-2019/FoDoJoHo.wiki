# DECO3500 Bad Habits Battle Royale Application User Testing 

## Application Introduction

Bad Habits Battle Royale is a mobile application that provides a platform that helps people get rid of their benign bad habits.  This application resembles a battle royale game, users are placed in a virtual room with other users who are experiencing same habit and that they are trying to get rid of. At the start of each game, there will be a predefined round time, and the user is required to check in with the app every certain amount of days during this period of time. If a bad habit of that kind is performed by the user, they will lose a rank, and become eliminated if they are below a certain threshold when the battle ends. If a user lasts through the end of the round, they will "win" and continue onto the next round. Every game a user participates in intends to help them practice self-control by restricting the bad habit through an external means.

### Tasks for testing 
Task 1: User account 
1. Sign up to an account
2. Log out of the account
3. Log in using the same account

Task 2: Create a battle 
1. Create a battle 
2. Specify all fields
3. Finish the creation

Task 3: Join a battle 
1. Browse through the battle
2. Join the ‘eating well’ battle
3. Describe all the details on the battle detail page

Task 4: User profile
1. View your own profile
2. View the profile of Justin Dong
3. View the journals

Error metrics
1. User required assistance 
2. User spent more than 10 seconds trying to figure out a specific functionality 
3. Unnecessary clicks
Exemptions
1. Adobe XD prototype constraints 

### Post-task questions
Q1: Do you understand how to complete this task?
Q2: Do you see the control needed for the actions to complete the task?
Q3: Do you recognise the actions as the correct ones?
Q4: Do you understand the visual feedback after each action?


Moderated Usability Test

![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/74382963_515771432339016_569047071814844416_n.png?_nc_cat=111&_nc_oc=AQkQnMSR6CmLLzNUzblVA0qODqLVLAagXiyak1_Fogfn9Ma2S8J3SsuhfkgmWcOc1FI&_nc_ht=scontent.fbne3-1.fna&oh=e6402f805b49d5773faf4f05bedbfe0d&oe=5E5635C4)


Findings:
* The logout button was hard to find, for users 2 and 4.
* Users 1 and 3 could not find the user profile.
* Question 4 (Visual Feedback) saw a consistently negative response when asked on the first task (log in).
* Of the four tasks, "Log in" was rated as the most difficult among participants; users 2 and 4 responded that the control, actions and feedback were difficult to find.

Limitations and analysis:
* The difficulty for users 1 and 3 to find the user profile was likely due to the instruction given. As they were never instructed that "Justin Dong" was the user currently logged in, they were likely confused when scanning the account lists in a battle.
* The difficult "Log in" task was likely due to a mix of prototype fidelity (the fields were not filled in) and the difficulty of the "log out" step. As the "Log out" function is intended to be difficult to find, this data may, in fact, signal a positive outcome. The difficulty of this task also may be due to the limitations of the test plan written - as it stands, the success of the "Log in" and "log out" tasks cannot be uncoupled due to them being in the same task.
* The limitations of the prototype also are visible in User 1's remark, that "It’s weird when I sign up for an account and I am in the home page already" - in most apps, a more lengthy sign-up process would occur, but in the prototype, this is not visible.


Recommendations:
* As the logout button is intended to be difficult to find by design, (the developers did not want a user to accidentally log out without explicitly meaning to), there should be no change made on this part.
* There were no significant issues that would need redesigning. 

Heuristic Evaluation

A heuristic evaluation was conducted using the popular Nielsen[1] heuristics, on a near-final version of the XD prototype. This was conducted not specifically to gain further user data, but to verify the status of the prototype against certain metrics. Additionally, while this was conducted too late in development to make any meaningful changes, it does raise some points as to potential directions for improvement. As all four members of the team were involved in the design of the UI, it was not possible to conduct a heuristic evaluation from a completely unbiased perspective; however, as the prototype had not been designed with the heuristics explicitly in mind, the heuristic evaluation was seen as a suitable method for evaluating the prototype.

![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/72939962_414631452560839_5525789714830852096_n.png?_nc_cat=111&_nc_oc=AQmrvulMOTB_WFozZD1QmIT8VwBoKAg7ztU1ktCQLXRNDaIGNeDuY3CrCflA0-eaK1o&_nc_ht=scontent.fbne3-1.fna&oh=79e682f40f3e8241f7e3f60b8bd55ad8&oe=5E271B62)
![](https://scontent.fbne3-1.fna.fbcdn.net/v/t1.15752-9/72971342_404525457140749_6045582595616407552_n.png?_nc_cat=100&_nc_oc=AQkZUO3RkWRYfj_gUwt8vHcjVFXq9GJ9wbln6V1qna42M7or24ee5ZfO2R8LIXbxpmI&_nc_ht=scontent.fbne3-1.fna&oh=3c637b930319a6fe5138de62ba2b18ff&oe=5E25B659)

## Summary of Results and Recommendations.
* Most changes suggested are visual, such as editing the appearance of certain fields and forms, or fulfilling certain criteria through visual cues.
* The limitations of the prototype created difficulty in judging certain criteria.
* Progress can be made on reducing error through prevention and recovery - this can be done by providing error alerts, or adding a "undo" method. User testing also showed that several users had difficulty in gauging feedback from the system, so success alerts may also be included for improvement of the prototype's interactions.
* A significant learning curve may be introduced due to the amount of terminology used in the prototype. This could be solved with further use of tooltips or other help methods, such as a tutorial.

## References
[1] Nielsen, J. 10 Usability Heuristics for User Interface Design, April 1994. Available at: https://www.nngroup.com/articles/ten-usability-heuristics/

