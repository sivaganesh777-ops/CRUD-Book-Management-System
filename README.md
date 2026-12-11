# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations
# Date: 15.10.2026
**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.

### source code 

```
from django.db import models


class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=200)
    price = models.IntegerField()

    def __str__(self):
        return self.title
```
```

<!DOCTYPE html>
<html>
<head>
    <title>Book Management System</title>
</head>
<body>

    <h1>Book Management System</h1>

    <a href="{% url 'add_book' %}">Add New Book</a>

    <h2>Book Details</h2>

    <table border="1" cellpadding="10">
        <tr>
            <th>ID</th>
            <th>Title</th>
            <th>Author</th>
            <th>Price</th>
            <th>Action</th>
        </tr>

        {% for book in books %}
        <tr>
            <td>{{ book.id }}</td>
            <td>{{ book.title }}</td>
            <td>{{ book.author }}</td>
            <td>{{ book.price }}</td>
            <td>
                <a href="{% url 'update_book' book.id %}">Edit</a>
                |
                <a href="{% url 'delete_book' book.id %}">Delete</a>
            </td>
        </tr>
        {% endfor %}

    </table>

</body>
</html>
```
### output

<img width="1610" height="712" alt="Screenshot 2026-12-09 193148" src="https://github.com/user-attachments/assets/801d97ba-6e41-4976-bb22-8d0770217424" />
<img width="1610" height="732" alt="Screenshot 2026-12-09 193211" src="https://github.com/user-attachments/assets/c9c1129d-7e80-415c-a769-cd6387f42bb6" />
<img width="1610" height="732" alt="Screenshot 2026-12-09 193233" src="https://github.com/user-attachments/assets/8356f425-e1a1-4446-8695-541ffb9c73c2" />
<img width="1582" height="701" alt="Screenshot 2026-12-09 193306" src="https://github.com/user-attachments/assets/f8a13d86-e76a-4ee4-b2d4-c2ad08f71a61" />


**Expected Result:**

A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
