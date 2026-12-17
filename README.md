
# Web Technology Laboratory

Complete Web Technology Lab Programs with source code and execution instructions.

## Experiments

<details>
<summary><b>Program 1: Basic HTML Tags</b></summary>

**File:** `first_program.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Web Page</title>
</head>
<body>
    <marquee direction="right">Basic HTML Tags</marquee>

    <h1>Welcome to My Web Page</h1>
    <h2>HTML Introduction</h2>
    <h3>Basic Tags</h3>
    <h4>Web Development</h4>
    <h5>Learning HTML</h5>
    <h6>Thank You</h6>

    <p>
        HTML is a markup language used to create web pages.
        It provides the basic structure of a webpage using different tags.
    </p>

    <hr>

    <p>
        HTML is easy to learn.<br>
        We can create simple webpages using HTML tags.
    </p>

    <blockquote>
        Learning HTML is the first step towards web development.
    </blockquote>

    <pre>
Name : Student
Course : Computer Science
Subject : Web Technology
    </pre>

    <h3>Different Logical Styles</h3>
    <b>Bold Text</b><br>
    <i>Italic Text</i><br>
    <strong>Strong Text</strong><br>
    <em>Emphasized Text</em><br>
    <u>Underlined Text</u><br>
    <small>Small Text</small><br>
    <mark>Highlighted</mark><br>
    H<sub>2</sub>O<br>
    A<sup>2</sup> + B<sup>2</sup>
</body>
</html>
```

**Run:** Open `first_program.html` in a browser.

</details>

<details>
<summary><b>Program 2: Class Time Table (HTML Table)</b></summary>

**File:** `timetable.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>Time Table</title>
<style>
table {
    width: 95%;
    margin: auto;
    border-collapse: collapse;
    text-align: center;
}
th, td {
    border: 2px solid black;
    padding: 10px;
}
th {
    background-color: lightblue;
}
.break {
    background-color: orange;
    font-weight: bold;
}
.cns { background-color: pink; }
.os { background-color: lightgreen; }
.dbms { background-color: yellow; }
.lab { background-color: violet; }
.lab1 { background-color: rgb(46, 213, 225); }
.lab2 { background-color: rgb(209, 219, 13); }
tfoot {
    background-color: lightgray;
    font-weight: bold;
}
</style>
</head>
<body>

<h1 align="center">CLASS TIME TABLE</h1>

<table>
<thead>
<tr>
<th colspan="11">B.E. Computer Science & Engineering</th>
</tr>
<tr>
<th>Day</th>
<th>9-10</th>
<th>10-11</th>
<th>11-11:15</th>
<th>11:15-12:15</th>
<th>12:15-1:15</th>
<th>1:15-2:00</th>
<th>2:00-3:00</th>
<th>3:00-4:00</th>
<th>4:00-5:00</th>
</tr>
</thead>

<tbody>
<tr>
<th>Monday</th>
<td class="cns">CNS</td>
<td class="os">OS</td>
<td rowspan="5" class="break">BREAK</td>
<td class="dbms">DBMS</td>
<td>AI</td>
<td rowspan="5" class="break">LUNCH</td>
<td colspan="2" class="lab">Web Technology Lab</td>
<td>--</td>
</tr>

<tr>
<th>Tuesday</th>
<td class="os">OS</td>
<td class="dbms">DBMS</td>
<td>AI</td>
<td>CNS</td>
<td>--</td>
<td>--</td>
<td>--</td>
</tr>

<tr>
<th>Wednesday</th>
<td>AI</td>
<td class="cns">CNS</td>
<td class="os">OS</td>
<td>Web</td>
<td colspan="2" class="lab1">Computer Network Lab</td>
<td>--</td>
</tr>

<tr>
<th>Thursday</th>
<td class="dbms">DBMS</td>
<td>AI</td>
<td>OS</td>
<td>CNS</td>
<td colspan="2" class="lab2">Mini Project</td>
<td>--</td>
</tr>

<tr>
<th>Friday</th>
<td class="cns">CNS</td>
<td class="os">OS</td>
<td class="dbms">DBMS</td>
<td>AI</td>
<td>--</td>
<td>--</td>
<td>--</td>
</tr>

<tr>
<th>Saturday</th>
<td>--</td>
<td>--</td>
<td>--</td>
<td>--</td>
<td>--</td>
<td>--</td>
<td>--</td>
<td>--</td>
</tr>
</tbody>

<tfoot>
<tr>
<td colspan="11">Class Time Table - Academic Year 2026</td>
</tr>
</tfoot>
</table>

</body>
</html>
```

