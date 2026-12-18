# Ex08 CAMU Schedule using Bootstrap
## Date:2/12/2026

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
```
<html>
    <head>
        <title>My Schedule</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
         <img src="logo.png"   width="1100" >
        <table  border="1" align="center" bgcolor="lightblue" >
            <tr>
                <th bgcolor="yellow">time and days</th>
                <th bgcolor="yellow">8:00-9:30</th>
                <th bgcolor="yellow">9:45-11:14</th>
                <th bgcolor="yellow">11:30-12:15</th>
                <th bgcolor="yellow">12:15-1:00</th>
                <th bgcolor="yellow">1:15-2:45</th>
                <th bgcolor="yellow">3:00-4:30</th>
            </tr>
            <tr>
                <th bgcolor="yellow">monday</th>
                <td> computer archticture</td>
                <td>web application</td>
                <td > mentor meet</td>
                <td colspan="3" align="center">-</td>
            </tr>
            <tr>
                <th bgcolor="yellow">tuesday</th>
                <td align="center">-</td>
                <td>mechanics</td>
                <td>mentor meet</td>
                <td align="center">-</td>
                <td>maths</td>
                <td>EDM</td>
            </tr>
            <tr>
                <th bgcolor="yellow">Wednesday</th>
                <td>web</td>
                <td align="center">-</td>
                <td  > mentor meet </td>
                <td colspan="2" align="center">-</td>
                <td>python</td>
            </tr>
            <tr>
                <th bgcolor="yellow">Thursday</th>
                <td>maths</td>
                <td>mechanics</td>
                <td colspan="3" align="center">-</td>
                <td>EEE</td>
            </tr>
            <tr>
                <th bgcolor="yellow">Friday</th>
                <td>computer</td>
                <td align="center">-</td>
                <td>mentor meet</td>
                <td colspan="2" align="center">-</td>
                <td>python</td>
            </tr>
            <tr>
                <th bgcolor="yellow">Saturday</th>
                <td align="center">-</td>
                <td>EDM</td>
                <td>mentor meet</td>
                <td align="center">-</td>
                <td>Maths</td>
                <td>python</td>
            </tr>

        </table>
        <table border="1" align="center" >
            <tr>
                <th bgcolor="yellow" >S.NO</th>
                <th bgcolor="yellow">Subject code</th>
                <th bgcolor="yellow">subject</th>
            </tr>
            <tr>
                <th bgcolor="yellow">1</th>
                <td>26ODJ148</td>
                <td>Fundamentals of web application</td>
            </tr>
            <tr>
                <th bgcolor="yellow">2</th>
                <td>4x1-20</td>
                <td>computer architecture</td>
            </tr>
            <tr>
                <th bgcolor="yellow">3</th>
                <td>26ODJ051</td>
                <td>matrix and calcus</td>
            </tr>
            <tr>
                <th bgcolor="yellow">4</th>
                <td>26ODJ157</td>
                <td>python</td>
            </tr>
            <tr>
                <th bgcolor="yellow">5</th>
                <td>26ODJ084</td>
                <td>Basic EEE</td>
            </tr>
            <tr>
                <th bgcolor="yellow">6</th>
                <td>26ODJ184</td>
                <td>EMPD</td>
            </tr>
        </table>
    </body>

</html>
```

## OUTPUT:
<img width="1896" height="976" alt="image" src="https://github.com/user-attachments/assets/844c5d71-8a46-4c74-9c4b-e5af36fcfb39" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
