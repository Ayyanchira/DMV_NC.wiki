Welcome to the DMV_NC wiki!

DMV NC Test practice APP

Project description: Our Project - Python based software which will allow us to practice questions preparing us to give DMV test in North Carolina.

Requirements : 


DATA GATHERING
Our program should have questions, 4 answer options and their respective correct answers in an excel sheet.
We will refer websites like this. Feel free to search more websites using google to get more questions.
Use this shared excel sheet to keep adding new questions. (Anyone with this link can edit the document)
Focus on this type of questions

Some websites have questions in this format(without answers)

In this case, we have to write our own options and choose one of them to be the correct one.
NOTE: Omit the questions having images. Our project is only text based.
TIP: Text selection may be cumbersome. You may have to copy entire text area paste it in a seperate notepad and then add it in excel sheet as shown below:



This is how it looks. - > 

	f. Do 20 - 25 questions for each sheet - Easy, Medium and Difficult. It will be fine if 2 or 3 questions repeat.
SO FINAL OUTPUT : A Excel file with three sheets of questionnaire based on difficulty.
2. GENERATING MODEL CLASSES IN PYTHON

Temporary idea:

Create two model classes
Questionnaire
[ Question  ]
TotalMarks
Score

Question
Question 
Answer 1
Answer 2
Answer 3
Answer 4
Correct Answer



3. Writing a function to READ CSV/EXCEL File and Mapping it to Model Classes.


Create a function 
GenerateQuestionaire (string: difficulty) -> Questionaire

Returning value will be a questionaire having 15 randomly selected questions from the excel sheet based on the difficulty selected. 
If we can read different sheet within a file programmatically, we will prefer keeping one excel file. Or else we can keep three seperate files for each difficulty level.



4. GAME LOGIC

Create main application which does the following
1. Welcomes user
2. Asks user for difficulty
3. Begins the test
Ask questions
Shows available options
For each question
Waits for input
If correct answer, increases the score
If wrong answer -> gives second chance
If correct , increases the score
If wrong -> pass on to next question
Declare Score
4. Wait for input to go back to main menu - i.e. step 1
