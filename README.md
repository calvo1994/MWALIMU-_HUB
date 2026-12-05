# MWALIMU-_HUB
<!DOCTYPE html>
Kenyan CBC and 8-4-4 learning platform 

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MWALIMU HUB</title>
<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f1f5f9;
  color: #172554;
}
header {
  background: #075985;
  color: white;
  text-align: center;
  padding: 25px 10px;
}
.container {
  padding: 18px;
  max-width: 700px;
  margin: auto;
}
select, button {
  padding: 12px;
  margin: 7px 0;
  width: 100%;
  border-radius: 7px;
  border: 1px solid #ccc;
  font-size: 16px;
}
button {
  background: #0284c7;
  color: white;
  border: none;
  cursor: pointer;
}
.card {
  background: white;
  padding: 17px;
  margin: 12px 0;
  border-radius: 10px;
  box-shadow: 0 2px 6px #ddd;
}
footer {
  text-align: center;
  padding: 20px;
  color: #64748b;
}
</style>
</head>
<body>

<header>
<h1>MWALIMU HUB</h1>
<p>Your Learning Partner</p>
<p>Learn • Practice • Succeed</p>
</header>

<div class="container">
<div class="card">
<h2>Welcome Learner!</h2>
<p>Choose your grade and start learning.</p>

<select id="grade">
<option value="Grade 7">Grade 7</option>
<option value="Grade 8">Grade 8</option>
<option value="Grade 9">Grade 9</option>
</select>

<select id="curriculum">
<option>CBC</option>
<option>8-4-4</option>
</select>
</div>

<div class="card">
<h2>Learning Subjects</h2>
<div id="subjects"></div>
</div>

<div class="card">
<h2>Practice Quiz</h2>
<p id="question">What is 5 × 5?</p>
<button onclick="answer(25)">25</button>
<button onclick="answer(20)">20</button>
<button onclick="answer(30)">30</button>
<p id="result"></p>
</div>

<div class="card">
<h2>My Learning Progress</h2>
<p id="score">Questions answered correctly: 0</p>
</div>
</div>

<footer>
<p>© 2026 MWALIMU HUB</p>
<p>Education for Every Learner</p>
</footer>

<script>
const subjects = [
"Mathematics",
"English",
"Kiswahili",
"Integrated Science",
"Social Studies",
"Pre-Technical Studies",
"Creative Arts",
"Religious Education"
];

const subjectArea = document.getElementById("subjects");

subjects.forEach(subject => {
  const button = document.createElement("button");
  button.textContent = subject;
  button.onclick = () => {
    alert("Welcome to " + subject + " lessons!");
  };
  subjectArea.appendChild(button);
});

let correct = 0;

function answer(value) {
  if (value === 25) {
    correct++;
    document.getElementById("result").textContent =
      "Correct! Well done!";
  } else {
    document.getElementById("result").textContent =
      "Incorrect. Try again!";
  }

  document.getElementById("score").textContent =
    
    "Questions answered correctly: " + correct;
}
</script>
<section id="grade7-pretechnical" style="padding:20px; background:#f1f5f9; color:#172554; border-radius:12px; margin:20px 0;">

<h2>Grade 7 – Pre-Technical Studies</h2>
<p>Welcome to your Pre-Technical Studies learning centre.</p>

<h3>Topic 1: Introduction to Pre-Technical Studies</h3>
<p><strong>Meaning:</strong> Pre-Technical Studies introduces learners to practical skills, design, technology, tools, materials and problem-solving.</p>

<p><strong>Learning objectives:</strong></p>
<ul>
<li>Explain the meaning of Pre-Technical Studies.</li>
<li>Identify areas where technical skills are applied.</li>
<li>Explain the importance of creativity and innovation.</li>
</ul>

<p><strong>Importance of Pre-Technical Studies:</strong></p>
<ul>
<li>Develops practical skills.</li>
<li>Encourages creativity.</li>
<li>Promotes problem-solving.</li>
<li>Prepares learners for future careers.</li>
</ul>

<h3>Topic 2: Safety in the Working Environment</h3>
<p>Safety means protecting ourselves and others from accidents and injuries when working.</p>

<p><strong>Safety rules:</strong></p>
<ul>
<li>Wear appropriate protective clothing.</li>
<li>Keep the working area clean.</li>
<li>Use tools correctly.</li>
<li>Follow instructions.</li>
<li>Report accidents immediately.</li>
<li>Never play with tools or equipment.</li>
</ul>

