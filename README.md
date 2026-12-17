To-Do List App
A lightweight, browser-based to-do list built with plain HTML, CSS and JavaScript. Everything lives in a single `index.html` file, with no frameworks, dependencies or build step.
Features
Simple login screen: enter a username and password to open your task list.
Per-user task lists: each username has its own saved tasks.
Add tasks: click Add or press Enter.
Complete tasks: tick a checkbox to move a task to Completed, or untick it to move it back.
Delete tasks: remove any task with its Delete button.
Live counters: see how many tasks are pending and completed.
Duplicate protection: you can't add the same task twice, regardless of capitalisation.
Persistent sessions: you stay logged in after refreshing the page.
Responsive design: the layout adapts to small screens.
Getting Started
Download or clone the project.
Open `index.html` in any modern web browser.
Enter any username and password, then click Login.
Start adding tasks.
No installation or server is required.
How It Works
Data is stored in the browser's `localStorage`:
Key	Contents
`loggedInUser`	Username of the current user
`tasks_<username>`	That user's tasks, saved as JSON
Each task is a simple object:
```json
{ "text": "Buy groceries", "completed": false }
```
Logging out ends the session but keeps your tasks. Log in with the same username (it is case-sensitive) to see them again.
Limitations
The login is for demonstration only. Passwords are neither checked nor saved, so anyone using the same browser can open any user's list by typing their username. Do not store sensitive information.
Tasks do not sync between browsers or devices.
Clearing browser data permanently deletes all tasks.
Existing tasks cannot be edited; delete and re-add them instead.
Possible Improvements
Real authentication with a backend
Task editing
Due dates and priorities
Search and filtering
Dark mode
Built With
HTML5
CSS3 (custom properties and Flexbox)
Vanilla JavaScript
