import os

TASKS_FILE = "tasks.txt"

def load_tasks():
    tasks = []
    if os.path.exists(TASKS_FILE):
        with open(TASKS_FILE, "r") as file:
            for line in file:
                tasks.append(line.strip())
    return tasks

def save_tasks(tasks):
    with open(TASKS_FILE, "w") as file:
        for task in tasks:
            file.write(task + "\n")

# Add a new task
def add_task(tasks, task):
    tasks.append(task)
    print(f"Task '{task}' added.")

def delete_task(tasks, index):
    if 0 <= index < len(tasks):
        removed = tasks.pop(index)
        print(f"Task '{removed}' deleted.")
    else:
        print("Invalid task number.")

def complete_task(tasks, index):
    if 0 <= index < len(tasks):
        if not tasks[index].endswith(" (completed)"):
            tasks[index] += " (completed)"
            print(f"Task '{tasks[index]}' marked as completed.")
        else:
            print("Task already completed.")
    else:
        print("Invalid task number.")

# Display all tasks
def display_tasks(tasks):
    if not tasks:
        print("No tasks found.")
    else:
        print("\nYour To-Do List:")
        for i, task in enumerate(tasks, start=1):
            print(f"{i}. {task}")

def main():
    tasks = load_tasks()
    
    while True:
        print("\n--- To-Do List Manager ---")
        print("1. View Tasks")
        print("2. Add Task")
        print("3. Delete Task")
        print("4. Mark Task as Completed")
        print("5. Exit")
        
        choice = input("Enter your choice: ")
        
        if choice == "1":
            display_tasks(tasks)
        elif choice == "2":
            task = input("Enter a new task: ")
            add_task(tasks, task)
        elif choice == "3":
            display_tasks(tasks)
            try:
                index = int(input("Enter task number to delete: ")) - 1
                delete_task(tasks, index)
            except ValueError:
                print("Invalid input. Please enter a number.")
        elif choice == "4":
            display_tasks(tasks)
            try:
                index = int(input("Enter task number to mark as completed: ")) - 1
                complete_task(tasks, index)
            except ValueError:
                print("Invalid input. Please enter a number.")
        elif choice == "5":
            save_tasks(tasks)
            print("Tasks saved. Goodbye!")
            break
        else:
            print("Invalid choice. Please try again.")

if __name__ == "__main__":
    main()