**Run:** Open `timetable.html` in a browser.

</details>

<details>
<summary><b>Program 3: CSS Selectors (External CSS)</b></summary>

**Files:** `index.html`, `style.css`

### index.html

```html
<!DOCTYPE html>
<html>
<head>
<title>CSS Selectors Demonstration</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<h2>External CSS Demonstration</h2>
<h3>Different CSS Selectors</h3>
<hr>

<p>
This paragraph demonstrates the use of an element selector.
CSS can change its color, font size, spacing and alignment.
</p>

<div>
This is a div element.<br>
<span>It demonstrates how CSS can style a complete block of content.</span>
</div>

<p>
This is a paragraph containing a
<span>highlighted span element</span>.
</p>

<p>
Today's date is
<time datetime="2026-09-28">September 28, 2026</time>.
</p>

<img src="Nature.png" alt="Nature Image">

<p>
Visit <a href="https://www.example.com">Example Website</a>
to see how hyperlinks can be styled.
</p>

<p class="highlight">
This paragraph uses a class selector.
</p>

<p id="special">
This paragraph uses an ID selector.
</p>

</body>
</html>
```

### style.css

```css
/* ELEMENT SELECTORS */

h2 {
    color: darkblue;
    text-align: center;
    font-family: Arial, sans-serif;
    font-size: 30px;
}

h3 {
    color: darkgreen;
    text-decoration: underline;
    font-family: Georgia, serif;
}

hr {
    border: 0;
    height: 3px;
    background-color: orange;
}

p {
    color: #333333;
    font-size: 18px;
    line-height: 1.6;
    font-family: Arial, sans-serif;
}

div {
    background-color: lightyellow;
    border: 2px solid orange;
    padding: 15px;
    margin: 15px 0;
}

span {
    color: red;
    font-weight: bold;
    background-color: #ffff99;
    padding: 3px;
}

time {
    color: purple;
    font-weight: bold;
    font-style: italic;
}

img {
    width: 300px;
    height: 200px;
    border: 4px solid darkblue;
    border-radius: 10px;
}

a {
    color: blue;
    text-decoration: none;
    font-weight: bold;
}

a:hover {
    color: red;
    text-decoration: underline;
}

/* CLASS SELECTOR */
.highlight {
    background-color: yellow;
    color: red;
}

/* ID SELECTOR */
#special {
    color: purple;
    font-weight: bold;
}

/* GROUP SELECTOR */
h2, h3 {
    letter-spacing: 1px;
}

/* DESCENDANT SELECTOR */
div span {
    color: blue;
}
```

**Run:** Open `index.html` in a browser. Keep both files in the same folder.

</details>

<details>
<summary><b>Program 4: Student Registration Form</b></summary>

