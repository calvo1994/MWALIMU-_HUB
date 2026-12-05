
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#103b70">
<title>ELIMUPLEX | Digital Learning Platform</title>

<style>
:root{
 --blue:#1259a7;--dark:#10345e;--light:#eaf3ff;
 --bg:#f4f7fc;--white:#fff;--text:#193451;
 --muted:#71839a;--border:#e3eaf3;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:var(--bg);color:var(--text)}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
header{
 background:white;padding:15px 5%;display:flex;
 align-items:center;justify-content:space-between;
 border-bottom:1px solid var(--border);
 position:sticky;top:0;z-index:20
}
.logo{font-size:25px;font-weight:900;color:var(--blue)}
.logo span{color:#35a3e5}
nav{display:flex;align-items:center;gap:17px}
nav button{background:none;border:0;color:var(--text);font-weight:600}
nav button:hover{color:var(--blue)}
.menu{display:none;background:none;border:0;font-size:27px}
.btn{
 background:var(--blue);color:white;border:0;
 border-radius:9px;padding:12px 17px;font-weight:bold
}
.btn:hover{background:var(--dark)}
.btn.secondary{background:#e8f1fc;color:var(--blue)}
.btn.small{padding:8px 12px;font-size:13px}
.hero{
 margin:25px 5%;padding:55px 7%;border-radius:20px;
 background:linear-gradient(120deg,#10345e,#176bc1);
 color:white;display:grid;grid-template-columns:1.5fr 1fr;gap:25px;
 align-items:center
}
.hero h1{font-size:43px;margin-bottom:17px;line-height:1.15}
.hero p{line-height:1.8;color:#dceaff;margin-bottom:22px}
.hero .btn{background:white;color:var(--blue)}
.hero-art{
 background:#ffffff18;border:1px solid #ffffff35;
 border-radius:18px;padding:35px;text-align:center;font-size:65px
}
.container{padding:25px 5%}
.heading{margin-bottom:20px}
.heading h2{font-size:25px;margin-bottom:7px}
.heading p,.muted{color:var(--muted);font-size:14px;line-height:1.6}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}
.card{
 background:white;border:1px solid var(--border);
 border-radius:14px;padding:22px;
 box-shadow:0 5px 20px #163b6410
}
.card h3{margin:9px 0;font-size:18px}
.card p{font-size:14px;line-height:1.6;color:var(--muted);margin-bottom:14px}
.icon{font-size:35px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:13px;margin:20px 0}
.stat{background:white;border:1px solid var(--border);padding:19px;border-radius:12px}
.stat strong{font-size:25px;color:var(--blue);display:block;margin-bottom:6px}
.stat small{color:var(--muted)}
.panel{background:white;padding:24px;border:1px solid var(--border);border-radius:14px}
.field{margin:13px 0}
label{display:block;font-weight:bold;font-size:13px;margin-bottom:7px}
input,select,textarea{
 width:100%;padding:12px;border:1px solid var(--border);
 border-radius:8px;background:white;color:var(--text)
}
textarea{min-height:120px;resize:vertical}
.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
.row>*{flex:1}
.tag{display:inline-block;background:var(--light);color:var(--blue);
 border-radius:20px;padding:5px 10px;font-size:12px;font-weight:bold}
.hidden{display:none!important}
.section{padding:25px 5%}
.item{padding:17px 0;border-bottom:1px solid var(--border)}
.item:last-child{border:0}
.item h3{margin:7px 0}
.item p{color:var(--muted);font-size:14px;line-height:1.7}
.notice{background:var(--light);padding:14px;border-radius:9px;margin:15px 0;font-size:13px;line-height:1.6}
footer{background:var(--dark);color:white;padding:35px 5%;margin-top:40px}
footer p{color:#c8dcf3;font-size:13px;margin-top:10px;line-height:1.7}
#toast{
 position:fixed;bottom:20px;left:50%;transform:translateX(-50%);
 background:#10345e;color:white;padding:13px 20px;
 border-radius:9px;display:none;z-index:50
}
@media(max-width:850px){
 nav{display:none;position:absolute;top:65px;left:0;width:100%;
 background:white;padding:20px;flex-direction:column;align-items:stretch}
 nav.open{display:flex}
 nav button{text-align:left;padding:10px}
 .menu{display:block}
 .hero{grid-template-columns:1fr;padding:35px 25px}
 .hero h1{font-size:35px}
 .grid{grid-template-columns:repeat(2,1fr)}
 .stats{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:520px){
 .grid{grid-template-columns:1fr}
 .hero h1{font-size:30px}
 header{padding:13px 4%}
 .container,.section{padding:20px 4%}
 .stats{gap:9px}
}
</style>
</head>

<body>

<header>
 <div class="logo">ELIMU<span>PLEX</span></div>
 <button class="menu" onclick="toggleMenu()">☰</button>
 <nav id="nav">
  <button onclick="go('home')">Home</button>
  <button onclick="go('schools')">Schools</button>
  <button onclick="go('materials')">Learning Materials</button>
  <button onclick="go('exams')">Exams</button>
  <button onclick="go('teachers')">Teachers</button>
  <button onclick="go('dashboard')">Dashboard</button>
  <button class="btn" onclick="go('account')">Sign In</button>
 </nav>
</header>

<!-- HOME -->
<main id="home" class="page">
 <section class="hero">
  <div>
   <span class="tag">KENYA'S DIGITAL LEARNING PLATFORM</span>
   <h1>Learn. Grow.<br>Succeed.</h1>
   <p>One learning destination for every stage of education.
   Explore learning resources, notes, revision questions and examinations.</p>
   <button class="btn" onclick="go('schools')">Explore Education</button>
  </div>
  <div class="hero-art">🎓 📚</div>
 </section>

 <section class="container">
  <div class="heading">
   <h2>Education for every learner</h2>
   <p>Choose your stage and begin learning.</p>
  </div>
  <div class="grid">
   <div class="card">
    <div class="icon">🧸</div>
    <h3>Play Group & Pre-Primary</h3>
    <p>Early childhood development, play, language and foundational skills.</p>
    <button class="btn" onclick="selectLevel('Early Childhood')">Explore</button>
   </div>
   <div class="card">
    <div class="icon">📘</div>
    <h3>Primary School</h3>
    <p>Grade 1 to Grade 6 learning resources and activities.</p>
    <button class="btn" onclick="selectLevel('Primary School')">Explore</button>
   </div>
   <div class="card">
    <div class="icon">🎒</div>
    <h3>Junior School</h3>
    <p>Grade 7, Grade 8 and Grade 9 learning materials.</p>
    <button class="btn" onclick="selectLevel('Junior School')">Explore</button>
   </div>
   <div class="card">
    <div class="icon">🎓</div>
    <h3>Senior School</h3>
    <p>Grade 10, Grade 11 and Grade 12 pathways and subjects.</p>
    <button class="btn" onclick="selectLevel('Senior School')">Explore</button>
   </div>
   <div class="card">
    <div class="icon">📚</div>
    <h3>8-4-4 Archive</h3>
    <p>Legacy primary and secondary learning resources.</p>
    <button class="btn" onclick="selectLevel('8-4-4 Archive')">Explore</button>
   </div>
   <div class="card">
    <div class="icon">👩‍🏫</div>
    <h3>Teacher Centre</h3>
    <p>Prepare learning resources, notes and assessments.</p>
    <button class="btn" onclick="go('teachers')">Enter</button>
   </div>
  </div>
 </section>

 <section class="container">
  <div class="heading"><h2>Learning at your fingertips</h2></div>
  <div class="stats">
   <div class="stat"><strong>4</strong><small>Education stages</small></div>
   <div class="stat"><strong>12</strong><small>CBC school grades</small></div>
   <div class="stat"><strong>24/7</strong><small>Website access</small></div>
   <div class="stat"><strong>All</strong><small>Learners welcome</small></div>
  </div>
 </section>
</main>

<!-- SCHOOL LEVELS -->
<section id="schools" class="page hidden section">
 <div class="heading">
  <h2>Explore School Levels</h2>
  <p>Select your education stage and grade.</p>
 </div>
 <div class="grid" id="levelCards"></div>
 <div class="panel" style="margin-top:22px">
  <h3>Select a grade or class</h3>
  <div class="field">
   <label>Education stage</label>
   <select id="levelSelect" onchange="updateGrades()">
    <option>Early Childhood</option>
    <option>Primary School</option>
    <option>Junior School</option>
    <option>Senior School</option>
    <option>8-4-4 Archive</option>
   </select>
  </div>
  <div class="field">
   <label>Grade / Class</label>
   <select id="gradeSelect"></select>
  </div>
  <button class="btn" onclick="openGrade()">Open Learning Centre</button>
 </div>
</section>

<!-- MATERIALS -->
<section id="materials" class="page hidden section">
 <div class="heading">
  <h2>Learning Materials</h2>
  <p>Find notes, topics and learning activities.</p>
 </div>
 <div class="panel">
  <div class="row">
   <div class="field">
    <label>School level</label>
    <select id="filterLevel" onchange="renderMaterials()">
     <option value="">All levels</option>
     <option>Early Childhood</option>
     <option>Primary School</option>
     <option>Junior School</option>
     <option>Senior School</option>
     <option>8-4-4 Archive</option>
    </select>
   </div>
   <div class="field">
    <label>Search learning materials</label>
    <input id="search" placeholder="Search subject or topic..." oninput="renderMaterials()">
   </div>
  </div>
 </div>
 <div id="materialList" class="panel" style="margin-top:18px"></div>
 <div id="noteDetail" class="panel hidden" style="margin-top:18px"></div>
</section>

<!-- EXAMS -->
<section id="exams" class="page hidden section">
 <div class="heading">
  <h2>Examinations & Revision</h2>
  <p>Test your knowledge with practice questions.</p>
 </div>
 <div class="panel">
  <h3>Practice Quiz: General Knowledge</h3>
  <p class="muted">Choose an answer to each question, then submit.</p>
  <div id="quiz"></div>
  <button class="btn" onclick="gradeQuiz()">Submit Answers</button>
  <div id="quizResult" class="notice hidden"></div>
 </div>
 <div class="panel" style="margin-top:18px">
  <h3>Assessment resources</h3>
  <p class="muted">Teachers can add examinations and marking schemes using the Teacher Centre.</p>
  <button class="btn secondary" onclick="go('teachers')">Open Teacher Centre</button>
 </div>
</section>

<!-- TEACHERS -->
<section id="teachers" class="page hidden section">
 <div class="heading">
  <h2>Teacher Centre</h2>
  <p>Prepare and organise educational materials.</p>
 </div>
 <div class="notice">
  Teacher workspace demonstration. Materials created here are stored in this browser only.
  A shared online teacher account and central database require a backend.
 </div>
 <div class="grid">
  <div class="card"><div class="icon">📝</div><h3>Create Notes</h3><p>Add learning notes and topics.</p></div>
  <div class="card"><div class="icon">📋</div><h3>Prepare Exams</h3><p>Organise assessments and questions.</p></div>
  <div class="card"><div class="icon">📚</div><h3>Manage Materials</h3><p>View materials added in this browser.</p></div>
 </div>
 <div class="panel" style="margin-top:20px">
  <h3>Add Learning Material</h3>
  <div class="field">
   <label>School level</label>
   <select id="newLevel">
    <option>Early Childhood</option>
    <option>Primary School</option>
    <option>Junior School</option>
    <option>Senior School</option>
    <option>8-4-4 Archive</option>
   </select>
  </div>
  <div class="field">
   <label>Grade / Class</label>
   <input id="newGrade" placeholder="e.g. Grade 7, PP1">
  </div>
  <div class="field">
   <label>Learning area / Subject</label>
   <input id="newSubject" placeholder="e.g. Mathematics">
  </div>
  <div class="field">
   <label>Topic</label>
   <input id="newTopic" placeholder="Enter topic">
  </div>
  <div class="field">
   <label>Learning notes</label>
   <textarea id="newContent" placeholder="Write the learning material here..."></textarea>
  </div>
  <button class="btn" onclick="addMaterial()">Save Material</button>
 </div>
 <div class="panel" style="margin-top:20px">
  <h3>Your added materials</h3>
  <div id="teacherMaterials"></div>
 </div>
</section>

<!-- DASHBOARD -->
<section id="dashboard" class="page hidden section">
 <div class="heading">
  <h2>Learning Dashboard</h2>
  <p>Overview of your learning activities.</p>
 </div>
 <div class="stats">
  <div class="stat"><strong id="totalNotes">0</strong><small>Available materials</small></div>
  <div class="stat"><strong id="savedNotes">0</strong><small>Saved materials</small></div>
  <div class="stat"><strong id="quizScore">0</strong><small>Latest quiz score</small></div>
  <div class="stat"><strong>12</strong><small>CBC grades</small></div>
 </div>
 <div class="panel">
  <h3>My Learning</h3>
  <p class="muted">Browse resources and save topics you want to study.</p>
  <button class="btn" onclick="go('materials')">Browse Materials</button>
 </div>
 <div class="panel" style="margin-top:18px">
  <h3>Saved Materials</h3>
  <div id="savedList"></div>
 </div>
</section>

<!-- ACCOUNT -->
<section id="account" class="page hidden section">
 <div class="panel" style="max-width:520px;margin:auto">
  <h2>ELIMUPLEX Account</h2>
  <p class="muted">Account interface preview.</p>
  <div class="field">
   <label>Your name</label>
   <input id="accountName" placeholder="Enter your name">
  </div>
  <div class="field">
   <label>Your email</label>
   <input id="accountEmail" type="email" placeholder="Enter email address">
  </div>
  <div class="field">
   <label>Select your role</label>
   <select id="accountRole">
    <option>Learner</option>
    <option>Teacher</option>
   </select>
  </div>
  <button class="btn" onclick="demoAccount()">Continue</button>
  <div class="notice">This is a local demonstration, not a secure registration or login system. Real accounts will be connected in a later stage.</div>
 </div>
</section>

<footer>
 <h2>ELIMUPLEX</h2>
 <p>Learn. Grow. Succeed.</p>
 <p>Supporting learners and teachers across Kenya.</p>
 <p>Education resources for Play Group, Primary, Junior and Senior School.</p>
 <p>© 2026 ELIMUPLEX. All rights reserved.</p>
</footer>

<div id="toast"></div>

<script>
const levels={
 "Early Childhood":["Play Group","PP1","PP2"],
 "Primary School":["Grade 1","Grade 2","Grade 3","Grade 4","Grade 5","Grade 6"],
 "Junior School":["Grade 7","Grade 8","Grade 9"],
 "Senior School":["Grade 10","Grade 11","Grade 12"],
 "8-4-4 Archive":["Class 1","Class 2","Class 3","Class 4","Class 5","Class 6","Class 7","Class 8","Form 1","Form 2","Form 3","Form 4"]
};

const subjects={
 "Early Childhood":["Language Activities","Mathematical Activities","Environmental Activities","Creative Activities","Psychomotor Activities","Religious Activities"],
 "Primary School":["Mathematics","English","Kiswahili","Science and Technology","Social Studies","Creative Arts","Religious Education"],
 "Junior School":["Mathematics","English","Kiswahili","Integrated Science","Social Studies","Pre-Technical Studies","Agriculture","Creative Arts and Sports","Religious Education"],
 "Senior School":["English","Kiswahili","Mathematics","Biology","Chemistry","Physics","History and Citizenship","Geography","Business Studies","Computer Studies","Arts and Sports Science"],
 "8-4-4 Archive":["Mathematics","English","Kiswahili","Science","Social Studies","History","Geography","Biology","Chemistry","Physics"]
};

const pathways=[
 "STEM","Social Sciences","Arts and Sports Science"
];

let materials=JSON.parse(localStorage.getItem("elimuplexMaterials")||"null");
let saved=JSON.parse(localStorage.getItem("elimuplexSaved")||"[]");
let latestScore=Number(localStorage.getItem("elimuplexScore")||0);

if(!materials){
 materials=[
  {id:1,level:"Early Childhood",grade:"PP1",subject:"Language Activities",topic:"Listening and Speaking",content:"Listening and speaking activities help children communicate. Learners practise greetings, listening to instructions, naming familiar objects and speaking clearly."},
  {id:2,level:"Primary School",grade:"Grade 4",subject:"Mathematics",topic:"Fractions",content:"A fraction represents part of a whole. It has a numerator and a denominator. For example, 1/2 means one part out of two equal parts."},
  {id:3,level:"Junior School",grade:"Grade 7",subject:"Pre-Technical Studies",topic:"Introduction to Technology",content:"Technology involves using knowledge, skills, tools and materials to solve problems. Technological activities include designing, making, testing and improving products."},
  {id:4,level:"Junior School",grade:"Grade 7",subject:"Integrated Science",topic:"Living Things",content:"Living things carry out life processes such as nutrition, respiration, growth, excretion, movement and reproduction."},
  {id:5,level:"Senior School",grade:"Grade 10",subject:"Biology",topic:"Introduction to Biology",content:"Biology is the scientific study of living organisms. It includes the study of plants, animals and microorganisms."},
  {id:6,level:"8-4-4 Archive",grade:"Form 1",subject:"History",topic:"Introduction to History",content:"History is the study of past human activities and events. Historical sources include oral traditions, written records, archaeology and linguistics."}
 ];
 saveMaterials();
}

function saveMaterials(){
 localStorage.setItem("elimuplexMaterials",JSON.stringify(materials));
}
function toast(message){
 const t=document.getElementById("toast");
 t.textContent=message;t.style.display="block";
 setTimeout(()=>t.style.display="none",2500);
}
function toggleMenu(){
 document.getElementById("nav").classList.toggle("open");
}
function go(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 document.getElementById(id).classList.remove("hidden");
 document.getElementById("nav").classList.remove("open");
 window.scrollTo(0,0);
 if(id==="schools")renderLevels();
 if(id==="materials")renderMaterials();
 if(id==="teachers")renderTeacherMaterials();
 if(id==="dashboard")renderDashboard();
 if(id==="exams")renderQuiz();
}
function selectLevel(level){
 go("schools");
 document.getElementById("levelSelect").value=level;
 updateGrades();
}
function renderLevels(){
 const container=document.getElementById("levelCards");
 const icons=["🧸","📘","🎒","🎓","📚"];
 container.innerHTML=Object.keys(levels).map((level,i)=>`
 <div class="card">
  <div class="icon">${icons[i]}</div>
  <h3>${level}</h3>
  <p>${levels[level].join(", ")}</p>
  <button class="btn" onclick="selectLevel('${level}')">Explore</button>
 </div>`).join("");
 updateGrades();
}
function updateGrades(){
 const level=document.getElementById("levelSelect").value;
 document.getElementById("gradeSelect").innerHTML=
 levels[level].map(g=>`<option>${g}</option>`).join("");
}
function openGrade(){
 const level=document.getElementById("levelSelect").value;
 const grade=document.getElementById("gradeSelect").value;
 go("materials");
 document.getElementById("filterLevel").value=level;
 document.getElementById("search").value=grade;
 renderMaterials();
}

function renderMaterials(){
 const level=document.getElementById("filterLevel").value;
 const search=document.getElementById("search").value.toLowerCase();
 const list=materials.filter(m=>
  (!level||m.level===level) &&
  (m.topic+" "+m.subject+" "+m.grade+" "+m.level).toLowerCase().includes(search)
 );
 document.getElementById("materialList").innerHTML=list.length?
 list.map(m=>`
 <div class="item">
  <span class="tag">${m.level}</span>
  <span class="tag">${m.grade}</span>
  <h3>${escapeHTML(m.topic)}</h3>
  <p>${escapeHTML(m.subject)}</p>
  <button class="btn small" onclick="viewNote(${m.id})">Read Notes</button>
  <button class="btn secondary small" onclick="saveNote(${m.id})">Save</button>
 </div>`).join(""):"<p>No materials found. Teachers can add resources in the Teacher Centre.</p>";
 document.getElementById("noteDetail").classList.add("hidden");
}
function viewNote(id){
 const m=materials.find(x=>x.id===id);
 if(!m)return;
 const detail=document.getElementById("noteDetail");
 detail.classList.remove("hidden");
 detail.innerHTML=`
 <span class="tag">${m.level} · ${escapeHTML(m.grade)}</span>
 <h2 style="margin:12px 0">${escapeHTML(m.topic)}</h2>
 <p class="muted">${escapeHTML(m.subject)}</p>
 <div style="line-height:1.9;margin:18px 0;white-space:pre-wrap">${escapeHTML(m.content)}</div>
 <button class="btn" onclick="window.print()">Print Notes</button>
 <button class="btn secondary" onclick="saveNote(${m.id})">Save Notes</button>`;
 detail.scrollIntoView({behavior:"smooth"});
}
function saveNote(id){
 if(!saved.includes(id)){
  saved.push(id);
  localStorage.setItem("elimuplexSaved",JSON.stringify(saved));
  toast("Material saved!");
 }else toast("Already saved.");
}
function addMaterial(){
 const level=document.getElementById("newLevel").value;
 const grade=document.getElementById("newGrade").value.trim();
 const subject=document.getElementById("newSubject").value.trim();
 const topic=document.getElementById("newTopic").value.trim();
 const content=document.getElementById("newContent").value.trim();
 if(!grade||!subject||!topic||!content){
  toast("Please complete all fields.");return;
 }
 materials.push({id:Date.now(),level,grade,subject,topic,content});
 saveMaterials();
 ["newGrade","newSubject","newTopic","newContent"].forEach(id=>document.getElementById(id).value="");
 renderTeacherMaterials();
 toast("Learning material saved!");
}
function renderTeacherMaterials(){
 const el=document.getElementById("teacherMaterials");
 el.innerHTML=materials.length?materials.map(m=>`
 <div class="item">
 <b>${escapeHTML(m.topic)}</b>
 <p>${escapeHTML(m.level)} · ${escapeHTML(m.grade)} · ${escapeHTML(m.subject)}</p>
 <button class="btn secondary small" onclick="deleteMaterial(${m.id})">Delete</button>
 </div>`).join(""):"No materials added.";
}
function deleteMaterial(id){
 if(!confirm("Delete this material?"))return;
 materials=materials.filter(m=>m.id!==id);
 saved=saved.filter(x=>x!==id);
 saveMaterials();
 localStorage.setItem("elimuplexSaved",JSON.stringify(saved));
 renderTeacherMaterials();
}
function renderDashboard(){
 document.getElementById("totalNotes").textContent=materials.length;
 document.getElementById("savedNotes").textContent=saved.length;
 document.getElementById("quizScore").textContent=latestScore+"%";
 const list=materials.filter(m=>saved.includes(m.id));
 document.getElementById("savedList").innerHTML=list.length?
 list.map(m=>`<div class="item"><b>${escapeHTML(m.topic)}</b><p>${escapeHTML(m.subject)} · ${escapeHTML(m.grade)}</p><button class="btn small" onclick="go('materials');viewNote(${m.id})">Open</button></div>`).join("")
 :"<p class='muted'>You have not saved any materials yet.</p>";
}
const questions=[
 {q:"Which planet is known as the Red Planet?",a:["Earth","Mars","Venus"],correct:1},
 {q:"What is 8 multiplied by 7?",a:["54","56","64"],correct:1},
 {q:"Which organ pumps blood around the body?",a:["Lungs","Heart","Kidney"],correct:1},
 {q:"Which language is widely spoken in Kenya?",a:["Kiswahili","French","German"],correct:0}
];
function renderQuiz(){
 document.getElementById("quizResult").classList.add("hidden");
 document.getElementById("quiz").innerHTML=questions.map((q,i)=>`
 <div class="item">
 <b>${i+1}. ${q.q}</b>
 ${q.a.map((a,j)=>`<label style="display:block;margin:12px 0;font-weight:normal">
 <input style="width:auto" type="radio" name="q${i}" value="${j}"> ${a}</label>`).join("")}
 </div>`).join("");
}
function gradeQuiz(){
 let score=0;
 questions.forEach((q,i)=>{
 const answer=document.querySelector('input[name="q'+i+'"]:checked');
 if(answer&&Number(answer.value)===q.correct)score++;
 });
 latestScore=Math.round(score/questions.length*100);
 localStorage.setItem("elimuplexScore",String(latestScore));
 const result=document.getElementById("quizResult");
 result.classList.remove("hidden");
 result.textContent="You scored "+score+" out of "+questions.length+" ("+latestScore+"%).";
}
function demoAccount(){
 const name=document.getElementById("accountName").value.trim();
 const email=document.getElementById("accountEmail").value.trim();
 if(!name||!email){toast("Enter your name and email.");return;}
 toast("Welcome, "+name+"! This is a demonstration account.");
 go("dashboard");
}
function escapeHTML(value){
 return String(value).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 }[c]));
}
renderLevels();
renderMaterials();
renderQuiz();
</script>

<section id="elimuplex-notes">
  <style>
    #elimuplex-notes {
      font-family: Arial, sans-serif;
      padding: 22px;
      color: #17345b;
      background: #f3f7fc;
      border-radius: 14px;
    }
    #elimuplex-notes h2 { color: #0756a5; }
    #elimuplex-notes .notes-controls {
      display: grid;
      grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
      gap: 10px;
      margin: 15px 0;
    }
    #elimuplex-notes select,
    #elimuplex-notes input {
      padding: 12px;
      border: 1px solid #b9cce2;
      border-radius: 8px;
      width: 100%;
      box-sizing: border-box;
    }
    #elimuplex-notes .note-card {
      background: white;
      padding: 18px;
      margin: 12px 0;
      border-radius: 12px;
      border-left: 5px solid #0874ce;
      box-shadow: 0 2px 8px #17345b12;
    }
    #elimuplex-notes .note-card h3 { color: #0756a5; }
    #elimuplex-notes .note-card h4 { margin-bottom: 5px; }
    #elimuplex-notes .note-card li { margin: 6px 0; }
    #elimuplex-notes .tag {
      display: inline-block;
      background: #e4f1ff;
      padding: 5px 9px;
      border-radius: 20px;
      font-size: 12px;
      margin: 3px;
    }
    #elimuplex-notes button {
      background: #0756a5;
      color: white;
      border: 0;
      padding: 10px 15px;
      border-radius: 7px;
      cursor: pointer;
      margin-top: 8px;
    }
    #elimuplex-notes .answer {
      display: none;
      background: #edf6ff;
      padding: 10px;
      margin-top: 8px;
      border-radius: 8px;
    }
  </style>

  <h2>ELIMUPLEX Learning Notes</h2>
  <p>Learning materials for Play Group, PP1 and PP2.</p>

  <div class="notes-controls">
    <select id="ep-grade">
      <option value="all">All levels</option>
      <option value="Play Group">Play Group</option>
      <option value="PP1">PP1</option>
      <option value="PP2">PP2</option>
    </select>

    <select id="ep-area">
      <option value="all">All learning areas</option>
      <option value="Language Activities">Language Activities</option>
      <option value="Mathematical Activities">Mathematical Activities</option>
      <option value="Environmental Activities">Environmental Activities</option>
      <option value="Creative Activities">Creative Activities</option>
      <option value="Religious Education">Religious Education</option>
    </select>

    <input id="ep-search" type="search"
      placeholder="Search notes or topics...">
  </div>

  <div id="ep-results"></div>

  <script>
  (() => {
    const notes = [
      {
        grade:"Play Group",
        area:"Language Activities",
        topic:"Listening and Speaking",
        objectives:"Develop listening skills and communicate using simple words.",
        content:[
          "Listening means paying attention when another person speaks.",
          "Speaking means using words to communicate ideas and needs.",
          "Children learn language through songs, stories, games and conversation.",
          "Use polite words such as please, thank you and excuse me."
        ],
        examples:["Good morning.","My name is Akinyi.","Please give me water."],
        activity:"Ask learners to introduce themselves and name familiar objects.",
        questions:["What do we use to speak?","Mention one polite word."],
        answers:["The mouth.","Please, thank you or excuse me."]
      },
      {
        grade:"Play Group",
        area:"Mathematical Activities",
        topic:"Sorting and Matching",
        objectives:"Recognise similarities and differences between objects.",
        content:[
          "Sorting means putting objects into groups according to their features.",
          "Objects can be sorted by colour, shape, size or type.",
          "Matching means finding objects that are alike or belong together."
        ],
        examples:["Group red objects together.","Match two similar cups.","Separate big and small balls."],
        activity:"Give learners bottle tops of different colours and ask them to sort them.",
        questions:["What does sorting mean?","Name one feature used when sorting."],
        answers:["Putting objects into groups.","Colour, shape or size."]
      },
      {
        grade:"Play Group",
        area:"Environmental Activities",
        topic:"My Body",
        objectives:"Identify basic body parts and their functions.",
        content:[
          "The body has different parts that help us perform daily activities.",
          "Eyes help us to see.",
          "Ears help us to hear.",
          "The nose helps us to smell.",
          "The tongue helps us to taste.",
          "Hands help us to hold objects."
        ],
        examples:["We use our legs to walk.","We use our teeth to chew food."],
        activity:"Let learners point to and name different parts of their bodies.",
        questions:["Which body part helps us to see?","Which body part helps us to hear?"],
        answers:["Eyes.","Ears."]
      },
      {
        grade:"Play Group",
        area:"Creative Activities",
        topic:"Drawing and Colouring",
        objectives:"Develop creativity and hand coordination.",
        content:[
          "Drawing is making pictures using lines and shapes.",
          "Colouring means adding colour to pictures.",
          "Common colours include red, blue, yellow and green.",
          "Learners should be encouraged to express their ideas through art."
        ],
        examples:["Draw a house.","Colour a tree green.","Draw a round ball."],
        activity:"Provide paper and crayons for free drawing and colouring.",
        questions:["Name two colours.","What do we use to colour pictures?"],
        answers:["Any two: red, blue, yellow or green.","Crayons or colouring pencils."]
      },
      {
        grade:"Play Group",
        area:"Religious Education",
        topic:"God's Creation",
        objectives:"Appreciate the world and living things.",
        content:[
          "Religious education teaches children about God and good behaviour.",
          "In Christian teaching, God is the creator of the world.",
          "The world has people, animals, plants, water and land.",
          "Children should show care and kindness to other people and living things."
        ],
        examples:["Care for plants.","Be kind to friends.","Avoid harming animals."],
        activity:"Ask learners to name things they see in nature.",
        questions:["Name one thing found in nature.","How can we care for plants?"],
        answers:["Animals, plants, water or land.","By watering them and avoiding damage."]
      },

      {
        grade:"PP1",
        area:"Language Activities",
        topic:"Alphabet Recognition",
        objectives:"Recognise letters and develop early reading skills.",
        content:[
          "The alphabet consists of 26 letters in English.",
          "Letters have uppercase and lowercase forms.",
          "Vowels are a, e, i, o and u.",
          "Other letters are called consonants.",
          "Learners develop letter recognition through songs, pictures and games."
        ],
        examples:["A a – apple","B b – ball","C c – cat","D d – dog"],
        activity:"Show learners letter cards and ask them to identify the letters.",
        questions:["How many letters are in the English alphabet?","Name the five vowels."],
        answers:["26 letters.","A, E, I, O and U."]
      },
      {
        grade:"PP1",
        area:"Mathematical Activities",
        topic:"Counting Numbers",
        objectives:"Count objects and recognise numbers.",
        content:[
          "Counting helps us know how many objects are in a group.",
          "Numbers can be represented using objects, fingers and number symbols.",
          "Learners practise counting in the correct order.",
          "One-to-one correspondence means matching one number word to one object."
        ],
        examples:["One ball.","Two cups.","Three books.","Four pencils.","Five stones."],
        activity:"Count five objects using bottle tops or stones.",
        questions:["What number comes after 3?","Count from 1 to 5."],
        answers:["4.","1, 2, 3, 4, 5."]
      },
      {
        grade:"PP1",
        area:"Environmental Activities",
        topic:"Personal Hygiene",
        objectives:"Practise cleanliness and healthy habits.",
        content:[
          "Personal hygiene means keeping our bodies clean.",
          "We should wash our hands with clean water and soap.",
          "We should brush our teeth regularly.",
          "We should bathe and wear clean clothes.",
          "Clean surroundings help prevent the spread of diseases."
        ],
        examples:["Wash hands before eating.","Brush teeth in the morning and before sleeping.","Keep fingernails clean."],
        activity:"Demonstrate proper handwashing using water and soap.",
        questions:["Why should we wash our hands?","Name one item used to clean our teeth."],
        answers:["To remove dirt and germs and reduce illness.","A toothbrush."]
      },
      {
        grade:"PP1",
        area:"Creative Activities",
        topic:"Drawing Basic Shapes",
        objectives:"Identify and create simple shapes.",
        content:[
          "Shapes are forms that we can identify around us.",
          "A circle is round.",
          "A square has four equal sides.",
          "A triangle has three sides.",
          "A rectangle has four sides, with opposite sides equal."
        ],
        examples:["Clock – circle.","Window – rectangle.","Some road signs – triangle."],
        activity:"Draw a circle, square, triangle and rectangle.",
        questions:["How many sides does a triangle have?","Which shape is round?"],
        answers:["Three.","A circle."]
      },
      {
        grade:"PP1",
        area:"Religious Education",
        topic:"Kindness and Sharing",
        objectives:"Develop positive relationships and moral values.",
        content:[
          "Kindness means treating other people with care and respect.",
          "Sharing means allowing others to use or enjoy something with us.",
          "Children should help one another and avoid fighting.",
          "In Christian teaching, Jesus taught people to love one another."
        ],
        examples:["Share learning materials.","Help a friend who has fallen.","Speak politely."],
        activity:"Role-play sharing toys and helping a friend.",
        questions:["What is kindness?","Mention one way of helping a friend."],
        answers:["Treating others with care and respect.","Sharing, helping or comforting them."]
      },

      {
        grade:"PP2",
        area:"Language Activities",
        topic:"Word Building and Early Reading",
        objectives:"Build simple words and develop early reading confidence.",
        content:[
          "A word is made up of one or more letters.",
          "Some simple words can be formed by joining letter sounds.",
          "Learners can practise recognising familiar words.",
          "Pictures help children understand the meaning of words.",
          "Reading should be practised through simple stories and conversations."
        ],
        examples:["c-a-t = cat","b-a-g = bag","s-u-n = sun","p-e-n = pen"],
        activity:"Use letter cards to build simple three-letter words.",
        questions:["Build a word using c-a-t.","What is a word?"],
        answers:["Cat.","A group of letters that has meaning."]
      },
      {
        grade:"PP2",
        area:"Mathematical Activities",
        topic:"Addition Using Objects",
        objectives:"Understand simple addition through practical activities.",
        content:[
          "Addition means putting quantities together.",
          "The plus sign (+) is used to show addition.",
          "The equals sign (=) shows that two quantities have the same value.",
          "Learners can add using stones, sticks, bottle tops or fingers."
        ],
        examples:["1 + 1 = 2","2 + 1 = 3","3 + 2 = 5"],
        activity:"Give learners three stones and two more stones. Ask them to count the total.",
        questions:["What is 2 + 1?","What is 3 + 2?"],
        answers:["3.","5."]
      },
      {
        grade:"PP2",
        area:"Environmental Activities",
        topic:"Plants and Their Needs",
        objectives:"Identify basic plant parts and explain what plants need to grow.",
        content:[
          "Plants are living things.",
          "Common parts of a plant include roots, stems, leaves and flowers.",
          "Roots absorb water and help hold the plant in the soil.",
          "The stem supports the plant.",
          "Leaves help the plant make food.",
          "Plants need water, air, sunlight and suitable soil to grow."
        ],
        examples:["Beans","Maize","Grass","Mango tree"],
        activity:"Plant a bean seed in soil and observe its growth.",
        questions:["Name two parts of a plant.","What do plants need to grow?"],
        answers:["Any two: roots, stem, leaves or flowers.","Water, air, sunlight and suitable soil."]
      },
      {
        grade:"PP2",
        area:"Creative Activities",
        topic:"Paper Folding and Modelling",
        objectives:"Develop creativity and coordination through making objects.",
        content:[
          "Paper folding involves bending paper into different shapes.",
          "Modelling involves making objects using materials such as clay.",
          "Creative activities help learners develop imagination and hand coordination.",
          "Learners should use materials safely and keep their work area clean."
        ],
        examples:["Fold paper into a boat.","Make a ball using clay.","Create simple shapes using paper."],
        activity:"Guide learners to fold paper into a simple shape.",
        questions:["What is paper folding?","Name one material used for modelling."],
        answers:["Bending paper to make shapes or objects.","Clay."]
      },
      {
        grade:"PP2",
        area:"Religious Education",
        topic:"Honesty and Responsibility",
        objectives:"Practise honesty, responsibility and respect.",
        content:[
          "Honesty means telling the truth and avoiding cheating.",
          "Responsibility means doing what we are expected to do.",
          "Children should take care of their belongings and learning materials.",
          "In Christian teaching, honesty and love are important values."
        ],
        examples:["Return something that does not belong to you.","Tell the truth.","Keep the classroom clean."],
        activity:"Discuss a story about a child who finds and returns a lost pencil.",
        questions:["What is honesty?","Mention one responsibility at school."],
        answers:["Telling the truth.","Keeping the classroom clean or caring for learning materials."]
      }
    ];

    const results = document.getElementById("ep-results");

    function renderNotes() {
      const grade = document.getElementById("ep-grade").value;
      const area = document.getElementById("ep-area").value;
      const search = document.getElementById("ep-search").value.toLowerCase();

      const filtered = notes.filter(n =>
        (grade === "all" || n.grade === grade) &&
        (area === "all" || n.area === area) &&
        (n.topic + " " + n.content.join(" ") + " " + n.area)
          .toLowerCase().includes(search)
      );

      results.innerHTML = "";

      if (!filtered.length) {
        results.innerHTML = "<p>No matching notes found. Try another search.</p>";
        return;
      }

      filtered.forEach((n, index) => {
        const card = document.createElement("article");
        card.className = "note-card";

        const title = document.createElement("h3");
        title.textContent = n.topic;
        card.appendChild(title);

        const tags = document.createElement("p");
        tags.innerHTML = '<span class="tag"></span><span class="tag"></span>';
        tags.children[0].textContent = n.grade;
        tags.children[1].textContent = n.area;
        card.appendChild(tags);

        const objective = document.createElement("p");
        objective.innerHTML = "<strong>Learning objectives:</strong> ";
        objective.append(document.createTextNode(n.objectives));
        card.appendChild(objective);

        const heading = document.createElement("h4");
        heading.textContent = "Detailed notes";
        card.appendChild(heading);

        const list = document.createElement("ul");
        n.content.forEach(item => {
          const li = document.createElement("li");
          li.textContent = item;
          list.appendChild(li);
        });
        card.appendChild(list);

        const examples = document.createElement("p");
        examples.innerHTML = "<strong>Examples:</strong> ";
        examples.append(document.createTextNode(n.examples.join(" | ")));
        card.appendChild(examples);

        const activity = document.createElement("p");
        activity.innerHTML = "<strong>Learning activity:</strong> ";
        activity.append(document.createTextNode(n.activity));
        card.appendChild(activity);

        const qHeading = document.createElement("h4");
        qHeading.textContent = "Revision questions";
        card.appendChild(qHeading);

        n.questions.forEach((q, i) => {
          const p = document.createElement("p");
          p.textContent = (i + 1) + ". " + q;
          card.appendChild(p);
        });

        const button = document.createElement("button");
        button.textContent = "Show answers";
        const answer = document.createElement("div");
        answer.className = "answer";

        n.answers.forEach((a, i) => {
          const p = document.createElement("p");
          p.textContent = (i + 1) + ". " + a;
          answer.appendChild(p);
        });

        button.addEventListener("click", () => {
          const open = answer.style.display === "block";
          answer.style.display = open ? "none" : "block";
          button.textContent = open ? "Show answers" : "Hide answers";
        });

        card.appendChild(button);
        card.appendChild(answer);
        results.appendChild(card);
      });
    }

    document.getElementById("ep-grade").addEventListener("change", renderNotes);
    document.getElementById("ep-area").addEventListener("change", renderNotes);
    document.getElementById("ep-search").addEventListener("input", renderNotes);

    renderNotes();
  })();
  </script>
