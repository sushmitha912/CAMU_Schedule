# Ex08 CAMU Schedule using Bootstrap
## Date:18-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Weekly Time Table</title>

    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>

    <h1 align="center"><b>SUSHMITHA S.</b></h1>
    <h2 align="center"><b>WEEKLY TIME TABLE</b></h2>

    <table class="table">

        <tr class="bg-primary">
            <td>Day/Time</td>
            <td>8:00-9:30 AM</td>
            <td>9:45-11:15 AM</td>
            <td>11:30-12:15 PM</td>
            <td>1:15-2:45 PM</td>
            <td>3:00-4:30 PM</td>
        </tr>

        <tr class="bg-success">
            <td>Monday</td>
            <td>Python</td>
            <td>Web Application</td>
            <td>Mentor Meet</td>
            <td>Free Slot</td>
            <td>CA</td>
        </tr>

        <tr class="bg-warning">
            <td>Tuesday</td>
            <td>Python</td>
            <td>Maths</td>
            <td>Mentor Meet</td>
            <td>Maths</td>
            <td>EDM</td>
        </tr>

        <tr class="bg-success">
            <td>Wednesday</td>
            <td>Python</td>
            <td>Free Slot</td>
            <td>Mentor Meet</td>
            <td>Free Slot</td>
            <td>CA</td>
        </tr>

        <tr class="bg-warning">
            <td>Thursday</td>
            <td>English</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>CDS</td>
            <td>Web Application</td>
        </tr>

        <tr class="bg-success">
            <td>Friday</td>
            <td>Free Slot</td>
            <td>Free Slot</td>
            <td>Mentor Meet</td>
            <td>Free Slot</td>
            <td>BEEE</td>
        </tr>

        <tr class="bg-warning">
            <td>Saturday</td>
            <td>Free Slot</td>
            <td>EDM</td>
            <td>Mentor Meet</td>
            <td>English</td>
            <td>Web Application</td>
        </tr>

    </table>

    <h2 align="center"><b>SUBJECTS</b></h2>

    <table class="table">

        <tr class="bg-primary">
            <td>S.No</td>
            <td>Subject Name</td>
        </tr>

        <tr class="bg-success">
            <td>1</td>
            <td>Python Programming</td>
        </tr>

        <tr class="bg-warning">
            <td>2</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>

        <tr class="bg-danger">
            <td>3</td>
            <td>Mathematics</td>
        </tr>

        <tr class="bg-success">
            <td>4</td>
            <td>English</td>
        </tr>

        <tr class="bg-warning">
            <td>5</td>
            <td>Career Development Skills (CDS)</td>
        </tr>

        <tr class="bg-danger">
            <td>6</td>
            <td>Computer Architecture (CA)</td>
        </tr>

        <tr class="bg-success">
            <td>7</td>
            <td>Engineering Design and Modelling (EDM)</td>
        </tr>

        <tr class="bg-warning">
            <td>8</td>
            <td>Basic Electrical and Electronics Engineering (BEEE)</td>
        </tr>

    </table>

</body>
</html>
~~~

## OUTPUT:
<img width="1880" height="910" alt="Screenshot 2026-12-18 213042" src="https://github.com/user-attachments/assets/21c5119e-877c-47ba-a623-e7de55151239" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