**File:** `registration.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>Registration Form</title>

<style>
body {
    background-color: lightblue;
    font-family: Arial, sans-serif;
}

h1 {
    color: darkblue;
    text-align: center;
    font-size: 32px;
}

.form-container {
    width: 600px;
    margin: 30px auto;
    background-color: white;
    padding: 20px;
    border: 2px solid darkblue;
    border-radius: 10px;
}

table {
    width: 100%;
}

td {
    padding: 10px;
}

label {
    color: darkgreen;
    font-size: 17px;
    font-weight: bold;
}

input, select, textarea {
    width: 95%;
    padding: 8px;
    background-color: #f0f8ff;
    border: 1px solid gray;
    font-size: 15px;
}

input[type="radio"],
input[type="checkbox"] {
    width: auto;
}

input[type="submit"],
input[type="reset"] {
    width: 120px;
    background-color: darkblue;
    color: white;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
}

input[type="reset"] {
    background-color: darkred;
}
</style>
</head>

<body>

<div class="form-container">
<h1>Student Registration Form</h1>

<form>
<table>

<tr>
<td><label for="fname">First Name:</label></td>
<td><input type="text" id="fname" name="fname"
placeholder="Enter first name"></td>
</tr>

<tr>
<td><label for="lname">Last Name:</label></td>
<td><input type="text" id="lname" name="lname"
placeholder="Enter last name"></td>
</tr>

<tr>
<td><label for="email">Email:</label></td>
<td><input type="email" id="email" name="email"
required placeholder="Enter your email"></td>
</tr>

<tr>
<td><label for="password">Password:</label></td>
<td><input type="password" id="password" name="password"
placeholder="Enter password"></td>
</tr>

<tr>
<td><label>Gender:</label></td>
<td>
<input type="radio" name="gender" value="male"> Male
<input type="radio" name="gender" value="female"> Female
<input type="radio" name="gender" value="other"> Other
</td>
</tr>

<tr>
<td><label>Hobbies:</label></td>
<td>
<input type="checkbox" name="hobby" value="reading"> Reading
<input type="checkbox" name="hobby" value="music"> Music
<input type="checkbox" name="hobby" value="sports"> Sports
</td>
</tr>

<tr>
<td><label for="dob">Date of Birth:</label></td>
<td><input type="date" id="dob" name="dob"></td>
</tr>

<tr>
<td><label for="age">Age:</label></td>
<td><input type="number" id="age" name="age"
min="1" max="100"></td>
</tr>

<tr>
<td><label for="course">Course:</label></td>
<td>
<select id="course" name="course">
<option value="">--Select Course--</option>
<option value="be">B.E</option>
<option value="btech">B.Tech</option>
<option value="bca">BCA</option>
<option value="mca">MCA</option>
</select>
</td>
</tr>

<tr>
<td><label for="phone">Phone Number:</label></td>
<td>
<input type="tel" id="phone" name="phone"
pattern="[6-9][0-9]{9}" maxlength="10"
required placeholder="Enter mobile number">
</td>
</tr>

<tr>
<td><label for="address">Address:</label></td>
<td>
<textarea id="address" name="address" rows="4"
placeholder="Enter your address"></textarea>
</td>
</tr>

<tr>
<td><label for="photo">Upload Photo:</label></td>
<td><input type="file" id="photo" name="photo"></td>
</tr>

<tr>
<td colspan="2" style="text-align:center;">
<input type="submit" value="Register">
<input type="reset" value="Reset">
</td>
</tr>

</table>
</form>
</div>

</body>
</html>
```

**Run:** Open `registration.html` in a browser.

</details>

<details>
<summary><b>Program 6: Simple Calculator (JavaScript)</b></summary>

**File:** `calculator.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>Simple Calculator</title>

<style>
body {
    font-family: Arial;
    background-color: lightblue;
    text-align: center;
}

.calculator {
    width: 550px;
    margin: 30px auto;
    padding: 40px;
    background: white;
    border-radius: 15px;
    box-shadow: 0 0 15px gray;
}

h1 {
    color: darkblue;
    margin-bottom: 45px;
}

input {
    width: 90%;
    padding: 18px;
    margin: 15px;
    font-size: 20px;
}

.buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px 20px;
    margin: 20px;
}

button {
    padding: 15px;
    background: darkblue;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 18px;
    cursor: pointer;
}

button:hover {
    background: green;
}

#result {
    color: green;
    font-size: 25px;
}
</style>
</head>

<body>

<div class="calculator">
<h1>Simple Calculator</h1>

<input type="number" id="num1" placeholder="Enter First Number">
<input type="number" id="num2" placeholder="Enter Second Number">

<div class="buttons">
<button onclick="calculate('+')">Sum (+)</button>
<button onclick="calculate('*')">Product (*)</button>
<button onclick="calculate('-')">Difference (-)</button>
<button onclick="calculate('%')">Remainder (%)</button>
<button onclick="calculate('/')">Quotient (/)</button>
<button onclick="calculate('**')">Power (^)</button>
<button onclick="calculate('sqrt')">Square Root</button>
<button onclick="calculate('square')">Square (x2)</button>
</div>

<h2 id="result">Result will appear here</h2>
</div>

<script>
function calculate(op) {
    let a = parseFloat(document.getElementById("num1").value);
    let b = parseFloat(document.getElementById("num2").value);
    let r;

    if (isNaN(a)) {
        r = "Please enter the first number";
    }
    else if (op != 'sqrt' && op != 'square' && isNaN(b)) {
        r = "Please enter the second number";
    }
    else {
        switch(op) {
            case '+': r = a + b; break;
            case '*': r = a * b; break;
            case '-': r = a - b; break;
            case '%': r = b != 0 ? a % b : "Cannot divide by zero"; break;
            case '/': r = b != 0 ? a / b : "Cannot divide by zero"; break;
            case '**': r = a ** b; break;
            case 'sqrt': r = a >= 0 ? Math.sqrt(a) : "Invalid number"; break;
            case 'square': r = a * a; break;
        }
    }

    document.getElementById("result").innerHTML = r;
}
</script>

</body>
</html>
```

