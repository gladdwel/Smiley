# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07/12/2026
## REF NO: 26013221
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
index.html
<!DOCTYPE html>
<html>
<head>
    <title>Smiley</title>

    <style>
        .face {
            width: 250px;
            height: 250px;
            background: yellow;
            border: 5px solid black;
            border-radius: 50%;
            position: relative;
        }

        .eye {
            width: 25px;
            height: 25px;
            background: black;
            border-radius: 50%;
            position: absolute;
            top: 70px;
        }

        .left {
            left: 60px;
        }

        .right {
            right: 60px;
        }

        .mouth {
            width: 100px;
            height: 50px;
            border-bottom: 8px solid black;
            border-radius: 50%;
            position: absolute;
            bottom: 55px;
            left: 70px;
        }
    </style>
</head>

<body>

    <div class="face">
        <div class="eye left"></div>
        <div class="eye right"></div>
        <div class="mouth"></div>
    </div>

</body>
</html>


## OUTPUT

<img width="1162" height="733" alt="Screenshot 2026-12-04 224353" src="https://github.com/user-attachments/assets/978d4dbf-c778-4613-a60b-e19f807c67aa" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
