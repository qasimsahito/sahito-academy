<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sahto Academy | E-Kit & MT-CET Preparation</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f4f7fb;
    color:#172033;
}

/* LOGIN */
#loginPage{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:20px;
    background:linear-gradient(135deg,#071b52,#1261d8,#00a6a6);
}

.login-box{
    width:100%;
    max-width:450px;
    background:white;
    padding:40px 30px;
    border-radius:25px;
    text-align:center;
    box-shadow:0 25px 70px rgba(0,0,0,.25);
}

.logo{
    width:80px;
    height:80px;
    margin:auto;
    border-radius:22px;
    display:flex;
    align-items:center;
    justify-content:center;
    background:linear-gradient(135deg,#1261d8,#00a6a6);
    color:white;
    font-size:30px;
    font-weight:bold;
}

.login-box h1{
    margin-top:18px;
    font-size:30px;
}

.login-box p{
    margin:10px 0 25px;
    color:#667085;
}

.google-btn{
    width:100%;
    border:1px solid #ddd;
    background:white;
    padding:14px;
    border-radius:12px;
    font-size:16px;
    cursor:pointer;
}

.google-btn:hover{
    background:#f5f5f5;
}

/* FORM */
#formPage{
    display:none;
    min-height:100vh;
    padding:30px 15px;
    background:linear-gradient(135deg,#edf6ff,#f8fbff);
}

.form-box{
    max-width:650px;
    margin:auto;
    background:white;
    padding:35px;
    border-radius:25px;
    box-shadow:0 15px 50px rgba(0,0,0,.10);
}

.form-box h2{
    text-align:center;
    margin-bottom:10px;
}

.form-box .subtitle{
    text-align:center;
    color:#777;
    margin-bottom:25px;
}

.input-group{
    margin-bottom:18px;
}

.input-group label{
    display:block;
    margin-bottom:7px;
    font-weight:bold;
}

.input-group input,
.input-group select{
    width:100%;
    padding:13px;
    border:1px solid #d6dce5;
    border-radius:10px;
    outline:none;
    font-size:15px;
}

.input-group input:focus,
.input-group select:focus{
    border-color:#1261d8;
}

.primary-btn{
    width:100%;
    border:none;
    padding:14px;
    border-radius:12px;
    background:linear-gradient(135deg,#1261d8,#00a6a6);
    color:white;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
}

/* DASHBOARD */
#dashboard{
    display:none;
}

header{
    background:linear-gradient(135deg,#071b52,#1261d8);
    color:white;
    padding:18px 6%;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:15px;
    position:sticky;
    top:0;
    z-index:10;
}

.brand{
    display:flex;
    align-items:center;
    gap:12px;
}

.brand-logo{
    width:45px;
    height:45px;
    border-radius:13px;
    background:white;
    color:#1261d8;
    display:flex;
    align-items:center;
    justify-content:center;
    font-weight:bold;
}

.brand h2{
    font-size:20px;
}

.logout{
    background:#ffffff20;
    border:1px solid #ffffff55;
    color:white;
    padding:9px 15px;
    border-radius:10px;
    cursor:pointer;
}

.hero{
    padding:60px 7%;
    color:white;
    background:
    linear-gradient(90deg,rgba(5,24,72,.95),rgba(5,24,72,.65)),
    url("https://images.unsplash.com/photo-1523240795612-9a054b0db644?auto=format&fit=crop&w=1600&q=80");
    background-size:cover;
    background-position:center;
}

.hero h1{
    font-size:42px;
    max-width:700px;
}

.hero p{
    margin-top:15px;
    max-width:650px;
    font-size:17px;
    line-height:1.6;
}

.container{
    max-width:1200px;
    margin:auto;
    padding:35px 18px;
}

.student-card{
    background:white;
    padding:22px;
    border-radius:18px;
    box-shadow:0 8px 30px rgba(0,0,0,.06);
    margin-bottom:30px;
}

.student-card h3{
    margin-bottom:8px;
}

.stats{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
    margin-top:18px;
}

.stat{
    background:#f4f8ff;
    padding:18px;
    border-radius:15px;
}

.stat strong{
    display:block;
    font-size:27px;
    color:#1261d8;
    margin-top:5px;
}

/* SECTION CARDS */
.section-title{
    margin:30px 0 18px;
    font-size:27px;
}

.programs{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:20px;
}

.program{
    padding:30px;
    border-radius:22px;
    color:white;
    min-height:220px;
    cursor:pointer;
    transition:.3s;
}

.program:hover{
    transform:translateY(-5px);
}

.ekit{
    background:linear-gradient(135deg,#1261d8,#4d8cff);
}

.mtcet{
    background:linear-gradient(135deg,#008b8b,#00bfa6);
}

.program h2{
    font-size:28px;
    margin-bottom:12px;
}

.program p{
    line-height:1.6;
}

/* SUBJECTS */
#subjectArea{
    display:none;
}

.back-btn{
    border:none;
    background:#172033;
    color:white;
    padding:10px 18px;
    border-radius:9px;
    cursor:pointer;
    margin-bottom:20px;
}

.subject-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:18px;
}

.subject{
    background:white;
    padding:25px;
    border-radius:18px;
    box-shadow:0 7px 25px rgba(0,0,0,.07);
    cursor:pointer;
    transition:.3s;
}

.subject:hover{
    transform:translateY(-4px);
    box-shadow:0 12px 35px rgba(0,0,0,.12);
}

.subject-icon{
    font-size:38px;
    margin-bottom:10px;
}

.subject h3{
    margin-bottom:7px;
}

.subject p{
    color:#777;
}

/* CHAPTERS */
#chapterArea{
    display:none;
}

.chapter-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:15px;
}

