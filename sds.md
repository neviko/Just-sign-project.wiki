# SDS - Software Design Specification

## Document Goals
1-Describe the system and the software components.

2-Agreement and understanding of the software's implementation among all the team members.

3-Efficient and unified programming of the software.

4-Contribute for planning the software proccess on the best side.



### Main Product Features

#### 1 - register
any user will be able to register to the app, and enjoy all the app features and specially the score table. 
at the registeration the user will be asked to fill user name and password.


#### 2 - sign in
any register user can use the app after entering username and password.


#### 3 - game mode

any registered user can play "trivia" game, and his score will be passed to the score table.


#### 4 - learn mode

any registered user can learn new words by watching short video clips,
the words will be sorted by categories.


#### 4 - administrator

the admin will be able to add/remove/change any data from data base. 




## UML Diagrams

### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behaviour : Sequence and/or State Diagrams

### Persistence

The data will be saved in MongoDB:
manager will be able to edit all user data.
the score table will be seved for each user.


### Non-functional Requirements

Performance - we want a super fast appication.
Quality - reliability, availability and flexible to changes.
technology- new technology.


### risk managment 
|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | The computer will break | low| Work with a tepmorary computer |
| 2 | New Team | Low | Diversity will help us overcome problems |
| 3 | Absence of one or more team members | Medium | redivision of missions and times |
| 4 | The client will make meaningful change in an advanced stage | Medium | finding an alternative that will please the client and won't exceed project's limits. |
| 5 | Misunderstanding of client requirements | Low | Making an appointment with the client to discuss the details of the of the mission. |
| 6 | The chemistry between the team members will be bad | Low | We will set a staff meeting. |


### Initial Test Plan

## Related Documentation
- [Risk Management](./inception#Risk-management)
- [[user manual]]
- [[SDS Review Summary]]