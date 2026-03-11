# Smart-Classroom
The Smart Classroom System is an integrated academic management solution designed to automate and streamline core university operations. The system brings together multiple functionalities—automated timetable generation, dynamic attendance tracking, and file-based assignment management—into a single cohesive platform.
Built using Python as the primary programming language and MySQL as a robust relational database, the project ensures efficient handling of interconnected academic data such as students, subjects, schedules, and attendance. The timetable module uses a round-robin allocation technique to distribute subjects evenly across the week, while the attendance module combines a linked list structure for rapid in-memory operations with permanent storage in MySQL for long-term accessibility.
The Student and Teacher Portals further enhance workflow efficiency. Students can view all assignments, track pending work, and submit files securely through a filesystem-supported submission stack. Teachers can create, review, delete, and monitor assignments via a structured interface.
Overall, the system improves accuracy, reduces manual workload, strengthens data integrity, and supports a more modern, technology-assisted academic environment.

# INTRODUCTION
A traditional classroom setup requires teachers and administrators to manually manage timetables, track attendance, and handle assignments—processes that are not only time-consuming but also prone to errors. The Smart Classroom System addresses these limitations by introducing an automated and digitized approach to academic management.
This system consists of multiple modules working together to provide a seamless experience for students, teachers, and administrators. The architecture (page 3 of the PPT) highlights the use of Python modules integrated with a MySQL database, ensuring real-time data access and long-term storage. The interconnected components—Timetable Management, Attendance Tracker, Student Portal, and Teacher Portal—communicate efficiently to eliminate redundancy and improve academic fluidity.
The project’s goal is to enhance the student learning experience by ensuring that schedules, attendance logs, and assignment information are well-organized, easily accessible, and accurately maintained. At the same time, it reduces the teacher’s administrative burden, allowing them to focus more on teaching and less on paperwork.

# SCOPE OF THE PROJECT
– Automated Timetable Generation
Uses a predefined list of semester-wise subjects (Mathematics, Programming Fundamentals, etc.)
Follows a fixed schedule of 6 periods per day (Monday–Friday), including breaks and lunch.
Implements a round-robin algorithm for fair distribution across weekly periods.
Stores generated timetables in the MySQL timetable table.
– Student Attendance Management
Teachers can mark daily attendance for each subject.
A real-time dynamic tracker allows status selection: Present / Absent.
Attendance is stored both in a linked list (temporary) and in MySQL (permanent).
Summary reports calculate attendance percentage for evaluation.
– Assignment Management (Student Portal)
Students can view all assigned tasks with deadlines.
Tracks which assignments are pending.
Supports file uploading using filesystem storage.
Uses a stack-like structure (stack_data.txt) to maintain submission order.
– Teacher Portal
Allows teachers to create, review, and delete assignments.
Displays student submissions with timestamps, file names, and assignment titles.
Helps maintain academic oversight and transparency.

4. SYSTEM REQUIREMENTS
1. Python Environment
Required for implementing timetable logic, attendance linked list, filesystem operations, and portal interactions.


Python supports data structures such as dictionaries (for subjects), lists (for periods), and linked lists (for attendance).



2. MySQL Database
Acts as the backbone of structured storage.


Tables include: students, subjects, timetable, attendance, class_section.


Uses foreign keys to maintain data integrity.


Stores long-term information like timetables, subject lists, attendance logs.



3. Filesystem Support
Used in the Student Portal for assignment submissions.


assignments.txt stores assignment details.


submissions/ folder stores uploaded files.


stack_data.txt maintains a submission stack.








5. SYSTEM DESIGN
1. Overall Architecture
The system's architecture consists of four primary interconnected modules:
Timetable Management


Student Portal


Teacher Portal


Attendance Tracker


2. Database Design
The system uses a relational model with tables such as:
students – stores student information


subjects – stores semester-wise subjects


timetable – records generated schedules


attendance – stores attendance per subject per student


class_section – maps classes and sections


The database ensures:
Referential integrity using foreign keys


Structured storage of academic data


Prevention of invalid entries





3. Timetable Design
Uses SEMESTER_SUBJECTS dictionary for mapping subjects to semesters.


PERIODS list defines period number, start time, and end time.


The round-robin algorithm assigns subjects cyclically to avoid repetition and ensure fairness.


Each period entry is saved in MySQL with:


Student ID


Day


Period


Subject name


Timing
 Smart-Classroom


4. Attendance Design
Python Linked List (temporary layer)
AttendanceLinkedList


Nodes store date, subject, status, and next pointer


Used for fast in-memory manipulation before saving to MySQL



MySQL Table (permanent layer)
Columns:


attendance_id


student_id


subject_name


attendance_date


status


Linked to students and subjects via foreign keys


5. Assignment System Design
Filesystem Storage
assignments.txt holds assignment details (title | description | deadline)


submissions/ folder stores uploaded files under unique names


Stack Structure
stack_data.txt maintains LIFO behavior for submissions


Each entry stores:


Student name


Assignment title


File name


Timestamp


Prevents duplicate submissions and helps teachers track order


6. IMPLEMENTATION
A. Timetable Module
Python script reads subjects from SEMESTER_SUBJECTS.


For each weekday (Mon–Fri), the script assigns subjects to 6 periods.


Round-robin algorithm ensures equal distribution.


Each assigned slot is inserted into MySQL using insert queries.
 Smart-Classroom


B. Attendance Module
Teachers select subject and date.


AttendanceLinkedList creates nodes for each attendance entry.


After marking is complete, all nodes are transferred to MySQL.


Summary generation calculates attendance percentage from stored records.
 Smart-Classroom


C. Student Portal Implementation
Reads assignment definitions from assignments.txt.


Displays pending vs. submitted assignments.


Stores uploaded files in the filesystem.


Pushes submission details into stack_data.txt maintaining last-in-first-out order.


D. Teacher Portal Implementation
Enables teachers to create assignments (appended to assignments.txt).


View and delete assignments by modifying the file.


Displays all student submissions by reading stack_data.txt.


Shows submission details including timestamp and file name.


























