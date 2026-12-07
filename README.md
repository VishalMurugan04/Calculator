# Ex.06 Design of a Standard Calculator
## Date:07-12-2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
```
<html>
    <head>
        <h1>Simple Calculator</h1>
       <style>
            .x{
                display: flex;
                justify-content: center;
                margin:20px;
            }
            .input{
                width:45px;
                height:45px;
                margin:20px;
                background-color:rgb(198, 17, 17);
            }
            .x input{
                width: 40px;
                height:40px;
                background-color:rgb(255, 255, 255);
                text-align:center;
                margin:5px;
            }
            h1{
                text-align:center;
            }
            #cal {
            display: block;
            margin: 0 auto 20px auto;
            width: 190px;
            height: 60px;
            font-size: 18px;
            text-align: right;
            padding-right: 10px;
            }
            .box {
            width: 220px;
            margin: 15px;
            padding: 20px;
            background-color: gold;
            border: 3px solid, grey;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
          }
          .x input:hover {
            background-color: rgb(0, 0, 0);
            color: white;
          }
          body{
            display: flex;
            justify-content: center;
            flex-direction: column;
            align-items: center;
            height: 100vh;
            background-color: white;
          }
        
        </style>
    </head>
    <body>
        <div class="box">
            <input type="text" id="cal">
            <div class="x">
                <input type="button" value="1" onclick="cal.value+='1'">
                <input type="button" value="2" onclick="cal.value+='2'">
                <input type="button" value="3" onclick="cal.value+='3'">
                <input type="button" value="+" onclick="cal.value+='+'">
            </div>
            <div class="x">
                <input type="button" value="4" onclick="cal.value+='4'">
                <input type="button" value="5" onclick="cal.value+='5'">
                <input type="button" value="6" onclick="cal.value+='6'">
                <input type="button" value="-" onclick="cal.value+='-'">
            </div>
            <div class="x">
                <input type="button" value="7" onclick="cal.value+='7'">
                <input type="button" value="8" onclick="cal.value+='8'">
                <input type="button" value="9" onclick="cal.value+='9'">
                <input type="button" value="*" onclick="cal.value+='*'">
            </div>
            <div class="x">
                <input type="button" value="0" onclick="cal.value='0'">
                <input type="button" value="c" onclick="cal.value=''">
                <input type="button" value="=" onclick="cal.value=eval(cal.value)">
                <input type="button" value="/" onclick="cal.value+='/'">
            </div>
        </div>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)
## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
