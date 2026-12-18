# T3 – State management with forms, validation and dynamic data

AI-Powered Student Productivity App · App Development internship at Megsyra Solution

**Task:** State management with forms, validation and dynamic data  
**Outcome:** Interactive app module

This repository builds on the previous task: it contains everything from T1–T2 plus the files listed below.

## Files for this task

- tasks.html + js/tasks.js – task form (title, subject, description, priority, estimated hours, due date, reminder), validation, add/edit/delete/complete, filters
- planner.html + js/planner.js – study planner and timetable rendered from stored task data
- js/storage.js – S storage helper and task-related state functions

## Run

`python3 -m http.server 8000` (or VS Code Live Server) then open http://localhost:8000

Student: register on the landing page, then log in. Mentor: choose the Mentor role (demo mentor login is on the landing page).

## Notes

Sidebar links for feedback and the assistant belong to later tasks. Reminder and notification buttons use js/notify-stub.js (placeholder) until T5. Data lives in browser LocalStorage only.
