# Project Proposal (First Draft)

Group Members: Jayvee Balona, Joseph Mateo Bernardez Borbor, Perz Aquiles Marc B. Abella, Ramjhon Hael Licup Periña, Zak Aiden Ross

## 1. Project Title

Task Tracker

## 2. Brief Description

Our project is a Task Tracker made in Python. It lets users add their tasks, see their list of tasks, mark tasks as done, and delete tasks. The tasks are saved in a JSON file so they are not lost when the program is closed. It also shows a summary of how many tasks are done and not done.

## 3. Problem Statement

Problem: Students have many tasks like homework, projects, and tests. Sometimes they forget a task or miss a deadline because they only remember it in their head or write it on random papers.

Our Task Tracker helps by keeping all tasks in one place so students can see what they still need to do.

Target Users: Students, but anyone who wants to keep track of their tasks can use it.

## 4. Features

1. Add Task - The user types the task name and deadline. The task is saved in the JSON file.
2. View Tasks - Shows all the saved tasks from the JSON file.
3. Mark Task as Done - The user picks a task and its status changes to "Done". The change is saved.
4. Delete Task - The user picks a task to remove. It is removed from the JSON file.
5. Summary - Counts how many tasks there are in total, how many are done, and how many are not done yet.

## 5. Data to be Saved

The tasks are saved in a file called tasks.json. Each task has:

- Name - the name of the task (example: Math homework)
- Deadline - when the task is due (example: Dec 7)
- Status - if the task is "Done" or "Not done"

Example of one saved task:

```
{"name": "Math homework", "deadline": "Dec 7", "status": "Not done"}
```

## 6. Wireframe

Main Menu:

```
=== TASK TRACKER ===
1 - Add task
2 - View tasks
3 - Mark task as done
4 - Delete task
5 - Summary
0 - Exit
Choice:
```

How the program works:

- Add Task: Main Menu -> type task name -> type deadline -> save -> back to Main Menu
- View Tasks: Main Menu -> show all tasks -> back to Main Menu
- Mark as Done: Main Menu -> show tasks -> pick a task number -> save -> back to Main Menu
- Delete Task: Main Menu -> show tasks -> pick a task number -> save -> back to Main Menu
- Summary: Main Menu -> show the counts -> back to Main Menu
- Exit: Main Menu -> program ends

Expected output (Summary):

```
Total tasks: 5
Done: 3
Not done: 2
```

Later we also want to show a simple chart of done vs. not done tasks. We will choose how to make the chart in Q3.

## 7. Task Schedule

- Planning and choosing the topic - All members - Dec 3 - Done
- Making the GitHub repository - Jayvee - Dec 3 - Done
- members.txt and uploading the proposal - Perz - Dec 3 - Done
- Writing the description and problem - Jayvee - Dec 5
- Writing the features - Joseph - Dec 5
- Writing the data part - Ramjhon - Dec 5
- Making the wireframe - Zak - Dec 6
- Checking the whole proposal - All members - Dec 7
- Coding the program - All members - Q3
- Testing the program - All members - Q3

## 8. Other Notes

- The program will be a simple text program that runs in Python.
- We might add more features in Q3 and Q4.
