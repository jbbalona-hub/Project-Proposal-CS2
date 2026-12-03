# Project Milestone 1: Project Proposal (First Draft)

**Group Members:** Jayvee Balona, Joseph Mateo Bernardez Borbor, Perz Aquiles Marc B. Abella, Ramjhon Hael Licup Periña, Zak Aiden Ross

---

## 1. Project Title

**Project Name:** Task Tracker

---

## 2. Brief Description

The Task Tracker is a Python program that helps users organize their tasks, manage their time, and keep track of their daily responsibilities. Users can add tasks, set a priority and a deadline, mark tasks as done, and edit or delete them. All tasks are saved in a JSON file, so they are still there the next time the program is opened. The program also shows a progress summary, such as how many tasks are finished, how many are overdue, and which category has the most tasks.

---

## 3. Problem Statement

**Problem Identified:**
Many students have a lot of tasks at the same time, like homework, projects, long tests, and club work. It is easy to forget a task or miss a deadline when tasks are only written on scattered notes or remembered in your head. It is also hard to see how much work is already done and what should be done first.

Our Task Tracker solves this by keeping all tasks in one saved list, showing which tasks are urgent, and giving a summary of the user's progress.

**Target Users / Beneficiaries:**
- Students who need to manage schoolwork and deadlines
- Teachers or class officers who want to track class tasks
- Anyone who wants a simple way to organize daily responsibilities

---

## 4. Outline of Features

| Feature | Description | Persistent Data Used |
|---|---|---|
| Feature 1: Add Task | Enter a task name, category, priority (High/Medium/Low), and deadline, then save it. | Adds a new task to `tasks.json` |
| Feature 2: View All Tasks | Shows all tasks in a table, sorted by deadline. | Reads all tasks from `tasks.json` |
| Feature 3: Search / Filter Tasks | Find tasks by name, or show only tasks of a certain category, priority, or status. | Reads and filters tasks from `tasks.json` |
| Feature 4: Edit Task / Mark as Done | Change a task's details, or mark it as done. | Updates a task in `tasks.json` |
| Feature 5: Delete Task | Remove a task (asks for confirmation first). | Deletes a task from `tasks.json` |
| Feature 6: View Progress Summary | Shows total tasks, number done and pending, percent completed, overdue tasks, tasks due soon, and the category with the most tasks. Also shows a chart of tasks per category. | Reads all tasks and computes statistics |

**Input checking:** The program will not accept a blank task name, will only accept High, Medium, or Low as priority, and will check that the deadline is a valid date (YYYY-MM-DD).

**How this connects to CS2 Q2 topics:**
- **Functions:** each menu option is its own function (e.g., `add_task()`, `show_summary()`).
- **Loops:** used to show the menu again and again, and to go through every task when counting or searching.
- **Arrays/Lists:** all tasks are stored in a list.
- **Libraries:** `json` for saving and loading tasks, `datetime` for checking deadlines, and a chart library later (to be chosen in Q3).

---

## 5. Description of Data to be Collected and Stored as Persistent Data

All tasks are saved in `data/tasks.json`.

| Data Field | Description | Purpose/Use |
|---|---|---|
| Task ID | Unique number for each task | Used to find, edit, and delete a specific task |
| Task Name | Short name of the task | Used to display and search tasks |
| Category | Type of task (e.g., School, Home, Club) | Used to filter tasks and count tasks per category |
| Priority | High, Medium, or Low | Used to sort tasks and show which to do first |
| Deadline | Date the task is due (YYYY-MM-DD) | Used to sort tasks and find overdue or upcoming tasks |
| Status | Pending or Done | Used to track progress and compute percent completed |
| Date Added | Date the task was created | Used to see how long tasks take to finish |

**Sample record:**
```json
{
  "id": 1,
  "name": "CS2 Project Proposal",
  "category": "School",
  "priority": "High",
  "deadline": "2026-12-07",
  "status": "Pending",
  "date_added": "2026-12-03"
}
```

*Note: The data fields may still be revised in Q3 when database design is discussed.*

---

## 6. Sample Wireframe of the Application

### Part 1: Program Flow

**Main Menu:**
```
====================================
           TASK TRACKER
====================================
 [1] Add Task
 [2] View All Tasks
 [3] Search / Filter Tasks
 [4] Edit Task / Mark as Done
 [5] Delete Task
 [6] View Progress Summary
 [0] Exit
------------------------------------
 Enter your choice: _
```

