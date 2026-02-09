# Task-Tracker-Spring-Boot
Task Tracker CLI

A simple command-line task tracker used to manage what you need to do, what you’re working on, and what you’ve completed.
This project is built to practice working with the filesystem, handling user input, and building a CLI application without external libraries.

⸻

Features
	•	Add tasks
	•	Update tasks
	•	Delete tasks
	•	Mark tasks as todo, in-progress, or done
	•	List all tasks
	•	List tasks by status
	•	Stores tasks in a local JSON file
	•	Runs entirely from the command line
	•	No external libraries required

⸻

Requirements
	•	Any programming language (Python, JavaScript, etc.)
	•	Must run from the command line
	•	Uses positional CLI arguments
	•	Stores tasks in a JSON file in the current directory
	•	Creates the JSON file if it does not exist
	•	Uses only native filesystem modules
	•	Handles errors gracefully

⸻

Usage

Add a task

task-cli add "Buy groceries"

Update a task

task-cli update 1 "Buy groceries and cook dinner"

Delete a task

task-cli delete 1

Mark task status

task-cli mark-in-progress 1
task-cli mark-done 1

List tasks

task-cli list

List by status

task-cli list done
task-cli list todo
task-cli list in-progress


⸻

Task Structure

Each task is stored in a JSON file with the following properties:

{
  "id": 1,
  "description": "Buy groceries",
  "status": "todo",
  "createdAt": "2026-01-01T12:00:00",
  "updatedAt": "2026-01-01T12:00:00"
}

Property	Description
id	Unique task ID
description	Task description
status	todo / in-progress / done
createdAt	Created timestamp
updatedAt	Last updated timestamp


⸻

Project Setup

git clone https://github.com/your-username/task-tracker-cli.git
cd task-tracker-cli

Run with your language runtime:

node task-cli.js

or

python task_cli.py


⸻

Goal

This project is meant to practice:
	•	CLI development
	•	File handling
	•	JSON storage
	•	Error handling
	•	Clean code structure

⸻

License

MIT
