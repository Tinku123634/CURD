# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION


## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
```


**students/views.py**

```python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

# READ operation
def home(request):
    students = Student.objects.all()
    return render(request, 'home.html', {'students': students})


# CREATE operation
def add(request):
    if request.method == 'POST':
        name = request.POST['name']
        email = request.POST['email']

        Student.objects.create(
            name=name,
            email=email
        )

        return redirect('/')

    return redirect('/')


# UPDATE operation
def update(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()

        return redirect('/')

    return render(request, 'update.html', {'student': student})


# DELETE operation
def delete(request, id):
    student = get_object_or_404(Student, id=id)

    if request.method == 'POST':
        student.delete()

    return redirect('/')
```



**students/urls.py**

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]
```



**StudentCRUD/urls.py**

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```



**students/templates/home.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD Application</title>

    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            text-align: center;
        }

        h1 {
            color: darkblue;
        }

        .container {
            background: white;
            width: 80%;
            margin: 30px auto;
            padding: 25px;
            border-radius: 10px;
        }

        input {
            padding: 10px;
            margin: 10px;
            width: 250px;
        }

        button {
            padding: 10px 20px;
            background: green;
            color: white;
            border: none;
            cursor: pointer;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 25px;
        }

        th, td {
            padding: 12px;
            border: 1px solid black;
        }

        th {
            background: darkblue;
            color: white;
        }

        .update {
            background: orange;
            text-decoration: none;
            color: white;
            padding: 8px;
        }

        .delete {
            background: red;
            color: white;
            padding: 8px;
        }
    </style>
</head>

<body>

    <h1>Student Management System</h1>

    <div class="container">

        <h2>Add Student</h2>

        <form method="POST" action="{% url 'add' %}">
            {% csrf_token %}

            <input type="text" name="name"
                   placeholder="Enter Student Name" required>

            <input type="email" name="email"
                   placeholder="Enter Student Email" required>

            <button type="submit">Add Student</button>
        </form>

        <h2>Student Records</h2>

        <table>
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Update</th>
                <th>Delete</th>
            </tr>

            {% for student in students %}
            <tr>
                <td>{{ student.id }}</td>
                <td>{{ student.name }}</td>
                <td>{{ student.email }}</td>

                <td>
                    <a class="update"
                       href="{% url 'update' student.id %}">
                       Edit
                    </a>
                </td>

                <td>
                    <form method="POST"
                          action="{% url 'delete' student.id %}">
                        {% csrf_token %}

                        <button class="delete" type="submit">
                            Delete
                        </button>
                    </form>
                </td>
            </tr>

            {% empty %}
            <tr>
                <td colspan="5">No student records found.</td>
            </tr>
            {% endfor %}
        </table>

    </div>

</body>
</html>
```


**students/templates/update.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Update Student</title>

    <style>
        body {
            font-family: Arial;
            background: #f2f2f2;
            text-align: center;
        }

        .container {
            background: white;
            width: 400px;
            margin: 100px auto;
            padding: 30px;
            border-radius: 10px;
        }

        input {
            padding: 12px;
            width: 90%;
            margin: 10px;
        }

        button {
            padding: 12px 25px;
            background: orange;
            color: white;
            border: none;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <div class="container">

        <h2>Update Student Details</h2>

        <form method="POST">
            {% csrf_token %}

            <input type="text" name="name"
                   value="{{ student.name }}" required>

            <input type="email" name="email"
                   value="{{ student.email }}" required>

            <button type="submit">Update Student</button>

        </form>

        <br>

        <a href="/">Back to Home</a>

    </div>

</body>
</html>
```




## OUTPUT

![alt text](<../Screenshot 2026-12-07 125748.png>)

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.