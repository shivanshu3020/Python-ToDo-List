# Python-ToDo-List
A Python-based To-Do List application designed to help users manage, organize, and track their daily tasks efficiently. Developed as Task 1 of my Python Development Internship at CodSoft.

from tkinter import *
from tkinter import messagebox
import sqlite3

# Database
con = sqlite3.connect("listOfTasks.db")
cur = con.cursor()
cur.execute("CREATE TABLE IF NOT EXISTS tasks (title TEXT)")

tasks = []

def update_list():
    task_listbox.delete(0, END)
    for task in tasks:
        task_listbox.insert(END, task)

def add_task():
    task = task_field.get()
    if task:
        tasks.append(task)
        cur.execute("INSERT INTO tasks VALUES (?)", (task,))
        task_field.delete(0, END)
        update_list()
        con.commit()
    else:
        messagebox.showinfo("Error", "Field is Empty")

def delete_task():
    try:
        task = task_listbox.get(ACTIVE)
        tasks.remove(task)
        cur.execute("DELETE FROM tasks WHERE title=?", (task,))
        update_list()
        con.commit()
    except:
        messagebox.showinfo("Error", "No Task Selected")

def delete_all():
    if messagebox.askyesno("Delete All", "Are you sure?"):
        tasks.clear()
        cur.execute("DELETE FROM tasks")
        update_list()
        con.commit()

def close():
    con.close()
    guiWindow.destroy()

# GUI Window
guiWindow = Tk()
guiWindow.title("To-Do List")
guiWindow.geometry("665x400")
guiWindow.configure(bg="#B5E5CF")
guiWindow.resizable(False, False)

frame = Frame(guiWindow, bg="#8EE5EE")
frame.pack(fill=BOTH, expand=True)

Label(frame, text="TO-DO-LIST\nEnter Task Title:",
      font=("Arial", 14, "bold"), bg="#8EE5EE").place(x=20, y=30)

task_field = Entry(frame, width=42, font=("Arial", 14))
task_field.place(x=180, y=30)

Button(frame, text="Add", width=15, command=add_task).place(x=18, y=80)
Button(frame, text="Remove", width=15, command=delete_task).place(x=240, y=80)
Button(frame, text="Delete All", width=15, command=delete_all).place(x=460, y=80)
Button(frame, text="Exit / Close", width=52, command=close).place(x=17, y=330)

task_listbox = Listbox(frame, width=70, height=9)
task_listbox.place(x=17, y=140)

# Load saved tasks
tasks = [row[0] for row in cur.execute("SELECT title FROM tasks")]
update_list()

guiWindow.mainloop()
