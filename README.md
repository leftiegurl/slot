# Ex03 Time Table
## Date:07.12.2026
## NAME: DHARSHA.S
## REFERENCE.NO: 26014588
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
'''
<!DOCTYPE html>
<html>
<head>
    <title> Slot Time Table</title>

    <style>
        body {
            background-color: #f0f8ff;
            font-family: Georgia, serif;
        }

        /* Top College Image */
        .header {
            text-align: center;
            margin: 20px;
        }

        .header img {
            width: 90%;
            max-width: 1000px;
            height: auto;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: #173b70;
            margin: 20px;
        }

        table {
            width: 95%;
            margin: auto;
            border-collapse: collapse;
            text-align: center;
            background-color: #5bd0dc;
        }

        th {
            background-color: #ffdf32;
            color: #172554;
            padding: 15px;
            border: 3px solid #267c68;
        }

        td {
            border: 3px solid #267c68;
            padding: 15px;
            font-weight: bold;
            color: #073b4c;
        }

        .time {
            background-color: #ffe45e;
        }

        .subjects {
            background-color: #65d4df;
        }

        .free {
            background-color: #b7e4c7;
        }

        .lunch {
            background-color: #f6a6c1;
            color: #6b1741;
            letter-spacing: 5px;
        }

    </style>
</head>

<body>

    <!-- College Image at Top -->
    <div class="header">
        <img src="/static/logo.png"
             alt="Saveetha Engineering College">
    </div>

    <h2>SLOT TIME TABLE</h2>

    <table>

        <tr>
            <th>Day / Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <td class="time">8 - 10</td>
            <td class="subjects">Fundamentals of C Programming</td>
            <td class="subjects">Communicative English</td>
            <td class="subjects">Physics for Quantum Computation</td>
            <td class="subjects">Statistics and Numerical Methods</td>
            <td class="subjects">Fundamentals of C Programming</td>
        </tr>

        <tr>
            <td class="time">10 - 12</td>
            <td class="free">FREE SLOT</td>
            <td class="subjects">Fundamentals of Web Application Development</td>
            <td class="subjects">Principles of Chemistry in Engineering</td>
            <td class="free">FREE SLOT</td>
            <td class="subjects">Statistics and Numerical Methods</td>
        </tr>

        <tr>
            <td class="time">12 - 1</td>
            <td colspan="5" class="lunch">L U N C H</td>
        </tr>

        <tr>
            <td class="time">1 - 3</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
            <td class="subjects">Communicative English</td>
            <td class="subjects">Fundamentals of Web Application</td>
            <td class="subjects">Soft Skills</td>
        </tr>

        <tr>
            <td class="time">3 - 5</td>
            <td class="subjects">Statistics and Numerical Methods</td>
            <td class="free">FREE SLOT</td>
            <td class="subjects">Fundamentals of Web Application Development</td>
            <td class="subjects">Physics for Quantum Computation</td>
            <td class="subjects">Principles of Chemistry in Engineering</td>
        </tr>

    </table>

</body>
</html>
'''

## OUTPUT
##![alt text](<Screenshot 2026-12-13 123250.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
