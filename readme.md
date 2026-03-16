# **Smart To-Do Tracker (NativePHP Android Demo)**

Smart To-Do Tracker is a **mobile task management demo application** built with **PHP using NativePHP for Android**.  
The goal of this project is to demonstrate how a PHP application can run as a **native Android mobile application** while still using familiar PHP architecture patterns such as routing, controllers, models, and views.

This project is designed as a **demo application** to showcase NativePHP capabilities including:

* Mobile UI rendering  
* Local database usage  
* API-style routing  
* CRUD operations  
* Mobile interactions

---

# **What is NativePHP?**

NativePHP allows developers to build **native mobile or desktop applications using PHP**.  
Instead of building separate Android applications with Java/Kotlin, developers can use PHP with web technologies while NativePHP handles the native packaging and runtime.

Key benefits:

* Write application logic in PHP  
* Use familiar MVC patterns  
* Package the application as a **native Android APK**  
* Access local storage and device capabilities

---

# **Application Features**

## **Task Management**

Users can manage their daily tasks easily.

Features:

* Create new tasks  
* Assign **category**  
* Assign **priority**  
* Mark tasks as completed  
* Delete tasks  
* Filter tasks

Task filters include:

* All tasks  
* Pending tasks  
* Completed tasks  
* Filter by category  
* Filter by priority

---

## **Task Priority**

Each task has a priority level:

| Priority | Description |
| ----- | ----- |
| Low | Non-urgent tasks |
| Medium | Normal tasks |
| High | Important or urgent tasks |

This feature helps demonstrate **filtering and sorting functionality**.

---

## **Category Management**

Categories allow tasks to be organized.

Features:

* Create category  
* Edit category  
* Delete category  
* Assign color labels for mobile UI

Example categories:

| Category | Color |
| ----- | ----- |
| Work | Blue |
| Personal | Green |
| Shopping | Orange |

---

# **Application Screens**

## **1\. Task Dashboard**

Main screen of the application.

Features:

* View all tasks  
* Filter tasks  
* See task category  
* See task priority  
* Mark tasks complete  
* Delete tasks

Filters available:

All | Pending | Done

---

## **2\. Add Task Screen**

Users can create a new task.

Fields:

Task Title

Category

Priority

Add Button

Example:

Task: Fix login bug

Category: Work

Priority: High

---

## **3\. Category Manager**

Manage task categories.

Features:

Add Category

Edit Category

Delete Category

---

# **Database Schema**

The application uses a **local SQLite database** bundled with the mobile app.

---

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
| category\_id | Category reference |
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
| color | Category color label |
| created\_at | Creation timestamp |

---

# **Project Folder Structure**

smart-todo-nativephp/

│

├── app/

│   ├── Controllers/

│   │   ├── TaskController.php

│   │   └── CategoryController.php

│   │

│   ├── Models/

│   │   ├── Task.php

│   │   └── Category.php

│

├── routes/

│   └── web.php

│

├── resources/

│   ├── views/

│   │   ├── tasks/

│   │   └── categories/

│   │

│   ├── css/

│   └── js/

│

├── database/

│   └── migrations/

│

├── nativephp/

│   └── android/

│

└── public/

    └── index.php

---

# **Application Architecture**

The application follows an **MVC architecture**.

| Layer | Purpose |
| ----- | ----- |
| Routes | Map mobile requests to controllers |
| Controllers | Handle application logic |
| Models | Database interaction |
| Views | Render mobile UI |

---

# **Routes**

## **Task Routes**

GET    /tasks

POST   /tasks

PUT    /tasks/{id}/complete

DELETE /tasks/{id}

---

## **Category Routes**

GET    /categories

POST   /categories

PUT    /categories/{id}

DELETE /categories/{id}

---

# **Filtering Examples**

Filter pending tasks:

/tasks?status=pending

Filter by category:

/tasks?category=2

Filter by priority:

/tasks?priority=high

---

# **Example API Response**

Example task JSON response:

{

  "id": 5,

  "title": "Fix login bug",

  "category": "Work",

  "priority": "High",

  "status": "Pending"

}

---

# **Running the Application**

### **1\. Install dependencies**

composer install

### **2\. Run development server**

php artisan serve

### **3\. Run NativePHP Android build**

php artisan native:android

This will package the project into a **native Android application**.

---

# **Demo Flow**

Suggested demonstration steps:

1. Create category **Work**  
2. Add task **Fix login bug**  
3. Set priority **High**  
4. Mark task completed  
5. Filter tasks by **Completed**  
6. Filter tasks by **Priority**

This demo highlights:

* PHP mobile development  
* CRUD operations  
* Data relationships  
* Mobile UI rendering  
* NativePHP Android packaging

---

# **Purpose**

This application exists to demonstrate how **PHP can be used to build native mobile applications** using NativePHP.

It highlights how developers can reuse their existing PHP knowledge while building **mobile applications for Android**.