
# Task Manager App – Flutter

A Flutter-based Task Management Application designed to streamline team collaboration and task allocation through role-based access for Admins, Managers, and Employees. The application provides task creation, assignment, recurring tasks, progress tracking, calendar views, and document uploads.

## Features

### Admin
- Create, manage, and assign tasks.
- Manage employees and task assignments.
- View tasks through dashboard and calendar views.
- Create and manage recurring tasks.
- Monitor task progress and status.

### Manager
- Assign tasks to employees.
- Create and manage recurring tasks.
- View assigned and ongoing tasks.
- Track task progress and details.

### Employee
- View assigned tasks.
- Access task details and descriptions.
- Track tasks based on their progress and status.
- Upload documents related to assigned tasks.

### General Features
- Role-based access control.
- User authentication.
- Task creation, reading, updating, and deletion (CRUD).
- Recurring task management.
- Dashboard and calendar-based task views.
- Document upload functionality.
- Task status and progress tracking.
- Form validation and permission handling.

## Tech Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database and data management |
| Firebase Storage | File and document storage |
| Git & GitHub | Version control |

*Note: Firebase Storage is listed based on the document upload functionality; verify the actual implementation before publishing.*

## Application Workflow

1. Users authenticate through the login system.
2. Access is provided according to the assigned role.
3. Admins and Managers create and assign tasks.
4. Employees view their assigned tasks and update their progress.
5. Documents can be uploaded as part of task-related workflows.
6. Admins and Managers can monitor tasks through dashboard and calendar views.

## Project Highlights

- Implemented role-based workflows for Admin, Manager, and Employee.
- Developed task management functionality with CRUD operations.
- Integrated Firebase Authentication and Cloud Firestore.
- Implemented recurring task functionality.
- Developed task assignment and progress-tracking workflows.
- Added document upload functionality.
- Implemented dashboard and calendar-based task visualization.

## Getting Started

### Prerequisites
- Flutter SDK
- Dart SDK
- Android Studio or VS Code
- Firebase project configuration

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Aditya7738/task_management_app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd task_management_app
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure Firebase for your application.

5. Run the application:

   ```bash
   flutter run
   ```

## Future Improvements

- Enhanced analytics and reporting.
- Push notifications for task assignments and deadlines.
- Advanced task filtering and search.
- Improved task performance monitoring.
- Additional team collaboration features.

## Author

**Aditya Shigvan**

- GitHub: [Aditya7738](https://github.com/Aditya7738)

---

If you find this project useful, consider giving the repository a star!
