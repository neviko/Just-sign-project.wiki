## Iteration Goals

* Create server side
* Create the DataBase in mLam
* Fill the DataBase with the Documents
* Create the methods (in the server side) to access and use the data in the DataBase
* Finish uploading clips to blob storage
* Create express module
* Development of learning mode

## Roles
* Scrum Master: Edi 
* Product Owner: Arie

## Issues
* Opened issues
![](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Itr2/beforeItr2.png)

* Closed issues
![](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Itr2/afterItr2.png)
![](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/Itr2/closedIssuseIrt2.png)




# Code review
####for download all code project of ITR2 click [here](https://github.com/neviko/Diff-sign-project/blob/master/code%20review/ITR%202/Diff-sign-project-master%20(1).zip)



##special codes from ITR2

###Server side-connecting to db:

![](https://github.com/neviko/Diff-sign-project/blob/master/code%20review/ITR%202/db1.png)

![](https://github.com/neviko/Diff-sign-project/blob/master/code%20review/ITR%202/db2.png)



###Learning mode-using dummy db
![](https://github.com/neviko/Diff-sign-project/blob/master/code%20review/ITR%202/dummyDBInLearningMode.png)



###Create a video service 
![](https://github.com/neviko/Diff-sign-project/blob/master/code%20review/ITR%202/videoService.png)



#Testing
* We inserted video to the DB using MLab and checked if it was uploaded.
* printed from CMD rows from the collections and see if give us the right row.
* check the table from the shell before we wrote it with JS.
* we made a dummyDB from an array to test the trivia game and learning mode.


## Iteration Result
 * Server side:
   + Now we can run the application from our server
   + we have created all the methods to access and use the data in the databas

* Database (mlab):
   + The struct of the collection is built
   + We added data to the collection (but not finished yet)  
   + All the route is now working with mongo express


![](https://github.com/neviko/Diff-sign-project/blob/master/wiki_documents/viewDb.png)


* Blob Storage:
  + We have uploaded the clips into the data storage

* Learning mode
  + We developped the logic of the learning mode by using dummy DB.
  + We developped the struct of the learning mode page

* Repository
  + We have arranged folders of the application


## Team Cooperation
We will seperate to pairs and teams for efficient work.
One pair will build the server side and the database (Mlab and Azure).
The others will build the UI, client side.


## Points Summary
* Building database - 5 points
* Create DB Methods (in server side) - 4 points
* Create Express module - 3 points
* Trivia service - 3 points
* Developement of the logic of the learning mode - 4 points
* Making an instruction button in the game - 2 points

Total: 21 points.

## Iteration 3 Planning
* Connect the DB to the Trivia game and Learning mode
* Finish the Trivia game logic and add some features like timers,score and failures
* Open services that will holds the logic and will make the Trivia- Controller more readable
* Check all the videos from the client and make sure there is no any mistakes
* Developing the style of the learning mode
* Complete fill the DataBase with the Documents
* Create contact page with node mailer

## Next Iteration
[Iteration 3](https://github.com/neviko/Diff-sign-project/wiki/iterations-3---Integration)


