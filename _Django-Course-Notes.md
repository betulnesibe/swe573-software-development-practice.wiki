# Course: Django ile Web Geliştirme – BTK Akademi
Course project can be found [here](https://github.com/betulnesibe/learning-projects/tree/main/btk_djangoCourse).

## 1. Introduction

### 1.1 About Django
- Django is a web development framework that works on the server-side (backend).
- Alternatives include ASP.NET, PHP, Node.js.
- Unlike static HTML, Django processes requests and dynamically generates HTML:
  - HTML alone: The server serves static files, which remain unchanged.
  - Django + HTML: Django dynamically alters HTML based on database queries, logic, etc.

### 1.2 Setup & Installation
- **Command-line tools:** Install Python from [python.org](https://www.python.org/) and Django from [djangoproject.com](https://www.djangoproject.com/).
- **Commands:**
  - `python --version`: Check the installed Python version (python3 for MacOS).
  - `pip install django`: Install Django (pip3 for MacOS). Use pip install django --timeout=100 if there are timeout errors.
  - `pip freeze`: List installed Python libraries.
  - Basic navigation commands:
    - `cls`: Clear terminal screen.
    - `dir`: List directory contents (ls for MacOS).
    - `cd DIR_NAME`: Change directory; use .. to go up one level.
    - `mkdir DIR_NAME`: Create a new directory.
  - Virtual environment:
    - `python -m venv VIRENV_NAME`: Create a virtual environment.
    - `.\VIRENV_NAME\Scripts\activate`: Activate the virtual environment.
    - `deactivate`: Deactivate the virtual environment.
  - Django commands:
    - `django-admin startproject PROJECTNAME`: Create a new Django project.
    - `python manage.py runserver`: Start the Django development server.
    - `django-admin startapp APPNAME`: Create a new app inside the project.
  - Git Commands:
    - `git init`: Initialize a Git repository in the current folder.
    - `git remote add origin <repo-url>`: Link the local repository to a remote GitHub repository.
    - `git add .`: Stage all files for commit.
    - `git commit -m "Initial commit - Django project setup"`: Commit the staged files.
    - `git push -u origin main`: Push changes to the GitHub repository.

### Notes:
- Virtual Environments: Always use a virtual environment to manage dependencies.
- VS Code vs. Visual Studio:
  - VS Code: Lightweight and ideal for frontend integration (React, etc.).
  - Visual Studio: A full-featured IDE for larger projects.
  - For more, see [FreeCodeCamp's guide](https://www.freecodecamp.org/news/visual-studio-vs-visual-studio-code/).
- Recommended VS Code Extensions:
  - Python
  - Django
  - Emmet: Add the following to settings.json for better HTML formatting: `"emmet.includeLanguages": { "django-html": "html" }`

### 1.3 Django Apps
- A Django project can contain multiple apps, e.g., a "Courses" app may have sub-apps for "Admin" and "Account."
- Every app must be registered in `INSTALLED_APPS` in `settings.py`.
- App files are organized as follows:
  - models.py: Database models.
  - views.py: Request-handling logic.
  - urls.py: Routing logic.
- At least one app is required for every project.

### 1.4 Summary
1. Create a project folder and set up a virtual environment.
2. Install Django and create the project and apps.
3. Register apps in `settings.py`.

---

## 2. URLs & Views

### 2.1 Request & Response
- Request: The user sends a request to the server (e.g., for index.html or to save data in the database).
- Response: The server processes the request and sends back the appropriate response.

### 2.2 URLs & Views
#### URLs
- Define URL patterns in `urls.py` using the `path()` function.
- Define URL patterns in `urls.py`:
  ```python
  from django.urls import path
  from . import views
  
  urlpatterns = [
      path("", views.home),
      path("courses/", views.courses),
  ]
- Dynamic URL patterns: 
  ```python
  # Accepts a category variable in the URL
  path("<category>/", views.get_courses_by_category)
  
  def get_courses_by_category(request, category):
    return HttpResponse(f"{category} Courses")
- Named paths:
  ```python
  path("courses/<str:category_name>/", views.get_courses, name="category_courses")
#### Views
- Define views in views.py:
  ```python
  from django.http import HttpResponse
  
  def home(request):
      return HttpResponse("Welcome to Home!")
- Redirecting:
  ```python
  from django.shortcuts import redirect
  def redirect_view(request):
    return redirect("url_name")

---

## 3. Templates & Static Files

### 3.1 HTML in Django
- Use templates instead of inline HTML for maintainability.

### 3.2 Templates
- Store templates in `templates` folders within apps or at the project level.
- Use `render()` to serve templates:
  ```python
  from django.shortcuts import render
    
  def home(request):
      return render(request, "home.html")

### 3.3 Layouts
- Use layouts for common elements (e.g., headers, footers).
- Create a base layout (e.g., `layout.html`) and extend it for specific pages.
  ```html
  <html>
      <head>{% block head %}{% endblock %}</head>
      <body>
          <header>Header Content</header>
          {% block content %}{% endblock %}
      </body>
  </html>
- Define dynamic content areas with `{% block %}`:
  ```html
  {% block content %}
  {% endblock %}
- Extend layouts in other templates:
  ```html
  {% extends "layout.html" %}
  {% block content %}
      <h1>Home Page</h1>
  {% endblock %}

### 3.4 Partial Templates
- Reusable components (e.g., navigation bars) can be stored in `partials/` or `includes/` folders:
  ```html
  {% include "partials/_navbar.html" %}

### 3.5 Working with Dynamic Data
- Pass data to templates using dictionaries:
  ```python
  return render(request, 'template.html', {'key': value})

### 3.6 Filtering Data
- Use Django filters for dynamic data display:
  ```html
  {% if condition %}
      {{ data }}
  {% endif %}

### 3.7 Static Files
- Create a `static` folder for CSS, JS, and images.
- Reference files with `{% static %}`:
  ```html
  {% load static %}
  <link rel="stylesheet" href="{% static 'css/style.css' %}">
  <img src="{% static 'images/logo.png' %}" alt="Logo">

---

## 4. Django Models

### 4.1 Overview
- Models define database structure using Python classes.
- Migrations sync models with the database.

### 4.2 Creating Models
- Define models in `models.py` using classes:
- Example:
  ```python
  from django.db import models
  class Course(models.Model):
      title = models.CharField(max_length=100)
      description = models.TextField()
      is_active = models.BooleanField(default=True)

### 4.3 Migrations
- Sync models with the database:
    - `python manage.py makemigrations`: Create migration files.
    - `python manage.py migrate`: Apply migrations.

### 4.4 Adding Data
- Use the Django shell to add data:
    ```python
    from courses.models import Course
    course = Course(title="Django Basics", is_active=True)
    course.save()

### 4.5 Querying Data
- Retrieve data:
    ```python
    Course.objects.all()
    Course.objects.filter(is_active=True)

### 4.6 Filtering Data
- Advanced filtering with query operators:
  - `__contains`, `__startswith`, `__endswith`
  - Example:
  ```python
  Course.objects.filter(title__contains="Django")

---

## 5. Admin Panel

- Django provides a built-in admin interface for managing application data.
- Accessible via `http://127.0.0.1:8000/admin/`.
- Default admin app is included in `INSTALLED_APPS` in `settings.py`.
- To use the admin panel:
  1. Create a superuser:
  ```python
  python manage.py createsuperuser
  2. Add models to the admin interface:
  ```python
  from django.contrib import admin
  from .models import ModelName
  
  admin.site.register(ModelName)
  3. Customize the admin interface by overriding `Admin` classes.
  ```python
  class CustomAdmin(admin.ModelAdmin):
      list_display = ('field1', 'field2', 'field3')
  admin.site.register(ModelName, CustomAdmin)

---

## 6. Django Model Relations

- One-to-Many Relationship:
    ```python
    class Category(models.Model):
        name = models.CharField(max_length=100)

    class Course(models.Model):
        category = models.ForeignKey(Category, on_delete=models.CASCADE)
- Many-to-Many Relationship:
    ```python
    class Student(models.Model):
        name = models.CharField(max_length=100)
        courses = models.ManyToManyField(Course)
- One-to-One Relationship:
    ```python
    class Profile(models.Model):
        user = models.OneToOneField(User, on_delete=models.CASCADE)

---

## 7. Django Forms

- Forms handle user input and integrate with models.
- Create a form class:
  ```python
  from django import forms
  
  class CourseForm(forms.Form):
      title = forms.CharField(max_length=100)
      description = forms.Textarea()
- Model forms:
  ```python
  from django.forms import ModelForm
  from .models import Course
  
  class CourseForm(ModelForm):
      class Meta:
          model = Course
          fields = ['title', 'description']
- Use forms in views:
  ```python
  def course_create(request):
      form = CourseForm(request.POST or None)
      if form.is_valid():
          form.save()
- Render forms in templates:
  ```html
  <form method="post">
      {% csrf_token %}
      {{ form.as_p }}
      <button type="submit">Submit</button>
  </form>

---

## 8. File Uploads

- Add a `FileField` or `ImageField` to a model:
    ```python
    class Document(models.Model):
      title = models.CharField(max_length=100)
      file = models.FileField(upload_to='documents/')
- Handle file uploads in forms:
    ```python
    def upload_file(request):
    if request.method == 'POST':
        form = UploadForm(request.POST, request.FILES)
        if form.is_valid():
            form.save()
- Configure media settings in settings.py:
    ```python
    MEDIA_URL = '/media/'
    MEDIA_ROOT = BASE_DIR / 'media' 

---

## 9. Membership System

- Use Django's built-in `User` model for authentication or create a custom model.
- Extend the user model with a `Profile` model for additional fields.
- Register and authenticate users:
    ```python
    from django.contrib.auth.models import User
    from django.contrib.auth import authenticate, login, logout
- Example for user registration:
    ```python
    user = User.objects.create_user(username='user', password='pass')
    user.save()
- Use `django.contrib.auth` views for login/logout:
    ```python
    path('login/', auth_views.LoginView.as_view(template_name='login.html'))

---

## 10. Publishing

- Deploy with services like Heroku, Docker, AWS, Google.
- Ensure `DEBUG` is set to `False` in `settings.py` for production.

---

## 11. RESTful APIs

- Use Django REST Framework (DRF) to build APIs: `pip install djangorestframework`
- Create a serializer:
  ```python
  from rest_framework import serializers
  from .models import Course

  class CourseSerializer(serializers.ModelSerializer):
      class Meta:
          model = Course
          fields = '__all__'
- Create API view:
  ```python
  from rest_framework.views import APIView
  from rest_framework.response import Response

  class CourseList(APIView):
      def get(self, request):
          courses = Course.objects.all()
          serializer = CourseSerializer(courses, many=True)
          return Response(serializer.data)
- Add API URLs:
  ```python
   path('api/courses/', CourseList.as_view())