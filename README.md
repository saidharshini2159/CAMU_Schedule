# Ex08 CAMU Schedule using Bootstrap
## Date:20.12.2026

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
    <title>SLOT TIME TABLE</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>
    <center>
        <h3>SLOT TIME TABLE - SAI DHARSHINI S (26019085)</h3>
    </center>

    
    <table class="table table-stripped table-bordered">
    
        <tr class="bg-primary">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr class="bg-success" >
            <th>8-10</th>
            <td colspan="3">CA</td>
            <td>EMPD</td>
            <td>PY</td>
            <td>FREE SLOT</td>
        </tr>
        <tr class="bg-warning">
            <th >10-12</th>
            <td>JAP</td>
            <td>FWAD</td>
            <td>FWAD</td>
            <td>FREE SLOT</td>
            <td>EDM</td>
            <td>CA</td>
        </tr>
        <tr class="bg-light">
            <th>1-3</th>
            <td>FREE SLOT</td>
            <td>MAT</td>
            <td>MAT</td>
            <td>EMPD</td>
            <td>FREE SLOT</td>
            <td>JAP</td>
        </tr>
        <tr class="bg-danger">
            <th>3-5</th>
            <td colspan="2">FREE SLOT</td>
            <td>JAP</td>
            <td>CA</td>
            <td>EDM</td>
            <td>MAT</td>
        </tr>
  
    </table>

</body>
</html>
```
## OUTPUT:
<img width="1917" height="976" alt="スクリーンショット 2026-12-19 210457" src="https://github.com/user-attachments/assets/bfe2ff03-b626-448c-aa37-bd9ed163c71a" />
