# Ex02 Time Table
## Date: 03-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'timetable',
]
```
views.py
```
from django.shortcuts import render

def timetable(request):
    return render(request, 'timetable.html')
```
urls.py
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.timetable, name='timetable'),
]
```
timetable.html
```

<!DOCTYPE html>
<html>
<head>
    <title>Weekly Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: white;
            text-align: center;
        }

        h1 {
            color: #003366;
            font-size: 38px;
            margin-top: 25px;
        }

        table {
            width: 92%;
            margin: 25px auto;
            border-collapse: collapse;
            border: 2px solid black;
        }

        th {
            background-color: #064477;
            color: white;
            padding: 18px;
            font-size: 22px;
        }

        td {
            border: 1.5px solid black;
            padding: 20px 10px;
            height: 85px;
            font-size: 19px;
        }

        td:first-child {
            background-color: #e3efff;
            color: #003366;
            font-weight: bold;
            font-size: 22px;
        }
    </style>
</head>

<body>

    <h1>WEEKLY TIMETABLE</h1>

    <table>

        <tr>
            <th>DAY</th>
            <th>8 - 10</th>
            <th>10 - 12</th>
            <th>1 - 3</th>
            <th>3 - 5</th>
        </tr>

        <tr>
            <td>MON</td>
            <td>Fundamentals of<br>Web Development</td>
            <td>Engineering Mechanics &<br>Product Development</td>
            <td></td>
            <td>Digital<br>Electronic</td>
        </tr>

        <tr>
            <td>TUE</td>
            <td>Maths for AI</td>
            <td>Python<br>Programming</td>
            <td>Engineering Mechanics &<br>Product Development</td>
            <td>Fundamentals of<br>Web Development</td>
        </tr>

        <tr>
            <td>WED</td>
            <td>Maths for AI</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td>THU</td>
            <td>Fundamentals of<br>Web Development</td>
            <td>Python<br>Programming</td>
            <td>Public<br>Speaking</td>
            <td>Digital<br>Electronic</td>
        </tr>

        <tr>
            <td>FRI</td>
            <td>Maths for AI</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>

        <tr>
            <td>SAT</td>
            <td>Public<br>Speaking</td>
            <td>Python<br>Programming</td>
            <td>Career Development<br>Skill</td>
            <td></td>
        </tr>

    </table>

</body>
</html>
python manage.py runserver
```

## OUTPUT

<img width="1901" height="937" alt="image" src="https://github.com/user-attachments/assets/70a0275f-b149-47df-8e60-505ee83d8ed3" />
<img width="1901" height="347" alt="image" src="https://github.com/user-attachments/assets/6c14f590-c679-4325-8762-5eecd2236b93" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
