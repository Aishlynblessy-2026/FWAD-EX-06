EX-6 Design of a Standard Calculator
Date: 17/11/2026
AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Calculator</title>
<style>
body{font-family:Arial;background:#f2f2f2;text-align:center}
.calculator{width:320px;margin:50px auto;background:white;padding:20px;border-radius:10px;box-shadow:0 0 10px gray}
#display{width:95%;height:50px;font-size:24px;text-align:right;margin-bottom:15px}
button{width:65px;height:50px;font-size:20px;margin:5px;cursor:pointer}
.clear{background:red;color:white}
.equal{background:green;color:white}
</style>
</head>
<body>
<div class="calculator">
<h2>Calculator</h2>
<input type="text" id="display" readonly>
<br>
<button onclick="clearDisplay()" class="clear">C</button>
<button onclick="append('/')">/</button>
<button onclick="append('*')">*</button>
<button onclick="deleteLast()">⌫</button>
<br>
<button onclick="append('7')">7</button>
<button onclick="append('8')">8</button>
<button onclick="append('9')">9</button>
<button onclick="append('-')">-</button>
<br>
<button onclick="append('4')">4</button>
<button onclick="append('5')">5</button>
<button onclick="append('6')">6</button>
<button onclick="append('+')">+</button>
<br>
<button onclick="append('1')">1</button>
<button onclick="append('2')">2</button>
<button onclick="append('3')">3</button>
<button onclick="calculate()" class="equal">=</button>
<br>
<button onclick="append('0')">0</button>
<button onclick="append('.')">.</button>
</div>
<script>
function append(value){document.getElementById("display").value+=value;}
function clearDisplay(){document.getElementById("display").value="";}
function deleteLast(){let d=document.getElementById("display");d.value=d.value.slice(0,-1);}
function calculate(){let d=document.getElementById("display");try{d.value=eval(d.value);}catch{d.value="Error";}}
</script>
</body>
</html>

OUTPUT:
<img width="1895" height="916" alt="Screenshot 2026-12-27 174818" src="https://github.com/user-attachments/assets/f16ca0d1-b920-434b-bf34-56fdfa011830" />


RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