</section>

<section id="elimuplex-primary-notes">
<style>
#elimuplex-primary-notes{font-family:Arial,sans-serif;background:#f3f7fc;padding:22px;border-radius:14px;color:#17345b}
#elimuplex-primary-notes h2{color:#0756a5}
#elimuplex-primary-notes .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;margin:15px 0}
#elimuplex-primary-notes input,#elimuplex-primary-notes select{padding:12px;border:1px solid #b9cce2;border-radius:8px;width:100%;box-sizing:border-box}
#elimuplex-primary-notes .lesson{background:white;padding:18px;margin:14px 0;border-radius:12px;border-left:5px solid #0874ce}
#elimuplex-primary-notes h3{color:#0756a5}
#elimuplex-primary-notes h4{margin-bottom:5px}
#elimuplex-primary-notes li{margin:7px 0}
#elimuplex-primary-notes button{background:#0756a5;color:white;border:0;padding:10px 15px;border-radius:7px;cursor:pointer}
#elimuplex-primary-notes .answers{display:none;background:#edf6ff;padding:12px;margin-top:10px;border-radius:8px}
#elimuplex-primary-notes .tag{display:inline-block;background:#e4f1ff;padding:5px 9px;border-radius:20px;font-size:12px;margin:3px}
</style>

<h2>ELIMUPLEX – Grades 1, 2 and 3 Notes</h2>
<p>Lower Primary learning materials, activities and revision exercises.</p>

