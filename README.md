# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 18/12/2026
# Reference Number : 26012923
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
```
<!DOCTYPE html>
<html>
<head>
    <title>Winking Smiley</title>

    <style>
        body {
            background-color: #f0f4f8;
            text-align: center;
            font-family: Arial;
        }

        h2 {
            color: #34495e;
            margin-top: 50px;
        }

        canvas {
            background-color: white;
            border: 2px solid #ccc;
            border-radius: 10px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h2>Winking Smiley Face</h2>

    <canvas id="myCanvas" width="400" height="300"></canvas>

    <script>

        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        function drawFace() {
            ctx.beginPath();
            ctx.arc(200, 150, 100, 0, Math.PI * 2);
            ctx.fillStyle = "#FFD966";
            ctx.fill();
            ctx.strokeStyle = "#B8860B";
            ctx.lineWidth = 3;
            ctx.stroke();
        }

        function drawEyes() {

            // Left eye
            ctx.beginPath();
            ctx.arc(165, 120, 9, 0, Math.PI * 2);
            ctx.fillStyle = "black";
            ctx.fill();

            // Right winking eye
            ctx.beginPath();
            ctx.moveTo(220, 120);
            ctx.quadraticCurveTo(235, 135, 250, 120);
            ctx.lineWidth = 5;
            ctx.strokeStyle = "black";
            ctx.stroke();
        }

        function drawMouth() {
            ctx.beginPath();
            ctx.arc(200, 155, 45, 0.2, Math.PI - 0.2);
            ctx.lineWidth = 5;
            ctx.strokeStyle = "black";
            ctx.stroke();
        }

        function drawSmiley() {
            drawFace();
            drawEyes();
            drawMouth();
        }

        drawSmiley();

    </script>

</body>
</html>


```


## OUTPUT

![alt text](<Screenshot 2026-12-18 212108.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
