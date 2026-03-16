# **Smart To-Do Tracker**

A lightweight **mobile-friendly task management application** built to demonstrate the capabilities of a PHP framework.  
The project showcases routing, MVC architecture, CRUD operations, filtering, and relational data handling.

This project is designed primarily as a **framework demo application**, not a production system.

---

# **Features**

## **Task Management**

* Create new tasks  
* Assign a **category**  
* Assign a **priority level**  
* Mark tasks as **completed**  
* Delete tasks  
* Filter tasks by:  
  * Status (All / Pending / Completed)  
  * Category  
  * Priority

## **Category Management**

* Create categories  
* Edit categories  
* Delete categories  
* Assign color labels for UI display

## **Task Priority**

Each task can have a priority level:

* Low  
* Medium  
* High

Priority helps demonstrate **data filtering and sorting features** in the framework.

---

# **Application Screens**

### **Task Dashboard**

Displays all tasks with filtering options.

Functions available:

* Add task  
* Mark complete  
* Delete task  
* Filter tasks  
* View task category and priority

### **Add Task**

Create a new task with:

* Title  
* Category  
* Priority

### **Category Manager**

Manage categories used for tasks.

Functions:

* Add category  
* Edit category  
* Delete category

---

# **Database Schema**

## **Tasks Table**

tasks  
\-----  
id  
title  
category\_id  
priority  
status  
created\_at

Field description:

| Field | Description |
| ----- | ----- |
| id | Primary key |
| title | Task title |
| category\_id | Linked category |
| priority | low / medium / high |
| status | 0 \= pending, 1 \= completed |
| created\_at | Task creation timestamp |

---

## **Categories Table**

categories  
\----------  
id  
name  
color  
created\_at

Field description:

| Field | Description |
| ----- | ----- |
| id | Primary key |
| name | Category name |
| color | Category label color |
| created\_at | Creation timestamp |

---

# **Folder Structure**

smart-todo/  
│  
├── index.php  
├── routes.php  
│  
├── config/  
│   └── database.php  
│  
├── controllers/  
│   ├── TaskController.php  
│   └── CategoryController.php  
│  
├── models/  
│   ├── Task.php  
│   └── Category.php  
│  
├── views/  
│   ├── tasks/  
│   │   ├── list.php  
│   │   └── create.php  
│   │  
│   └── categories/  
│       └── manage.php  
│  
└── assets/  
    ├── css/  
    └── js/

---

# **Architecture**

The application follows a simplified **MVC pattern**.

| Layer | Responsibility |
| ----- | ----- |
| Routes | Map URL requests to controllers |
| Controllers | Handle business logic |
| Models | Handle database operations |
| Views | Render the user interface |

---

# **Routes**

## **Task Routes**

GET    /tasks  
POST   /tasks  
PUT    /tasks/{id}/complete  
DELETE /tasks/{id}

## **Category Routes**

GET    /categories  
POST   /categories  
PUT    /categories/{id}  
DELETE /categories/{id}

---

# **Filtering Examples**

Filter by status:

/tasks?status=pending

Filter by category:

/tasks?category=2

Filter by priority:

/tasks?priority=high

---

# **Example Task JSON**

Example API response:

{  
  "id": 5,  
  "title": "Fix login bug",  
  "category": "Work",  
  "priority": "High",  
  "status": "Pending"  
}

---

# **Priority Levels**

| Priority | Description |
| ----- | ----- |
| Low | Non-urgent tasks |
| Medium | Normal tasks |
| High | Important or urgent tasks |

Priority helps demonstrate **sorting and filtering capabilities**.

---

# **Demo Flow**

Suggested demo steps:

1. Create a category "Work"  
2. Add a task "Fix login bug"  
3. Set priority to **High**  
4. Mark the task complete  
5. Filter tasks by **Completed**  
6. Filter tasks by **Priority: High**

This demonstrates:

* Routing  
* Database CRUD  
* Relationships  
* Filtering  
* Mobile UI rendering

---

# **Purpose**

This project is intentionally small and simple to clearly demonstrate:

* PHP routing  
* MVC structure  
* Database interactions  
* REST-style endpoints  
* Mobile-friendly UI

It serves as a **reference implementation for the PHP framework demo**.