# Django To-Do List Application

A functional To-Do List application built with Django for the backend and HTML/CSS for the frontend.

## Features

- ✅ Add new tasks
- ✅ Mark tasks as complete/incomplete
- ✅ Delete tasks
- ✅ Responsive design
- ✅ Clean, modern UI
- ✅ SQLite database (Django default)

## Tech Stack

- **Backend**: Python 3.x, Django 5.x
- **Frontend**: HTML5, CSS3
- **Database**: SQLite (Django default)

## Project Structure

```
todo_project/
├── manage.py
├── requirements.txt
├── todo_project/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── tasks/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations/
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── templates/
│   └── tasks/
│       └── task_list.html
└── static/
    └── css/
        └── style.css
```

## API Endpoints

- `GET /tasks/` - Fetch all tasks
- `POST /tasks/add/` - Add a new task
- `POST /tasks/<id>/update/` - Mark task as complete/incomplete
- `POST /tasks/<id>/delete/` - Delete a task

## Installation and Setup

1. **Clone or download the project files**

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   # On Windows
   venv\Scripts\activate
   # On Unix/MacOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run database migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Start the development server**
   ```bash
   python manage.py runserver
   ```

6. **Access the application**
   Open your browser and navigate to `http://127.0.0.1:8000/tasks/`

## Usage

1. **Adding Tasks**: Type a task in the input field and click "Add Task"
2. **Marking Complete**: Click the circular button (○) next to a task to mark it as complete (✓)
3. **Deleting Tasks**: Click the red × button to delete a task
4. **Viewing Tasks**: All tasks are displayed with their creation date

## Database Model

The Task model includes:
- `title`: CharField (max 200 characters)
- `is_completed`: BooleanField (default: False)
- `created_at`: DateTimeField (auto_now_add=True)

## Admin Panel

Access the Django admin panel at `http://127.0.0.1:8000/admin/` to manage tasks directly.

To create an admin user:
```bash
python manage.py createsuperuser
```

## Responsive Design

The application is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile devices

## Styling

The application features:
- Modern gradient backgrounds
- Smooth animations and transitions
- Hover effects
- Clean typography
- Accessible focus states
- Mobile-first responsive design
