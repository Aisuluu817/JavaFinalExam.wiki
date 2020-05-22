Welcome to the JavaFinalExam wiki!
Here you can view the full Project Report.

## Title of the Project – Quizzz
 The original code was taken from https://github.com/wadiemendja/Multiple-Choice-Quiz, and modified by me, so it meets the requirements of Final Project submission and satisfies my preferences.

## Background
As for me it is always easier to memorize new topic by using flashcards or by taking the multiple choice quiz. That’s why as for Final Project I decided to make a Java quiz, that will help students to memorize some Java semantics and syntax.

## Expected outcomes
Get benefit from taking the quiz by memorizing the information from it, enhance knowledge about Java Programming language, get a better understanding of using GUI.

## Changes
-Created file Record.txt, Name.java and Results.java classes to enter the user’s name and save it to the file with the score. 

-Changed the design of buttons, sizes of fonts, colors, foreground and background, so it looks nicer

-Added new buttons

-Changed questions, answers, options and hints

-Renamed some classes, so it meets the standard (proper names for classes starting with capital letter)

-Handled (threw) exceptions

-Added comments

-Provided full report

## Project Description

It is a multiple choice quiz consisting of 10 questions (number of questions can be changed according to the user) related to Java Programming language. There is a time limit to take this quiz. The user is given 1 minute to complete it. Also there are two hints that user can pick: 1) that looks like a lamp, which gives you a clue to the right answer and 2) 50:50 that eliminates the wrong answers and gives you a chance 50% to pick a correct answer. After you choose one option (among four) it moves to the next question. As user completes the quiz the record of the correct answers appears on the pane. User has an option to save the score with name (user can enter the name) or to exit the quiz-game.

## Feature list:

-Classes with creating objects

-Swing and JavaFx GUI Frameworks

-Exceptions handling

-Working with files as database – saving the user’s name, list of previous attempts

-png images – for hints

-record of time – as 60s passes the quiz will automatically finish even though user haven’t finished it.


## Detailed description

The main method is in Quiz.class, so everything starts here. To create an application window in Swing we use JFrame class and create object window of this class (set title and size for window). The JPanel is a simplest container class. It provides space in which an application can attach any other component. Then object of WelcomePage.class is created. Here we have working fields and buttons: 

“Play” – in order to start taking the quiz

“Instructions” – gives instructions that we need to follow (what is expected)

“Exit” – to exit the quiz and close window.

![](https://github.com/Aisuluu817/JavaFinalExam/blob/master/QuizzzFinal/Img/WelcomePage.png)

If user chooses “Play” the quiz starts and questions are given one by one within 4 options to choose (a.b.c.d.). The questions can be added by creating new object of the class Options and adding them to array qObj. Parameters that we pass to constructor are: question, option a, option b, option c, option d, correct answer, hint. In Question.java class we set the hints buttons for questions and buttons for each of the given options, timer – 60seconds. 
![](https://github.com/Aisuluu817/JavaFinalExam/blob/master/QuizzzFinal/Img/QuestionEx.png)

## Working with files

As user finishes attempting quiz or runs out of time the program ask to enter the name. Then user can choose to save score or to exit. If user chooses “Save score” the program shows saved records of previous attempts and gives a comment about user’s current score. First, it reads from the file and checks if the current score is higher than previous one. If it is, then the current score becomes the highest score. This way working with files as database systems is also included.

![](https://github.com/Aisuluu817/JavaFinalExam/blob/master/QuizzzFinal/Img/EnterName.png)

## Exceptions handling
We import java.io.* package because we intend to write and read files. While working with files it is important to handle exceptions, otherwise the program will not work in the way you wanted it. For example, if we use FileReader class to readLines from the file that does not exist, then we will have the FileNotFoundException. It is checked type of exception and we can throw it. Also we handle IOException exception, with using try and catch blocks. It is an exception that occurs with input/ouput operations. Because we parse the string we need to handle NumberFormatExcetion. It is an Exception that might be thrown when you try to convert a String into a numeric data type. 


























