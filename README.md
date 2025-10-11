# Ex03 Time Table
# Date:05.10.2025
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body bgcolor="black">
    <center>
        <img src="saveetha logo.png" border-radius="10px" >
        <h1 style="font-size: 20px;">Muruga (25010165)</h1>
        <table border="4" cellspacing="3" cellpadding="10" row="3"  style="border-color:black; ">
             <tr>
                <th bgcolor="yellow">DAY</th>
                <th bgcolor="yellow">8-10</th>
                <th bgcolor="yellow">10-12</th>
                <th bgcolor="yellow">1-3</th>
                <th bgcolor="yellow">3-5</th>
            </tr>
            <tr>
                <td bgcolor="yellow" >MONDAY</td>
                <td bgcolor="skyblue">Free Period</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
                <td bgcolor="skyblue">Free Period</td>
                <td bgcolor="skyblue">PYTHON</td>
            </tr>
            <tr>
                <td bgcolor="yellow">TUESDAY</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
                <td bgcolor="skyblue">Free Period</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
                <td rowspan="4" bgcolor="skyblue">Free Period</td>
                
            </tr>
            <tr>
                <td bgcolor="yellow">WEDNESDAY</td>
                <td rowspan="2" bgcolor="skyblue">Free Period</td>
                <td rowspan="2" bgcolor="skyblue">PYTHON</td>
                <td bgcolor="skyblue">Mentor Meet</td>
              
            </tr>
            <tr>
                <td bgcolor="yellow">THURSDAY</td>
                <td bgcolor="skyblue">Free Period</td>
            </tr> 
            <tr>
                <td bgcolor="yellow">FRIDAY</td>
                <td bgcolor="skyblue">PYTHON</td>
                <td rowspan="2" bgcolor="skyblue">Free Period</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
          
            </tr> 
            <tr>
            <td bgcolor="yellow">SATURDAY</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
                <td bgcolor="skyblue">Free Period </td>
                <td bgcolor="skyblue">PYTHON</td>
              </tr>  
        </center>    
        </table>
        
        <table border="3" cellpadding="10" cellspacing="3" row="3" style="border-color: black;">
            
          <table border="3" style="margin-top:20px;"> 
            <tr>
                <th bgcolor="yellow">S No</th>
                <th bgcolor="yellow">Subject Code</th>
                <th bgcolor="yellow">Subject Name</th>
            </tr>
              <tr>
                <td bgcolor="yellow">1</td>
                <td bgcolor="skyblue">19A1414</td>
                <td bgcolor="skyblue">Fundamentals of web development</td>
            </tr> 
            <tr>
                <td bgcolor="yellow">2</td>
                <td bgcolor="skyblue">19A1303</td>
                <td bgcolor="skyblue">PYTHON</td>
            </tr> 
          </table> 
                
                
    </center>
</body>
</html>

```
# OUTPUT

![time table](https://github.com/user-attachments/assets/aa27531a-5a9c-49f8-afc9-689e16f5142d)


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