.chapter{
    background:white;
    border-radius:15px;
    padding:20px;
    border-left:5px solid #1261d8;
    box-shadow:0 6px 20px rgba(0,0,0,.06);
}

.chapter h3{
    margin-bottom:12px;
}

.chapter button{
    border:none;
    padding:9px 12px;
    border-radius:8px;
    cursor:pointer;
    margin-right:5px;
    margin-top:5px;
}

.notes{
    background:#1261d8;
    color:white;
}

.test{
    background:#00a88f;
    color:white;
}

/* TEST */
#testArea{
    display:none;
}

.test-box{
    max-width:800px;
    margin:auto;
    background:white;
    padding:30px;
    border-radius:20px;
    box-shadow:0 10px 35px rgba(0,0,0,.08);
}

.question{
    margin-bottom:25px;
    padding-bottom:20px;
    border-bottom:1px solid #eee;
}

.question h3{
    margin-bottom:15px;
}

.option{
    display:block;
    padding:12px;
    margin:8px 0;
    background:#f5f7fa;
    border-radius:10px;
    cursor:pointer;
}

.option:hover{
    background:#e8f1ff;
}

.submit-test{
    width:100%;
    padding:14px;
    border:none;
    background:#1261d8;
    color:white;
    border-radius:12px;
    font-size:16px;
    cursor:pointer;
}

/* RESULT */
#resultArea{
    display:none;
}

.result-box{
    max-width:600px;
    margin:40px auto;
    background:white;
    padding:40px;
    text-align:center;
    border-radius:25px;
    box-shadow:0 12px 40px rgba(0,0,0,.1);
}

