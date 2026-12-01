Student Task and Submission Management System (STSMS)
1. Project Overview
The Student Task and Submission Management System (STSMS) is a web-based application designed to help teachers manage classroom activities and allow students to monitor and submit their assigned tasks online.

The system provides a centralized platform where teachers can create learning activities, assign tasks, monitor student submissions, check submitted work, and provide feedback. Students can log in to view their assigned activities, upload their completed work, and track their submission status.

The system implements role-based access control to ensure that teachers and students can only access the features appropriate to their roles.

2. Objectives
The main objective of this project is to develop a simple and user-friendly system that improves classroom task management and submission monitoring.

Specifically, the system aims to:

Provide teachers with an efficient way to create, manage, and assign classroom activities.
Allow students to conveniently view their assigned tasks and deadlines.
Enable students to submit their completed activities online.
Help teachers monitor student submissions and identify pending activities.
Allow teachers to review student work and provide feedback.
Implement role-based access to protect user accounts and information.
Improve communication and organization between teachers and students.
3. System Features
A. User Authentication and Role Management
User login and logout.
Separate access for teachers and students.
Role-based dashboard.
Secure account authentication.
B. Teacher Features
Create, edit, and delete learning activities.
Assign tasks to students.
Set activity descriptions and deadlines.
View the list of assigned activities.
Monitor student submission statuses.
Review submitted student activities.
Provide grades, comments, and feedback.
Identify students who have not submitted their work.
C. Student Features
Log in using student credentials.
View assigned classroom activities.
Check activity descriptions and deadlines.
Upload and submit completed activities.
View submission status.
Check teacher feedback and grades.
Monitor completed and pending tasks.
D. Submission Monitoring
The system provides submission status tracking to help teachers and students monitor activity progress.

The following statuses are available:

Pending – The student has not yet submitted the activity.
Submitted – The student has successfully submitted the activity.
Late – The student submitted the activity after the deadline.
Reviewed – The teacher has checked the submitted activity and provided feedback.
4. Technologies Used
The proposed technologies for developing the system are:


Technology	Purpose
HTML5	Structure of web pages
CSS3	Website styling and layout
JavaScript	Interactive website features
Bootstrap 5	Responsive and user-friendly interface
PHP 8.2+	Backend development
Laravel 12	Web application framework
MySQL	Database management
Visual Studio Code	Code editor
XAMPP	Local development environment
Git and GitHub	Version control and project repository

askTrack – Student Task and Submission Management System
TaskTrack is a simple classroom website for a four-hour system development activity. It has two user roles: Teacher and Student.
What the system can do
Teachers can log in and post classroom activities with instructions and deadlines.
Students can log in, view activities, and upload their work.
Teachers can view student submissions and provide feedback.
Students can check their submission status and read teacher feedback.
Technologies used
PHP – backend
MySQL – database
HTML and CSS – user interface
Visual Studio Code – code editor and place to run terminal commands
XAMPP – provides the PHP and MySQL programs
GitHub – team collaboration
Requirements
Install these before running the project:
Visual Studio Code
XAMPP for Windows (provides PHP and MySQL)
A web browser
You do not need to open the XAMPP Control Panel or phpMyAdmin. You will use the VS Code integrated terminal for the commands below. XAMPP must still be installed because it provides PHP and MySQL.
How to run the system using VS Code
Step 1: Open the project
Extract the TaskTrack folder to your computer.
Open Visual Studio Code.
Select File → Open Folder and choose the TaskTrack folder.
Open Terminal → New Terminal.
Make sure the terminal is using PowerShell.
The commands below assume XAMPP is installed in C:\xampp. If you installed it somewhere else, replace C:\xampp with your XAMPP folder location.
Step 2: Start MySQL from the VS Code terminal
In the first VS Code terminal, run:
& "C:\xampp\mysql\bin\mysqld.exe" --defaults-file="C:\xampp\mysql\bin\my.ini" --console
Keep this terminal open while using TaskTrack. MySQL is now running.
If the command reports that MySQL is already running, do not start another copy. Use the running MySQL server.
Step 3: Import the database
Open a second terminal in VS Code using Terminal → New Terminal.
Make sure the second terminal is in the TaskTrack project folder.
Run:
$sqlFile = (Resolve-Path ".\database.sql").Path -replace '\\','/'
& "C:\xampp\mysql\bin\mysql.exe" -u root -e "source $sqlFile"
This creates the tasktrack database and its tables.
The default XAMPP MySQL account is root with no password. If your MySQL account has a password, add -p after -u root and enter the password when asked.
Step 4: Check the database settings
Open config.php in VS Code. The default settings should be:
Host: localhost
Database: tasktrack
Username: root
Password: empty
Change these values only if your MySQL setup uses different settings.
Step 5: Create the sample accounts
In the second VS Code terminal, run:
& "C:\xampp\php\php.exe" setup_demo.php
This creates the sample Teacher and Student accounts. After the command succeeds, delete setup_demo.php from the project folder.
Step 6: Start the website from VS Code
In the second VS Code terminal, run:
& "C:\xampp\php\php.exe" -S localhost:8000
Keep this terminal open while using the website.
Step 7: Open TaskTrack
Open a web browser and visit:
http://localhost:8000
Sign in using one of the sample accounts:


Roles	
Username	
Password 
Teacher	
teacher	
teacher123 
Student	
student	
student123

How to stop the system
Return to the VS Code terminal running the PHP website and press Ctrl + C.
Return to the terminal running MySQL and press Ctrl + C.
Four-hour project scope
To finish within four hours, focus only on:
Teacher and Student login
Creating classroom activities
Viewing classroom activities
Student file submission
Teacher feedback
Basic submission status
Advanced features such as automatic grading, notifications, chat, and analytics are not part of this version.
Important notes
Keep the uploads folder in the project because student files are saved there.
Do not close the terminals while using the system.
If the website cannot connect to the database, check that MySQL is running and that the settings in config.php are correct.
This project is intended for a local classroom demonstration, not public deployment.
