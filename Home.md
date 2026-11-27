Welcome to the English4Future-Website wiki!

# 1.Vision and purpose: 
English for Future is an interactive LMS designed to balance self-paced study with teacher-guided instruction.

# 2. System Roles: 
The platform supports four distinct user roles—Visitor, Student, Teacher, and Administrator.

# 3. Functionality by Role: 
### Visitor: Landing Page, free class preview, and registration.
### Student: Dashboard access, submitting tasks with observations and attachments, and viewing courses.
### Teacher: Student management, creating and managing tasks, approving submissions, and course direction.
### Administrator: System oversight and user management."

# 4. Technical Architecture:
### Backend: Python + Django.
### Frontend: Django Templates + Tailwind CSS.
### Database: SQLite (development) / PostgreSQL (production).


# Core Apps and Modules

## Dashboard & Goal Alignment Module
### Student Dashboard: Learners access a personalized view to track active courses, monitor assignment grades, review professor feedback, and open all course learning materials.
### Goal Alignment (in Main Dashboard): Professors establish course objectives and syllabi, and select specific students to assign targeted goals. Both professors and assigned students view these established objectives prominently on their respective dashboards for continuous alignment from day one.
### Dynamic Visibility: The Goal Alignment section remains hidden whenever no objectives are defined, keeping the interface clean and free of empty spaces.
## Task Management Module
### Teacher Workflow: Professors create and assign exercises, tasks, or assessments to students using a dedicated form.
Student Workflow: Students receive assignments and submit their work by attaching files and writing direct observations within the system.
### Approval & Resubmission Workflow: Students can edit or unsubmit their work before the deadline (editing remains open until the teacher evaluates the submission). Teachers review submissions, leave feedback, and either approve the task or return it for revision. If returned, students can update and resubmit their work until final approval or deadline closure.
Courses Module
### Coursework & Materials: Professors create and manage coursework, while students access lessons and study materials.