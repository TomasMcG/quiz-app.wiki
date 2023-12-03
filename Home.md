# Welcome to the quiz-app wiki!
![Quiz image](https://github.com/TomasMcG/quiz-app/assets/54109449/e087d739-93e1-4dc7-9cc2-ca5bec1a56b6)
## What does the Quiz App do?

-

The quiz app runs a quiz where it loads up rounds with questions in them. You choose the round you want to participate them. 
If you can answer all the questions in one go then the round is completed otherwise your attempt counter for that round goes up.
A list of possible questions is displayed to you and you need to type in the exact answer to get it right
-
## Purpose of the app

---

This app was written as part of my 2nd Year, Semester 1, Software development tools assignments. This was our 3rd assignment this semester
and we had a few weeks to work on this project.
The project needed to have at least 2 models and also include gradle plugins, github functionality and use test driven development where we
did our issues in sprints and we closed our issues with pull requests that worked and did a version release.
-
## How does the app work
---

The app is made up of 2 data models Questions and Rounds
There is CRUD functionality so you can add,list,update and delete objects for both of these.
When dealing with Questions you assign them to Rounds
-
## Rounds
Rounds has the attributes:
- roudnId : This stores an Int used for the id of the round
- roundTitle: This stores a String used for the rounds title
- questionsAttempted: This stores an Int which is 0 be default and increases each time you attempt a round
- questions: This stores an array list of Questions objects
- isCompleted: This stores a boolean if the round has been completed yet
---
## Questions
- questionId: This stores an Int which is used for identifying the particular question
- questionTest: This stores a String, you enter the question you want to ask in here
- possibleAnswers: This stores a List<String> This stores a list of the possible answers that will be displayed to the user
- correctAnswer: Stores a String, the users input is checked against this
- difficulty: Stores a String, an identifier for how difficult a question is