**Run:** Open `calculator.html` in a browser.

</details>

<details>
<summary><b>Program 8: PHP Visitor Counter and Selection Sort</b></summary>

**Files:** `visitors.php`, `sort.php`

### visitors.php

```php
<?php
$file = "count.txt";

if (!file_exists($file))
    file_put_contents($file, 0);

$count = (int)file_get_contents($file);
$count++;

file_put_contents($file, $count);
?>

<html>
<head>
<title>Visitor Counter</title>
<style>
body {
    background-color: lightblue;
    text-align: center;
    font-family: Arial;
}
h1 { color: blue; }
h2 { color: green; }
</style>
</head>

<body>
<h1>Welcome to My Website</h1>
<h2>Total Visitors</h2>
<h1><?php echo $count; ?></h1>
<h3>Thank You for Visiting!</h3>
</body>
</html>
```

### sort.php

```php
<?php
$conn = mysqli_connect("localhost", "root", "", "college");

$result = mysqli_query($conn, "SELECT * FROM students");

$a = [];

while ($row = mysqli_fetch_assoc($result)) {
    $a[] = $row;
}

// Selection Sort
$n = count($a);

for ($i = 0; $i < $n-1; $i++) {
    $min = $i;

    for ($j = $i+1; $j < $n; $j++) {
        if (strcmp($a[$j]['name'], $a[$min]['name']) < 0)
            $min = $j;
    }

    $temp = $a[$i];
    $a[$i] = $a[$min];
    $a[$min] = $temp;
}
?>

<html>
<head>
<title>Student Records</title>
<style>
body {
    background-color: lightblue;
    text-align: center;
    font-family: Arial;
}
table {
    margin: auto;
    background: white;
    border-collapse: collapse;
}
th, td {
    padding: 12px;
    border: 1px solid black;
}
th {
    background: darkblue;
    color: white;
}
</style>
</head>

<body>

<h1>Student Records</h1>
<h2>Sorted Using Selection Sort</h2>

<table>
<tr>
<th>ID</th>
<th>Name</th>
<th>Marks</th>
</tr>

<?php
foreach ($a as $s) {
    echo "<tr>";
    echo "<td>".$s['id']."</td>";
    echo "<td>".htmlspecialchars($s['name'])."</td>";
    echo "<td>".$s['marks']."</td>";
    echo "</tr>";
}
?>

</table>
</body>
</html>
```

### SQL

```sql
CREATE DATABASE college;
USE college;

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    marks INT
);

INSERT INTO students(name, marks) VALUES
('Ravi', 85),
('Anu', 92),
('Kiran', 75),
('Priya', 88);
```

### Run

```bash
sudo apt install php php-mysql mariadb-server
sudo service mariadb start
```

Configure the database, place the PHP files in your server directory, and run:

```bash
php -S localhost:8000
```

Open `http://localhost:8000/visitors.php` or `http://localhost:8000/sort.php`.

</details>

<details>
<summary><b>Program 9: jQuery Append and Animate</b></summary>