<h3>Topic 3: Materials and Their Properties</h3>
<p>Materials are substances used to make different products.</p>

<p><strong>Examples of materials:</strong></p>
<ul>
<li>Wood – used in furniture making.</li>
<li>Metal – used in construction and tools.</li>
<li>Plastic – used in containers.</li>
<li>Glass – used in windows.</li>
<li>Fabric – used in clothing.</li>
</ul>

<h3>Topic 4: Tools and Equipment</h3>
<p>Tools are objects used to perform different tasks.</p>
<ul>
<li>Hammer – driving nails.</li>
<li>Screwdriver – tightening and loosening screws.</li>
<li>Ruler – measuring length.</li>
<li>Saw – cutting suitable materials.</li>
<li>Pliers – gripping and bending materials.</li>
</ul>

<h3>Topic 5: Technical Drawing</h3>
<p>Technical drawing communicates ideas and designs using lines, symbols and measurements.</p>
<ul>
<li>Freehand drawing.</li>
<li>Geometrical drawing.</li>
<li>Use of drawing instruments.</li>
<li>Simple product sketches.</li>
</ul>

<h3>Topic 6: Design and Problem Solving</h3>
<p>The design process involves identifying a problem, generating ideas, planning, making and evaluating a solution.</p>

<h3>Grade 7 Revision Quiz</h3>
<p id="question">1. Which tool is used for driving nails?</p>

<button onclick="checkAnswer('hammer')" style="padding:10px; margin:5px;">A. Hammer</button>
<button onclick="checkAnswer('ruler')" style="padding:10px; margin:5px;">B. Ruler</button>
<button onclick="checkAnswer('saw')" style="padding:10px; margin:5px;">C. Saw</button>

<p id="quiz-result" aria-live="polite"></p>

<script>
function checkAnswer(answer) {
  const result = document.getElementById('quiz-result');
  if (answer === 'hammer') {
    result.textContent = 'Correct! A hammer is used for driving nails.';
    result.style.color = 'green';
  } else {
    result.textContent = 'Not quite. Try again!';
    result.style.color = 'red';
  }
}
</script>

</section>


<section id="pretech-assessment" style="padding:20px;background:#fff;border-radius:12px;margin:20px 0;">
<h2>Grade 7 Pre-Technical Studies Assessment</h2>
<p>Answer all 10 questions and check your score.</p>

<form id="pretech-quiz">
<div id="quiz-questions"></div>
<button type="button" onclick="markPretechQuiz()" style="padding:12px;background:#14532d;color:white;border:0;border-radius:8px;">Submit Answers</button>
</form>
<h3 id="pretech-score"></h3>

<script>
const pretechQuestions = [
["What is Pre-Technical Studies mainly concerned with?",["Practical skills","Singing","Dancing"],0],
["Which tool drives nails?",["Ruler","Hammer","Saw"],1],
["Which material is commonly used to make furniture?",["Wood","Water","Smoke"],0],
["What is the purpose of safety clothing?",["Decoration","Protection","Entertainment"],1],
["Which tool measures length?",["Ruler","Hammer","Pliers"],0],
["Which material is transparent?",["Wood","Glass","Cloth"],1],
["What is technical drawing used for?",["Communicating designs","Cooking food","Playing games"],0],
["What should you do after an accident?",["Hide it","Report it","Ignore it"],1],
["Which tool is used for cutting wood?",["Saw","Screwdriver","Ruler"],0],
["What is innovation?",["Creating new ideas","Copying without thinking","Wasting materials"],0]
];

const quizArea = document.getElementById("quiz-questions");
pretechQuestions.forEach((q,i)=>{
 const div=document.createElement("div");
 div.style.marginBottom="18px";
 const title=document.createElement("p");
 title.textContent=(i+1)+". "+q[0];
 div.appendChild(title);
 q[1].forEach((option,j)=>{
  const label=document.createElement("label");
  label.style.display="block";
  const radio=document.createElement("input");
  radio.type="radio";
  radio.name="pretech"+i;
  radio.value=j;
  label.appendChild(radio);
  label.appendChild(document.createTextNode(" "+option));
  div.appendChild(label);
 });
 quizArea.appendChild(div);
});

