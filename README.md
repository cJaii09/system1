STSMS – Student Task and Submission Management System
System Description

STSMS is a simple web-based system that helps teachers manage classroom activities and helps students keep track of their assigned tasks. Teachers create and manage learning activities, monitor student submissions, and give grades and feedback. Students view their tasks, submit files, and check their grades and feedback. Access is based on user role (Teacher or Student).

The system is built with plain HTML, CSS, and JavaScript, so it needs no server, database, or installation. All data is saved in the browser (localStorage).

Objectives
Provide teachers with an organized way to create, edit, and delete learning activities.
Let students view assigned tasks and submit their work in one place.
Allow teachers to monitor the submission status of every student.
Enable teachers to give grades and written feedback on submitted work.
Restrict access by role so each user only sees the tools they need.
Offer a simple and user-friendly interface.
Features

Role-based access

Teacher and Student login
Student self-registration (teacher accounts are pre-made)

Teacher

Dashboard with totals (activities, students, submissions, awaiting grade, missing)
Create, edit, and delete activities (title, description, due date, points)
View all students' submissions per activity
Download submitted files
Give grades and feedback

Student

View all assigned tasks with due dates and points
Submit a file with an optional note, and resubmit before it is graded
See submission status for each task
View grade and teacher feedback

Submission statuses

Status	Meaning
Not Submitted	No submission yet, still before the due date
Submitted	Submitted on time, waiting for grading
Submitted (Late)	Submitted after the due date
Missing	Past the due date with no submission
Graded	Teacher has given a grade and feedback

Other

Data saved locally in the browser
Responsive layout for desktop and mobile
Technologies Used
HTML5
CSS3
JavaScript (vanilla, ES6)
Browser localStorage (data) and sessionStorage (login session)
Project Structure
STSMS/
├── index.html   # Page structure
├── style.css    # Styling
├── app.js       # System logic and data storage
└── README.md    # Documentation
How to Run the System
Put index.html, style.css, app.js, and README.md in one folder.
Open the folder in VS Code (optional).
Open index.html in a web browser:
Right-click index.html in VS Code and choose Reveal in File Explorer, then double-click it; or
If you use the Live Server extension, right-click index.html and choose Open with Live Server.
Log in using a demo account:
Role	Username	Password
Teacher	teacher	teacher123
Student	student1	student123
Student	student2	student123

Students can also create their own account using the Student Sign Up tab.

Notes and Limitations
Data is stored in the browser you use. Another browser or device will not see the same data, and clearing browser data erases it.
Uploaded files are limited to 1 MB because browser storage is small.
This is a classroom/learning project. Passwords are stored as plain text in the browser, so do not use real passwords. A production system would need a backend server with a database and password hashing.
To reset the system to its demo state, clear the site's data (localStorage) in your browser.