**User Flow Diagram:**
```
Start
  |
  v
Load tasks.json
  |
  v
Main Menu <-------------------------------+
  |                                       |
  +-- 1. Add Task                         |
  |     +-- Enter Task Name               |
  |     +-- Enter Category                |
  |     +-- Enter Priority (H/M/L)        |
  |     +-- Enter Deadline (YYYY-MM-DD)   |
  |     +-- Check inputs                  |
  |     +-- Save to JSON File ------------+
  |                                       |
  +-- 2. View All Tasks                   |
  |     +-- Display Table of Tasks -------+
  |                                       |
  +-- 3. Search / Filter Tasks            |
  |     +-- Choose: Name / Category /     |
  |     |   Priority / Status             |
  |     +-- Display Matching Tasks -------+
  |                                       |
  +-- 4. Edit Task / Mark as Done         |
  |     +-- Enter Task ID                 |
  |     +-- Choose field to change        |
  |     |   (or mark as Done)             |
  |     +-- Save to JSON File ------------+
  |                                       |
  +-- 5. Delete Task                      |
  |     +-- Enter Task ID                 |
  |     +-- Confirm (Y/N)                 |
  |     +-- Save to JSON File ------------+
  |                                       |
  +-- 6. View Progress Summary            |
  |     +-- Display Totals and % Done     |
  |     +-- Display Overdue Tasks         |
  |     +-- Display Tasks Due This Week   |
  |     +-- Display Busiest Category      |
  |     +-- Show Chart -------------------+
  |
  +-- 0. Exit
        |
        v
       End
```

### Part 2: Expected Output

**Text Summary (console output):**
```
====================================
         PROGRESS SUMMARY
====================================
 Total Tasks:        12
 Done:                7
 Pending:             5
 Percent Completed:  58%

 Overdue Tasks:       1
   - Filipino Reflection (due 2026-12-01)

 Due This Week:       3
 Busiest Category:   School (8 tasks)
====================================
```
*(Numbers above are only sample values.)*

**Visual Output (sketch): Tasks per Category**
```
Tasks
 8 |  ##
 6 |  ##
 4 |  ##
 2 |  ##     ##     ##
 0 +--School--Home--Club--
     [## Done]  [.. Pending]
```
*(The chart tool will be chosen in Q3.)*

**Screen Description:**
- **Screen 1 – Main Menu:** Shows all options; the user types a number to choose.
- **Screen 2 – Task List / Input Screens:** Used for adding, viewing, searching, editing, and deleting tasks.
- **Screen 3 – Progress Summary:** Shows the computed statistics and the chart.

---

## 7. Task Schedule and Assigned Team Members

| Task/Activity | Assigned Member(s) | Target Date | Status |
|---|---|---|---|
| Project planning and topic selection | All members | Dec 3, 2026 | Done |
| Create GitHub repository and README | Jayvee Balona | Dec 3, 2026 | Done |
| Add members.txt and upload proposal | Perz Aquiles Marc B. Abella | Dec 3, 2026 | Done |
| Title, description, and problem statement | Jayvee Balona | Dec 5, 2026 | Done |
| Outline of features | Joseph Mateo Bernardez Borbor | Dec 5, 2026 | Done |
| Data design (data fields table) | Ramjhon Hael Licup Periña | Dec 5, 2026 | Done |
| Wireframe creation | Zak Aiden Ross | Dec 6, 2026 | Done |
| Review and finalize first draft | All members | Dec 7, 2026 | In progress |
| Load and save JSON data (Features 1–2) | Perz Aquiles Marc B. Abella, Jayvee Balona | Q3, Week 2 | Not started |
| Search, edit, and delete (Features 3–5) | Joseph Mateo Bernardez Borbor, Ramjhon Hael Licup Periña | Q3, Week 4 | Not started |
| Progress summary and chart (Feature 6) | Zak Aiden Ross, Perz Aquiles Marc B. Abella | Q3, Week 6 | Not started |
| Testing and input validation | All members | Q3, Week 7 | Not started |
| Documentation and README updates | Jayvee Balona, Ramjhon Hael Licup Periña | Ongoing | In progress |

---

## 8. Additional Notes / Considerations

- The program will run in the console (text-based) using Python.
- Dates will use the YYYY-MM-DD format so they are easy to compare and sort.
- The chart library will be chosen in Q3 after we learn about visualization tools.
- Features may still change as we learn new topics in Q3 and Q4.
