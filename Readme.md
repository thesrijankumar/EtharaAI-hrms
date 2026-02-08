# HR Management System

A full-stack HR Management System built with **React**, **Django REST Framework**, and **Tailwind CSS**, designed to manage employees and track daily attendance efficiently.

---

## 🚀 Features

- Employee management (Create, View, Delete)
- Date-based attendance tracking
- Bulk attendance marking for all employees
- Edit attendance for previous dates
- Attendance status tracking (Present / Absent / Leave)
- Dynamic attendance summary (counts per status)
- Responsive and user-friendly UI

---

## 🛠️ Tech Stack

### Frontend
- React (Client-Side Rendering)
- Tailwind CSS
- Axios
- React DatePicker

### Backend
- Django
- Django REST Framework
- PostgreSQL (or SQLite for development)

---

## 📁 Project Structure

```
├── 📁 backend
│   ├── 📁 backend
│   │   ├── 🐍 __init__.py
│   │   ├── 🐍 asgi.py
│   │   ├── 🐍 settings.py
│   │   ├── 🐍 urls.py
│   │   └── 🐍 wsgi.py
│   │   ├── 📁 Scripts
│   │   │   ├── 📄 Activate.ps1
│   │   │   ├── 📄 activate
│   │   │   ├── 📄 activate.bat
│   │   │   ├── 📄 deactivate.bat
│   │   │   ├── ⚙️ django-admin.exe
│   │   │   ├── ⚙️ dotenv.exe
│   │   │   ├── ⚙️ pip.exe
│   │   │   ├── ⚙️ pip3.12.exe
│   │   │   ├── ⚙️ pip3.exe
│   │   │   ├── ⚙️ python.exe
│   │   │   ├── ⚙️ pythonw.exe
│   │   │   └── ⚙️ sqlformat.exe
│   │   └── 📄 pyvenv.cfg
│   ├── 📁 management_system
│   │   ├── 📁 migrations
│   │   │   ├── 🐍 0001_initial.py
│   │   │   └── 🐍 __init__.py
│   │   ├── 🐍 __init__.py
│   │   ├── 🐍 admin.py
│   │   ├── 🐍 apps.py
│   │   ├── 🐍 models.py
│   │   ├── 🐍 serializers.py
│   │   ├── 🐍 tests.py
│   │   ├── 🐍 urls.py
│   │   └── 🐍 views.py
│   └── 🐍 manage.py
├── 📁 frontend
│   ├── 📁 public
│   │   └── 🖼️ vite.svg
│   ├── 📁 src
│   │   ├── 📁 Context
│   │   │   └── 📄 appContext.jsx
│   │   ├── 📁 assets
│   │   │   └── 🖼️ react.svg
│   │   ├── 📁 components
│   │   │   ├── 📄 AttendenceCard.jsx
│   │   │   ├── 📄 CreateEmployee.jsx
│   │   │   ├── 📄 DropDownButton.jsx
│   │   │   ├── 📄 EmployeeList.jsx
│   │   │   ├── 📄 Layout.jsx
│   │   │   ├── 📄 Navbar.jsx
│   │   │   ├── 📄 NoEmployee.jsx
│   │   │   └── 📄 Sidebar.jsx
│   │   ├── 📁 pages
│   │   │   ├── 📄 Employees.jsx
│   │   │   ├── 📄 Home.jsx
│   │   │   └── 📄 MarkAttendence.jsx
│   │   ├── 🎨 App.css
│   │   ├── 📄 App.jsx
│   │   ├── 🎨 index.css
│   │   └── 📄 main.jsx
│   ├── ⚙️ .gitignore
│   ├── 📝 README.md
│   ├── 📄 eslint.config.js
│   ├── 🌐 index.html
│   ├── ⚙️ package-lock.json
│   ├── ⚙️ package.json
│   └── 📄 vite.config.js
├── ⚙️ .gitignore
└── 📝 Readme.md
```
