# Ex02 Time Table
## Date:22/10/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM

'''

<!DOCTYPE html>
<html>
<head>
    <title>College Slot Timetable</title>

    <style>
        body {
            background-color: white;
            font-family: "Times New Roman", serif;
        }

        .header {
            text-align: center;
            margin-top: 20px;
        }

        .header img {
            width: 380px;
            height: 100px;
            object-fit: contain;
        }

        h3 {
            text-align: center;
            margin-top: 15px;
        }

        table {
            border-collapse: collapse;
            margin: 20px auto;
            text-align: center;
            width: 75%;
            border: 4px solid #777;
        }

        th {
            background-color: yellow;
            padding: 10px;
            border: 2px solid #777;
        }

        td {
            background-color: #00CED1;
            padding: 12px;
            border: 2px solid #777;
            font-size: 14px;
            font-weight: bold;
        }

        .time {
            background-color: yellow;
            font-weight: bold;
        }

        .lunch {
            background-color: #00CED1;
            font-weight: bold;
            letter-spacing: 3px;
        }

        .details {
            width: 55%;
            margin-top: 25px;
        }

        .details th,
        .details td {
            background-color: white;
            padding: 7px;
            border: 1px solid black;
            text-align: left;
        }

        .details th {
            text-align: center;
        }
    </style>
</head>

<body>

    <!-- COLLEGE LOGO -->
    <div class="header">
        <img src="/static/logo.png" alt="College Logo">
        <h2>MY COLLEGE</h2>
    </div>

    <!-- MAIN TIMETABLE -->
    <h3>WEEKLY SLOT TIME TABLE - 2026</h3>

    <table>

        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <td class="time">8-9 AM</td>
            <td>Digital Electronics</td>
            <td>Calculus and Matrix Algebra</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>Python Programming</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <td class="time">9-10 AM</td>
            <td>Digital Electronics</td>
            <td>Calculus and Matrix Algebra</td>
            <td>FREE SLOT</td>
            <td>FREE SLOT</td>
            <td>Python Programming</td>
            <td>FREE SLOT</td>
        </tr>

        <tr>
            <td class="time">10-11 AM</td>
            <td>Python Programming</td>
            <td>Calculus and Matrix Algebra</td>
            <td>FREE SLOT</td>
            <td>Public Speaking</td>
            <td>FREE SLOT</td>
            <td>Digital Electronics</td>
        </tr>

        <tr>
            <td class="time">11-12 PM</td>
            <td>Python Programming</td>
            <td>Calculus and Matrix Algebra</td>
            <td>FREE SLOT</td>
            <td>Public Speaking</td>
            <td>FREE SLOT</td>
            <td>Digital Electronics</td>
        </tr>

        <tr>
            <td class="time">12-1 PM</td>
            <td colspan="6" class="lunch">L U N C H</td>
        </tr>

        <tr>
            <td class="time">1-2 PM</td>
            <td>FREE SLOT</td>
            <td>Fundamentals of Web Applications</td>
            <td>Mentor Meet</td>
            <td>Fundamentals of Web Applications</td>
            <td>FREE SLOT</td>
            <td>Public Speaking</td>
        </tr>

        <tr>
            <td class="time">2-3 PM</td>
            <td>FREE SLOT</td>
            <td>Fundamentals of Web Applications</td>
            <td>Mentor Meet</td>
            <td>Fundamentals of Web Applications</td>
            <td>FREE SLOT</td>
            <td>Public Speaking</td>
        </tr>

    </table>

    <!-- SUBJECT DETAILS -->
    <h3>SUBJECT DETAILS</h3>

    <table class="details">

        <tr>
            <th>S.No.</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Digital Electronics</td>
        </tr>

        <tr>
            <td>2</td>
            <td>Python Programming</td>
        </tr>

        <tr>
            <td>3</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>

        <tr>
            <td>4</td>
            <td>Fundamentals of Web Applications</td>
        </tr>

        <tr>
            <td>5</td>
            <td>Public Speaking</td>
        </tr>

        <tr>
            <td>6</td>
            <td>Mentor Meet</td>
        </tr>

    </table>

</body>
</html>

'''


## OUTPUT

![alt text](<Screenshot 2026-12-11 123941.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