**File:** `jquery_example.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>jQuery Example</title>

<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<style>
body {
    background-color: lightblue;
    text-align: center;
    font-family: Arial;
}

.box {
    width: 100px;
    height: 100px;
    background-color: blue;
    color: white;
    margin: 20px auto;
    line-height: 100px;
}
</style>
</head>

<body>

<h2>jQuery Operations</h2>

<p id="paragraph">This is an existing paragraph.</p>

<ul id="list">
<li>Item 1</li>
<li>Item 2</li>
</ul>

<div class="box" id="box">Animate me!</div>

<button id="appendButton">Append Content</button>
<button id="animateButton">Animate Box</button>

<script>
$(document).ready(function() {

    // Append content
    $("#appendButton").click(function() {
        $("#paragraph").append(" Appended text.");
        $("#list").append("<li>New Item</li>");
    });

    // Animate and change color
    $("#animateButton").click(function() {
        $("#box").animate({
            width: "200px",
            height: "200px",
            opacity: 0.5
        }, 1000, function() {
            $(this).css("background-color", "green");
        });
    });

});
</script>

</body>
</html>
```

**Run:** Open `jquery_example.html` in a browser with an internet connection.

</details>

<details>
<summary><b>Program 10: AJAX and JSON</b></summary>

**Files:** `index.html`, `data.txt`, `data.json`

### index.html

```html
<!DOCTYPE html>
<html>
<head>
<title>AJAX Example</title>

<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

<style>
body {
    background: lightblue;
    text-align: center;
    font-family: Arial;
}

.box {
    background: white;
    width: 500px;
    margin: 30px auto;
    padding: 20px;
    border-radius: 10px;
}

button {
    padding: 10px;
    margin: 8px;
    background: blue;
    color: white;
    border: none;
    cursor: pointer;
}
</style>
</head>

<body>

<div class="box">
<h2>AJAX Operations</h2>

<button onclick="loadText()">AJAX (JavaScript)</button>
<button onclick="loadJQuery()">AJAX (jQuery)</button>
<button onclick="loadJSON()">getJSON()</button>
<button onclick="parseJSON()">parseJSON()</button>

<p id="result">Result will appear here</p>
</div>

<script>
// AJAX without jQuery
function loadText() {
    let x = new XMLHttpRequest();

    x.onload = function() {
        document.getElementById("result").innerHTML = this.responseText;
    };

    x.open("GET", "data.txt");
    x.send();
}

// AJAX with jQuery
function loadJQuery() {
    $.ajax({
        url: "data.txt",
        success: function(data) {
            $("#result").html(data);
        }
    });
}

// getJSON()
function loadJSON() {
    $.getJSON("data.json", function(data) {
        $("#result").html("Name: " + data.name +
        "<br>Age: " + data.age);
    });
}

// parseJSON()
function parseJSON() {
    let txt = '{"name":"Ravi","age":21}';
    let obj = $.parseJSON(txt);

    $("#result").html("Name: " + obj.name +
    "<br>Age: " + obj.age);
}
</script>

</body>
</html>
```

### data.txt

```text
Welcome to AJAX Programming!
```

### data.json

```json
{
    "name": "Ravi",
    "age": 21
}
```

### Run

```bash
php -S localhost:8000
```

Open `http://localhost:8000/index.html`.

</details>

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- PHP
- MySQL
- jQuery
- AJAX
- JSON

## Author

Web Technology Laboratory









# CodeMap

CodeMap maps public TypeScript and JavaScript repositories so a team can see how folders, files, and imports fit together.

## Local setup

1. Copy `.env.example` to `.env.local` and fill in the Clerk and Supabase values.
2. In Clerk, enable the sign in methods you want, require organization membership, and enable automatic creation of the first organization with a default naming rule. Set the app sign in URL to `/sign-in` so invitation acceptance returns to CodeMap.
3. In Supabase, add Clerk as a third party authentication provider. The server client sends the signed Clerk session token with its publishable key. Do not add a service role key to the app environment.
4. Start the app with `pnpm dev` and open `http://localhost:3000`.

If required values are missing, CodeMap displays their names and keeps workspace routes closed. The schema is tracked in `supabase/migrations/`; local database resets also load the two organization fixtures from `supabase/seed.sql`.

To start the local Supabase stack and load the schema plus fixtures, run `npx --yes supabase@latest start` and then `npx --yes supabase@latest db reset`. These commands require Docker.

## Checks

- `pnpm lint`
- `pnpm build`

The implementation decisions and acceptance criteria are in [`docs/specs/phase-01.md`](docs/specs/phase-01.md) and [`docs/specs/phase-02.md`](docs/specs/phase-02.md).
