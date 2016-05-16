# SDS - Software Design Specification

## Document Goals
1-Describe the system and the software components.

2-Agreement and understanding of the software's implementation among all the team members.

3-Efficient and unified programming of the software.

4-Contribute for planning the software proccess on the best side.



### Main Product Features

#### 1 - Register
Any user will be able to register to the app, and enjoy all the app features and specially the score table. 
At the registeration the user will be asked to fill user name and password.


#### 2 - Sign in
Any register user can use the app after entering username and password.


#### 3 - Game mode

Any registered user can play "trivia" game, and his score will be passed to the score table.


#### 4 - Learn mode

Any registered user can learn new words by watching short video clips,
the words will be sorted by categories.


#### 4 - Administrator

The admin will be able to add/remove/change any data from data base. 




## UML Diagrams

### Deployment Diagrams

### CRC Cards & Class Diagrams  
[class diagram](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Design/classDiagram.jpg)

[CRC Cards](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Design/CRC.jpg)

### Behaviour : Sequence and/or State Diagrams
- [SquenceDiagram Game](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Design/SquenceDiagram%20Game.jpg)

- [SquenceDiagram learning](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Design/SquenceDiagram%20learning.jpg)

### Persistence

The data will be saved in MongoDB:
Manager will be able to edit all user data.
the score table will be seved for each user.


### Non-functional Requirements

Performance - we want a super fast appication.
Quality - reliability, availability and flexible to changes.
technology- new technology.


### Initial Test Plan

## Related Documentation
- [Risk Management](https://github.com/neviko/Diff-sign-project/wiki/inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]