function markPretechQuiz(){
 let score=0;
 pretechQuestions.forEach((q,i)=>{
  const selected=document.querySelector('input[name="pretech'+i+'"]:checked');
  if(selected && Number(selected.value)===q[2]) score++;
 });
 document.getElementById("pretech-score").textContent=
 "Your score: "+score+"/10 ("+(score*10)+"%)";
}
</script>
</section>

<section id="pretech-assessment" style="padding:20px;background:#fff;border-radius:12px;margin:20px 0;">
<h2>Grade 7 Pre-Technical Studies Assessment</h2>
<p>Answer all 10 questions and check your score.</p>

<form id="pretech-quiz">
<div id="quiz-questions"></div>
<button type="button" onclick="markPretechQuiz()" style="padding:12px;background:#14532d;color:white;border:0;border-radius:8px;">Submit Answers</button>
</form>
<h3 id="pretech-score"></h3>
<section id="pretech-assessment" style="padding:20px;background:#fff;border-radius:12px;margin:20px 0;">
<h2>Grade 7 Pre-Technical Studies Assessment</h2>
<p>Answer all 10 questions and check your score.</p>

<form id="pretech-quiz">
<div id="quiz-questions"></div>
<button type="button" onclick="markPretechQuiz()" style="padding:12px;background:#14532d;color:white;border:0;border-radius:8px;">Submit Answers</button>
</form>
<h3 id="pretech-score"></h3>
<section id="pretech-assessment" style="padding:20px;background:#fff;border-radius:12px;margin:20px 0;">
<h2>Grade 7 Pre-Technical Studies Assessment</h2>
<p>Answer all 10 questions and check your score.</p>

<form id="pretech-quiz">
<div id="quiz-questions"></div>
<button type="button" onclick="markPretechQuiz()" style="padding:12px;background:#14532d;color:white;border:0;border-radius:8px;">Submit Answers</button>
</form>
<h3 id="pretech-score"></h3>
<section id="student-dashboard" style="padding:20px;background:#eaf2ff;border-radius:14px;margin:20px 0;">
<h2>MWALIMU HUB – Student Dashboard</h2>
<p>Welcome! Enter your details to access your learning centre.</p>

<label>Student Name</label>
<input id="student-name" type="text" placeholder="Enter your full name" style="display:block;width:95%;padding:12px;margin:8px 0;">

<label>Select Grade</label>
<select id="student-grade" style="display:block;width:100%;padding:12px;margin:8px 0;">
<option value="">Choose Grade</option>
<option>Grade 7</option>
<option>Grade 8</option>
<option>Grade 9</option>
</select>

<button onclick="openStudentDashboard()" style="padding:12px;background:#14532d;color:white;border:0;border-radius:8px;">
Enter Learning Centre
</button>

<div id="student-welcome" style="margin-top:15px;"></div>
</section>

<script>
function openStudentDashboard(){
 const name=document.getElementById("student-name").value.trim();
 const grade=document.getElementById("student-grade").value;
 const welcome=document.getElementById("student-welcome");

 if(!name || !grade){
  welcome.textContent="Please enter your name and select your grade.";
  return;
 }

 welcome.innerHTML="<h3>Welcome, "+name.replace(/[&<>"']/g,"")+
 "!</h3><p>You have selected "+grade+
 ".</p><p>Your learning journey starts here!</p>";
}
</script>

<section style="padding:20px;background:#fff;border-radius:12px;margin:20px;">
<h2 style="color:#075985;">Grade 7 Pre-Technical Studies</h2>

<h3>Learning Topics</h3>

<details>
<summary>1. Introduction to Pre-Technical Studies</summary>
<p>Meaning, importance and career opportunities in Pre-Technical Studies.</p>
</details>

<details>
<summary>2. Safety in the Workshop</summary>
<p>Workshop rules, personal protective equipment and accident prevention.</p>
</details>

<details>
<summary>3. Materials and their Properties</summary>
<p>Types of materials, their properties and uses.</p>
</details>

<details>
<summary>4. Drawing and Design</summary>
<p>Basic drawing instruments, lines and simple designs.</p>
</details>

<details>
<summary>5. Tools and Equipment</summary>
<p>Identification, uses, care and maintenance of tools.</p>
</details>

<h3>Revision Questions</h3>
<ol>
<li>Define Pre-Technical Studies.</li>
<li>State four workshop safety rules.</li>
<li>Name three materials used in construction.</li>
<li>Give three examples of personal protective equipment.</li>
<li>Explain why tools should be maintained.</li>
</ol>
</section>

</body>

</html>

