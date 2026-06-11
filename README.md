# decodelabs_task1
# 📝 To-Do List Application 
##  Author
**Shaik Nazma**  

## 📌 Project Title
To-Do List Application using Python

## 📖 Project Description
The To-Do List Application is a simple command-line program developed using Python. This project was completed as part of the Decode Labs Python Programming Internship. It allows users to add tasks, view tasks, and manage their daily activities efficiently.

The application demonstrates the use of Python lists, loops, functions, and conditional statements to create a basic task management system.

## 🎯 Objective
The primary objective of this project is to help users organize their tasks and improve productivity by maintaining a digital to-do list.

## ✨ Features
- Add new tasks
- View all tasks
- Delete completed tasks
- User-friendly menu interface
- Continuous task management until exit

## 🛠 Technologies Used
- Python 3
- Visual Studio Code (VS Code)

## 📂 Project Structure

To-Do-List/
│
├── todo_list.py
├── README.md
└── screenshots/

## 💻 Source Code

```python
tasks = []

while True:
    print("\n===== TO-DO LIST =====")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Delete Task")
    print("4. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        task = input("Enter task: ")
        tasks.append(task)
        print("Task added successfully!")

    elif choice == "2":
        if not tasks:
            print("No tasks available.")
        else:
            print("\nYour Tasks:")
            for i, task in enumerate(tasks, start=1):
                print(f"{i}. {task}")

    elif choice == "3":
        if not tasks:
            print("No tasks to delete.")
        else:
            for i, task in enumerate(tasks, start=1):
                print(f"{i}. {task}")

            delete_task = int(input("Enter task number to delete: "))
            if 1 <= delete_task <= len(tasks):
                removed = tasks.pop(delete_task - 1)
                print(f"Task '{removed}' deleted successfully!")
            else:
                print("Invalid task number.")

    elif choice == "4":
        print("Thank you for using To-Do List!")
        break

    else:
        print("Invalid choice. Please try again.")
```

## 🔄 Workflow
1. Start the application.
2. Choose an option from the menu.
3. Add tasks to the list.
4. View existing tasks.
5. Delete completed tasks.
6. Exit the application.

## 📸 Sample Output

```text
===== TO-DO LIST =====
1. Add Task
2. View Tasks
3. Delete Task
4. Exit

Enter your choice: 1
Enter task: Complete Internship Task
Task added successfully!

Enter your choice: 2

Your Tasks:
1. Complete Internship Task
```

## 📚 Learning Outcomes
- Understanding Python Lists
- Working with Loops and Conditions
- Managing User Input
- Implementing CRUD Operations
- Improving Problem-Solving Skills

## 🌟 Applications
- Daily Task Management
- Personal Productivity Tracking
- Reminder Systems
- Learning Python Programming Concepts

## ✅ Conclusion
This project successfully demonstrates the implementation of Python fundamentals through a practical To-Do List Application. It helps users organize tasks efficiently while strengthening programming logic and problem-solving abilities

## 🔗 Internship
Completed as part of the Python Programming Internship at Decode Labs.