<div class="filters">
<select id="ep13-grade">
<option value="all">All grades</option>
<option>Grade 1</option>
<option>Grade 2</option>
<option>Grade 3</option>
</select>
<select id="ep13-area">
<option value="all">All learning areas</option>
<option>English</option>
<option>Kiswahili</option>
<option>Mathematics</option>
<option>Environmental Activities</option>
<option>Creative Activities</option>
<option>CRE</option>
<option>Indigenous Languages</option>
</select>
<input id="ep13-search" placeholder="Search a topic or keyword...">
</div>
<div id="ep13-results"></div>

<script>
(() => {
const lessons = [
{
g:"Grade 1",a:"English",t:"Alphabet and Letter Sounds",
o:"Recognise letters, say their sounds and connect letters to familiar words.",
n:["The English alphabet has 26 letters.","Each letter has an uppercase and a lowercase form.","The five vowels are a, e, i, o and u. The remaining letters are consonants.","A letter sound helps us read and build words.","Pictures can help learners connect letters with familiar objects."],
e:["A – apple","B – ball","C – cat","D – dog"],
act:"Use letter cards. Ask learners to name each letter and give a word that begins with its sound.",
q:["How many letters are in the English alphabet?","Name the five vowels.","Give a word beginning with B."],
ans:["26.","A, E, I, O and U.","Ball, book or bag."]
},
{
g:"Grade 1",a:"English",t:"Naming Words",
o:"Identify naming words in familiar situations.",
n:["A naming word is a word used to name a person, animal, place or thing.","Names of people include Amina, Peter and Mary.","Names of animals include goat, cow and dog.","Names of things include desk, cup and book.","Naming words help us identify the things around us."],
e:["Person – teacher","Animal – sheep","Place – school","Thing – pencil"],
act:"Ask learners to name five people, animals and objects in their surroundings.",
q:["What is a naming word?","Give two examples of animals.","Name one place."],
ans:["A word that names a person, animal, place or thing.","Cow and goat.","School, home or market."]
},
{
g:"Grade 1",a:"Kiswahili",t:"Salamu na Kujitambulisha",
o:"Kutumia salamu na kujitambulisha kwa Kiswahili.",
n:["Salamu ni maneno tunayotumia kuonyesha heshima tunapokutana na watu.","Habari yako? Ni salamu ya kuuliza hali ya mtu.","Nzuri, asante ni jibu linalofaa.","Jina langu ni ... hutumiwa kujitambulisha.","Tunapaswa kutumia lugha ya heshima tunapozungumza na wengine."],
e:["Habari za asubuhi?","Habari yako?","Jina langu ni Amina.","Ninafurahi kukutana nawe."],
act:"Wanafunzi waigize mazungumzo ya kusalimiana na kujitambulisha.",
q:["Salamu ni nini?","Taja salamu moja ya Kiswahili.","Unajitambulishaje?"],
ans:["Maneno ya kuonyesha heshima tunapokutana.","Habari yako?","Jina langu ni ..."]
},
{
g:"Grade 1",a:"Kiswahili",t:"Vitu vya Darasani",
o:"Kutambua na kutaja vitu vinavyopatikana darasani.",
n:["Darasa ni mahali ambapo wanafunzi hujifunza.","Meza hutumiwa kuweka vitabu na vifaa.","Kiti hutumiwa kukalia.","Ubao hutumiwa kuandikia.","Kalamu na penseli hutumiwa kuandika."],
e:["Meza","Kiti","Ubao","Kitabu","Penseli"],
act:"Wanafunzi watazame darasa na kutaja vitu wanavyoviona.",
q:["Taja vitu viwili vya darasani.","Tunatumia nini kuandika?","Tunatumia nini kukalia?"],
ans:["Meza na kiti.","Kalamu au penseli.","Kiti."]
},
{
g:"Grade 1",a:"Mathematics",t:"Numbers and Counting",
o:"Count objects and recognise number symbols.",
n:["Numbers help us count and describe quantities.","Counting means saying numbers in their correct order.","A numeral is a symbol used to represent a number.","We can count objects using one-to-one correspondence.","Zero represents no objects."],
e:["0 – no objects","1 – one book","2 – two pencils","3 – three balls","4 – four cups","5 – five stones"],
act:"Arrange bottle tops in groups and count them aloud.",
q:["What number comes after 4?","How many objects are there if you have two pencils and one more?","What does zero mean?"],
ans:["5.","3 objects.","No objects."]
},
{
g:"Grade 1",a:"Mathematics",t:"Basic Addition",
o:"Combine small quantities using objects and number symbols.",
n:["Addition means putting two or more quantities together.","The plus sign (+) shows addition.","The equals sign (=) shows that two sides have the same value.","We can add by counting objects or using fingers.","The total obtained after adding is called the sum."],
e:["1 + 1 = 2","2 + 1 = 3","2 + 2 = 4","3 + 2 = 5"],
act:"Give learners two bottle tops, then add one more. Count the total.",
q:["Calculate 1 + 2.","Calculate 2 + 2.","Which sign means addition?"],
ans:["3.","4.","The plus sign (+)."]
},
{
g:"Grade 1",a:"Environmental Activities",t:"My Family",
o:"Identify family members and appreciate relationships.",
n:["A family is a group of people related by birth, marriage, adoption or care.","Family members may include parents, children, grandparents, guardians and relatives.","Families provide care, protection and guidance.","Family members should help one another.","Families may have different sizes and structures."],
e:["Mother","Father","Grandmother","Grandfather","Brother","Sister","Guardian"],
act:"Let learners draw or describe people who care for them.",
q:["What is a family?","Name two family members.","How can you help at home?"],
ans:["A group of related people who care for one another.","Any two family members.","By tidying, helping or following instructions."]
},
{
g:"Grade 1",a:"Environmental Activities",t:"Personal Hygiene",
o:"Practise cleanliness and understand healthy habits.",
n:["Personal hygiene means keeping our bodies clean.","We wash our hands with soap and clean water.","We brush our teeth to keep them clean.","We bathe regularly and wear clean clothes.","We keep our fingernails short and clean.","Good hygiene helps reduce the spread of germs."],
e:["Wash hands before eating.","Brush teeth regularly.","Use a clean towel.","Keep nails clean."],
act:"Demonstrate handwashing using soap and clean water.",
q:["What is personal hygiene?","Name two things used when washing hands.","Why should we brush our teeth?"],
ans:["Keeping our bodies clean.","Soap and clean water.","To keep teeth clean and healthy."]
},
{
g:"Grade 1",a:"Creative Activities",t:"Lines and Shapes",
o:"Identify and make simple lines and shapes.",
n:["A line is a mark made by moving a point.","A straight line does not bend.","A curved line bends.","A circle is round.","A triangle has three sides.","A square has four equal sides."],
e:["Straight line","Curved line","Circle","Triangle","Square"],
act:"Draw different lines and shapes using pencils and crayons.",
q:["How many sides does a triangle have?","Which shape is round?","What is a curved line?"],
ans:["Three.","A circle.","A line that bends."]
},
{
g:"Grade 1",a:"CRE",t:"God's Creation",
o:"Appreciate creation and demonstrate care for living things.",
n:["Christians believe that God created the world.","Genesis chapter 1 describes God's creation.","God created light, the sky, land, seas, plants, animals and people.","People should appreciate and care for creation.","We can protect the environment by planting trees and avoiding pollution."],
e:["Plants","Animals","Water","Land","Human beings"],
act:"Let learners identify things in nature and discuss how to care for them.",
q:["Who do Christians believe created the world?","Name two things found in creation.","How can we care for creation?"],
ans:["God.","Plants and animals, for example.","By planting trees, conserving water and avoiding pollution."]
},
{
g:"Grade 1",a:"Indigenous Languages",t:"Greetings and Family Words",
o:"Use familiar words and greetings from the learner's local language.",
n:["Indigenous languages are languages traditionally spoken by communities.","Greetings help people communicate respectfully.","Family names and words differ from one language to another.","Learners should listen carefully and pronounce familiar words correctly.","Respect all languages and speakers."],
e:["Practise a greeting used in the learner's home language.","Name a parent or grandparent using the local language."],
act:"Invite learners to share greetings and family words used in their homes.",
q:["What is an indigenous language?","Why do people greet one another?"],
ans:["A language traditionally spoken by a community.","To show respect and begin communication."]
},

{
g:"Grade 2",a:"English",t:"Nouns and Pronouns",
o:"Use nouns and pronouns correctly in simple sentences.",
n:["A noun names a person, animal, place or thing.","A pronoun is a word used instead of a noun.","Examples of pronouns include I, you, he, she, it, we and they.","Pronouns help avoid unnecessary repetition.","A sentence begins with a capital letter and ends with suitable punctuation."],
e:["Mary is a learner. She is reading.","John has a book. He is reading.","The dog is hungry. It needs food."],
act:"Replace repeated names in short sentences with suitable pronouns.",
q:["What is a noun?","Give two pronouns.","Replace Mary with a pronoun: Mary is singing."],
ans:["A word that names a person, animal, place or thing.","He and she, for example.","She is singing."]
},
{
g:"Grade 2",a:"English",t:"Reading Comprehension",
o:"Read short passages and answer questions about them.",
n:["Reading comprehension means understanding what we read.","A reader should identify the main characters and events.","Questions may ask who, what, where, when or why.","A good reader uses information from the passage to answer questions.","New words can be understood using context and pictures."],
e:["Passage: Jane has a red bag. She takes it to school. Her book is inside.","Who has a bag? Jane.","What colour is the bag? Red.","Where does Jane go? School."],
act:"Read a short story aloud and ask learners to answer oral questions.",
q:["What is reading comprehension?","Who has the bag in the example?","Where does Jane go?"],
ans:["Understanding what we read.","Jane.","School."]
},
{
g:"Grade 2",a:"Kiswahili",t:"Nomino na Vitendo",
o:"Kutambua nomino na vitenzi katika sentensi.",
n:["Nomino ni jina la mtu, mnyama, mahali au kitu.","Kitenzi ni neno linaloonyesha kitendo.","Mifano ya nomino ni mtoto, shule, paka na kitabu.","Mifano ya vitenzi ni kula, kucheza, kusoma na kuimba.","Sentensi huwasilisha ujumbe kamili."],
e:["Mtoto anakula.","Mwalimu anafundisha.","Paka anakimbia."],
act:"Wanafunzi watunge sentensi kwa kutumia nomino na vitenzi.",
q:["Nomino ni nini?","Kitenzi ni nini?","Taja kitenzi kimoja."],
ans:["Jina la mtu, mnyama, mahali au kitu.","Neno linaloonyesha kitendo.","Kula, kucheza au kusoma."]
},
{
g:"Grade 2",a:"Kiswahili",t:"Umoja na Wingi",
o:"Kutambua mifano rahisi ya umoja na wingi.",
n:["Umoja huonyesha kitu au mtu mmoja.","Wingi huonyesha vitu au watu zaidi ya mmoja.","Baadhi ya maneno hubadilika yanapotoka umoja kwenda wingi.","Mifano inapaswa kutumiwa katika sentensi ili kuelewa matumizi yake."],
e:["mtoto – watoto","kitabu – vitabu","mti – miti","kiti – viti"],
act:"Tumia picha kuonyesha kitu kimoja na vitu vingi. Wanafunzi wataje majina yake.",
q:["Wingi wa mtoto ni upi?","Umoja wa vitabu ni upi?","Umoja huonyesha nini?"],
ans:["Watoto.","Kitabu.","Kitu au mtu mmoja."]
},
{
g:"Grade 2",a:"Mathematics",t:"Addition and Subtraction",
o:"Add and subtract numbers using objects and written calculations.",
n:["Addition combines quantities.","Subtraction means taking away one quantity from another.","The plus sign is + and the minus sign is −.","The answer to subtraction is called the difference.","Learners should check calculations by counting or using objects."],
e:["12 + 5 = 17","10 − 3 = 7","8 + 4 = 12","15 − 5 = 10"],
act:"Use counters to demonstrate adding and taking away quantities.",
q:["Calculate 12 + 3.","Calculate 10 − 4.","What does subtraction mean?"],
ans:["15.","6.","Taking away a quantity."]
},
{
g:"Grade 2",a:"Mathematics",t:"Fractions",
o:"Recognise halves and quarters through practical sharing.",
n:["A fraction represents part of a whole.","A whole can be divided into equal parts.","One half means one of two equal parts.","One quarter means one of four equal parts.","The parts must be equal for the fraction to be fair."],
e:["Cut a paper circle into two equal parts: each part is one half.","Divide a square into four equal parts: each part is one quarter."],
act:"Fold paper into two and four equal parts.",
q:["What is one half?","How many quarters make one whole?","Why must parts be equal?"],
ans:["One of two equal parts.","Four quarters.","To share or divide fairly."]
},
{
g:"Grade 2",a:"Environmental Activities",t:"Weather",
o:"Identify common weather conditions and describe their effects.",
n:["Weather is the condition of the atmosphere at a particular time and place.","Sunny weather has bright sunshine.","Rainy weather occurs when water falls from clouds.","Windy weather involves moving air.","Cloudy weather occurs when clouds cover much of the sky.","Weather affects clothing, farming and daily activities."],
e:["Wear light clothing on a hot day.","Use an umbrella when it rains.","Farmers may plant when there is enough rain."],
act:"Observe the weather daily and record whether it is sunny, rainy, cloudy or windy.",
q:["What is weather?","Name two types of weather.","What can protect us from rain?"],
ans:["The condition of the atmosphere at a particular time and place.","Sunny and rainy, for example.","An umbrella or raincoat."]
},
{
g:"Grade 2",a:"Environmental Activities",t:"Water and Its Uses",
o:"Identify sources of water and explain safe water practices.",
n:["Water is important for people, animals and plants.","Sources of water include rivers, lakes, springs, rain and wells.","People use water for drinking, cooking, cleaning and farming.","Drinking water should be safe and clean.","Water can be made safer through appropriate treatment, boiling or approved methods.","We should avoid wasting and polluting water."],
e:["Store drinking water in a clean, covered container.","Turn off taps after use.","Do not throw rubbish into rivers."],
act:"Discuss water sources in the local community and ways of conserving water.",
q:["Name two sources of water.","Give two uses of water.","How can we save water?"],
ans:["Rivers and wells, for example.","Drinking and cooking.","Close taps and repair leaking pipes."]
},
{
g:"Grade 2",a:"Creative Activities",t:"Colour and Pattern",
o:"Identify colours and create simple patterns.",
n:["Colour helps make artwork attractive and meaningful.","Primary colours are red, yellow and blue in traditional art teaching.","A pattern is a design that repeats in a regular way.","Patterns may use shapes, colours, lines or objects.","Learners can create patterns using locally available safe materials."],
e:["Red, yellow, blue.","Circle, square, circle, square.","Red, blue, red, blue."],
act:"Create a repeating pattern using coloured paper or bottle tops.",
q:["Name two primary colours.","What is a pattern?","Continue: red, blue, red, blue, ..."],
ans:["Red and yellow, for example.","A design that repeats in a regular way.","Red."]
},
{
g:"Grade 2",a:"CRE",t:"The Birth and Childhood of Jesus",
o:"Describe the birth of Jesus and lessons from his childhood.",
n:["Christians believe Jesus Christ is the Son of God.","The Bible accounts of his birth are found in Matthew and Luke.","Jesus was born in Bethlehem.","Mary was his mother and Joseph cared for him.","The visit of the shepherds and wise men is part of the Christmas story.","The story teaches humility, joy and faith."],
e:["Bethlehem – the birthplace of Jesus.","Mary – the mother of Jesus.","Joseph – his earthly guardian."],
act:"Tell the Christmas story and let learners retell the main events.",
q:["Where was Jesus born?","Who was Jesus' mother?","Name one lesson from the story."],
ans:["Bethlehem.","Mary.","Humility, faith or obedience."]
},
{
g:"Grade 2",a:"Indigenous Languages",t:"Simple Sentences",
o:"Listen to and use simple sentences in a familiar local language.",
n:["A sentence communicates a complete idea.","Words are arranged according to the rules of a language.","Learners should practise listening, speaking and responding.","Stories, songs and conversations help preserve community languages.","Different communities may use different words for the same object."],
e:["Practise a sentence about the family.","Practise a sentence about the weather.","Practise a sentence about school."],
act:"Ask learners to describe their homes using simple sentences in a local language.",
q:["What does a sentence communicate?","Name one way of learning an indigenous language."],
ans:["A complete idea.","Listening, speaking, storytelling or songs."]
},

{
g:"Grade 3",a:"English",t:"Verbs and Tenses",
o:"Identify action words and use simple present, past and future forms.",
n:["A verb is a word that expresses an action or state.","The present tense describes what happens now or regularly.","The past tense describes an action that has already happened.","The future tense describes an action that will happen later.","Time words help us identify the tense."],
e:["Present: I play.","Past: I played.","Future: I will play.","Present: She walks.","Past: She walked."],
act:"Ask learners to describe what they did yesterday, what they do today and what they will do tomorrow.",
q:["What is a verb?","Change 'I walk' into the past tense.","Which tense describes tomorrow?"],
ans:["A word expressing an action or state.","I walked.","Future tense."]
},
{
g:"Grade 3",a:"English",t:"Paragraph Writing",
o:"Write short organised paragraphs using correct sentences.",
n:["A paragraph is a group of sentences about one main idea.","A paragraph usually begins with a topic sentence.","Supporting sentences explain the main idea.","A closing sentence may complete the paragraph.","Use capital letters at the beginning of sentences and full stops at the end.","Check spelling and punctuation after writing."],
e:["My School: My school is near my home. It has classrooms and a playground. I enjoy learning with my friends."],
act:"Write a short paragraph of four or five sentences about your school.",
q:["What is a paragraph?","What does a topic sentence do?","Name one punctuation mark."],
ans:["A group of sentences about one main idea.","It introduces the main idea.","Full stop, comma or question mark."]
},
{
g:"Grade 3",a:"Kiswahili",t:"Aina za Sentensi",
o:"Kutambua na kutumia aina mbalimbali za sentensi.",
n:["Sentensi ni kundi la maneno linalotoa ujumbe kamili.","Sentensi ya taarifa hutoa habari.","Sentensi ya swali huuliza jambo.","Sentensi ya amri hutoa agizo au maelekezo.","Sentensi ya mshangao huonyesha hisia kali.","Alama za uandishi hutusaidia kuelewa maana ya sentensi."],
e:["Taarifa: Asha anasoma.","Swali: Unaenda wapi?","Amri: Funga mlango.","Mshangao: Lo! Kumbe umefika!"],
act:"Wanafunzi watunge sentensi moja ya kila aina.",
q:["Sentensi ni nini?","Taja aina mbili za sentensi.","Ni alama gani hutumika mwishoni mwa swali?"],
ans:["Kundi la maneno linalotoa ujumbe kamili.","Taarifa na swali, kwa mfano.","Alama ya kuuliza (?)."]
},
{
g:"Grade 3",a:"Kiswahili",t:"Ufahamu",
o:"Kusoma kifungu na kujibu maswali kwa usahihi.",
n:["Ufahamu ni uwezo wa kuelewa habari tunayosoma au kusikiliza.","Soma kifungu kwa makini.","Tambua wahusika na matukio muhimu.","Jibu maswali kulingana na habari iliyotolewa.","Tumia sentensi kamili inapohitajika."],
e:["Kifungu: Juma anaishi kijijini. Kila asubuhi humsaidia mama yake kuchota maji kabla ya kwenda shule.","Juma anaishi wapi? Kijijini.","Juma humsaidia nani? Mama yake."],
act:"Wanafunzi wasome kifungu kifupi na wajibu maswali ya nani, nini, wapi na lini.",
q:["Ufahamu ni nini?","Juma anaishi wapi?","Anamsaidia nani?"],
ans:["Uwezo wa kuelewa habari.","Kijijini.","Mama yake."]
},
{
g:"Grade 3",a:"Mathematics",t:"Multiplication",
o:"Understand multiplication as repeated addition.",
n:["Multiplication is a quick way of adding equal groups.","The multiplication sign is ×.","The numbers being multiplied are called factors.","The answer is called the product.","Learners can use arrays and groups of objects to understand multiplication."],
e:["2 × 3 = 6","3 × 4 = 12","4 × 5 = 20","3 groups of 2 = 2 + 2 + 2 = 6."],
act:"Arrange objects in equal groups and count the total.",
q:["Calculate 3 × 2.","Calculate 4 × 3.","What is multiplication?"],
ans:["6.","12.","Repeated addition of equal groups."]
},
{
g:"Grade 3",a:"Mathematics",t:"Division",
o:"Share quantities equally and relate division to multiplication.",
n:["Division means sharing or grouping a quantity equally.","The division sign is ÷.","The answer is called the quotient.","Division can be demonstrated using objects.","Division is related to multiplication."],
e:["6 ÷ 2 = 3","12 ÷ 3 = 4","10 ÷ 5 = 2"],
act:"Share 12 counters equally among three learners. Count how many each receives.",
q:["Calculate 8 ÷ 2.","Calculate 15 ÷ 3.","What does division mean?"],
ans:["4.","5.","Sharing or grouping equally."]
},
{
g:"Grade 3",a:"Environmental Activities",t:"Living and Non-Living Things",
o:"Distinguish living things from non-living things.",
n:["Living things carry out life processes such as growth and reproduction.","Plants and animals are living things.","Non-living things do not carry out life processes independently.","Some non-living things are natural while others are made by people.","Living things need suitable conditions to survive."],
e:["Living: human beings, trees, birds.","Non-living: stones, chairs, pencils."],
act:"Walk around the school compound and classify things as living or non-living.",
q:["Give two examples of living things.","Give two examples of non-living things.","Mention one feature of living things."],
ans:["Trees and birds.","Stones and chairs.","Growth, reproduction or needing food."]
},
{
g:"Grade 3",a:"Environmental Activities",t:"Soil and Its Importance",
o:"Identify soil types and explain the importance of soil.",
n:["Soil is the upper layer of the earth in which many plants grow.","Soil contains mineral particles, organic matter, air and water.","Sandy soil has large particles and drains water quickly.","Clay soil has very small particles and holds more water.","Loam contains a mixture of sand, silt and clay and is often suitable for farming.","Soil supports plant growth and provides habitats for organisms."],
e:["Sandy soil – feels gritty.","Clay soil – feels sticky when wet.","Loam – a balanced mixture of soil particles."],
act:"Observe soil samples and compare their colour, texture and ability to hold water.",
q:["What is soil?","Which soil feels sticky when wet?","Give one importance of soil."],
ans:["The upper layer of the earth in which many plants grow.","Clay soil.","It supports plant growth."]
},
{
g:"Grade 3",a:"Creative Activities",t:"Drawing, Painting and Collage",
o:"Use different materials to create and communicate ideas.",
n:["Drawing uses lines and shapes to create pictures.","Painting uses colour applied with suitable tools.","A collage is artwork made by arranging and attaching different materials.","Materials may include paper, leaves, fabric and safe recycled items.","Learners should use tools safely and keep their work area clean."],
e:["Draw a landscape.","Paint a picture of a fruit.","Make a collage using coloured paper."],
act:"Create a collage showing the local environment using safe materials.",
q:["What is a collage?","Name one painting material.","Why should art tools be handled safely?"],
ans:["Artwork made by arranging and attaching different materials.","Paint or a paintbrush.","To prevent injury and damage."]
},
{
g:"Grade 3",a:"CRE",t:"The Teachings of Jesus",
o:"Identify lessons from the teachings of Jesus and apply them in daily life.",
n:["Jesus taught people to love God and their neighbours.","The parable of the Good Samaritan teaches compassion and helping others.","The Lord's Prayer teaches Christians to pray.","Jesus encouraged forgiveness, kindness and humility.","Christians are encouraged to practise these teachings at home, school and in the community."],
e:["Help a person in need.","Forgive someone who has wronged you.","Pray and show kindness."],
act:"Retell the parable of the Good Samaritan and discuss how learners can help others.",
q:["Who is a neighbour according to Jesus' teaching?","What lesson does the Good Samaritan teach?","Name one teaching of Jesus."],
ans:["Someone who needs our care and kindness.","Compassion and helping people in need.","Love, forgiveness or humility."]
},
{
g:"Grade 3",a:"Indigenous Languages",t:"Storytelling and Oral Literature",
o:"Listen to, retell and appreciate stories in a familiar indigenous language.",
n:["Oral literature includes stories, songs, riddles and proverbs passed from one generation to another.","Stories can teach values and preserve community history.","A story often has characters, a setting and events.","Learners should listen carefully and retell stories in their own words.","Respect different community traditions and languages."],
e:["A folktale about a clever hare.","A traditional song about work.","A proverb that teaches cooperation."],
act:"Invite a fluent speaker to tell a short community story. Learners retell its lesson.",
q:["What is oral literature?","Name two forms of oral literature.","Why are stories important?"],
ans:["Literature shared through speaking and listening.","Stories and songs, for example.","They teach lessons and preserve culture."]
}
];

const root = document.getElementById("elimuplex-primary-notes");
const grade = root.querySelector("#ep13-grade");
const area = root.querySelector("#ep13-area");
const search = root.querySelector("#ep13-search");
const results = root.querySelector("#ep13-results");

function addText(parent, tag, value) {
  const el = document.createElement(tag);
  el.textContent = value;
  parent.appendChild(el);
  return el;
}

function render() {
  const g = grade.value;
  const a = area.value;
  const s = search.value.toLowerCase().trim();

  const filtered = lessons.filter(x =>
    (g === "all" || x.g === g) &&
    (a === "all" || x.a === a) &&
    (x.t + " " + x.n.join(" ") + " " + x.a).toLowerCase().includes(s)
  );

  results.replaceChildren();
  addText(results,"p",filtered.length + " lesson(s) found.");

  filtered.forEach(x => {
    const card = document.createElement("article");
    card.className = "lesson";
    addText(card,"h3",x.t);

    const tags = document.createElement("p");
    [x.g,x.a].forEach(v => {
      const span = document.createElement("span");
      span.className = "tag";
      span.textContent = v;
      tags.appendChild(span);
    });
    card.appendChild(tags);

    addText(card,"h4","Learning objectives");
    addText(card,"p",x.o);
    addText(card,"h4","Detailed notes");

    const list = document.createElement("ul");
    x.n.forEach(v => addText(list,"li",v));
    card.appendChild(list);

    addText(card,"h4","Examples");
    const examples = document.createElement("ul");
    x.e.forEach(v => addText(examples,"li",v));
    card.appendChild(examples);

    addText(card,"h4","Learning activity");
    addText(card,"p",x.act);
    addText(card,"h4","Revision questions");

    x.q.forEach((v,i) => addText(card,"p",(i+1)+". "+v));

    const button = document.createElement("button");
    button.textContent = "Show answers";
    const answerBox = document.createElement("div");
    answerBox.className = "answers";
    x.ans.forEach((v,i) => addText(answerBox,"p",(i+1)+". "+v));

    button.addEventListener("click",() => {
      const open = answerBox.style.display === "block";
      answerBox.style.display = open ? "none" : "block";
      button.textContent = open ? "Show answers" : "Hide answers";
    });

    card.append(button,answerBox);
    results.appendChild(card);
  });
}

grade.addEventListener("change",render);
area.addEventListener("change",render);
search.addEventListener("input",render);
render();
})();
</script>
</section>

</body>
</html>
