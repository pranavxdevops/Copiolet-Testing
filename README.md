# My Django App

This is a simple Django application.

## Project Structure

```
my-django-app
├── my_django_app
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── manage.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd my-django-app
   ```

2. **Create a virtual environment:**
   ```
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```

4. **Run migrations:**
   ```
   python manage.py migrate
   ```

5. **Start the development server:**
   ```
   python manage.py runserver
   ```

## Usage

Access the application at `http://127.0.0.1:8000/`.

## Docker Instructions

To build and run the Docker container, use the following commands:

1. **Build the Docker image:**
   ```
   docker build -t my-django-app .
   ```

2. **Run the Docker container:**
   ```
   docker run -p 8000:8000 my-django-app
   ```

Access the application at `http://localhost:8000/`.

## License

This project is licensed under the MIT License.