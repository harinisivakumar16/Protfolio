# Ex01 Portfolio
## Date:

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```
html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f2f2f2;
}

.container{
    display:grid;
    grid-template-columns:30% 70%;
    min-height:100vh;
}

.left{
    background:#2f2f2f;
    color:white;
    text-align:center;
    padding:30px;
}

.left img{
    width:200px;
    height:200px;
    border-radius:50%;
    border:5px solid white#d8d2c8;
    object-fit:cover;
    margin-bottom:20px;
}

.left h2{
    color:white#dbcfbe;
    margin:20px 0 10px;
}

.left p{
    margin:8px 0;
}

.left ul{
    list-style:none;
}

.left li{
    background:#444;
    margin:10px;
    padding:10px;
    border-radius:20px;
}

.right{
    background:white;
    padding:40px;
}

.right h1{
    color:white
    font-size:50px;
}

.right h3{
    color:#555;
    margin-top:10px;
}

.section{
    margin-top:40px;
}

.section h2{
    color:whitewh#b4b0aa#b4b0aa;
    border-bottom:3px solid white#beb3a1;
    display:inline-block;
    margin-bottom:15px;
}

.section p{
    line-height:28px;
    color:#444;
}

table{
    width:100%;
    border-collapse:collapse;
}

table th{
    background:#4a3b25;
    color:white;
    padding:10px;
}

table td{
    border:1px solid #ddd;
    padding:10px;
}

button{
    margin-top:25px;
    padding:12px 25px;
    background:#a7957a;
    color:white;
    border:none;
    border-radius:25px;
    cursor:pointer;
    font-size:18px;
}

button:hover{
    background:#16120d;
}
</style>

</head>
<body>

<div class="container">

<div class="left">

<img src="Photo.jpeg" alt="Profile">

<h2>Contact</h2>

<p>📞 +91 1234569871</p>
<p>📧 harinisivakumar@gmai.com</p>
<p>📍 Krishnagiri</p>

<h2>Skills</h2>

<ul>
<li>C Programming</li>
<li>Python</li>
<li>HTML</li>
<li>CSS</li>
<li>JavaScript</li>
<li>SQL</li>
</ul>

<h2>Languages</h2>

<p>English</p>
<p>Tamil</p>

</div>

<div class="right">

<h1>Harini S K </h1>

<h3>Artificial Intelligence And Data Science </h3>

<div class="section">

<h2>Profile</h2>

<p>
A passionate Artificial Intelligence and Data Science student with an interest in
Web Development, Artificial Intelligence, Python, C Programming,
and problem solving. I enjoy learning new technologies and building
creative projects.
</p>

</div>

<div class="section">

<h2>Education</h2>

<table>

<tr>
<th>Course</th>
<th>Institution</th>
<th>Year</th>
</tr>

<tr>
<td>B.TECH AIDS</td>
<td>Saveetha Engineering College</td>
<td>2025-2029</td>
</tr>

</table>

</div>

<div class="section">

<h2>Projects</h2>

<p>✔ Portfolio Website</p>
<p>✔ Student Management System</p>
<p>✔ Electricity Monitoring (VOLTIQ)</p>

</div>

<div class="section">

<h2>Hobbies</h2>

<p>🏸 Playing Kho-Kho</p>
<p>💻 Programming</p>
<p>🎵 Listening to Music</p>

</div>

<button>Contact Me</button>

</div>

</div>

</body>
</html>
```

## OUTPUT
<img width="1535" height="732" alt="Screenshot 2026-07-27 153412" src="https://github.com/user-attachments/assets/ca7a7775-45ce-499d-ba1b-60beb11e28f7" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
