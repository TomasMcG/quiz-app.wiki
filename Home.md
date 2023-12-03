# Welcome to the Quiz App Wiki!

![Quiz App Image](https://github.com/TomasMcG/quiz-app/assets/54109449/e087d739-93e1-4dc7-9cc2-ca5bec1a56b6)

## What does the Quiz App do?

The Quiz App runs quizzes with rounds containing questions. Participants choose a round and attempt to answer all questions in one go. If successful, the round is completed; otherwise, the attempt counter increases. You need to provide the exact answer from a list of possible questions.

## Purpose of the App

This app was developed as part of my 2nd Year, Semester 1, Software Development Tools assignments. It served as our 3rd assignment, requiring at least 2 models, gradle plugins, GitHub functionality, and following test-driven development principles. Issues were managed in sprints, closed with working pull requests, and released in versions.

## How does the App Work?

The app comprises two data models: Questions and Rounds. CRUD functionality allows adding, listing, updating, and deleting objects for both models. Questions are assigned to Rounds.

### Rounds

- **roundId**: Int used for the round's ID.
- **roundTitle**: String used for the round's title.
- **questionsAttempted**: Int, defaults to 0, increases with each attempted round.
- **questions**: ArrayList of Question objects.
- **isCompleted**: Boolean indicating if the round is completed.

### Questions

- **questionId**: Int for identifying the question.
- **questionText**: String for the question.
- **possibleAnswers**: List<String> for possible answers displayed to the user.
- **correctAnswer**: String, the correct answer.
- **difficulty**: String, an identifier for question difficulty.