.score-circle{
    width:150px;
    height:150px;
    border-radius:50%;
    background:linear-gradient(135deg,#1261d8,#00a6a6);
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    margin:25px auto;
    font-size:38px;
    font-weight:bold;
}

footer{
    margin-top:50px;
    background:#071b52;
    color:white;
    text-align:center;
    padding:25px;
}

/* MOBILE */
@media(max-width:800px){
    .programs,
    .subject-grid,
    .chapter-grid{
        grid-template-columns:1fr;
    }

    .stats{
        grid-template-columns:1fr;
    }

    .hero h1{
        font-size:32px;
    }

    header{
        padding:15px;
    }
}
</style>
</head>

<body>

<!-- LOGIN PAGE -->
<section id="loginPage">

<div class="login-box">

    <div class="logo">SA</div>

    <h1>Sahto Academy</h1>

    <p>
        E-Kit & MT-CET Preparation Platform
    </p>

    <button class="google-btn" onclick="showRegistration()">
        🔵 Continue with Google
    </button>

    <p style="font-size:13px;margin-top:20px;">
        Your learning journey starts here.
    </p>

</div>

</section>


<!-- REGISTRATION FORM -->
<section id="formPage">

<div class="form-box">

<h2>Student Registration</h2>

<p class="subtitle">
Complete your profile before starting your preparation.
</p>

<div class="input-group">
<label>Student Name</label>
<input id="studentName" type="text" placeholder="Enter your full name">
</div>

<div class="input-group">
<label>Father Name</label>
<input id="fatherName" type="text" placeholder="Enter father name">
</div>

<div class="input-group">
<label>Class</label>
<select id="studentClass">
<option value="">Select Class</option>
<option>First Year Intermediate</option>
<option>Second Year Intermediate</option>
<option>Matric</option>
</select>
</div>

<div class="input-group">
<label>Study Group</label>
<select id="group">
<option value="">Select Group</option>
<option>Engineering</option>
<option>Medical</option>
<option>Computer Science</option>
<option>General Science</option>
</select>
</div>

<button class="primary-btn" onclick="submitForm()">
Start Learning →
</button>

</div>

</section>


<!-- MAIN DASHBOARD -->
<section id="dashboard">

<header>

<div class="brand">

<div class="brand-logo">SA</div>

<div>
<h2>Sahto Academy</h2>
<small>Learn • Practice • Succeed</small>
</div>

</div>

<button class="logout" onclick="logout()">Logout</button>

</header>


<section class="hero">

<h1>Welcome to Sahto Academy 🎓</h1>

<p>
Your complete preparation platform for E-Kit and MT-CET.
Study chapter-wise, practice MCQs, take tests and check your results.
</p>

</section>


<div class="container">

<div class="student-card">

<h3 id="welcomeStudent">Welcome Student</h3>

<p id="studentInfo">
Your academic dashboard
</p>

<div class="stats">

<div class="stat">
Tests Attempted
<strong id="testsAttempted">0</strong>
</div>

<div class="stat">
Best Score
<strong id="bestScore">0%</strong>
</div>

<div class="stat">
Progress
<strong id="progress">0%</strong>
</div>

</div>

</div>


<h2 class="section-title">
Choose Your Preparation
</h2>

<div class="programs">

<div class="program ekit" onclick="openProgram('E-Kit')">

<h2>📘 E-Kit Preparation</h2>

<p>
First Year Intermediate Engineering preparation,
subject-wise chapters, notes, MCQs, exercises and tests.
</p>

<br>

<b>Explore E-Kit →</b>

</div>


<div class="program mtcet" onclick="openProgram('MT-CET')">

<h2>🎯 MT-CET Preparation</h2>

<p>
Practice important concepts, MCQs, chapter tests
and mock preparation for competitive examinations.
</p>

<br>

<b>Explore MT-CET →</b>

</div>

</div>


<!-- SUBJECT AREA -->
<section id="subjectArea">

<h2 class="section-title" id="programTitle"></h2>

<button class="back-btn" onclick="backDashboard()">
← Back
</button>

<div class="subject-grid" id="subjectGrid"></div>

</section>


<!-- CHAPTER AREA -->
<section id="chapterArea">

<h2 class="section-title" id="chapterTitle"></h2>

<button class="back-btn" onclick="backSubjects()">
← Back to Subjects
</button>

<div class="chapter-grid" id="chapterGrid"></div>

</section>


<!-- TEST AREA -->
<section id="testArea">

<h2 class="section-title" id="testTitle"></h2>

<button class="back-btn" onclick="backChapters()">
← Back
</button>

<div class="test-box" id="questions"></div>

</section>


<!-- RESULT AREA -->
<section id="resultArea">

<div class="result-box">

<h2>🎉 Test Completed!</h2>

<p id="resultMessage"></p>

<div class="score-circle" id="scoreCircle">
0%
</div>

<p id="resultDetails"></p>

<br>

<button class="primary-btn" onclick="backDashboard()">
Return to Dashboard
</button>

</div>

</section>

</div>


<footer>

<h3>Sahto Academy</h3>

<p>
E-Kit & MT-CET Preparation Platform
</p>

<p style="margin-top:8px;">
© 2026 Sahto Academy. All Rights Reserved.
</p>

</footer>

</section>


<script>

/* DATA */

const subjects = {

"E-Kit":[

{
name:"Mathematics",
icon:"📐",
desc:"First Year Mathematics",
chapters:[
"Number Systems",
"Sets and Functions",
"Quadratic Equations",
"Sequences & Series",
"Permutations & Combinations",
"Binomial Theorem"
]
},

{
name:"Physics",
icon:"⚡",
desc:"First Year Physics",
chapters:[
"Measurements",
"Vectors",
"Motion",
"Force & Momentum",
"Work & Energy",
"Rotational Motion"
]
},

{
name:"Chemistry",
icon:"🧪",
desc:"First Year Chemistry",
chapters:[
"Basic Concepts",
"Atomic Structure",
"Chemical Bonding",
"States of Matter",
"Thermodynamics",
"Chemical Equilibrium"
]
},

{
name:"English",
icon:"📖",
desc:"English Preparation",
chapters:[
"Grammar",
"Vocabulary",
"Comprehension",
"Sentence Structure",
"Parts of Speech",
"Writing Skills"
]
}

],

"MT-CET":[

{
name:"Mathematics",
icon:"📐",
desc:"MT-CET Mathematics",
chapters:[
"Algebra",
"Trigonometry",
"Coordinate Geometry",
"Calculus",
"Probability",
"Statistics"
]
},

{
name:"Physics",
icon:"⚡",
desc:"MT-CET Physics",
chapters:[
"Kinematics",
"Dynamics",
"Current Electricity",
"Electromagnetism",
"Optics",
"Modern Physics"
]
},

{
name:"Chemistry",
icon:"🧪",
desc:"MT-CET Chemistry",
chapters:[
"Physical Chemistry",
"Inorganic Chemistry",
"Organic Chemistry",
"Atomic Structure",
"Chemical Bonding",
"Electrochemistry"
]
}

]

};


/* SAMPLE QUESTIONS */

const questions = [

{
q:"What is the SI unit of force?",
options:["Joule","Newton","Watt","Pascal"],
answer:1
},

{
q:"If velocity changes with time, the body has:",
options:["Mass","Acceleration","Density","Pressure"],
answer:1
},

{
q:"What is the value of 2 + 3 × 2?",
options:["10","8","7","12"],
answer:2
},

{
q:"Which particle has a negative charge?",
options:["Proton","Neutron","Electron","Nucleus"],
answer:2
},

{
q:"Which subject deals with matter and its properties?",
options:["Physics","Chemistry","English","History"],
answer:1
}

];


/* LOGIN */

function showRegistration(){

document.getElementById("loginPage").style.display="none";

document.getElementById("formPage").style.display="block";

}


/* FORM */

function submitForm(){

let name=document.getElementById("studentName").value.trim();

let father=document.getElementById("fatherName").value.trim();

let cls=document.getElementById("studentClass").value;

let group=document.getElementById("group").value;

if(!name || !father || !cls || !group){

alert("Please complete all fields.");

return;

}

localStorage.setItem("studentName",name);

localStorage.setItem("fatherName",father);

localStorage.setItem("studentClass",cls);

localStorage.setItem("group",group);

localStorage.setItem("tests",0);

localStorage.setItem("best",0);

showDashboard();

}


/* DASHBOARD */

function showDashboard(){

document.getElementById("loginPage").style.display="none";

document.getElementById("formPage").style.display="none";

document.getElementById("dashboard").style.display="block";

document.getElementById("subjectArea").style.display="none";

document.getElementById("chapterArea").style.display="none";

document.getElementById("testArea").style.display="none";

document.getElementById("resultArea").style.display="none";

let name=localStorage.getItem("studentName");

let father=localStorage.getItem("fatherName");

let cls=localStorage.getItem("studentClass");

let group=localStorage.getItem("group");

document.getElementById("welcomeStudent").innerText=
"Welcome, "+name+" 👋";

document.getElementById("studentInfo").innerText=
"Father: "+father+
" | Class: "+cls+
" | Group: "+group;

document.getElementById("testsAttempted").innerText=
localStorage.getItem("tests") || 0;

document.getElementById("bestScore").innerText=
(localStorage.getItem("best") || 0)+"%";

}


/* PROGRAM */

let currentProgram="";
let currentSubject="";

function openProgram(program){

currentProgram=program;

document.querySelector(".programs").style.display="none";

document.querySelector(".student-card").style.display="none";

document.getElementById("subjectArea").style.display="block";

document.getElementById("programTitle").innerText=
program+" Preparation";

let grid=document.getElementById("subjectGrid");

grid.innerHTML="";

subjects[program].forEach((subject,index)=>{

grid.innerHTML+=`

<div class="subject" onclick="openSubject(${index})">

<div class="subject-icon">
${subject.icon}
</div>

<h3>${subject.name}</h3>

<p>${subject.desc}</p>

<br>

<b>View Chapters →</b>

</div>

`;

});

}


/* SUBJECT */

function openSubject(index){

let subject=subjects[currentProgram][index];

currentSubject=subject;

document.getElementById("subjectArea").style.display="none";

document.getElementById("chapterArea").style.display="block";

document.getElementById("chapterTitle").innerText=
subject.name+" — Chapters";

let grid=document.getElementById("chapterGrid");

grid.innerHTML="";

subject.chapters.forEach((chapter,i)=>{

grid.innerHTML+=`

<div class="chapter">

<h3>Chapter ${i+1}</h3>

<p>${chapter}</p>

<button class="notes"
onclick="showNotes('${chapter}')">
📖 Notes
</button>

<button class="test"
onclick="startTest('${chapter}')">
📝 Test
</button>

</div>

`;

});

}


/* NOTES */

function showNotes(chapter){

alert(
"📖 NOTES\n\n"+
chapter+
"\n\nImportant concepts, formulas, definitions and examples will be available here.\n\n"+
"Sahto Academy — Study Smart!"
);

}


/* TEST */

function startTest(chapter){

document.getElementById("chapterArea").style.display="none";

document.getElementById("testArea").style.display="block";

document.getElementById("testTitle").innerText=
chapter+" — MCQ Test";

let box=document.getElementById("questions");

box.innerHTML="";

questions.forEach((item,index)=>{

let html=`

<div class="question">

<h3>${index+1}. ${item.q}</h3>

`;

item.options.forEach((option,o)=>{

html+=`

<label class="option">

<input type="radio"
name="q${index}"
value="${o}">

${option}

</label>

`;

});

html+=`</div>`;

box.innerHTML+=html;

});

box.innerHTML+=`

<button class="submit-test"
onclick="submitTest()">

Submit Test

</button>

`;

}


/* SUBMIT TEST */

function submitTest(){

let score=0;

questions.forEach((item,index)=>{

let selected=
document.querySelector(
`input[name="q${index}"]:checked`
);

if(selected && Number(selected.value)===item.answer){

score++;

}

});

let percentage=
Math.round((score/questions.length)*100);

let tests=
Number(localStorage.getItem("tests") || 0)+1;

let best=
Number(localStorage.getItem("best") || 0);

if(percentage>best){

best=percentage;

}

localStorage.setItem("tests",tests);

localStorage.setItem("best",best);

document.getElementById("testArea").style.display="none";

document.getElementById("resultArea").style.display="block";

document.getElementById("scoreCircle").innerText=
percentage+"%";

document.getElementById("resultMessage").innerText=
percentage>=80
?"Excellent Performance! 🏆"
:percentage>=50
?"Good Job! Keep Practicing 💪"
:"Keep Learning and Try Again 📚";

document.getElementById("resultDetails").innerText=
"You answered "+score+
" out of "+questions.length+
" questions correctly.";

}


/* BACK FUNCTIONS */

function backDashboard(){

document.querySelector(".programs").style.display="grid";

document.querySelector(".student-card").style.display="block";

document.getElementById("subjectArea").style.display="none";

document.getElementById("chapterArea").style.display="none";

document.getElementById("testArea").style.display="none";

document.getElementById("resultArea").style.display="none";

document.getElementById("testsAttempted").innerText=
localStorage.getItem("tests") || 0;

document.getElementById("bestScore").innerText=
(localStorage.getItem("best") || 0)+"%";

}


function backSubjects(){

document.getElementById("chapterArea").style.display="none";

document.getElementById("subjectArea").style.display="block";

}


function backChapters(){

document.getElementById("testArea").style.display="none";

document.getElementById("chapterArea").style.display="block";

}


/* LOGOUT */

function logout(){

localStorage.clear();

location.reload();

}


/* AUTO LOGIN */

window.onload=function(){

if(localStorage.getItem("studentName")){

showDashboard();

}

};

</script>

</bo
