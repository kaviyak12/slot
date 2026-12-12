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

```

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Weekly Timetable</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 24px;
      font-family: Arial, sans-serif;
      background: #f3f6f9;
      color: #19324d;
    }

    h1 {
      margin: 0 0 8px;
      font-size: 26px;
    }

    .week {
      margin: 0 0 20px;
      color: #667b8d;
    }

    .table-container {
      overflow-x: auto;
      background: white;
      border: 1px solid #d4dce3;
      border-radius: 8px;
      box-shadow: 0 4px 14px #18324d12;
    }

    table {
      width: 100%;
      min-width: 850px;
      border-collapse: collapse;
      table-layout: fixed;
    }

    th,
    td {
      height: 70px;
      padding: 8px;
      border: 1px solid #d7dfe5;
      vertical-align: top;
    }

    thead th {
      height: auto;
      padding: 14px 8px;
      background: #eaf1f6;
      color: #59758c;
      text-align: center;
    }

    .time {
      width: 100px;
      background: #eaf1f6;
      color: #59758c;
      text-align: right;
      vertical-align: middle;
    }

    .class {
      display: block;
      min-height: 54px;
      padding: 8px;
      border: 1px solid #4d9cc5;
      border-radius: 4px;
      background: #78abc5;
      color: white;
      font-size: 14px;
      line-height: 1.35;
    }

    .empty {
      background: #fff;
    }

    @media (max-width: 600px) {
      body {
        padding: 12px;
      }

      h1 {
        font-size: 21px;
      }
    }
  </style>
</head>

<body>
  <h1>My Weekly Timetable</h1>
  <p class="week">Week: December 6–12, 2026</p>

  <div class="table-container">
    <table>
      <thead>
        <tr>
          <th class="time">Time</th>
          <th>Sunday<br>12/6</th>
          <th>Monday<br>12/7</th>
          <th>Tuesday<br>12/8</th>
          <th>Wednesday<br>12/9</th>
          <th>Thursday<br>12/10</th>
          <th>Friday<br>12/11</th>
          <th>Saturday<br>12/12</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <th class="time">8:00 am</th>
          <td class="empty"></td>
          <td rowspan="2"><span class="class">Digital Electronics</span></td>
          <td rowspan="4"><span class="class">Calculus and Matrix Algebra</span></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td rowspan="2"><span class="class">Python Programming</span></td>
          <td class="empty"></td>
        </tr>

        <tr>
          <th class="time">9:00 am</th>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
        </tr>

        <tr>
          <th class="time">10:00 am</th>
          <td class="empty"></td>
          <td rowspan="2"><span class="class">Python Programming</span></td>
          <td class="empty"></td>
          <td rowspan="2"><span class="class">Public Speaking</span></td>
          <td class="empty"></td>
          <td rowspan="2"><span class="class">Digital Electronics</span></td>
        </tr>

        <tr>
          <th class="time">11:00 am</th>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
        </tr>

        <tr>
          <th class="time">12:00 pm</th>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
          <td class="empty"></td>
        </tr>

        <tr>
          <th class="time">1:00 pm</th>
          <td class="empty"></td>
          <td class="empty"></td>
          <td><span class="class">Fundamentals of Web Application</span></td>
          <td><span class="class">Mentor Meet</span></td>
          <td><span class="class">Fundamentals of Web Application</span></td>
          <td class="empty"></td>
          <td><span class="class">Public Speaking</span></td>
        </tr>
      </tbody>
    </table>
  </div>
</body>
</html>>

```

 
## OUTPUT

![alt text](<Screenshot 2026-12-11 123941.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
