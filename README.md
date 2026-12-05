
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

<section id="ep46">
<style>
#ep46{font-family:Arial;background:#f3f7fc;color:#17345b;padding:20px;border-radius:14px}
#ep46 input,#ep46 select{padding:12px;border:1px solid #bbcce0;border-radius:8px;width:100%;box-sizing:border-box}
#ep46 .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin:15px 0}
#ep46 article{background:white;padding:18px;margin:12px 0;border-left:5px solid #0874ce;border-radius:10px}
#ep46 h2,#ep46 h3{color:#0756a5}
#ep46 button{background:#0756a5;color:white;padding:10px 15px;border:0;border-radius:7px;cursor:pointer}
#ep46 .answer{display:none;background:#edf6ff;padding:12px;margin-top:10px}
</style>

<h2>ELIMUPLEX – Upper Primary Notes</h2>
<p>Grades 4, 5 and 6 learning materials.</p>

<div class="filters">
<select id="ep46grade">
<option value="all">All grades</option>
<option>Grade 4</option><option>Grade 5</option><option>Grade 6</option>
</select>
<select id="ep46area">
<option value="all">All learning areas</option>
<option>English</option><option>Kiswahili</option>
<option>Mathematics</option><option>Science and Technology</option>
<option>Agriculture and Nutrition</option>
<option>Social Studies</option><option>Creative Activities</option>
<option>CRE</option>
</select>
<input id="ep46search" placeholder="Search topics...">
</div>
<div id="ep46results"></div>

<script>
(()=>{
const lessons=[
{g:"Grade 4",a:"English",t:"Parts of Speech",o:"Identify and use different parts of speech.",n:["A noun names a person, animal, place or thing.","A verb expresses an action or state.","An adjective describes a noun.","An adverb gives more information about a verb, adjective or another adverb.","A pronoun replaces a noun.","A preposition shows the relationship between words, often involving place or time."],e:["Noun: teacher, school.","Verb: read, write.","Adjective: beautiful, tall.","Adverb: quickly, slowly.","Pronoun: he, she, they.","Preposition: under, beside, behind."],act:"Write five sentences and identify the nouns, verbs and adjectives.",q:["What is a noun?","What is an adjective?","Give two examples of verbs."],ans:["A word naming a person, animal, place or thing.","A word describing a noun.","Read and write."]},
{g:"Grade 4",a:"English",t:"Comprehension Skills",o:"Read passages and identify important information.",n:["Comprehension is the ability to understand a text.","The main idea is what a passage is mostly about.","Supporting details explain the main idea.","A character is a person or animal in a story.","The setting is where and when a story takes place.","A summary gives the important points in a shorter form."],e:["Read a story and identify its characters, setting and main events.","Use who, what, where, when and why questions."],act:"Read a short story and write a three-sentence summary.",q:["What is comprehension?","What is a setting?","What is a summary?"],ans:["Understanding a text.","The time and place where a story happens.","A short account of the main points."]},
{g:"Grade 4",a:"Kiswahili",t:"Aina za Maneno",o:"Kutambua aina mbalimbali za maneno.",n:["Nomino ni majina ya watu, wanyama, vitu na mahali.","Vitenzi huonyesha vitendo au hali.","Vivumishi hueleza sifa za nomino.","Vielezi hueleza zaidi kuhusu kitendo.","Viwakilishi hutumika badala ya nomino.","Vihusishi huonyesha uhusiano wa maneno."],e:["Nomino: mtoto, shule.","Kitenzi: soma, cheza.","Kivumishi: mzuri, mrefu.","Kiwakilishi: yeye, wao."],act:"Tunga sentensi na utambue aina za maneno zilizotumika.",q:["Nomino ni nini?","Kitenzi huonyesha nini?","Taja mfano wa kivumishi."],ans:["Jina la mtu, mnyama, kitu au mahali.","Kitendo au hali.","Mzuri au mrefu."]},
{g:"Grade 4",a:"Mathematics",t:"Place Value",o:"Understand the value of digits in whole numbers.",n:["Place value is the value of a digit according to its position in a number.","Positions include ones, tens, hundreds, thousands and ten thousands.","A digit may have different values in different positions.","Expanded form shows a number as the sum of its place values."],e:["4,582 = 4,000 + 500 + 80 + 2.","In 6,341, the digit 3 represents 300."],act:"Write five numbers and expand them according to place value.",q:["What is the value of 5 in 5,426?","Expand 2,315.","What is the place of 7 in 3,721?"],ans:["5,000.","2,000 + 300 + 10 + 5.","Hundreds."]},
{g:"Grade 4",a:"Mathematics",t:"Fractions and Decimals",o:"Represent fractions and relate simple fractions to decimals.",n:["A fraction represents part of a whole.","The numerator is the number above the fraction line.","The denominator is the number below the fraction line.","Equivalent fractions represent the same value.","A decimal uses a decimal point to separate whole numbers from fractional parts.","One half is equal to 0.5 and one quarter is equal to 0.25."],e:["1/2 = 0.5","1/4 = 0.25","2/4 = 1/2"],act:"Fold paper into equal parts and shade different fractions.",q:["What is a numerator?","Give an equivalent fraction for 1/2.","Write one half as a decimal."],ans:["The number above the fraction line.","2/4.","0.5."]},
{g:"Grade 4",a:"Science and Technology",t:"Living Things and Their Characteristics",o:"Describe characteristics of living things.",n:["Living things carry out life processes.","They need nutrients or food.","They grow and develop.","They respond to changes in their environment.","They reproduce to produce offspring.","Plants and animals are living things."],e:["A seed grows into a plant.","A chick grows into a chicken.","A person grows from infancy to adulthood."],act:"Observe a plant and record changes as it grows.",q:["Name three characteristics of living things.","Give two examples of living things."],ans:["Growth, nutrition and reproduction, among others.","Plants and animals."]},
{g:"Grade 4",a:"Science and Technology",t:"States of Matter",o:"Identify the three common states of matter.",n:["Matter is anything that has mass and occupies space.","Solid matter has a definite shape and volume.","Liquid matter has a definite volume but takes the shape of its container.","Gas has no fixed shape or volume.","Heating and cooling can cause changes of state.","Melting changes a solid into a liquid. Evaporation changes a liquid into a gas."],e:["Solid: stone, ice.","Liquid: water, milk.","Gas: air, water vapour."],act:"Observe ice melting and discuss the change from solid to liquid.",q:["What is matter?","Name three states of matter.","What is melting?"],ans:["Anything that has mass and occupies space.","Solid, liquid and gas.","Change of a solid into a liquid."]},
{g:"Grade 4",a:"Agriculture and Nutrition",t:"Soil Preparation",o:"Explain basic steps in preparing land for planting.",n:["Land preparation makes soil suitable for planting.","Clearing involves removing unwanted vegetation and rubbish.","Digging loosens the soil and improves planting conditions.","Levelling makes the ground more even.","Adding suitable organic manure improves soil fertility.","Tools must be handled safely."],e:["Jembe for digging.","Rake for collecting debris and levelling.","Wheelbarrow for carrying materials."],act:"Prepare a small garden plot under teacher supervision.",q:["Why do we prepare land?","Name two tools used in land preparation.","What does manure do?"],ans:["To make the soil suitable for planting.","Jembe and rake.","It improves soil fertility."]},
{g:"Grade 4",a:"Agriculture and Nutrition",t:"Balanced Diet",o:"Identify food groups and explain healthy eating.",n:["Food provides energy, supports growth and protects the body.","Carbohydrates provide energy.","Proteins support growth and repair of body tissues.","Vitamins and minerals help maintain good health.","Fats provide stored energy and help the body absorb some vitamins.","Water is essential for body processes.","A balanced diet contains appropriate amounts of different nutrients."],e:["Carbohydrates: maize, rice, potatoes.","Proteins: beans, eggs, fish.","Vitamins: fruits and vegetables."],act:"Draw a meal and identify the nutrients supplied by each food.",q:["What is a balanced diet?","Give two protein foods.","Why do we need water?"],ans:["A diet containing suitable amounts of different nutrients.","Beans and eggs.","For hydration and normal body functions."]},
{g:"Grade 4",a:"Social Studies",t:"Maps and Map Symbols",o:"Interpret simple maps and use symbols.",n:["A map is a drawing representing an area as seen from above.","A map key explains the symbols used on a map.","A compass helps us identify direction.","The four main compass directions are north, south, east and west.","A scale shows the relationship between distance on a map and actual ground distance."],e:["A blue line may represent a river.","A road symbol represents a road.","A north arrow indicates direction."],act:"Draw a simple map of the school and include a key and north arrow.",q:["What is a map key?","Name the four main compass directions.","What does a map scale show?"],ans:["An explanation of map symbols.","North, south, east and west.","The relationship between map distance and actual distance."]},
{g:"Grade 4",a:"Social Studies",t:"Citizenship and Responsibilities",o:"Explain rights, responsibilities and good citizenship.",n:["A citizen belongs to a country and enjoys rights and responsibilities.","Rights are freedoms or protections recognised by law.","Responsibilities are duties people are expected to fulfil.","Good citizens obey laws, respect others and protect public property.","The Kenyan Constitution provides for rights and responsibilities."],e:["Right: access to education.","Responsibility: respect other people's rights.","Responsibility: obey lawful rules."],act:"Discuss ways learners can demonstrate responsible citizenship at school.",q:["Who is a citizen?","What is a responsibility?","Give one example of good citizenship."],ans:["A recognised member of a country.","A duty a person is expected to fulfil.","Respecting others and obeying laws."]},
{g:"Grade 4",a:"Creative Activities",t:"Elements of Art",o:"Use lines, shapes, colour and texture in artwork.",n:["A line is a mark joining points.","A shape is an enclosed area.","Colour adds visual interest and meaning.","Texture describes how a surface looks or feels.","Space refers to areas around, between or within objects.","Artists combine these elements to communicate ideas."],e:["Rough texture can be represented using repeated marks.","Warm colours include red, orange and yellow.","Cool colours include blue, green and violet."],act:"Create an artwork using different lines, shapes and colours.",q:["Name three elements of art.","What is texture?","Give two warm colours."],ans:["Line, shape and colour, among others.","How a surface looks or feels.","Red and orange."]},
{g:"Grade 4",a:"CRE",t:"The Bible and Its Importance",o:"Explain the importance and organisation of the Bible.",n:["The Bible is the sacred book of Christians.","It is divided into the Old Testament and New Testament.","The Old Testament contains accounts before the life of Jesus.","The New Testament includes the Gospels and writings of early Christians.","A Bible reference contains the book, chapter and verse.","Christians use the Bible for teaching, guidance and encouragement."],e:["Genesis 1:1 is a Bible reference.","Matthew, Mark, Luke and John are the four Gospels."],act:"Practise finding a Bible verse using its book, chapter and verse.",q:["What is the Bible?","Name its two main sections.","How many Gospels are there?"],ans:["The sacred book of Christians.","Old Testament and New Testament.","Four."]},

{g:"Grade 5",a:"English",t:"Direct and Reported Speech",o:"Distinguish direct speech from reported speech.",n:["Direct speech gives the exact words spoken by someone.","Quotation marks are used to show direct speech in writing.","Reported speech gives the meaning of what someone said without repeating the exact words.","Pronouns and verb tenses may change when converting speech.","Punctuation must be used correctly."],e:["Direct: Mary said, 'I am happy.'","Reported: Mary said that she was happy."],act:"Write five direct speech sentences and convert them into reported speech.",q:["What is direct speech?","Which punctuation marks enclose direct speech?","Change: He said, 'I am tired.'"],ans:["The exact words spoken by someone.","Quotation marks.","He said that he was tired."]},
{g:"Grade 5",a:"Kiswahili",t:"Nyakati za Vitenzi",o:"Kutumia nyakati mbalimbali katika sentensi.",n:["Wakati uliopo huonyesha jambo linalotendeka sasa.","Wakati uliopita huonyesha jambo lililotendeka zamani.","Wakati ujao huonyesha jambo litakalotendeka baadaye.","Vitenzi hubadilika kulingana na wakati.","Viambishi vya wakati hutusaidia kuelewa wakati wa kitendo."],e:["Ninasoma – wakati uliopo.","Nilisoma – wakati uliopita.","Nitasoma – wakati ujao."],act:"Tunga sentensi tatu kuhusu jana, leo na kesho.",q:["Taja nyakati tatu za vitenzi.","Neno 'nilicheza' linaonyesha wakati gani?","Tunga sentensi ya wakati ujao."],ans:["Uliopo, uliopita na ujao.","Wakati uliopita.","Mfano: Nitacheza kesho."]},
{g:"Grade 5",a:"Mathematics",t:"Factors and Multiples",o:"Identify factors and multiples of whole numbers.",n:["A factor divides a number exactly without leaving a remainder.","A multiple is obtained by multiplying a number by a whole number.","Every whole number has itself and 1 as factors, except that zero requires special treatment.","Common factors are factors shared by two or more numbers.","Common multiples are multiples shared by two or more numbers."],e:["Factors of 12: 1, 2, 3, 4, 6, 12.","Multiples of 3: 3, 6, 9, 12, 15."],act:"Find the factors of 18 and the first five multiples of 4.",q:["List the factors of 10.","Give the first four multiples of 5.","Is 4 a factor of 20?"],ans:["1, 2, 5, 10.","5, 10, 15, 20.","Yes."]},
{g:"Grade 5",a:"Science and Technology",t:"Human Body Systems",o:"Describe selected body systems and their functions.",n:["The human body has systems that work together.","The digestive system breaks down food and absorbs nutrients.","The respiratory system enables breathing and gas exchange.","The circulatory system transports blood around the body.","The skeletal system supports and protects the body.","The muscular system enables movement."],e:["The stomach is part of the digestive system.","The lungs are part of the respiratory system.","The heart pumps blood."],act:"Draw and label a simple diagram of one body system.",q:["What is the function of the digestive system?","Which organ pumps blood?","Which organs help us breathe?"],ans:["Breaks down food and absorbs nutrients.","The heart.","The lungs."]},
{g:"Grade 5",a:"Agriculture and Nutrition",t:"Crop Production",o:"Describe basic crop production practices.",n:["Crop production involves growing plants for food, income and other uses.","Select suitable seeds for the local environment.","Prepare land before planting.","Plant seeds at appropriate spacing and depth.","Control weeds, pests and diseases using safe methods.","Harvest crops when they are mature.","Store harvested produce properly to reduce losses."],e:["Maize is a cereal crop.","Beans are legumes.","Vegetables are grown for food and nutrition."],act:"Plant a suitable crop in a school garden and maintain a growth record.",q:["What is crop production?","Why is spacing important?","Give one method of reducing post-harvest losses."],ans:["Growing crops for various uses.","It reduces competition for light, water and nutrients.","Drying or proper storage."]},
{g:"Grade 5",a:"Social Studies",t:"Physical Features of Kenya",o:"Identify major physical features and their importance.",n:["Physical features are natural features found on the earth's surface.","Mountains are high areas of land.","Plains are broad areas of relatively flat land.","Plateaus are elevated areas with relatively level surfaces.","Rivers and lakes provide water and support economic activities.","The Great Rift Valley is an important physical feature in Kenya."],e:["Mount Kenya is a mountain.","Lake Victoria is a major lake.","The Great Rift Valley is a major valley."],act:"Use a map of Kenya to locate selected physical features.",q:["What is a mountain?","Name one major lake in Kenya.","What is a plain?"],ans:["A high area of land.","Lake Victoria or Lake Turkana.","A broad, relatively flat area of land."]},
{g:"Grade 5",a:"Creative Activities",t:"Music and Rhythm",o:"Identify rhythm and perform simple musical patterns.",n:["Music is organised sound used for expression and communication.","Rhythm is the pattern of sounds and silences over time.","A beat is a regular pulse in music.","Tempo refers to the speed of music.","Dynamics describe how loud or soft music is.","Songs can express culture, feelings and shared experiences."],e:["Clapping a steady beat.","Singing a song slowly or quickly.","Using loud and soft sounds."],act:"Clap and perform a simple repeated rhythm in groups.",q:["What is rhythm?","What is tempo?","What do dynamics describe?"],ans:["A pattern of sounds and silences.","The speed of music.","Loudness and softness."]},
{g:"Grade 5",a:"CRE",t:"The Life and Ministry of Jesus",o:"Explain selected events and teachings in the life of Jesus.",n:["Jesus was born in Bethlehem and grew up in Nazareth.","Jesus called disciples to follow him.","He taught about love, forgiveness, faith and the Kingdom of God.","Jesus performed miracles according to the Gospel accounts.","His parables used familiar situations to teach spiritual lessons.","The ministry of Jesus encourages Christians to serve others."],e:["The Good Samaritan teaches compassion.","The lost sheep teaches God's concern for those who are lost.","The feeding of the five thousand demonstrates care and provision."],act:"Choose a parable and explain its lesson in everyday life.",q:["What is a parable?","Name one teaching of Jesus.","What does the Good Samaritan teach?"],ans:["A story used to teach a lesson.","Love, forgiveness or humility.","Helping people in need."]},

{g:"Grade 6",a:"English",t:"Essay Writing",o:"Plan, organise and write coherent compositions.",n:["An essay is a piece of writing about a particular subject.","Planning helps organise ideas before writing.","An introduction introduces the topic.","The body contains supporting ideas and examples.","A conclusion brings the discussion to an end.","Use paragraphs, correct grammar, spelling and punctuation.","Revise and edit your work before presenting it."],e:["Narrative essay: tells a story.","Descriptive essay: describes a person, place or object.","Expository essay: explains information."],act:"Write an essay about the importance of education using an introduction, body and conclusion.",q:["What is an essay?","What is the purpose of an introduction?","Why should we edit writing?"],ans:["A piece of writing about a subject.","To introduce the topic.","To correct errors and improve clarity."]},
{g:"Grade 6",a:"Kiswahili",t:"Insha",o:"Kuandika insha yenye mpangilio mzuri.",n:["Insha ni maandishi yanayowasilisha mawazo kuhusu mada fulani.","Kichwa cha insha huonyesha mada.","Utangulizi huanzisha mawazo ya mwandishi.","Mwili huwa na maelezo na hoja muhimu.","Hitimisho humalizia insha.","Matumizi sahihi ya sarufi, tahajia na alama za uandishi ni muhimu."],e:["Insha ya masimulizi husimulia tukio.","Insha ya maelezo hueleza mtu, mahali au kitu.","Insha ya hoja huwasilisha na kutetea mawazo."],act:"Andika insha kuhusu umuhimu wa kutunza mazingira.",q:["Insha ni nini?","Taja sehemu tatu kuu za insha.","Kwa nini tahajia ni muhimu?"],ans:["Maandishi kuhusu mada fulani.","Utangulizi, mwili na hitimisho.","Husaidia kuandika maneno kwa usahihi."]},
{g:"Grade 6",a:"Mathematics",t:"Percentages",o:"Convert fractions and decimals to percentages and solve simple problems.",n:["A percentage is a fraction expressed out of 100.","The symbol for percentage is %.","To convert a fraction to a percentage, multiply by 100%.","To find a percentage of a quantity, multiply the quantity by the percentage expressed as a decimal or fraction.","Percentages are used in discounts, statistics and everyday transactions."],e:["1/2 = 50%.","1/4 = 25%.","10% of 200 = 20.","25% of 80 = 20."],act:"Calculate discounts on sample prices using percentages.",q:["What is 50% of 100?","Convert 1/4 to a percentage.","Find 10% of 500."],ans:["50.","25%.","50."]},
{g:"Grade 6",a:"Science and Technology",t:"Electricity and Simple Circuits",o:"Identify circuit components and explain electrical safety.",n:["Electricity is a form of energy used to power many devices.","A simple circuit may contain a cell, connecting wires, a switch and a bulb.","A closed circuit allows electric current to flow.","An open circuit has a break that stops current flow.","Conductors allow electricity to pass through them easily.","Insulators resist the flow of electricity.","Never experiment with mains electricity or damaged electrical equipment."],e:["Copper is a conductor.","Rubber and dry plastic are insulators.","A switch opens or closes a circuit."],act:"Use a safe low-voltage classroom circuit kit under teacher supervision.",q:["What is a circuit?","What happens in an open circuit?","Give one electrical safety rule."],ans:["A complete path through which electric current can flow.","Current cannot flow through the broken path.","Never touch exposed wires or mains electricity."]},
{g:"Grade 6",a:"Agriculture and Nutrition",t:"Livestock Production",o:"Explain basic animal care and livestock management.",n:["Livestock are domesticated animals kept for useful products or services.","Animals need suitable feed and clean water.","Animal housing should provide shelter, space and ventilation.","Good hygiene helps prevent diseases.","Farmers should observe animals for signs of illness.","Veterinary professionals help diagnose and treat animal diseases."],e:["Cattle provide milk and meat.","Chickens provide eggs and meat.","Goats provide milk and meat."],act:"Visit or observe a livestock unit and identify feeding, housing and hygiene practices.",q:["What is livestock?","Name two needs of farm animals.","Why is animal housing important?"],ans:["Domesticated animals kept for useful products or services.","Feed and clean water.","It provides shelter and protection."]},
{g:"Grade 6",a:"Social Studies",t:"Government and Leadership in Kenya",o:"Describe the structure and responsibilities of government.",n:["Kenya is a republic governed under the Constitution.","The Constitution is the supreme law of Kenya.","National government has three arms: Executive, Legislature and Judiciary.","The Executive implements laws and government policies.","The Legislature makes laws and oversees government.","The Judiciary interprets laws and administers justice.","County governments deliver devolved services at county level."],e:["Parliament is part of the Legislature.","Courts form part of the Judiciary.","The President heads the national Executive."],act:"Draw a diagram showing the three arms of government and discuss their roles.",q:["What is the Constitution?","Name the three arms of national government.","What is one role of the Judiciary?"],ans:["The supreme law of the country.","Executive, Legislature and Judiciary.","Interpreting laws and administering justice."]},
{g:"Grade 6",a:"Creative Activities",t:"Drama and Performance",o:"Use voice, movement and expression in performance.",n:["Drama is the representation of events or stories through performance.","A character is a person represented in a performance.","Dialogue is conversation between characters.","Stage directions guide movement and action.","Facial expressions and gestures communicate feelings.","Rehearsal helps performers improve confidence and coordination."],e:["A short play about environmental conservation.","A dialogue between a teacher and learner.","A role-play about helping a neighbour."],act:"Work in groups to prepare a short play about responsible citizenship.",q:["What is dialogue?","What is a character?","Why do actors rehearse?"],ans:["Conversation between characters.","A person represented in a performance.","To improve performance and confidence."]},
{g:"Grade 6",a:"CRE",t:"Christian Values and Responsibility",o:"Apply Christian values in family, school and community life.",n:["Christian values guide believers in making good choices.","Love involves caring for others.","Honesty means telling the truth.","Forgiveness involves releasing resentment and seeking reconciliation.","Respect means recognising the dignity of other people.","Stewardship means taking responsible care of resources and creation.","Service means helping others without expecting reward."],e:["Return lost property.","Help a person in need.","Protect the environment.","Forgive a friend."],act:"Discuss a school situation and identify a Christian value that can guide a good decision.",q:["What is honesty?","What is stewardship?","Name two Christian values."],ans:["Telling the truth.","Responsible care of resources and creation.","Love and forgiveness, for example."]}
];

function render(){
const g=document.getElementById("ep46grade").value;
const a=document.getElementById("ep46area").value;
const s=document.getElementById("ep46search").value.toLowerCase();
const out=document.getElementById("ep46results");
out.replaceChildren();
const selected=lessons.filter(x=>(g==="all"||x.g===g)&&(a==="all"||x.a===a)&&(x.t+" "+x.n.join(" ")+" "+x.a).toLowerCase().includes(s));
const count=document.createElement("p");count.textContent=selected.length+" lessons found";out.appendChild(count);
selected.forEach(x=>{
const card=document.createElement("article");
const add=(tag,txt)=>{const el=document.createElement(tag);el.textContent=txt;card.appendChild(el);return el;};
add("h3",x.t);add("p",x.g+" | "+x.a);
add("h4","Learning objectives");add("p",x.o);
add("h4","Detailed notes");
const ul=add("ul","");
x.n.forEach(v=>{const li=document.createElement("li");li.textContent=v;ul.appendChild(li);});
add("h4","Examples");
const ex=add("ul","");
x.e.forEach(v=>{const li=document.createElement("li");li.textContent=v;ex.appendChild(li);});
add("h4","Learning activity");add("p",x.act);
add("h4","Revision questions");
x.q.forEach((v,i)=>add("p",(i+1)+". "+v));
const btn=add("button","Show answers");
const box=add("div","");
box.className="answer";
x.ans.forEach((v,i)=>add.call({appendChild:box},"p",(i+1)+". "+v));
btn.onclick=()=>{const open=box.style.display==="block";box.style.display=open?"none":"block";btn.textContent=open?"Show answers":"Hide answers";};
out.appendChild(card);
});
}
["ep46grade","ep46area","ep46search"].forEach(id=>document.getElementById(id).addEventListener(id==="ep46search"?"input":"change",render));
render();
})();
</script>
</section>

<section id="elimuplex-junior">
<style>
#elimuplex-junior{font-family:Arial,sans-serif;background:#f3f7fc;color:#17345b;padding:20px;border-radius:14px}
#elimuplex-junior h2,#elimuplex-junior h3{color:#0756a5}
#elimuplex-junior .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin:15px 0}
#elimuplex-junior input,#elimuplex-junior select{padding:12px;border:1px solid #bbcce0;border-radius:8px;width:100%;box-sizing:border-box}
#elimuplex-junior article{background:white;padding:18px;margin:12px 0;border-left:5px solid #0874ce;border-radius:10px}
#elimuplex-junior li{margin:7px 0}
#elimuplex-junior button{background:#0756a5;color:white;padding:10px 15px;border:0;border-radius:7px;cursor:pointer}
#elimuplex-junior .answers{display:none;background:#edf6ff;padding:12px;margin-top:10px;border-radius:8px}
</style>

<h2>ELIMUPLEX – Junior School Notes</h2>
<p>Grades 7, 8 and 9 learning materials.</p>

<div class="filters">
<select id="ej-grade">
<option value="all">All grades</option>
<option>Grade 7</option><option>Grade 8</option><option>Grade 9</option>
</select>
<select id="ej-area">
<option value="all">All learning areas</option>
<option>English</option><option>Kiswahili</option>
<option>Mathematics</option><option>Integrated Science</option>
<option>Social Studies</option><option>Agriculture</option>
<option>Pre-Technical Studies</option><option>Business Studies</option>
<option>Computer Studies</option><option>Creative Arts and Sports</option>
<option>CRE</option>
</select>
<input id="ej-search" placeholder="Search notes and topics...">
</div>
<div id="ej-results"></div>

<script>
(()=>{
const lessons=[
{
g:"Grade 7",a:"English",t:"Communication Skills",
o:"Apply effective listening, speaking and communication skills.",
n:["Communication is the process of sharing information, ideas and feelings.","Verbal communication uses spoken or written words.","Non-verbal communication uses gestures, facial expressions and body movements.","Effective listening requires attention and respect for the speaker.","Feedback helps confirm whether a message has been understood.","Communication may be formal or informal depending on the situation."],
e:["A discussion in class is verbal communication.","Nodding may show understanding.","A formal letter is used for official communication."],
act:"In pairs, practise introducing yourselves and holding a short respectful conversation.",
q:["What is communication?","Give two forms of communication.","Why is feedback important?"],
ans:["Sharing information, ideas and feelings.","Verbal and non-verbal communication.","It helps confirm understanding."]
},
{
g:"Grade 7",a:"Kiswahili",t:"Mawasiliano",
o:"Kutumia lugha kwa ufasaha katika mawasiliano.",
n:["Mawasiliano ni mchakato wa kupashana habari, mawazo na hisia.","Mawasiliano ya mdomo hutumia maneno yanayozungumzwa.","Mawasiliano ya maandishi hutumia maandishi.","Ishara na sura za uso zinaweza kuwasilisha ujumbe.","Mzungumzaji bora huzingatia mada na kutumia lugha ya heshima.","Msikilizaji bora huwa makini na kutoa majibu yanayofaa."],
e:["Mazungumzo","Hotuba","Barua","Majadiliano"],
act:"Fanyeni majadiliano kuhusu umuhimu wa elimu katika jamii.",
q:["Mawasiliano ni nini?","Taja aina mbili za mawasiliano.","Msikilizaji bora anapaswa kufanya nini?"],
ans:["Kupashana habari, mawazo na hisia.","Ya mdomo na maandishi.","Kusikiliza kwa makini na kujibu ipasavyo."]
},
{
g:"Grade 7",a:"Mathematics",t:"Integers and Number Operations",
o:"Represent and perform operations involving positive and negative integers.",
n:["Integers are whole numbers, their negatives and zero.","Positive integers are greater than zero.","Negative integers are less than zero.","Zero is neither positive nor negative.","On a number line, numbers increase towards the right.","Adding a negative integer moves left on the number line.","Subtracting a negative number is equivalent to adding its positive value."],
e:["5 + (-2) = 3","-3 + 6 = 3","4 - (-2) = 6","-2 × 3 = -6"],
act:"Draw a number line and demonstrate addition and subtraction of integers.",
q:["Calculate 7 + (-3).","Calculate -4 + 9.","Calculate 5 - (-2)."],
ans:["4.","5.","7."]
},
{
g:"Grade 7",a:"Integrated Science",t:"Scientific Investigation",
o:"Use scientific procedures to investigate questions.",
n:["Science involves observing, asking questions and investigating the natural world.","An observation is information obtained using the senses or instruments.","A hypothesis is a possible explanation that can be tested.","An experiment is a planned investigation.","Variables are factors that may affect an experiment.","A fair test changes one factor while keeping other relevant factors constant.","Results should be recorded honestly and used to draw conclusions."],
e:["Question: Does light affect plant growth?","Independent variable: amount of light.","Dependent variable: plant growth."],
act:"Plan a safe investigation comparing plant growth under different light conditions.",
q:["What is a hypothesis?","What is an experiment?","Why should results be recorded honestly?"],
ans:["A possible explanation that can be tested.","A planned scientific investigation.","To make conclusions reliable and truthful."]
},
{
g:"Grade 7",a:"Social Studies",t:"Citizenship and the Constitution",
o:"Explain citizenship, constitutional rights and responsibilities in Kenya.",
n:["Citizenship is recognised membership of a country.","The Constitution of Kenya is the supreme law of the country.","The Constitution provides for rights and freedoms.","Citizens also have responsibilities towards other people and the country.","Good citizenship includes respecting the law, protecting public property and participating responsibly in society.","The rule of law means everyone is subject to the law."],
e:["Respecting other people's rights.","Protecting public property.","Obeying lawful rules."],
act:"Discuss examples of responsible citizenship in school and the community.",
q:["What is citizenship?","What is the supreme law of Kenya?","Give two responsibilities of citizens."],
ans:["Recognised membership of a country.","The Constitution of Kenya.","Obeying laws and respecting other people's rights."]
},
{
g:"Grade 7",a:"Agriculture",t:"Introduction to Crop Production",
o:"Explain basic practices involved in growing crops.",
n:["Agriculture involves crop production, livestock keeping and related activities.","Crop production begins with selecting a suitable crop and quality planting materials.","Land should be prepared appropriately before planting.","Spacing gives plants enough room to grow.","Weeding reduces competition for nutrients, water and light.","Pests and diseases should be managed using safe recommended practices.","Harvesting should be done when crops are mature."],
e:["Maize is a cereal crop.","Beans are legumes.","Vegetables provide vitamins and minerals."],
act:"Prepare a small demonstration garden and record the stages of crop growth.",
q:["What is agriculture?","Why is weeding important?","Name two examples of crops."],
ans:["Growing crops, keeping livestock and related activities.","It reduces competition for resources.","Maize and beans."]
},
{
g:"Grade 7",a:"Pre-Technical Studies",t:"Tools, Materials and Workshop Safety",
o:"Identify tools and practise safety when working with materials.",
n:["Pre-Technical Studies introduces practical skills, design and technology.","Tools are equipment used to perform particular tasks.","Materials are substances used to make products.","Measuring tools help determine length, width and other dimensions.","Marking tools show where cutting, drilling or shaping should take place.","Workshop safety involves using tools correctly and following instructions.","Personal protective equipment may include goggles, gloves and suitable footwear.","Damaged tools should not be used."],
e:["Ruler – measuring.","Try square – checking right angles.","Hand saw – cutting suitable materials.","Goggles – protecting the eyes."],
act:"Identify common workshop tools and explain their correct uses under teacher supervision.",
q:["What is a tool?","Give two examples of measuring tools.","Why is workshop safety important?"],
ans:["Equipment used to perform a task.","Ruler and tape measure.","To prevent accidents and injuries."]
},
{
g:"Grade 7",a:"Business Studies",t:"Introduction to Business",
o:"Explain the meaning and importance of business activities.",
n:["A business is an activity involving the production or exchange of goods and services.","Goods are physical items that satisfy human needs and wants.","Services are activities performed to benefit others.","Entrepreneurs identify opportunities and organise resources to start businesses.","Business activities create employment and provide goods and services.","A customer is a person who buys or uses goods and services."],
e:["Shop – sells goods.","Transport company – provides a service.","Bakery – produces bread."],
act:"Identify five businesses in your community and classify them according to the goods or services they provide.",
q:["What is a business?","Differentiate goods from services.","Who is an entrepreneur?"],
ans:["An activity involving production or exchange of goods and services.","Goods are physical items; services are activities.","A person who identifies opportunities and organises resources to establish a business."]
},
{
g:"Grade 7",a:"Computer Studies",t:"Introduction to Computers",
o:"Identify computer components and describe their functions.",
n:["A computer is an electronic device that receives, processes, stores and produces information.","Hardware refers to the physical parts of a computer.","Software refers to programmes and instructions used by a computer.","Input devices enter data into a computer.","Processing involves working on data to produce information.","Output devices present processed information.","Storage devices keep data for future use."],
e:["Keyboard – input.","Monitor – output.","Processor – processing.","Flash disk – storage."],
act:"Identify computer components and classify them as input, processing, output or storage devices.",
q:["What is a computer?","What is hardware?","Give two output devices."],
ans:["An electronic device that processes data into information.","The physical parts of a computer.","Monitor and printer."]
},
{
g:"Grade 7",a:"Creative Arts and Sports",t:"Elements of Art and Design",
o:"Apply elements of art and design in creative work.",
n:["Line is a mark made between points.","Shape is an enclosed area.","Form refers to objects with three dimensions.","Colour adds meaning and visual appeal.","Texture describes how a surface looks or feels.","Space refers to the area around or within an artwork.","Artists combine elements to communicate ideas."],
e:["A circle is a shape.","A cube is a three-dimensional form.","Rough and smooth are examples of texture."],
act:"Create a drawing using lines, shapes, colour and texture.",
q:["Name four elements of art.","What is form?","What is texture?"],
ans:["Line, shape, colour and texture.","An object with three dimensions.","How a surface looks or feels."]
},
{
g:"Grade 7",a:"CRE",t:"The Bible and Christian Living",
o:"Use biblical teachings to guide daily decisions.",
n:["The Bible is the sacred book of Christians.","It contains the Old Testament and New Testament.","The Ten Commandments provide moral guidance in the Old Testament.","Jesus taught love, forgiveness, honesty and service.","Christian living involves applying biblical teachings in everyday situations.","Prayer is an important part of Christian worship."],
e:["Love your neighbour.","Tell the truth.","Forgive others.","Help people in need."],
act:"Discuss a situation involving dishonesty and explain how Christian teachings can guide a learner.",
q:["Name the two main sections of the Bible.","Give two Christian values.","What is prayer?"],
ans:["Old Testament and New Testament.","Love and forgiveness, for example.","Communication with God."]
},

{
g:"Grade 8",a:"English",t:"Functional Writing",
o:"Produce clear formal and informal written communication.",
n:["Functional writing is writing for a specific practical purpose.","A formal letter follows an accepted structure and uses polite language.","An informal letter is written to friends or family.","An email uses a subject line, greeting, message and closing.","A report presents information about an activity or event.","A notice communicates important information to a target audience.","The intended audience determines the language and format used."],
e:["Application letter.","Invitation letter.","School activity report.","Meeting notice."],
act:"Write a formal letter requesting permission to organise a school activity.",
q:["What is functional writing?","Give two examples of functional writing.","Why should a writer consider the audience?"],
ans:["Writing intended to achieve a practical purpose.","Letters and reports, for example.","To use suitable language and format."]
},
{
g:"Grade 8",a:"Kiswahili",t:"Insha za Kazi Maalum",
o:"Kuandika maandishi kulingana na madhumuni maalum.",
n:["Maandishi ya kazi maalum huwa na lengo maalum la mawasiliano.","Barua rasmi hutumiwa katika mawasiliano ya kikazi au kiofisi.","Barua ya kirafiki hutumiwa kuwasiliana na watu tunaowafahamu.","Ripoti hutoa maelezo kuhusu tukio au shughuli.","Tangazo hutoa habari muhimu kwa hadhira lengwa.","Lugha, mpangilio na mtindo hutegemea madhumuni ya maandishi."],
e:["Barua rasmi.","Barua ya kirafiki.","Ripoti.","Tangazo."],
act:"Andika tangazo la mkutano wa wanafunzi shuleni.",
q:["Maandishi ya kazi maalum ni nini?","Taja aina mbili za maandishi hayo.","Ripoti hutumika kwa madhumuni gani?"],
ans:["Maandishi yanayoandikwa kwa lengo maalum.","Barua na ripoti, kwa mfano.","Kutoa maelezo kuhusu tukio au shughuli."]
},
{
g:"Grade 8",a:"Mathematics",t:"Algebraic Expressions",
o:"Form and simplify algebraic expressions.",
n:["Algebra uses letters and symbols to represent numbers.","A variable is a letter representing an unknown or changing value.","A constant is a fixed numerical value.","A coefficient is the number multiplying a variable.","Like terms have the same variables raised to the same powers.","Like terms can be combined by adding or subtracting their coefficients.","The distributive property allows multiplication across brackets."],
e:["3x + 2x = 5x.","4a + 3 - a = 3a + 3.","2(x + 3) = 2x + 6."],
act:"Simplify five algebraic expressions and explain each step.",
q:["What is a variable?","Simplify 4x + 3x.","Expand 3(a + 2)."],
ans:["A letter representing an unknown or changing value.","7x.","3a + 6."]
},
{
g:"Grade 8",a:"Integrated Science",t:"Force and Motion",
o:"Describe forces and their effects on objects.",
n:["A force is a push or pull acting on an object.","Forces can change the speed, direction or shape of an object.","A balanced force produces no change in an object's motion.","An unbalanced force can change an object's motion.","Friction opposes relative motion between surfaces in contact.","Gravity attracts objects towards one another.","Motion describes a change in position over time."],
e:["Pushing a trolley applies force.","Friction helps shoes grip the ground.","Gravity causes unsupported objects to fall towards Earth."],
act:"Use a toy car on different surfaces to observe how friction affects movement.",
q:["What is force?","What is friction?","What can an unbalanced force do?"],
ans:["A push or pull.","A force that opposes relative motion between surfaces.","Change an object's motion."]
},
{
g:"Grade 8",a:"Social Studies",t:"Democracy and Governance",
o:"Explain democratic principles and responsible leadership.",
n:["Democracy is a system of government in which people participate in decision-making.","Elections allow citizens to choose representatives.","The rule of law requires everyone to obey the law.","Accountability means leaders should explain their decisions and actions.","Transparency involves openness in public affairs.","Participation enables citizens to contribute to decisions affecting society.","Human rights should be respected in a democratic society."],
e:["Voting in elections.","Taking part in public participation.","Holding leaders accountable."],
act:"Hold a class election and discuss fairness, voting and accountability.",
q:["What is democracy?","What is accountability?","Why are elections important?"],
ans:["A system allowing people to participate in governing.","The duty to explain and take responsibility for actions.","They allow citizens to choose representatives."]
},
{
g:"Grade 8",a:"Agriculture",t:"Soil Fertility and Conservation",
o:"Explain methods of maintaining soil fertility and preventing erosion.",
n:["Soil fertility is the ability of soil to support plant growth.","Organic matter improves soil structure and adds nutrients.","Compost and well-decomposed manure can improve soil fertility.","Soil erosion is the removal of topsoil by water or wind.","Terracing reduces the speed of water flowing down slopes.","Mulching covers the soil and helps conserve moisture.","Crop rotation can help maintain soil health."],
e:["Mulching with dry grass.","Planting cover crops.","Terracing on slopes.","Adding compost."],
act:"Design a simple soil conservation plan for a sloping school garden.",
q:["What is soil fertility?","What is soil erosion?","Name two soil conservation methods."],
ans:["The ability of soil to support plant growth.","Removal of topsoil by water or wind.","Terracing and mulching."]
},
{
g:"Grade 8",a:"Pre-Technical Studies",t:"Design Process and Drawing",
o:"Apply the design process to solve practical problems.",
n:["Design is the process of planning a product or solution.","A design problem identifies a need that requires a solution.","Research helps the designer understand the problem.","Sketches communicate ideas visually.","Dimensions show the measurements of an object.","A prototype is an early model used to test a design.","Evaluation identifies strengths and areas for improvement."],
e:["Designing a simple desk organiser.","Sketching a storage box.","Building a model using cardboard."],
act:"Design and make a simple stationery holder from safe recycled materials.",
q:["What is design?","What is a prototype?","Why do designers evaluate their work?"],
ans:["Planning a product or solution.","An early model used to test a design.","To identify strengths and areas needing improvement."]
},
{
g:"Grade 8",a:"Business Studies",t:"Entrepreneurship and Business Opportunities",
o:"Identify business opportunities and qualities of entrepreneurs.",
n:["Entrepreneurship involves identifying opportunities and organising resources to establish a business.","A business opportunity is a need or problem that can be addressed through a product or service.","Entrepreneurs may demonstrate creativity, persistence and responsible decision-making.","A business plan describes the objectives and operations of a business.","Market research helps identify customers and their needs.","Profit is the excess of revenue over expenses when revenue is higher."],
e:["Selling locally produced food.","Offering repair services.","Producing reusable shopping bags."],
act:"Identify a problem in your community and propose a small business solution.",
q:["What is entrepreneurship?","What is market research?","What is profit?"],
ans:["Identifying opportunities and organising resources to establish a business.","Collecting information about customers and markets.","Revenue minus expenses when revenue exceeds expenses."]
},
{
g:"Grade 8",a:"Computer Studies",t:"Computer Networks and Internet Safety",
o:"Explain basic networking and practise safe internet use.",
n:["A computer network connects devices so they can share information and resources.","A local area network connects devices within a limited area.","The internet is a worldwide network of interconnected networks.","A web browser is used to access websites.","Personal information should be protected online.","Strong passwords should be unique and kept private.","Users should avoid suspicious links and report online harassment."],
e:["School computers connected to a network.","A browser used to access learning resources.","A secure password that is not shared."],
act:"Create a class poster showing five rules for safe internet use.",
q:["What is a computer network?","What is a web browser?","Give two internet safety rules."],
ans:["Connected devices that share information or resources.","Software used to access websites.","Protect passwords and avoid suspicious links."]
},
{
g:"Grade 8",a:"Creative Arts and Sports",t:"Movement and Physical Fitness",
o:"Explain physical fitness and participate safely in activities.",
n:["Physical fitness is the ability to perform daily activities effectively.","Endurance helps the body sustain activity over time.","Strength is the ability of muscles to exert force.","Flexibility is the ability of joints to move through a range of motion.","Warm-up prepares the body for exercise.","Cool-down helps the body return gradually to its resting state.","Hydration and safe equipment are important during physical activity."],
e:["Jogging develops endurance.","Stretching improves flexibility.","Body-weight exercises can develop strength."],
act:"Perform a teacher-guided warm-up, simple fitness activity and cool-down.",
q:["What is endurance?","Why do we warm up?","Why is hydration important?"],
ans:["The ability to sustain physical activity.","To prepare the body for exercise.","To replace water lost through sweating."]
},
{
g:"Grade 8",a:"CRE",t:"Christian Ethics and Decision-Making",
o:"Apply Christian principles when making decisions.",
n:["Ethics refers to principles that guide behaviour and decisions.","Christian ethics are informed by biblical teachings.","Honesty promotes trust.","Justice involves fairness and respect for rights.","Forgiveness helps restore relationships.","Love encourages care for other people.","Responsible decisions consider their effects on individuals and the community."],
e:["Returning lost property demonstrates honesty.","Treating learners fairly demonstrates justice.","Helping a person in need demonstrates love."],
act:"Discuss a conflict between friends and identify a peaceful Christian response.",
q:["What is ethics?","What does justice mean?","Give two Christian values."],
ans:["Principles that guide behaviour and decisions.","Fairness and respect for rights.","Love and honesty, for example."]
},

{
g:"Grade 9",a:"English",t:"Argumentative Writing",
o:"Construct arguments supported by evidence.",
n:["Argumentative writing presents a position on an issue.","A thesis statement expresses the writer's main position.","Arguments should be supported by facts, examples and logical explanations.","A counterargument presents an opposing view.","A rebuttal responds to an opposing argument.","A conclusion summarises the position and reinforces the main points.","Writers should use respectful and appropriate language."],
e:["Topic: Should schools promote environmental clubs?","Position: Yes, because learners develop conservation skills and responsibility."],
act:"Write an argumentative composition on whether every school should have an environmental club.",
q:["What is an argument?","What is a thesis statement?","Why is evidence important?"],
ans:["A reasoned position supported by explanations or evidence.","A sentence expressing the main position.","It makes arguments more convincing and reliable."]
},
{
g:"Grade 9",a:"Kiswahili",t:"Insha za Hoja",
o:"Kuwasilisha hoja kwa mpangilio na ushahidi.",
n:["Insha ya hoja huwasilisha msimamo kuhusu mada fulani.","Hoja ni sababu inayotumiwa kuunga mkono au kupinga wazo.","Utangulizi huonyesha mada na msimamo wa mwandishi.","Mwili wa insha huwa na hoja zinazofafanuliwa kwa mifano.","Hoja pinzani ni mawazo yanayopingana na msimamo wa mwandishi.","Hitimisho hufupisha hoja kuu na kusisitiza msimamo."],
e:["Mada: Umuhimu wa kutunza mazingira.","Hoja: Mazingira safi husaidia kulinda afya.","Mfano: Kuweka taka katika sehemu zinazofaa."],
act:"Andika insha ya hoja kuhusu umuhimu wa elimu kwa vijana.",
q:["Insha ya hoja ni nini?","Hoja ni nini?","Kwa nini mifano ni muhimu katika insha?"],
ans:["Insha inayowasilisha msimamo kuhusu mada.","Sababu inayounga mkono au kupinga wazo.","Hufafanua na kuimarisha hoja."]
},
{
g:"Grade 9",a:"Mathematics",t:"Linear Equations",
o:"Form and solve simple linear equations.",
n:["An equation is a mathematical statement showing that two expressions are equal.","A variable represents an unknown value.","The solution is the value that makes the equation true.","Performing the same operation on both sides maintains equality.","Inverse operations help isolate the variable.","Always check a solution by substituting it into the original equation."],
e:["x + 5 = 12; x = 7.","3x = 18; x = 6.","2x + 4 = 10; x = 3."],
act:"Solve five equations and verify each answer by substitution.",
q:["Solve x + 8 = 15.","Solve 4x = 28.","Solve 2x + 3 = 11."],
ans:["x = 7.","x = 7.","x = 4."]
},
{
g:"Grade 9",a:"Integrated Science",t:"Energy and Its Transformation",
o:"Describe energy forms and explain energy transformations.",
n:["Energy is the ability to do work or cause change.","Forms of energy include heat, light, sound, chemical, electrical and kinetic energy.","Potential energy is stored energy due to position or configuration.","Kinetic energy is energy associated with motion.","Energy can change from one form to another.","Energy conservation means energy cannot be created or destroyed, but it can be transformed.","Energy efficiency involves reducing unnecessary energy losses."],
e:["A bulb changes electrical energy into light and heat.","A moving ball has kinetic energy.","A battery stores chemical energy."],
act:"Identify energy transformations in household and school devices.",
q:["What is energy?","Differentiate kinetic and potential energy.","Give an example of energy transformation."],
ans:["The ability to do work or cause change.","Kinetic is energy of motion; potential is stored energy.","A bulb changes electrical energy into light and heat."]
},
{
g:"Grade 9",a:"Social Studies",t:"Peace, Conflict and Conflict Resolution",
o:"Explain causes of conflict and peaceful ways of resolving disputes.",
n:["Conflict occurs when people or groups have opposing interests, needs or opinions.","Conflicts may arise from misunderstanding, competition or unfair treatment.","Negotiation involves discussing an issue to reach agreement.","Mediation uses a neutral person to help parties resolve a disagreement.","Dialogue encourages listening and mutual understanding.","Peaceful conflict resolution protects relationships and promotes cooperation."],
e:["A class disagreement resolved through discussion.","A community dispute handled through mediation."],
act:"Role-play a disagreement and demonstrate negotiation and mediation.",
q:["What is conflict?","What is mediation?","Name two peaceful methods of resolving conflict."],
ans:["A disagreement arising from opposing interests or views.","A process where a neutral person helps parties resolve a dispute.","Dialogue and negotiation."]
},
{
g:"Grade 9",a:"Agriculture",t:"Agribusiness and Farm Records",
o:"Explain the importance of business skills and records in farming.",
n:["Agribusiness involves business activities related to agriculture.","Farm records provide information about farm operations.","Production records show quantities produced.","Sales records show produce sold and income received.","Expense records show money spent on farm activities.","A simple profit calculation compares income with expenses.","Accurate records support planning and decision-making."],
e:["Sales: KSh 5,000.","Expenses: KSh 3,000.","Profit: KSh 2,000."],
act:"Prepare a simple farm income and expenditure record using sample figures.",
q:["What is agribusiness?","Why are farm records important?","Calculate profit if income is KSh 8,000 and expenses are KSh 5,000."],
ans:["Business activities related to agriculture.","They help monitor operations and make decisions.","KSh 3,000."]
},
{
g:"Grade 9",a:"Pre-Technical Studies",t:"Product Development and Evaluation",
o:"Develop and assess a simple product using a design process.",
n:["Product development involves turning an idea into a useful product.","Identify the need or problem before designing.","Generate possible solutions and select a suitable design.","Prepare drawings and a list of materials.","Construct a prototype using safe methods.","Test the product against the original requirements.","Evaluate the result and identify improvements."],
e:["A storage container made from suitable recycled materials.","A simple phone stand designed to hold a device safely."],
act:"Design, construct and evaluate a useful classroom product under teacher supervision.",
q:["What is a prototype?","Why do we test a product?","What is product evaluation?"],
ans:["An early model of a product.","To check whether it works and meets requirements.","Assessing a product's performance and identifying improvements."]
},
{
g:"Grade 9",a:"Business Studies",t:"Business Planning and Financial Literacy",
o:"Explain simple budgeting and business planning.",
n:["A budget is a plan for expected income and expenditure.","Income is money received.","Expenditure is money spent.","Savings are amounts set aside for future use.","A business plan explains business goals, customers, resources and activities.","Financial literacy helps people make informed money decisions.","Responsible borrowing requires understanding repayment obligations and costs."],
e:["Income: KSh 10,000.","Expenses: KSh 7,000.","Balance: KSh 3,000."],
act:"Prepare a simple weekly budget using realistic sample income and expenses.",
q:["What is a budget?","What are savings?","Why should borrowing costs be understood?"],
ans:["A plan for expected income and expenditure.","Money set aside for future use.","To understand repayment obligations and avoid unsuitable debt."]
},
{
g:"Grade 9",a:"Computer Studies",t:"Digital Citizenship and Data Protection",
o:"Use digital technology responsibly and protect information.",
n:["Digital citizenship means responsible use of digital technology.","Personal data includes information that can identify a person.","Users should not share passwords or private information carelessly.","Strong passwords should be unique and difficult to guess.","Copyright protects creators' original work.","Plagiarism is presenting another person's work as your own.","Cyberbullying involves using digital technology to harass or harm others.","Report unsafe online behaviour to a trusted adult or responsible authority."],
e:["Ask permission before sharing another person's photograph.","Credit the creator of material used in an assignment.","Use privacy settings responsibly."],
act:"Create a digital citizenship pledge for your class.",
q:["What is digital citizenship?","What is plagiarism?","Give two ways of protecting personal data."],
ans:["Responsible use of digital technology.","Presenting another person's work as your own.","Use strong passwords and avoid sharing private information."]
},
{
g:"Grade 9",a:"Creative Arts and Sports",t:"Sportsmanship and Teamwork",
o:"Demonstrate teamwork, discipline and fair play.",
n:["Sportsmanship means showing fairness and respect during sporting activities.","Teamwork involves working together towards a shared goal.","Rules ensure fairness and safety in games.","Discipline helps participants follow instructions and practise consistently.","Respect opponents, officials and teammates.","Physical activity supports physical, mental and social well-being."],
e:["Accepting a referee's decision respectfully.","Encouraging teammates.","Following game rules."],
act:"Participate in a team game and assess how well the team cooperates.",
q:["What is sportsmanship?","What is teamwork?","Why are rules important in games?"],
ans:["Fairness and respect in sporting activities.","Working together towards a shared goal.","They promote fairness and safety."]
},
{
g:"Grade 9",a:"CRE",t:"Christian Responsibility in Society",
o:"Apply Christian teachings to social and moral issues.",
n:["Christian responsibility includes acting with love, honesty and justice.","Christians are encouraged to care for vulnerable people.","Stewardship involves responsible use of resources and care for creation.","Forgiveness and peaceful dialogue can help resolve disagreements.","Integrity means doing what is right even when no one is watching.","Service involves helping others and contributing positively to society."],
e:["Supporting a person in need.","Protecting the environment.","Rejecting dishonesty and unfair treatment."],
act:"Discuss a community challenge and propose a response guided by Christian values.",
q:["What is integrity?","What is stewardship?","Name two Christian values that promote peace."],
ans:["Doing what is right even when no one is watching.","Responsible care of resources and creation.","Forgiveness and love."]
}
];

const root=document.getElementById("elimuplex-junior");
const grade=root.querySelector("#ej-grade");
const area=root.querySelector("#ej-area");
const search=root.querySelector("#ej-search");
const results=root.querySelector("#ej-results");

function element(tag,text,parent){
const el=document.createElement(tag);
el.textContent=text;
parent.appendChild(el);
return el;
}

function render(){
const g=grade.value,a=area.value,s=search.value.toLowerCase().trim();
const chosen=lessons.filter(x=>
(g==="all"||x.g===g)&&
(a==="all"||x.a===a)&&
(x.t+" "+x.a+" "+x.n.join(" ")).toLowerCase().includes(s)
);
results.replaceChildren();
element("p",chosen.length+" lessons found.",results);

chosen.forEach(x=>{
const card=document.createElement("article");
element("h3",x.t,card);
element("p",x.g+" | "+x.a,card);
element("h4","Learning objectives",card);
element("p",x.o,card);
element("h4","Detailed notes",card);
const list=document.createElement("ul");
x.n.forEach(v=>element("li",v,list));
card.appendChild(list);
element("h4","Examples",card);
const examples=document.createElement("ul");
x.e.forEach(v=>element("li",v,examples));
card.appendChild(examples);
element("h4","Learning activity",card);
element("p",x.act,card);
element("h4","Revision questions",card);
x.q.forEach((v,i)=>element("p",(i+1)+". "+v,card));

const btn=element("button","Show answers",card);
const box=document.createElement("div");
box.className="answers";
x.ans.forEach((v,i)=>element("p",(i+1)+". "+v,box));
btn.addEventListener("click",()=>{
const open=box.style.display==="block";
box.style.display=open?"none":"block";
btn.textContent=open?"Show answers":"Hide answers";
});
card.appendChild(box);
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

<section id="elimuplex-senior">
<style>
#elimuplex-senior{font-family:Arial,sans-serif;background:#f3f7fc;color:#17345b;padding:20px;border-radius:14px}
#elimuplex-senior h2,#elimuplex-senior h3{color:#0756a5}
#elimuplex-senior .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin:15px 0}
#elimuplex-senior input,#elimuplex-senior select{padding:12px;border:1px solid #bbcce0;border-radius:8px;width:100%;box-sizing:border-box}
#elimuplex-senior article{background:white;padding:18px;margin:12px 0;border-left:5px solid #0874ce;border-radius:10px}
#elimuplex-senior li{margin:7px 0}
#elimuplex-senior button{background:#0756a5;color:white;padding:10px 15px;border:0;border-radius:7px;cursor:pointer}
#elimuplex-senior .answers{display:none;background:#edf6ff;padding:12px;margin-top:10px;border-radius:8px}
</style>

<h2>ELIMUPLEX – Senior School Notes</h2>
<p>Grades 10, 11 and 12 | STEM | Social Sciences | Arts & Sports Science</p>

<div class="filters">
<select id="es-grade">
<option value="all">All grades</option>
<option>Grade 10</option><option>Grade 11</option><option>Grade 12</option>
</select>
<select id="es-pathway">
<option value="all">All pathways</option>
<option>STEM</option>
<option>Social Sciences</option>
<option>Arts & Sports Science</option>
</select>
<input id="es-search" placeholder="Search subject or topic...">
</div>
<div id="es-results"></div>

<script>
(()=>{
const lessons=[
{
g:"Grade 10",p:"STEM",a:"Mathematics",t:"Functions and Relations",
o:"Understand relations, functions, domain and range.",
n:["A relation is a connection between elements of two sets.","A function is a relation in which every input has exactly one output.","The domain is the set of allowed input values.","The range is the set of output values produced by a function.","A function may be represented using a table, mapping diagram, graph or equation.","The notation f(x) represents the output of a function for an input x."],
e:["If f(x)=2x+3, then f(2)=2(2)+3=7.","For f(x)=x², f(3)=9."],
act:"Create a table of values for f(x)=2x+1 and draw its graph.",
q:["What is a function?","Find f(4) if f(x)=3x+2.","What is the domain?"],
ans:["A relation where each input has exactly one output.","14.","The set of allowed input values."]
},
{
g:"Grade 10",p:"STEM",a:"Biology",t:"Cell Structure and Functions",
o:"Describe the structure and functions of cell components.",
n:["The cell is the basic structural and functional unit of living organisms.","The cell membrane controls movement of substances into and out of the cell.","The cytoplasm is where many chemical reactions take place.","The nucleus contains genetic material and controls many cell activities.","Mitochondria release energy through cellular respiration.","Plant cells have a cell wall and chloroplasts in addition to structures found in animal cells.","Chloroplasts contain chlorophyll for photosynthesis."],
e:["A cheek cell is an example of an animal cell.","A leaf cell is an example of a plant cell."],
act:"Draw and label plant and animal cells, showing their main structures.",
q:["What is the basic unit of life?","What is the function of the nucleus?","Which organelle is associated with photosynthesis?"],
ans:["The cell.","It contains genetic material and controls cell activities.","Chloroplast."]
},
{
g:"Grade 10",p:"STEM",a:"Chemistry",t:"Introduction to Atomic Structure",
o:"Explain the basic structure of an atom.",
n:["An atom is the smallest unit of an element that retains its chemical properties.","The nucleus contains protons and neutrons.","Protons have a positive electrical charge.","Neutrons have no electrical charge.","Electrons have a negative electrical charge and occupy regions around the nucleus.","The atomic number is the number of protons in an atom.","In a neutral atom, the number of protons equals the number of electrons."],
e:["A neutral carbon atom has 6 protons and 6 electrons.","The mass number is the total number of protons and neutrons."],
act:"Draw simple atomic models and identify protons, neutrons and electrons.",
q:["Where are protons found?","What charge does an electron have?","What is atomic number?"],
ans:["In the nucleus.","Negative.","The number of protons in an atom."]
},
{
g:"Grade 10",p:"Social Sciences",a:"History",t:"Sources of Historical Information",
o:"Identify and evaluate sources used in studying the past.",
n:["History is the study of past human experiences and events.","Primary sources are materials produced during the period being studied or by people directly involved.","Secondary sources interpret or discuss information from primary and other sources.","Oral traditions transmit historical information through spoken accounts.","Archaeological evidence includes objects and remains from past societies.","Historians compare sources to assess accuracy, reliability and possible bias.","Historical evidence should be interpreted in its context."],
e:["An old letter is a primary source for the period in which it was written.","A modern textbook discussing that letter is a secondary source."],
act:"Compare an oral account and a written source about a local historical event.",
q:["What is a primary source?","Give two examples of historical sources.","Why should historians compare sources?"],
ans:["A source from the period or directly connected to the event.","Oral accounts and written records.","To assess accuracy, reliability and bias."]
},
{
g:"Grade 10",p:"Social Sciences",a:"Geography",t:"Weather and Climate",
o:"Differentiate weather from climate and identify weather elements.",
n:["Weather describes the atmospheric conditions of a place over a short period.","Climate describes average weather patterns over a long period, usually decades.","Temperature measures how hot or cold the atmosphere is.","Rainfall is precipitation that reaches the ground as water.","Wind is moving air.","Humidity describes the amount of water vapour in the air.","Weather instruments help collect atmospheric information."],
e:["A thermometer measures temperature.","A rain gauge measures rainfall.","A wind vane indicates wind direction."],
act:"Record daily weather conditions for one week and compare the observations.",
q:["Differentiate weather and climate.","Which instrument measures rainfall?","What is humidity?"],
ans:["Weather is short-term atmospheric conditions; climate is the long-term pattern.","Rain gauge.","The amount of water vapour in the air."]
},
{
g:"Grade 10",p:"Social Sciences",a:"Business Studies",t:"Entrepreneurship and Business Planning",
o:"Explain how business ideas are developed into plans.",
n:["Entrepreneurship involves identifying opportunities and organising resources to create value.","A business idea may arise from an unmet need or a problem in society.","Market research helps identify customers, competitors and demand.","A business plan describes objectives, products, operations and financial expectations.","Start-up capital is the money or resources needed to begin a business.","A budget estimates expected income and expenditure.","Ethical business practices promote trust and responsible operations."],
e:["A learner identifies demand for affordable school snacks.","Market research helps estimate customer demand and suitable prices."],
act:"Develop a one-page business plan for a small school-based enterprise.",
q:["What is entrepreneurship?","Why is market research important?","What is a business plan?"],
ans:["Identifying opportunities and organising resources to create value.","It helps understand customers, competitors and demand.","A document outlining business goals and how the business will operate."]
},
{
g:"Grade 10",p:"Arts & Sports Science",a:"Creative Arts",t:"Elements and Principles of Design",
o:"Apply design elements and principles in creative work.",
n:["Line, shape, form, colour, texture and space are elements of design.","Balance refers to the visual distribution of elements.","Contrast creates differences that attract attention.","Emphasis makes a particular part of an artwork stand out.","Pattern involves repetition of elements.","Proportion concerns the relative size of parts of a composition.","Artists use these principles to organise visual information."],
e:["A poster may use contrast to make its title visible.","Repeated shapes can create a pattern."],
act:"Design a poster promoting environmental conservation using at least four design principles.",
q:["Name four elements of design.","What is contrast?","What is balance?"],
ans:["Line, shape, colour and texture.","A noticeable difference between visual elements.","The distribution of visual weight in a composition."]
},
{
g:"Grade 10",p:"Arts & Sports Science",a:"Sports Science",t:"Physical Fitness and Training",
o:"Explain components of fitness and safe training principles.",
n:["Physical fitness supports effective performance in physical activities.","Cardiorespiratory endurance is the ability of the heart and lungs to support sustained activity.","Muscular strength is the ability of a muscle to exert force.","Muscular endurance is the ability to repeat or sustain muscular activity.","Flexibility is the range of movement available at a joint.","Training should be progressive and suitable for the participant.","Rest, hydration, nutrition and correct technique support safe exercise."],
e:["Jogging develops endurance.","Resistance exercises can develop muscular strength.","Stretching can improve flexibility."],
act:"Prepare a simple fitness plan with warm-up, activity, cool-down and rest.",
q:["What is flexibility?","Differentiate strength and endurance.","Why is recovery important?"],
ans:["The range of movement available at a joint.","Strength is the ability to exert force; endurance is the ability to sustain or repeat activity.","It allows the body to recover and adapt."]
},

{
g:"Grade 11",p:"STEM",a:"Mathematics",t:"Sequences and Series",
o:"Identify patterns and calculate terms in sequences.",
n:["A sequence is an ordered list of numbers following a rule.","An arithmetic sequence has a constant difference between consecutive terms.","A geometric sequence has a constant ratio between consecutive terms.","The common difference is found by subtracting one term from the next.","The common ratio is found by dividing a term by the preceding term.","A series is the sum of the terms of a sequence.","Recognising patterns helps predict later terms."],
e:["Arithmetic sequence: 2, 5, 8, 11. Common difference = 3.","Geometric sequence: 3, 6, 12, 24. Common ratio = 2."],
act:"Create two sequences and explain the rule used to generate each one.",
q:["What is a sequence?","Find the next term: 4, 7, 10, 13.","What is a common ratio?"],
ans:["An ordered list of numbers following a rule.","16.","The constant multiplier between consecutive terms in a geometric sequence."]
},
{
g:"Grade 11",p:"STEM",a:"Physics",t:"Motion and Newton's Laws",
o:"Explain motion and the relationship between force and acceleration.",
n:["Motion is a change in position over time.","Distance is the total length of the path travelled.","Displacement is the change in position in a specified direction.","Speed is distance travelled per unit time.","Velocity is displacement per unit time.","Acceleration is the rate of change of velocity.","Newton's first law describes inertia.","Newton's second law relates resultant force, mass and acceleration: F=ma.","Newton's third law states that interacting bodies exert equal and opposite forces on each other."],
e:["A car travelling 100 metres in 5 seconds has an average speed of 20 m/s.","A 2 kg object accelerating at 3 m/s² experiences a resultant force of 6 N."],
act:"Measure the time taken by a toy car to travel a known distance and calculate average speed.",
q:["Define speed.","State Newton's second law.","Calculate force for mass 4 kg and acceleration 2 m/s²."],
ans:["Distance travelled per unit time.","Resultant force equals mass multiplied by acceleration.","8 N."]
},
{
g:"Grade 11",p:"STEM",a:"Computer Science",t:"Algorithms and Programming",
o:"Develop logical steps to solve simple computational problems.",
n:["An algorithm is a finite sequence of steps for solving a problem.","An algorithm should be clear, ordered and capable of producing the intended result.","Pseudocode describes an algorithm using structured language.","A flowchart represents steps using standard symbols.","A variable stores a value that may change during program execution.","Selection allows a program to make decisions.","Iteration repeats instructions while a condition is satisfied.","Testing helps identify errors in a program."],
e:["IF mark >= 50 THEN display 'Pass' ELSE display 'Try again'.","A loop can repeat an instruction a specified number of times."],
act:"Write pseudocode to calculate the average of three numbers.",
q:["What is an algorithm?","What is iteration?","Why is program testing necessary?"],
ans:["A finite sequence of steps for solving a problem.","Repeating instructions.","To identify errors and check whether the program works correctly."]
},
{
g:"Grade 11",p:"Social Sciences",a:"History",t:"African Societies and Historical Change",
o:"Explain factors that influence change in African societies.",
n:["African societies have diverse histories, cultures and political systems.","Trade connected communities and encouraged the exchange of goods, ideas and technologies.","Migration influenced settlement patterns and cultural interaction.","Environmental conditions affected economic activities and settlement.","Political organisation changed in response to leadership, conflict and social needs.","Historical change should be examined using evidence from different communities and periods.","It is important to avoid treating Africa as a single uniform society."],
e:["Long-distance trade linked different regions.","Migration contributed to language and cultural interaction."],
act:"Research a local community's history and identify two factors that influenced change.",
q:["Give two factors that influenced change in African societies.","How did trade influence communities?","Why is historical evidence important?"],
ans:["Trade and migration, among others.","It encouraged exchange of goods, ideas and technologies.","It supports accurate interpretation of the past."]
},
{
g:"Grade 11",p:"Social Sciences",a:"Geography",t:"Population Distribution and Migration",
o:"Explain factors affecting population distribution and migration.",
n:["Population distribution describes how people are spread across an area.","Population density is the number of people per unit area.","Physical factors include relief, climate, water availability and soils.","Human factors include employment, transport, security and services.","Migration is the movement of people from one place to another.","Push factors encourage people to leave an area.","Pull factors attract people to a destination.","Migration can affect labour supply, housing and public services."],
e:["Employment opportunities may attract people to a town.","Drought may encourage movement away from an affected area."],
act:"Draw a simple map showing areas of high and low population density in a selected region using available data.",
q:["What is population density?","Give two push factors.","Give two pull factors."],
ans:["The number of people per unit area.","Drought and insecurity, for example.","Employment and better services, for example."]
},
{
g:"Grade 11",p:"Social Sciences",a:"Business Studies",t:"Marketing and Customer Care",
o:"Explain marketing activities and the importance of customer relationships.",
n:["Marketing involves identifying customer needs and satisfying them through products and services.","Market research helps a business understand its customers.","Product refers to the good or service offered.","Price is the amount charged for a product.","Place concerns how a product reaches customers.","Promotion communicates product information and encourages purchases.","Customer care involves treating customers fairly and responding to their needs.","Feedback can help a business improve its products and services."],
e:["A shop may promote its products through posters.","A business may use customer feedback to improve product quality."],
act:"Prepare a marketing plan for a simple product, identifying its customers and promotional method.",
q:["What is marketing?","Name the four traditional marketing mix elements.","Why is customer feedback useful?"],
ans:["Identifying and satisfying customer needs.","Product, price, place and promotion.","It helps improve products and services."]
},
{
g:"Grade 11",p:"Arts & Sports Science",a:"Creative Arts",t:"Visual Communication and Media",
o:"Explain how visual messages communicate ideas.",
n:["Visual communication uses images, symbols, colour and layout to communicate messages.","A target audience is the group a message is intended to reach.","Typography concerns the arrangement and appearance of text.","Composition is the arrangement of elements in an artwork or design.","Visual hierarchy guides the viewer towards important information.","Ethical use of images includes respecting copyright and obtaining permission where necessary."],
e:["A road safety poster uses symbols and short text.","A school campaign may use colour and images to attract attention."],
act:"Design a campaign poster aimed at promoting responsible digital behaviour.",
q:["What is visual communication?","What is typography?","What is a target audience?"],
ans:["Communicating messages using visual elements.","The arrangement and appearance of text.","The group a message is intended to reach."]
},
{
g:"Grade 11",p:"Arts & Sports Science",a:"Sports Science",t:"Sports Nutrition and Recovery",
o:"Explain the role of nutrition, hydration and recovery in performance.",
n:["Nutrition supplies energy and nutrients needed by the body.","Carbohydrates are an important source of energy during physical activity.","Proteins support growth and repair of body tissues.","Fats provide energy and support important body functions.","Vitamins and minerals help regulate body processes.","Water supports temperature regulation and normal body functions.","Recovery includes rest, sleep and appropriate nutrition.","Food and hydration needs vary according to activity, age and individual circumstances."],
e:["Whole grains provide carbohydrates.","Eggs and beans provide protein.","Water helps replace fluids lost through sweating."],
act:"Prepare a sample balanced meal plan for an active learner, considering different food groups.",
q:["What is the role of carbohydrates?","Why is protein important?","Why do athletes need water?"],
ans:["They provide energy.","It supports growth and tissue repair.","To maintain hydration and normal body functions."]
},

{
g:"Grade 12",p:"STEM",a:"Mathematics",t:"Statistics and Data Interpretation",
o:"Organise, analyse and interpret statistical data.",
n:["Statistics involves collecting, organising, analysing and interpreting data.","Data may be qualitative or quantitative.","The mean is calculated by dividing the total of values by the number of values.","The median is the middle value when data is arranged in order.","The mode is the most frequently occurring value.","The range is the difference between the highest and lowest values.","Graphs help communicate patterns and comparisons.","The choice of statistical measure depends on the data and purpose of analysis."],
e:["For 2, 4, 4, 6, 9, the mean is 5.","The median is 4.","The mode is 4.","The range is 7."],
act:"Collect class data on a selected topic and calculate the mean, median, mode and range where appropriate.",
q:["What is the mean?","Find the median of 3, 5, 7, 9, 11.","Find the range of 4, 8, 10, 15."],
ans:["The sum of values divided by the number of values.","7.","11."]
},
{
g:"Grade 12",p:"STEM",a:"Biology",t:"Genetics and Inheritance",
o:"Explain basic principles of inheritance.",
n:["Genetics is the study of heredity and variation.","Heredity is the passing of characteristics from parents to offspring.","Genes are units of hereditary information.","Genes are made of DNA.","Alleles are alternative forms of a gene.","A dominant allele is expressed in a heterozygous condition in simple Mendelian inheritance.","A recessive allele is expressed when no dominant allele masks it.","A genotype describes the genetic constitution for a trait.","A phenotype is the observable characteristic."],
e:["In a simple model, T may represent a dominant allele for tallness and t a recessive allele.","Tt is heterozygous while TT and tt are homozygous."],
act:"Use a simple Punnett square to investigate possible offspring genotypes from Tt × Tt.",
q:["What is heredity?","What is a gene?","Differentiate genotype and phenotype."],
ans:["Passing characteristics from parents to offspring.","A unit of hereditary information.","Genotype is genetic constitution; phenotype is an observable characteristic."]
},
{
g:"Grade 12",p:"STEM",a:"Chemistry",t:"Chemical Reactions and Equations",
o:"Represent chemical reactions using balanced equations.",
n:["A chemical reaction changes reactants into products.","Reactants are substances present at the beginning of a reaction.","Products are substances formed during a reaction.","A chemical equation represents a reaction using chemical symbols and formulae.","A balanced equation has the same number of atoms of each element on both sides.","The law of conservation of mass states that mass is conserved in a closed system during a chemical reaction.","Coefficients are used to balance equations without changing chemical formulae."],
e:["2H₂ + O₂ → 2H₂O.","The equation has four hydrogen atoms and two oxygen atoms on each side."],
act:"Balance simple chemical equations and count atoms on both sides.",
q:["What are reactants?","What are products?","Why must equations be balanced?"],
ans:["Substances present at the beginning of a reaction.","Substances formed during a reaction.","To represent conservation of atoms and mass."]
},
{
g:"Grade 12",p:"Social Sciences",a:"Geography",t:"Environmental Management and Sustainability",
o:"Explain sustainable management of natural resources.",
n:["The environment includes living and non-living components surrounding organisms.","Natural resources include water, soil, forests, minerals and wildlife.","Environmental degradation is the deterioration of environmental quality.","Pollution introduces harmful substances or energy into the environment.","Conservation involves protecting and responsibly managing resources.","Sustainable development meets present needs without compromising future generations' ability to meet their needs.","Community participation supports environmental management."],
e:["Tree planting supports forest restoration.","Proper waste disposal reduces pollution.","Water harvesting supports water conservation."],
act:"Conduct an environmental audit of the school and propose practical improvements.",
q:["What is conservation?","What is environmental degradation?","Explain sustainable development."],
ans:["Protection and responsible management of resources.","Deterioration of environmental quality.","Meeting present needs without compromising future generations."]
},
{
g:"Grade 12",p:"Social Sciences",a:"History",t:"Historical Interpretation and Evidence",
o:"Evaluate historical explanations using evidence and context.",
n:["Historical interpretation involves explaining the meaning and significance of past events.","Historians use evidence to develop explanations.","Different historians may interpret the same evidence differently.","Context includes the social, economic, political and cultural conditions of a period.","Bias may influence how a source presents information.","Corroboration involves comparing different sources to check consistency.","A strong historical argument uses relevant evidence and clear reasoning."],
e:["Compare two accounts of the same event.","Identify the author's purpose and intended audience."],
act:"Analyse two accounts of a historical event and identify similarities, differences and possible bias.",
q:["What is historical interpretation?","What is corroboration?","Why is context important?"],
ans:["Explaining the meaning and significance of past events.","Comparing sources to check consistency.","It helps explain events within their historical conditions."]
},
{
g:"Grade 12",p:"Social Sciences",a:"Business Studies",t:"Financial Management and Business Performance",
o:"Explain basic financial statements and business performance.",
n:["Financial management involves planning and controlling financial resources.","Revenue is income earned from business activities.","Expenses are costs incurred in operating a business.","Profit is the amount remaining when revenue exceeds expenses.","A cash flow statement records cash entering and leaving a business.","A balance sheet presents assets, liabilities and owner's equity at a particular date.","Financial records help managers make informed decisions.","Financial information should be accurate and handled responsibly."],
e:["Revenue = KSh 50,000.","Expenses = KSh 35,000.","Profit = KSh 15,000."],
act:"Prepare a simple income and expenditure statement using sample business figures.",
q:["What is revenue?","What is profit?","Name two items shown on a balance sheet."],
ans:["Income earned from business activities.","Revenue minus expenses when revenue exceeds expenses.","Assets and liabilities."]
},
{
g:"Grade 12",p:"Arts & Sports Science",a:"Creative Arts",t:"Portfolio Development and Artistic Evaluation",
o:"Develop and evaluate a portfolio of creative work.",
n:["A portfolio is an organised collection of a learner's creative work.","It may include sketches, final pieces, photographs and reflections.","A concept explains the idea behind a creative work.","Documentation records the stages of development.","Evaluation considers strengths, weaknesses and intended impact.","Reflection helps a learner identify areas for improvement.","Copyright and attribution should be respected when using other people's work."],
e:["A visual arts portfolio may contain preliminary sketches and finished artwork.","A performance portfolio may include scripts, rehearsal notes and recordings where permitted."],
act:"Prepare a portfolio containing a concept statement, process documentation and selected final work.",
q:["What is a portfolio?","Why is documentation important?","What is reflection?"],
ans:["An organised collection of creative work.","It records the development process.","Thinking critically about one's work and identifying improvements."]
},
{
g:"Grade 12",p:"Arts & Sports Science",a:"Sports Science",t:"Sports Performance and Injury Prevention",
o:"Explain factors affecting performance and ways to reduce injury risk.",
n:["Sports performance is influenced by physical, technical, tactical and psychological factors.","Fitness, skill, practice and appropriate preparation support performance.","An effective warm-up prepares the body for activity.","Correct technique reduces unnecessary strain.","Suitable equipment and safe playing conditions reduce injury risks.","Rest and recovery support adaptation to training.","Persistent pain or serious injury requires assessment by a qualified health professional."],
e:["A gradual warm-up before a match.","Using correctly fitted protective equipment.","Following safe training progression."],
act:"Develop a safe pre-training checklist for a selected sporting activity.",
q:["Name three factors affecting performance.","Why is warm-up important?","Give two injury prevention measures."],
ans:["Fitness, skill and psychological readiness, for example.","It prepares the body for activity.","Correct technique and suitable protective equipment."]
}
];

const root=document.getElementById("elimuplex-senior");
const grade=root.querySelector("#es-grade");
const pathway=root.querySelector("#es-pathway");
const search=root.querySelector("#es-search");
const results=root.querySelector("#es-results");

function add(tag,value,parent){
const el=document.createElement(tag);
el.textContent=value;
parent.appendChild(el);
return el;
}

function render(){
const g=grade.value,p=pathway.value,s=search.value.toLowerCase().trim();
const found=lessons.filter(x=>
(g==="all"||x.g===g)&&
(p==="all"||x.p===p)&&
(x.t+" "+x.a+" "+x.n.join(" ")).toLowerCase().includes(s)
);
results.replaceChildren();
add("p",found.length+" lessons found.",results);

found.forEach(x=>{
const card=document.createElement("article");
add("h3",x.t,card);
add("p",x.g+" | "+x.p+" | "+x.a,card);
add("h4","Learning objectives",card);
add("p",x.o,card);
add("h4","Detailed notes",card);
const ul=document.createElement("ul");
x.n.forEach(v=>add("li",v,ul));
card.appendChild(ul);
add("h4","Examples",card);
const examples=document.createElement("ul");
x.e.forEach(v=>add("li",v,examples));
card.appendChild(examples);
add("h4","Learning activity",card);
add("p",x.act,card);
add("h4","Revision questions",card);
x.q.forEach((v,i)=>add("p",(i+1)+". "+v,card));

const btn=add("button","Show answers",card);
const box=document.createElement("div");
box.className="answers";
x.ans.forEach((v,i)=>add("p",(i+1)+". "+v,box));
btn.addEventListener("click",()=>{
const open=box.style.display==="block";
box.style.display=open?"none":"block";
btn.textContent=open?"Show answers":"Hide answers";
});
card.appendChild(box);
results.appendChild(card);
});
}

grade.addEventListener("change",render);
pathway.addEventListener("change",render);
search.addEventListener("input",render);
render();
})();
</script>
</section>

<section id="elimuplex-844">
<style>
#elimuplex-844{font-family:Arial,sans-serif;background:#f3f7fc;color:#17345b;padding:20px;border-radius:14px}
#elimuplex-844 h2,#elimuplex-844 h3{color:#0756a5}
#elimuplex-844 .filters{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:10px;margin:15px 0}
#elimuplex-844 input,#elimuplex-844 select{width:100%;box-sizing:border-box;padding:12px;border:1px solid #bbcce0;border-radius:8px}
#elimuplex-844 article{background:white;padding:18px;margin:12px 0;border-left:5px solid #0874ce;border-radius:10px}
#elimuplex-844 li{margin:7px 0}
#elimuplex-844 button{background:#0756a5;color:white;border:0;border-radius:7px;padding:10px 15px;cursor:pointer}
#elimuplex-844 .answers{display:none;background:#edf6ff;padding:12px;margin-top:10px;border-radius:8px}
</style>

<h2>ELIMUPLEX – 8-4-4 Curriculum Archive</h2>
<p>Primary Classes 1–8 | Secondary Forms 1–4</p>

<div class="filters">
<select id="e844-level">
<option value="all">All levels</option>
<option value="Primary">Primary</option>
<option value="Secondary">Secondary</option>
</select>
<select id="e844-grade">
<option value="all">All classes and forms</option>
<option>Class 1</option><option>Class 2</option><option>Class 3</option>
<option>Class 4</option><option>Class 5</option><option>Class 6</option>
<option>Class 7</option><option>Class 8</option>
<option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option>
</select>
<select id="e844-subject">
<option value="all">All subjects</option>
<option>English</option><option>Kiswahili</option><option>Mathematics</option>
<option>Science</option><option>Social Studies</option><option>CRE</option>
<option>Biology</option><option>Chemistry</option><option>Physics</option>
<option>History</option><option>Geography</option><option>Business Studies</option>
</select>
<input id="e844-search" placeholder="Search topic or keyword...">
</div>
<div id="e844-results"></div>

<script>
(()=>{
const lessons=[
{
l:"Primary",g:"Class 1",s:"English",t:"Nouns",
o:"Identify naming words in everyday communication.",
n:["A noun is a naming word.","Nouns name people, animals, places and things.","A person may be a teacher, child or farmer.","An animal may be a cow, goat or dog.","A place may be a school, home or market.","A thing may be a book, chair or pencil."],
e:["The girl is reading. Girl is a noun.","The dog is running. Dog is a noun."],
a:"Write five names of people, animals and things around your home.",
q:["What is a noun?","Identify the noun: The boy is playing.","Give two examples of nouns."],
ans:["A naming word.","Boy.","Teacher and school, for example."]
},
{
l:"Primary",g:"Class 2",s:"Mathematics",t:"Addition and Subtraction",
o:"Add and subtract whole numbers.",
n:["Addition means putting quantities together.","The plus sign (+) shows addition.","Subtraction means taking one quantity away from another.","The minus sign (−) shows subtraction.","Numbers should be arranged according to place value when working with larger numbers.","Check subtraction by adding the answer to the number subtracted."],
e:["23 + 14 = 37.","45 − 12 = 33."],
a:"Use stones or bottle tops to demonstrate addition and subtraction.",
q:["Calculate 15 + 12.","Calculate 30 − 8.","What does the plus sign mean?"],
ans:["27.","22.","Addition."]
},
{
l:"Primary",g:"Class 3",s:"Science",t:"Living and Non-Living Things",
o:"Distinguish living things from non-living things.",
n:["Living things have life.","Most living things grow, reproduce, need nutrients and respond to their surroundings.","Plants and animals are living things.","Non-living things do not carry out life processes.","Examples of non-living things include stones, desks and books.","Some non-living things move when acted upon, but movement alone does not make something living."],
e:["A maize plant is living.","A stone is non-living."],
a:"Sort pictures or objects into living and non-living groups.",
q:["Give two examples of living things.","Give two examples of non-living things.","Do all moving things qualify as living things?"],
ans:["A human being and a plant.","A stone and a desk.","No."]
},
{
l:"Primary",g:"Class 4",s:"Kiswahili",t:"Aina za Maneno: Nomino",
o:"Kutambua nomino katika sentensi.",
n:["Nomino ni jina la mtu, mnyama, mahali au kitu.","Nomino za watu ni kama mwalimu, mwanafunzi na daktari.","Nomino za wanyama ni kama ng'ombe, mbuzi na paka.","Nomino za mahali ni kama shule, nyumbani na sokoni.","Nomino za vitu ni kama kitabu, kalamu na meza.","Nomino hutumika kujenga sentensi zenye maana."],
e:["Mwalimu anafundisha. Neno mwalimu ni nomino.","Paka amelala. Neno paka ni nomino."],
a:"Andika sentensi tano ukitumia nomino tofauti.",
q:["Nomino ni nini?","Taja nomino mbili za wanyama.","Tambua nomino: Mtoto anakula."],
ans:["Jina la mtu, mnyama, mahali au kitu.","Ng'ombe na mbuzi.","Mtoto."]
},
{
l:"Primary",g:"Class 5",s:"Mathematics",t:"Fractions",
o:"Recognise, compare and perform simple operations with fractions.",
n:["A fraction represents part of a whole.","The numerator is the number above the fraction line.","The denominator is the number below the fraction line.","Equivalent fractions have the same value.","Fractions can be compared by using common denominators or other suitable methods.","A proper fraction has a numerator smaller than its denominator."],
e:["1/2 = 2/4.","1/4 + 2/4 = 3/4."],
a:"Divide a paper circle into equal parts and shade different fractions.",
q:["Identify the numerator in 3/5.","Give an equivalent fraction for 1/2.","Calculate 1/4 + 2/4."],
ans:["3.","2/4.","3/4."]
},
{
l:"Primary",g:"Class 6",s:"Social Studies",t:"Map Reading",
o:"Interpret basic features represented on maps.",
n:["A map is a representation of an area as seen from above.","A title tells the subject or area represented by a map.","A key explains the symbols used on a map.","A compass direction helps identify north, south, east and west.","A scale shows the relationship between map distance and actual ground distance.","Symbols represent features such as roads, rivers, schools and settlements."],
e:["A blue line may represent a river, depending on the map key.","A north arrow indicates the direction of north."],
a:"Draw a simple map of your school and include a title, key and direction.",
q:["What is a map key?","Name the four main compass directions.","What does a map scale show?"],
ans:["It explains symbols on a map.","North, south, east and west.","The relationship between map distance and actual ground distance."]
},
{
l:"Primary",g:"Class 7",s:"Science",t:"Human Nutrition",
o:"Explain the functions of major food nutrients.",
n:["Food provides energy and materials needed for growth and body maintenance.","Carbohydrates are a major source of energy.","Proteins support growth and repair of body tissues.","Fats provide stored energy and insulation.","Vitamins help regulate body processes.","Minerals support functions such as strong bones and healthy blood.","Water is needed for transport of substances and temperature regulation.","A balanced diet contains appropriate amounts of different nutrients."],
e:["Rice is a source of carbohydrates.","Beans provide protein.","Fruits and vegetables provide vitamins and minerals."],
a:"Prepare a balanced meal using locally available foods.",
q:["Name two functions of proteins.","Give two sources of carbohydrates.","Why is water important?"],
ans:["Growth and repair of body tissues.","Rice and maize, for example.","It supports transport of substances and temperature regulation."]
},
{
l:"Primary",g:"Class 8",s:"Mathematics",t:"Percentage",
o:"Calculate percentages of quantities.",
n:["Percentage means per hundred.","The symbol for percentage is %.","To change a percentage into a fraction, write it over 100 and simplify.","To find a percentage of a quantity, multiply the quantity by the percentage expressed as a fraction or decimal.","Percentages are used in discounts, taxes, marks and statistics."],
e:["25% = 25/100 = 1/4.","20% of 200 = 0.20 × 200 = 40."],
a:"Calculate discounts on three imaginary items in a shop.",
q:["Express 50% as a fraction.","Find 10% of 300.","Find 25% of 80."],
ans:["1/2.","30.","20."]
},
{
l:"Primary",g:"Class 8",s:"CRE",t:"Christian Values and Responsibility",
o:"Explain how Christian values guide everyday behaviour.",
n:["Christian teachings encourage love, honesty, kindness and forgiveness.","Love involves caring for God and other people.","Honesty means telling the truth and acting with integrity.","Forgiveness involves letting go of resentment and seeking reconciliation where possible.","Respect means recognising the dignity of other people.","Responsible behaviour includes making wise choices and accepting the consequences of actions.","The Bible provides teachings that guide Christian living."],
e:["Helping a neighbour demonstrates kindness.","Returning a lost item demonstrates honesty."],
a:"Discuss practical ways learners can show respect and honesty at school.",
q:["Name three Christian values.","What is forgiveness?","Give one example of honesty."],
ans:["Love, honesty and forgiveness, for example.","Letting go of resentment and seeking reconciliation where appropriate.","Returning a lost item to its owner."]
},

{
l:"Secondary",g:"Form 1",s:"Mathematics",t:"Integers",
o:"Perform operations involving positive and negative integers.",
n:["Integers are whole numbers, their negatives and zero.","Positive integers are greater than zero.","Negative integers are less than zero.","When adding integers with the same sign, add their absolute values and keep the sign.","When adding integers with different signs, subtract the smaller absolute value from the larger and use the sign of the larger absolute value.","Multiplying or dividing two integers with the same sign gives a positive answer.","Multiplying or dividing integers with different signs gives a negative answer."],
e:["−4 + 7 = 3.","−3 × 4 = −12.","−5 × −2 = 10."],
a:"Use a number line to demonstrate addition and subtraction of integers.",
q:["Calculate −5 + 8.","Calculate −4 × 3.","Calculate −6 × −2."],
ans:["3.","−12.","12."]
},
{
l:"Secondary",g:"Form 1",s:"Biology",t:"The Cell",
o:"Describe cell structures and their functions.",
n:["The cell is the basic unit of life.","The cell membrane regulates movement of substances into and out of the cell.","The cytoplasm contains structures involved in cell activities.","The nucleus controls many cell activities and contains genetic material.","Plant cells have a cell wall for support.","Chloroplasts contain chlorophyll and are involved in photosynthesis.","Mitochondria are sites of aerobic respiration."],
e:["Onion epidermal cells can be observed using a light microscope.","Leaf cells may contain chloroplasts."],
a:"Draw and label a plant cell and an animal cell.",
q:["What is the function of the cell membrane?","Which structure contains genetic material?","Name one structure found in plant cells but not animal cells."],
ans:["It controls movement of substances into and out of the cell.","The nucleus.","Cell wall or chloroplast."]
},
{
l:"Secondary",g:"Form 1",s:"History",t:"Introduction to History",
o:"Explain the meaning and importance of studying history.",
n:["History is the study of past human activities and events.","Historians use evidence to investigate the past.","Sources include oral traditions, written records, archaeology and linguistics.","Primary sources are directly connected to the period or event being studied.","Secondary sources interpret or discuss historical evidence.","History helps societies understand change, continuity and identity.","Historical accounts should be examined critically for reliability and bias."],
e:["An old diary is a primary source for its period.","A modern textbook explaining the diary is a secondary source."],
a:"Interview an older community member about a historical event and record the account accurately.",
q:["Define history.","Name three sources of historical information.","Why do historians examine sources critically?"],
ans:["The study of past human activities and events.","Oral traditions, written records and archaeology.","To assess reliability, accuracy and bias."]
},
{
l:"Secondary",g:"Form 2",s:"Chemistry",t:"Acids, Bases and Indicators",
o:"Describe properties of acids and bases.",
n:["Acids produce hydrogen ions in aqueous solution.","Bases neutralise acids.","Alkalis are bases that dissolve in water.","Indicators change colour depending on whether a substance is acidic or alkaline.","The pH scale is commonly used to describe acidity and alkalinity.","A pH below 7 is acidic, pH 7 is neutral and pH above 7 is alkaline at ordinary reference conditions.","Neutralisation is a reaction between an acid and a base."],
e:["Litmus turns red in acidic solutions.","Litmus turns blue in alkaline solutions.","Hydrochloric acid reacts with sodium hydroxide to form salt and water."],
a:"Use safe, teacher-approved indicator experiments to compare household solutions. Never taste chemicals.",
q:["What is an acid?","What does pH 7 indicate?","What is neutralisation?"],
ans:["A substance that produces hydrogen ions in aqueous solution.","A neutral solution.","A reaction between an acid and a base."]
},
{
l:"Secondary",g:"Form 2",s:"Geography",t:"Weather and Climate",
o:"Differentiate weather and climate and explain weather elements.",
n:["Weather is the condition of the atmosphere at a particular place and time.","Climate is the average pattern of weather over a long period.","Temperature measures the degree of hotness or coldness.","Rainfall is measured using a rain gauge.","Wind direction can be observed using a wind vane.","Wind speed can be measured using an anemometer.","Humidity describes the amount of water vapour in the atmosphere.","Atmospheric pressure is measured using a barometer."],
e:["A thermometer measures temperature.","A barometer measures atmospheric pressure."],
a:"Keep a daily weather record and identify changes over one week.",
q:["Differentiate weather and climate.","Name an instrument used to measure wind speed.","What is humidity?"],
ans:["Weather is short-term atmospheric conditions; climate is the long-term average pattern.","Anemometer.","The amount of water vapour in the air."]
},
{
l:"Secondary",g:"Form 2",s:"English",t:"Comprehension Skills",
o:"Read a passage and answer questions accurately.",
n:["Comprehension involves understanding information in a written passage.","Read the passage carefully before answering questions.","Identify the main idea and supporting details.","Use context to understand unfamiliar vocabulary.","Distinguish facts from opinions.","Inference involves drawing a conclusion from clues in a passage.","Answers should be relevant and supported by information in the text."],
e:["If a passage says a learner studied every evening and improved, one may infer that regular study contributed to improvement."],
a:"Read a newspaper article and write its main idea in two sentences.",
q:["What is the main idea of a passage?","What is inference?","Why should answers be based on the passage?"],
ans:["The central point or message.","A conclusion drawn from clues and evidence.","To ensure answers are relevant and supported."]
},
{
l:"Secondary",g:"Form 3",s:"Physics",t:"Electric Current",
o:"Explain current, voltage and resistance in simple electric circuits.",
n:["Electric current is the rate of flow of electric charge.","Current is measured in amperes (A).","Potential difference is the energy transferred per unit charge between two points.","Potential difference is measured in volts (V).","Resistance is opposition to the flow of electric current.","Resistance is measured in ohms (Ω).","Ohm's law states that current is directly proportional to potential difference when physical conditions, especially temperature, remain constant.","The relationship is V = IR."],
e:["If V = 12 V and R = 4 Ω, then I = V/R = 3 A."],
a:"Draw a simple circuit diagram containing a cell, switch, resistor and ammeter.",
q:["Define electric current.","State Ohm's law.","Find current when V = 10 V and R = 5 Ω."],
ans:["The rate of flow of electric charge.","Current is directly proportional to potential difference when physical conditions remain constant.","2 A."]
},
{
l:"Secondary",g:"Form 3",s:"Business Studies",t:"Entrepreneurship",
o:"Explain the role of entrepreneurs in economic development.",
n:["An entrepreneur identifies a business opportunity and organises resources to establish an enterprise.","Entrepreneurs take calculated risks.","They create employment opportunities.","They may introduce new products and methods of production.","Entrepreneurship can promote innovation and competition.","A business plan helps guide business activities.","Business success depends on planning, management and understanding customers."],
e:["A person who starts a poultry enterprise is an entrepreneur.","A business may identify demand for affordable farm products."],
a:"Prepare a business idea and identify its customers, resources and possible risks.",
q:["Who is an entrepreneur?","Give two contributions of entrepreneurs.","Why is a business plan important?"],
ans:["A person who identifies an opportunity and organises resources to establish a business.","Employment creation and innovation.","It guides business activities and planning."]
},
{
l:"Secondary",g:"Form 3",s:"Kiswahili",t:"Insha za Hoja",
o:"Kuandika insha yenye hoja zilizoelezwa vizuri.",
n:["Insha ya hoja huwasilisha maoni kuhusu mada fulani.","Utangulizi hutambulisha mada na msimamo wa mwandishi.","Kila aya ya mwili inapaswa kuwa na hoja kuu.","Hoja huimarishwa kwa mifano na maelezo.","Lugha inapaswa kuwa sanifu na yenye mtiririko mzuri.","Hitimisho hufupisha msimamo na hoja muhimu.","Matumizi sahihi ya viunganishi huboresha mtiririko wa insha."],
e:["Hoja: Elimu ni muhimu kwa maendeleo ya jamii.","Mfano: Elimu huongeza maarifa na nafasi za ajira."],
a:"Andika insha ya hoja kuhusu umuhimu wa kuhifadhi mazingira.",
q:["Insha ya hoja ni nini?","Taja sehemu tatu kuu za insha.","Kwa nini mifano ni muhimu katika hoja?"],
ans:["Insha inayowasilisha na kueleza maoni kuhusu mada.","Utangulizi, mwili na hitimisho.","Husaidia kufafanua na kuimarisha hoja."]
},
{
l:"Secondary",g:"Form 4",s:"Mathematics",t:"Quadratic Equations",
o:"Solve quadratic equations using suitable methods.",
n:["A quadratic equation has the general form ax² + bx + c = 0, where a is not zero.","The highest power of the variable is two.","Quadratic equations may be solved by factorisation, completing the square or the quadratic formula.","The solutions are also called roots.","A quadratic equation may have two distinct real roots, one repeated real root or no real roots depending on its discriminant.","The discriminant is b² − 4ac."],
e:["x² − 5x + 6 = 0.","Factorising gives (x − 2)(x − 3) = 0.","Therefore x = 2 or x = 3."],
a:"Solve three quadratic equations by factorisation and check your answers by substitution.",
q:["What is a quadratic equation?","Solve x² − 7x + 12 = 0.","State the quadratic formula."],
ans:["An equation of degree two.","x = 3 or x = 4.","x = (−b ± √(b² − 4ac)) / 2a."]
},
{
l:"Secondary",g:"Form 4",s:"Biology",t:"Genetics and Inheritance",
o:"Explain the transmission of hereditary characteristics.",
n:["Genetics is the study of heredity and variation.","Genes are units of inheritance found on chromosomes.","Alleles are alternative forms of a gene.","A genotype is the genetic constitution of an organism for a trait.","A phenotype is the observable expression of a trait.","A dominant allele can be expressed in a heterozygous condition in simple Mendelian inheritance.","A recessive allele is expressed when no dominant allele masks it.","A Punnett square can be used to predict possible genetic combinations."],
e:["For Tt × Tt, the possible genotypes are TT, Tt, Tt and tt.","The expected genotypic ratio is 1:2:1."],
a:"Construct a Punnett square for a simple monohybrid cross.",
q:["Define heredity.","Differentiate genotype and phenotype.","What is an allele?"],
ans:["The passing of characteristics from parents to offspring.","Genotype is genetic constitution; phenotype is observable expression.","An alternative form of a gene."]
},
{
l:"Secondary",g:"Form 4",s:"Geography",t:"Environmental Conservation",
o:"Explain environmental problems and sustainable management.",
n:["Environmental conservation involves protecting and responsibly managing natural resources.","Deforestation reduces forest cover and may increase soil erosion.","Soil erosion removes fertile topsoil through agents such as water and wind.","Pollution affects air, water and land quality.","Climate change involves long-term changes in climate patterns.","Afforestation involves establishing forests on land that has not recently been forested.","Reforestation involves restoring tree cover in previously forested areas.","Community participation and sustainable resource use support conservation."],
e:["Terracing can reduce soil erosion on slopes.","Proper waste management can reduce land and water pollution."],
a:"Identify an environmental problem in your area and propose three practical solutions.",
q:["Define environmental conservation.","Give two effects of deforestation.","Differentiate afforestation and reforestation."],
ans:["Protection and responsible management of natural resources.","Soil erosion and loss of habitats, for example.","Afforestation establishes forest cover on land not recently forested; reforestation restores tree cover in previously forested areas."]
},
{
l:"Secondary",g:"Form 4",s:"CRE",t:"Christian Ethics and Social Responsibility",
o:"Apply Christian teachings to social and moral issues.",
n:["Christian ethics are moral principles informed by Christian teachings.","The Bible encourages love, justice, truthfulness and compassion.","Human dignity means every person deserves respect.","Responsible stewardship involves caring for the environment and resources.","Forgiveness promotes reconciliation and peaceful relationships.","Christians are encouraged to help people in need.","Moral decisions should consider their effects on individuals and society."],
e:["Supporting vulnerable people demonstrates compassion.","Rejecting corruption demonstrates integrity."],
a:"Discuss how Christian teachings can guide responsible citizenship.",
q:["What is Christian ethics?","Name three Christian values.","What is stewardship?"],
ans:["Moral principles informed by Christian teachings.","Love, justice and truthfulness, for example.","Responsible care and management of resources."]
}
];

const root=document.getElementById("elimuplex-844");
const level=root.querySelector("#e844-level");
const grade=root.querySelector("#e844-grade");
const subject=root.querySelector("#e844-subject");
const search=root.querySelector("#e844-search");
const results=root.querySelector("#e844-results");

function add(tag,value,parent){
const el=document.createElement(tag);
el.textContent=value;
parent.appendChild(el);
return el;
}

function render(){
const l=level.value,g=grade.value,su=subject.value;
const term=search.value.toLowerCase().trim();

const found=lessons.filter(x=>
(l==="all"||x.l===l)&&
(g==="all"||x.g===g)&&
(su==="all"||x.s===su)&&
(x.t+" "+x.s+" "+x.n.join(" ")+" "+x.e.join(" ")).toLowerCase().includes(term)
);

results.replaceChildren();
add("p",found.length+" lessons found.",results);

found.forEach(x=>{
const card=document.createElement("article");
add("h3",x.t,card);
add("p",x.l+" | "+x.g+" | "+x.s,card);
add("h4","Learning objective",card);
add("p",x.o,card);
add("h4","Notes",card);

const notes=document.createElement("ul");
x.n.forEach(v=>add("li",v,notes));
card.appendChild(notes);

add("h4","Examples",card);
const examples=document.createElement("ul");
x.e.forEach(v=>add("li",v,examples));
card.appendChild(examples);

add("h4","Activity",card);
add("p",x.a,card);
add("h4","Revision questions",card);

x.q.forEach((v,i)=>add("p",(i+1)+". "+v,card));

const button=add("button","Show answers",card);
const answers=document.createElement("div");
answers.className="answers";
x.ans.forEach((v,i)=>add("p",(i+1)+". "+v,answers));
card.appendChild(answers);

button.addEventListener("click",()=>{
const visible=answers.style.display==="block";
answers.style.display=visible?"none":"block";
button.textContent=visible?"Show answers":"Hide answers";
});

results.appendChild(card);
});
}

level.addEventListener("change",()=>{
grade.value="all";
render();
});
grade.addEventListener("change",()=>{
if(grade.value.startsWith("Class"))level.value="Primary";
if(grade.value.startsWith("Form"))level.value="Secondary";
render();
});
subject.addEventListener("change",render);
search.addEventListener("input",render);
render();
})();
</script>
</section>

<section id="elimuplex-learning-centre">
<style>
#elimuplex-learning-centre{
font-family:Arial,sans-serif;
background:#f2f6fc;
color:#17345b;
padding:22px;
border-radius:15px;
margin:20px 0
}
#elimuplex-learning-centre h2,
#elimuplex-learning-centre h3{color:#0756a5}
#elimuplex-learning-centre .ep-welcome{
background:#0756a5;color:white;padding:22px;border-radius:13px
}
#elimuplex-learning-centre .ep-welcome h2{color:white}
#elimuplex-learning-centre .ep-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(190px,1fr));
gap:12px;margin:18px 0
}
#elimuplex-learning-centre .ep-card{
background:white;border:1px solid #d7e2f0;
padding:17px;border-radius:12px
}
#elimuplex-learning-centre button{
background:#0756a5;color:white;border:0;
padding:11px 15px;border-radius:8px;
cursor:pointer;margin-top:8px
}
#elimuplex-learning-centre input,
#elimuplex-learning-centre select{
width:100%;box-sizing:border-box;padding:13px;
border:1px solid #bbcce0;border-radius:8px
}
#elimuplex-learning-centre .ep-search-results{
background:white;border-radius:10px;padding:12px;margin-top:12px
}
#elimuplex-learning-centre .ep-result{
padding:12px;border-bottom:1px solid #e0e8f2
}
#elimuplex-learning-centre .ep-result button{margin-top:5px}
</style>

<div class="ep-welcome">
<h2>Welcome to ELIMUPLEX Learning Centre</h2>
<p>Learn Today. Lead Tomorrow.</p>
<p>Choose your curriculum, level and learning materials.</p>
</div>

<h3>Select your curriculum</h3>
<div class="ep-grid">
<div class="ep-card">
<h3>CBC Curriculum</h3>
<p>Early Childhood, Primary, Junior and Senior School.</p>
<button onclick="document.getElementById('ep-cbc').scrollIntoView({behavior:'smooth'})">Explore CBC</button>
</div>
<div class="ep-card">
<h3>8-4-4 Curriculum</h3>
<p>Primary Classes 1–8 and Secondary Forms 1–4.</p>
<button onclick="document.getElementById('elimuplex-844').scrollIntoView({behavior:'smooth'})">Explore 8-4-4</button>
</div>
</div>

<div id="ep-cbc">
<h3>CBC Learning Levels</h3>
<div class="ep-grid">
<div class="ep-card">
<h3>Early Childhood</h3>
<p>Play Group, PP1 and PP2.</p>
<button onclick="document.getElementById('materials').scrollIntoView({behavior:'smooth'})">Open materials</button>
</div>
<div class="ep-card">
<h3>Primary School</h3>
<p>Grades 1–3 and Grades 4–6.</p>
<button onclick="document.getElementById('ep46').scrollIntoView({behavior:'smooth'})">Open Grades 4–6</button>
<button onclick="document.getElementById('materials').scrollIntoView({behavior:'smooth'})">Open existing materials</button>
</div>
<div class="ep-card">
<h3>Junior School</h3>
<p>Grades 7–9.</p>
<button onclick="document.getElementById('elimuplex-junior').scrollIntoView({behavior:'smooth'})">Open Grades 7–9</button>
</div>
<div class="ep-card">
<h3>Senior School</h3>
<p>Grades 10–12.</p>
<button onclick="document.getElementById('elimuplex-senior').scrollIntoView({behavior:'smooth'})">Open Grades 10–12</button>
</div>
</div>
</div>

<h3>Search learning notes</h3>
<p>Search lesson topics in the added learning packages.</p>
<input id="ep-global-search" placeholder="Example: Mathematics, cells, fractions, history...">
<div class="ep-search-results" id="ep-global-results">
Enter a topic or subject to search.
</div>

<h3>Quick access</h3>
<div class="ep-grid">
<div class="ep-card">
<h3>Revision and Questions</h3>
<p>Practise using lesson revision questions and answers.</p>
</div>
<div class="ep-card">
<h3>Teacher Centre</h3>
<p>Access the existing teacher section of ELIMUPLEX.</p>
<button onclick="document.getElementById('teachers').scrollIntoView({behavior:'smooth'})">Open Teacher Centre</button>
</div>
<div class="ep-card">
<h3>Learner Dashboard</h3>
<p>Access your existing learner dashboard.</p>
<button onclick="document.getElementById('dashboard').scrollIntoView({behavior:'smooth'})">Open Dashboard</button>
</div>
</div>

<script>
(()=>{
const root=document.getElementById("elimuplex-learning-centre");
const input=root.querySelector("#ep-global-search");
const output=root.querySelector("#ep-global-results");

const sections=[
"ep46",
"elimuplex-junior",
"elimuplex-senior",
"elimuplex-844"
];

function searchNotes(){
const term=input.value.trim().toLowerCase();
output.replaceChildren();

if(!term){
output.textContent="Enter a topic or subject to search.";
return;
}

let matches=[];

sections.forEach(id=>{
const section=document.getElementById(id);
if(!section)return;

section.querySelectorAll("article").forEach(card=>{
const text=card.innerText.toLowerCase();
if(text.includes(term)){
matches.push({card:card,section:section});
}
});
});

const count=document.createElement("p");
count.textContent=matches.length+" matching lessons found.";
output.appendChild(count);

matches.slice(0,40).forEach(item=>{
const result=document.createElement("div");
result.className="ep-result";

const heading=document.createElement("strong");
heading.textContent=item.card.querySelector("h3")?.innerText||"Learning lesson";
result.appendChild(heading);

const button=document.createElement("button");
button.textContent="Open lesson";
button.addEventListener("click",()=>{
item.section.scrollIntoView({behavior:"smooth"});
item.card.scrollIntoView({behavior:"smooth",block:"center"});
});

result.appendChild(button);
output.appendChild(result);
});

if(matches.length===0){
const message=document.createElement("p");
message.textContent="No matching lesson found in the added packages. Try another keyword.";
output.appendChild(message);
}
}

input.addEventListener("input",searchNotes);
})();
</script>
</section>

<button onclick="document.getElementById('elimuplex-learning-centre').scrollIntoView({behavior:'smooth'})"
style="position:fixed;right:16px;bottom:18px;z-index:9999;background:#0756a5;color:white;border:0;border-radius:30px;padding:13px 17px;font-weight:bold;box-shadow:0 3px 12px #777">
Learning Centre
</button>

<section id="elimuplex-exams">
<style>
#elimuplex-exams{font-family:Arial,sans-serif;background:#f2f6fc;color:#17345b;padding:22px;border-radius:15px;margin:20px 0}
#elimuplex-exams h2,#elimuplex-exams h3{color:#0756a5}
#elimuplex-exams .exam-panel{background:white;border:1px solid #dce6f2;border-radius:12px;padding:18px;margin:14px 0}
#elimuplex-exams select{width:100%;padding:12px;border:1px solid #bbcce0;border-radius:8px;margin:7px 0}
#elimuplex-exams button{background:#0756a5;color:white;padding:11px 16px;border:0;border-radius:8px;cursor:pointer;margin:7px 5px 7px 0}
#elimuplex-exams button:disabled{opacity:.5;cursor:not-allowed}
#elimuplex-exams .question{border-bottom:1px solid #e4eaf2;padding:14px 0}
#elimuplex-exams .option{display:block;padding:8px;margin:6px 0;background:#f3f7fc;border-radius:7px;cursor:pointer}
#elimuplex-exams .option input{margin-right:8px}
#elimuplex-exams .feedback{padding:12px;border-radius:8px;margin-top:8px}
#elimuplex-exams .correct{background:#e5f6eb;color:#176437}
#elimuplex-exams .wrong{background:#fff0ed;color:#a52b20}
#elimuplex-exams .score{font-size:25px;font-weight:bold;color:#0756a5}
</style>

<h2>ELIMUPLEX Examination Centre</h2>
<p>Practise, test your knowledge and receive instant feedback.</p>

<div class="exam-panel">
<h3>Set your examination</h3>
<label for="exam-curriculum">Curriculum</label>
<select id="exam-curriculum">
<option value="CBC">CBC</option>
<option value="844">8-4-4</option>
</select>

<label for="exam-grade">Grade or class</label>
<select id="exam-grade">
<option value="Grade 7">Grade 7</option>
<option value="Grade 8">Grade 8</option>
<option value="Grade 9">Grade 9</option>
<option value="Grade 10">Grade 10</option>
<option value="Grade 11">Grade 11</option>
<option value="Grade 12">Grade 12</option>
<option value="Class 1">Class 1</option>
<option value="Class 2">Class 2</option>
<option value="Class 3">Class 3</option>
<option value="Class 4">Class 4</option>
<option value="Class 5">Class 5</option>
<option value="Class 6">Class 6</option>
<option value="Class 7">Class 7</option>
<option value="Class 8">Class 8</option>
<option value="Form 1">Form 1</option>
<option value="Form 2">Form 2</option>
<option value="Form 3">Form 3</option>
<option value="Form 4">Form 4</option>
</select>

<label for="exam-subject">Subject</label>
<select id="exam-subject">
<option>Mathematics</option>
<option>English</option>
<option>Kiswahili</option>
<option>Science</option>
<option>Integrated Science</option>
<option>Biology</option>
<option>Chemistry</option>
<option>Physics</option>
<option>History</option>
<option>Geography</option>
<option>CRE</option>
<option>Business Studies</option>
<option>Computer Studies</option>
</select>

<button id="exam-start">Start examination</button>
</div>

<div class="exam-panel" id="exam-paper" hidden>
<h3 id="exam-heading">Examination paper</h3>
<p id="exam-instructions">Select one answer for each question.</p>
<form id="exam-form">
<div id="exam-questions"></div>
<button type="submit">Submit answers and mark</button>
</form>
</div>

<div class="exam-panel" id="exam-results" hidden>
<h3>Examination results</h3>
<p class="score" id="exam-score"></p>
<p id="exam-comment"></p>
<div id="exam-review"></div>
<button id="exam-retry">Try again</button>
</div>

<div class="exam-panel">
<h3>My examination history</h3>
<p id="exam-history">No examination attempted yet.</p>
</div>

<script>
(()=>{
const root=document.getElementById("elimuplex-exams");
const $=id=>root.querySelector("#"+id);

const bank=[
{curriculum:"CBC",grade:"Grade 7",subject:"Integrated Science",q:"Which part of a plant cell contains chlorophyll?",o:["Nucleus","Chloroplast","Cell membrane","Cytoplasm"],a:1,why:"Chloroplasts contain chlorophyll, which absorbs light energy for photosynthesis."},
{curriculum:"CBC",grade:"Grade 7",subject:"Integrated Science",q:"Which instrument measures temperature?",o:["Thermometer","Rain gauge","Barometer","Wind vane"],a:0,why:"A thermometer measures temperature."},
{curriculum:"CBC",grade:"Grade 7",subject:"Mathematics",q:"Calculate 25% of 200.",o:["25","40","50","75"],a:2,why:"25/100 × 200 = 50."},
{curriculum:"CBC",grade:"Grade 7",subject:"Mathematics",q:"What is 12 × 8?",o:["86","96","108","88"],a:1,why:"12 multiplied by 8 equals 96."},
{curriculum:"CBC",grade:"Grade 7",subject:"English",q:"Which word is a noun?",o:["Quickly","Beautiful","Teacher","Run"],a:2,why:"Teacher names a person, so it is a noun."},
{curriculum:"CBC",grade:"Grade 7",subject:"Social Studies",q:"Which direction is opposite east?",o:["North","West","South","North-east"],a:1,why:"West is opposite east."},
{curriculum:"CBC",grade:"Grade 8",subject:"Mathematics",q:"Solve: 5x = 40.",o:["5","6","7","8"],a:3,why:"Divide both sides by 5. x = 8."},
{curriculum:"CBC",grade:"Grade 8",subject:"Integrated Science",q:"Which gas is required for ordinary combustion?",o:["Nitrogen","Oxygen","Carbon dioxide","Hydrogen"],a:1,why:"Oxygen supports ordinary combustion."},
{curriculum:"CBC",grade:"Grade 9",subject:"Mathematics",q:"Find the value of 3² + 4².",o:["12","25","49","14"],a:1,why:"9 + 16 = 25."},
{curriculum:"CBC",grade:"Grade 9",subject:"English",q:"Which sentence is in the past tense?",o:["She walks home.","She is walking home.","She walked home.","She will walk home."],a:2,why:"Walked is the past tense of walk."},
{curriculum:"CBC",grade:"Grade 10",subject:"Mathematics",q:"If f(x)=2x+3, find f(4).",o:["8","10","11","14"],a:2,why:"2(4)+3 = 11."},
{curriculum:"CBC",grade:"Grade 10",subject:"Biology",q:"Which organelle is associated with aerobic respiration?",o:["Mitochondrion","Ribosome","Cell wall","Vacuole"],a:0,why:"Mitochondria are major sites of aerobic respiration."},
{curriculum:"CBC",grade:"Grade 11",subject:"Physics",q:"What is the SI unit of force?",o:["Joule","Newton","Watt","Pascal"],a:1,why:"Force is measured in newtons (N)."},
{curriculum:"CBC",grade:"Grade 12",subject:"Chemistry",q:"What is the atomic number of an element?",o:["Number of neutrons","Number of protons","Number of shells","Number of compounds"],a:1,why:"Atomic number is the number of protons in an atom."},

{curriculum:"844",grade:"Class 4",subject:"Mathematics",q:"What is 125 + 75?",o:["175","190","200","225"],a:2,why:"125 + 75 = 200."},
{curriculum:"844",grade:"Class 5",subject:"Mathematics",q:"What is 1/2 + 1/4?",o:["2/6","3/4","1/6","1/2"],a:1,why:"1/2 = 2/4, so 2/4 + 1/4 = 3/4."},
{curriculum:"844",grade:"Class 6",subject:"Science",q:"Which organ pumps blood around the body?",o:["Lungs","Kidney","Heart","Stomach"],a:2,why:"The heart pumps blood around the body."},
{curriculum:"844",grade:"Class 7",subject:"Science",q:"Which nutrient mainly supports growth and tissue repair?",o:["Protein","Water","Fibre","Salt"],a:0,why:"Proteins support growth and repair of body tissues."},
{curriculum:"844",grade:"Class 8",subject:"Mathematics",q:"Find 10% of 500.",o:["5","10","50","100"],a:2,why:"10/100 × 500 = 50."},
{curriculum:"844",grade:"Form 1",subject:"Biology",q:"What is the basic unit of life?",o:["Tissue","Organ","Cell","System"],a:2,why:"The cell is the basic structural and functional unit of life."},
{curriculum:"844",grade:"Form 2",subject:"Chemistry",q:"A solution with pH 7 is generally:",o:["Acidic","Neutral","Alkaline","Corrosive"],a:1,why:"At ordinary reference conditions, pH 7 is neutral."},
{curriculum:"844",grade:"Form 3",subject:"Physics",q:"What is the SI unit of electric current?",o:["Volt","Ohm","Ampere","Watt"],a:2,why:"Electric current is measured in amperes."},
{curriculum:"844",grade:"Form 4",subject:"Mathematics",q:"Solve x² - 5x + 6 = 0.",o:["x=1 or 6","x=2 or 3","x=−2 or −3","x=0 or 5"],a:1,why:"(x−2)(x−3)=0, so x=2 or x=3."}
];

let current=[];
let submitted=false;

function getHistory(){
try{return JSON.parse(localStorage.getItem("elimuplexExamHistory")||"[]")}
catch(e){return []}
}

function saveHistory(item){
const history=getHistory();
history.unshift(item);
localStorage.setItem("elimuplexExamHistory",JSON.stringify(history.slice(0,20)));
showHistory();
}

function showHistory(){
const history=getHistory();
$("exam-history").textContent=history.length?
history.map(x=>x.date+" — "+x.grade+" "+x.subject+": "+x.score+"/"+x.total).join(" | "):
"No examination attempted yet.";
}

function start(){
const curriculum=$("exam-curriculum").value;
const grade=$("exam-grade").value;
const subject=$("exam-subject").value;

current=bank.filter(x=>x.curriculum===curriculum&&x.grade===grade&&x.subject===subject);

if(!current.length){
alert("No sample questions are available for this selection yet. Try a different grade or subject.");
return;
}

submitted=false;
$("exam-paper").hidden=false;
$("exam-results").hidden=true;
$("exam-heading").textContent=grade+" — "+subject+" Examination";
$("exam-instructions").textContent=current.length+" sample questions. Select one answer for each question.";

const paper=$("exam-questions");
paper.replaceChildren();

current.forEach((item,index)=>{
const block=document.createElement("div");
block.className="question";
const title=document.createElement("h4");
title.textContent=(index+1)+". "+item.q;
block.appendChild(title);

item.o.forEach((option,i)=>{
const label=document.createElement("label");
label.className="option";
const radio=document.createElement("input");
radio.type="radio";
radio.name="question"+index;
radio.value=i;
label.appendChild(radio);
label.appendChild(document.createTextNode(option));
block.appendChild(label);
});
paper.appendChild(block);
});

$("exam-paper").scrollIntoView({behavior:"smooth"});
}

function mark(event){
event.preventDefault();
if(submitted)return;

let score=0;
const review=$("exam-review");
review.replaceChildren();

current.forEach((item,index)=>{
const selected=root.querySelector('input[name="question'+index+'"]:checked');
const chosen=selected?Number(selected.value):-1;
const correct=chosen===item.a;
if(correct)score++;

const box=document.createElement("div");
box.className="feedback "+(correct?"correct":"wrong");
const heading=document.createElement("strong");
heading.textContent="Question "+(index+1)+": "+(correct?"Correct":"Incorrect");
box.appendChild(heading);

const detail=document.createElement("p");
detail.textContent="Correct answer: "+item.o[item.a]+". "+item.why;
box.appendChild(detail);
review.appendChild(box);
});

const percent=Math.round(score/current.length*100);
$("exam-score").textContent=score+" / "+current.length+" ("+percent+"%)";
$("exam-comment").textContent=
percent>=80?"Excellent work! Keep practising.":
percent>=50?"Good effort. Review the explanations and try again.":
"Keep learning. Study the notes and attempt another practice test.";

$("exam-results").hidden=false;
$("exam-results").scrollIntoView({behavior:"smooth"});

saveHistory({
date:new Date().toLocaleDateString(),
grade:$("exam-grade").value,
subject:$("exam-subject").value,
score:score,
total:current.length
});

submitted=true;
}

$("exam-start").addEventListener("click",start);
$("exam-form").addEventListener("submit",mark);
$("exam-retry").addEventListener("click",start);
$("exam-curriculum").addEventListener("change",()=>{
const isCBC=$("exam-curriculum").value==="CBC";
$("exam-grade").value=isCBC?"Grade 7":"Form 1";
});
showHistory();
})();
</script>
</section>

<section id="elimuplex-teacher-exams" style="padding:25px;margin:25px auto;max-width:1100px;background:#f2f7ff;border-radius:18px;font-family:Arial,sans-serif;color:#17345f">
  <h2 style="color:#0756a6">ELIMUPLEX – Teacher Examination Manager</h2>
  <p>Create, save and manage your own examination questions.</p>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>Add a question</h3>
    <label>Curriculum</label>
    <select id="epTcurr" style="width:100%;padding:10px;margin:7px 0">
      <option>CBC</option><option>8-4-4</option>
    </select>
    <label>Grade / Class / Form</label>
    <select id="epTgrade" style="width:100%;padding:10px;margin:7px 0">
      <option>Play Group</option><option>PP1</option><option>PP2</option>
      <option>Grade 1</option><option>Grade 2</option><option>Grade 3</option>
      <option>Grade 4</option><option>Grade 5</option><option>Grade 6</option>
      <option>Grade 7</option><option>Grade 8</option><option>Grade 9</option>
      <option>Grade 10</option><option>Grade 11</option><option>Grade 12</option>
      <option>Class 1</option><option>Class 2</option><option>Class 3</option>
      <option>Class 4</option><option>Class 5</option><option>Class 6</option>
      <option>Class 7</option><option>Class 8</option>
      <option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option>
    </select>
    <label>Subject / Learning Area</label>
    <input id="epTsubject" placeholder="e.g. Mathematics, English, CRE" style="width:100%;box-sizing:border-box;padding:10px;margin:7px 0">
    <label>Question</label>
    <textarea id="epTquestion" placeholder="Type your examination question..." style="width:100%;box-sizing:border-box;padding:10px;margin:7px 0;min-height:85px"></textarea>
    <label>Option A</label><input id="epTA" style="width:100%;box-sizing:border-box;padding:9px;margin:5px 0">
    <label>Option B</label><input id="epTB" style="width:100%;box-sizing:border-box;padding:9px;margin:5px 0">
    <label>Option C</label><input id="epTC" style="width:100%;box-sizing:border-box;padding:9px;margin:5px 0">
    <label>Option D</label><input id="epTD" style="width:100%;box-sizing:border-box;padding:9px;margin:5px 0">
    <label>Correct answer</label>
    <select id="epTanswer" style="width:100%;padding:10px;margin:7px 0">
      <option value="A">Option A</option><option value="B">Option B</option>
      <option value="C">Option C</option><option value="D">Option D</option>
    </select>
    <label>Marks</label>
    <input id="epTmarks" type="number" min="1" value="1" style="width:100%;box-sizing:border-box;padding:10px;margin:7px 0">
    <button id="epTsave" style="background:#0756a6;color:white;border:0;padding:13px 22px;border-radius:8px;cursor:pointer;margin-top:12px">Save Question</button>
    <p id="epTmessage" role="status"></p>
  </div>

  <div style="background:white;padding:18px;border-radius:12px">
    <h3>Saved Questions</h3>
    <input id="epTsearch" placeholder="Search by subject, grade or question..." style="width:100%;box-sizing:border-box;padding:11px;margin-bottom:12px">
    <div id="epTlist"></div>
    <p id="epTtotal" style="font-weight:bold;color:#0756a6"></p>
  </div>
</section>

<script>
(function(){
  const key="elimuplexTeacherQuestionBank";
  let questions=[];
  try{questions=JSON.parse(localStorage.getItem(key)||"[]");}catch(e){questions=[];}
  if(!Array.isArray(questions))questions=[];

  const el=id=>document.getElementById(id);
  const save=()=>localStorage.setItem(key,JSON.stringify(questions));

  function render(){
    const list=el("epTlist");
    list.replaceChildren();
    const term=el("epTsearch").value.toLowerCase();
    const filtered=questions.filter(q=>
      [q.curriculum,q.grade,q.subject,q.question].join(" ").toLowerCase().includes(term)
    );
    filtered.forEach(q=>{
      const card=document.createElement("div");
      card.style.cssText="border:1px solid #d6e4f5;padding:13px;border-radius:10px;margin:10px 0";
      const heading=document.createElement("strong");
      heading.textContent=q.subject+" – "+q.grade+" ("+q.curriculum+")";
      card.appendChild(heading);
      const question=document.createElement("p");
      question.textContent=q.question;
      card.appendChild(question);
      ["A","B","C","D"].forEach(letter=>{
        const p=document.createElement("p");
        p.textContent=letter+". "+q.options[letter];
        card.appendChild(p);
      });
      const answer=document.createElement("p");
      answer.textContent="Correct answer: "+q.answer+" | Marks: "+q.marks;
      answer.style.color="#087443";
      card.appendChild(answer);
      const del=document.createElement("button");
      del.textContent="Delete question";
      del.style.cssText="background:#b42318;color:white;padding:9px;border:0;border-radius:6px;cursor:pointer";
      del.addEventListener("click",()=>{
        if(confirm("Delete this question?")){
          questions=questions.filter(item=>item.id!==q.id);
          save();render();
        }
      });
      card.appendChild(del);
      list.appendChild(card);
    });
    el("epTtotal").textContent="Showing "+filtered.length+" of "+questions.length+" saved questions";
    if(!filtered.length)list.textContent="No matching questions found.";
  }

  el("epTsave").addEventListener("click",()=>{
    const subject=el("epTsubject").value.trim();
    const question=el("epTquestion").value.trim();
    const options={A:el("epTA").value.trim(),B:el("epTB").value.trim(),C:el("epTC").value.trim(),D:el("epTD").value.trim()};
    const marks=Number(el("epTmarks").value);
    if(!subject||!question||Object.values(options).some(v=>!v)||!Number.isInteger(marks)||marks<1){
      el("epTmessage").textContent="Please complete every field and enter valid marks.";
      return;
    }
    questions.push({
      id:Date.now().toString()+"-"+Math.random().toString(36).slice(2),
      curriculum:el("epTcurr").value,
      grade:el("epTgrade").value,
      subject,question,options,
      answer:el("epTanswer").value,marks
    });
    try{
      save();
      el("epTmessage").textContent="Question saved successfully!";
      ["epTsubject","epTquestion","epTA","epTB","epTC","epTD"].forEach(id=>el(id).value="");
      el("epTmarks").value="1";
      render();
    }catch(e){
      questions.pop();
      el("epTmessage").textContent="Unable to save. Your browser storage may be full.";
    }
  });

  el("epTsearch").addEventListener("input",render);
  render();
})();
</script>

<section id="elimuplex-learner-exams" style="max-width:1100px;margin:25px auto;padding:24px;background:#f2f7ff;border-radius:18px;font-family:Arial,sans-serif;color:#17345f">
  <h2 style="color:#0756a6">ELIMUPLEX – Learner Examination Portal</h2>
  <p>Choose your class and subject, then attempt your examination.</p>

  <div style="background:white;padding:18px;border-radius:12px">
    <label>Curriculum</label>
    <select id="epLcurr" style="width:100%;padding:11px;margin:7px 0">
      <option>CBC</option><option>8-4-4</option>
    </select>

    <label>Grade / Class / Form</label>
    <select id="epLgrade" style="width:100%;padding:11px;margin:7px 0">
      <option>Play Group</option><option>PP1</option><option>PP2</option>
      <option>Grade 1</option><option>Grade 2</option><option>Grade 3</option>
      <option>Grade 4</option><option>Grade 5</option><option>Grade 6</option>
      <option>Grade 7</option><option>Grade 8</option><option>Grade 9</option>
      <option>Grade 10</option><option>Grade 11</option><option>Grade 12</option>
      <option>Class 1</option><option>Class 2</option><option>Class 3</option>
      <option>Class 4</option><option>Class 5</option><option>Class 6</option>
      <option>Class 7</option><option>Class 8</option>
      <option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option>
    </select>

    <label>Subject</label>
    <input id="epLsubject" placeholder="Enter subject exactly as saved by teacher" style="width:100%;box-sizing:border-box;padding:11px;margin:7px 0">

    <button id="epLstart" style="background:#0756a6;color:white;border:0;padding:12px 20px;border-radius:8px;cursor:pointer;margin-top:10px">Find Examination</button>
    <p id="epLmessage" role="status"></p>
  </div>

  <div id="epLpaper" style="margin-top:18px"></div>
  <div id="epLresult" style="margin-top:18px"></div>
</section>

<script>
(function(){
  const bankKey="elimuplexTeacherQuestionBank";
  const el=id=>document.getElementById(id);
  let paper=[],submitted=false;

  function add(parent,tag,text){
    const node=document.createElement(tag);
    node.textContent=text;
    parent.appendChild(node);
    return node;
  }

  el("epLstart").addEventListener("click",()=>{
    el("epLpaper").replaceChildren();
    el("epLresult").replaceChildren();
    submitted=false;

    let bank=[];
    try{bank=JSON.parse(localStorage.getItem(bankKey)||"[]");}
    catch(e){bank=[];}

    if(!Array.isArray(bank))bank=[];

    const curriculum=el("epLcurr").value;
    const grade=el("epLgrade").value;
    const subject=el("epLsubject").value.trim().toLowerCase();

    if(!subject){
      el("epLmessage").textContent="Please enter your subject.";
      return;
    }

    paper=bank.filter(q=>
      q.curriculum===curriculum &&
      q.grade===grade &&
      (q.subject||"").trim().toLowerCase()===subject
    );

    if(!paper.length){
      el("epLmessage").textContent="No examination found. Ask your teacher to add questions for this class and subject.";
      return;
    }

    el("epLmessage").textContent=paper.length+" questions found.";
    const area=el("epLpaper");
    add(area,"h3","Your Examination");

    paper.forEach((q,index)=>{
      const card=document.createElement("div");
      card.style.cssText="background:white;border:1px solid #d6e4f5;padding:16px;border-radius:12px;margin:12px 0";
      add(card,"h4","Question "+(index+1)+" ("+q.marks+" marks)");
      add(card,"p",q.question);

      ["A","B","C","D"].forEach(letter=>{
        const label=document.createElement("label");
        label.style.cssText="display:block;padding:8px;cursor:pointer";
        const radio=document.createElement("input");
        radio.type="radio";
        radio.name="epLanswer"+index;
        radio.value=letter;
        radio.style.marginRight="9px";
        label.appendChild(radio);
        label.appendChild(document.createTextNode(letter+". "+q.options[letter]));
        card.appendChild(label);
      });
      area.appendChild(card);
    });

    const submit=document.createElement("button");
    submit.textContent="Submit Examination";
    submit.style.cssText="background:#087443;color:white;padding:13px 22px;border:0;border-radius:8px;cursor:pointer";
    submit.addEventListener("click",markPaper);
    area.appendChild(submit);
  });

  function markPaper(){
    if(submitted)return;
    if(!confirm("Are you ready to submit your examination?"))return;

    submitted=true;
    let score=0,total=0;
    const result=el("epLresult");
    result.replaceChildren();

    paper.forEach((q,index)=>{
      const chosen=document.querySelector('input[name="epLanswer'+index+'"]:checked');
      const answer=chosen?chosen.value:"";
      const correct=answer===q.answer;
      const marks=Number(q.marks)||1;
      total+=marks;
      if(correct)score+=marks;

      const card=document.createElement("div");
      card.style.cssText="background:white;border:1px solid #d6e4f5;padding:14px;border-radius:10px;margin:10px 0";
      add(card,"strong","Question "+(index+1));
      add(card,"p",correct?"Correct answer!":"Incorrect or unanswered.");
      add(card,"p","Your answer: "+(answer||"Not answered"));
      add(card,"p","Correct answer: "+q.answer+" – "+q.options[q.answer]);
      add(card,"p","Marks awarded: "+(correct?marks:0)+" / "+marks);
      result.appendChild(card);
    });

    const percent=total?Math.round(score/total*100):0;
    const summary=document.createElement("div");
    summary.style.cssText="background:#e1efff;padding:18px;border-radius:12px;margin-bottom:15px";
    add(summary,"h2","Your Examination Results");
    add(summary,"h3","Score: "+score+" / "+total);
    add(summary,"h3","Percentage: "+percent+"%");
    add(summary,"p",percent>=80?"Excellent work!":percent>=50?"Good effort. Keep practising.":"Keep studying and try again.");
    result.prepend(summary);

    try{
      const key="elimuplexLearnerResults";
      let history=JSON.parse(localStorage.getItem(key)||"[]");
      if(!Array.isArray(history))history=[];
      history.unshift({
        date:new Date().toLocaleString(),
        curriculum:el("epLcurr").value,
        grade:el("epLgrade").value,
        subject:el("epLsubject").value.trim(),
        score,total,percentage:percent
      });
      localStorage.setItem(key,JSON.stringify(history.slice(0,50)));
    }catch(e){}
    el("epLmessage").textContent="Examination submitted. Review your answers below.";
    el("epLpaper").replaceChildren();
  }
})();
</script>

<section id="elimuplex-admin" style="max-width:1150px;margin:25px auto;padding:24px;background:#f2f7ff;border-radius:18px;font-family:Arial,sans-serif;color:#17345f">
  <h2 style="color:#0756a6">ELIMUPLEX – School Administrator Dashboard</h2>
  <p>Manage your school's basic records and monitor examination performance.</p>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>School information</h3>
    <input id="epaSchool" placeholder="School name" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <input id="epaCode" placeholder="School code (optional)" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <input id="epaCounty" placeholder="County" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <button id="epaSaveSchool" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Save school details</button>
    <p id="epaSchoolMessage" role="status"></p>
  </div>

  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:12px;margin-bottom:18px">
    <div style="background:white;padding:17px;border-radius:12px"><small>Teachers</small><h2 id="epaTeacherCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Learners</small><h2 id="epaLearnerCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Exam attempts</small><h2 id="epaExamCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Average score</small><h2 id="epaAverage">0%</h2></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>Register a teacher</h3>
    <input id="epaTeacherName" placeholder="Teacher's full name" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaTeacherTsc" placeholder="TSC number (optional)" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaTeacherSubject" placeholder="Teaching subjects" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <button id="epaAddTeacher" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Add teacher</button>
    <div id="epaTeacherList"></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>Register a learner</h3>
    <input id="epaLearnerName" placeholder="Learner's full name" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaAdmission" placeholder="Admission number" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <select id="epaLearnerGrade" style="width:100%;padding:11px;margin:6px 0">
      <option>Play Group</option><option>PP1</option><option>PP2</option>
      <option>Grade 1</option><option>Grade 2</option><option>Grade 3</option>
      <option>Grade 4</option><option>Grade 5</option><option>Grade 6</option>
      <option>Grade 7</option><option>Grade 8</option><option>Grade 9</option>
      <option>Grade 10</option><option>Grade 11</option><option>Grade 12</option>
      <option>Class 1</option><option>Class 2</option><option>Class 3</option>
      <option>Class 4</option><option>Class 5</option><option>Class 6</option>
      <option>Class 7</option><option>Class 8</option>
      <option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option>
    </select>
    <button id="epaAddLearner" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Register learner</button>
    <div id="epaLearnerList"></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px">
    <h3>Examination performance records</h3>
    <button id="epaRefresh" style="background:#0756a6;color:white;padding:10px 16px;border:0;border-radius:7px">Refresh records</button>
    <button id="epaExport" style="background:#087443;color:white;padding:10px 16px;border:0;border-radius:7px">Download results CSV</button>
    <div id="epaResults" style="overflow-x:auto;margin-top:15px"></div>
  </div>
  <p style="font-size:12px;color:#64748b">Demonstration dashboard: records are stored in this browser only. Do not enter sensitive personal information into this demo.</p>
</section>

<script>
(function(){
  const $=id=>document.getElementById(id);
  const keys={
    school:"elimuplexSchoolDetails",
    teachers:"elimuplexTeachers",
    learners:"elimuplexLearners",
    results:"elimuplexLearnerResults"
  };
  function read(key){
    try{
      const value=JSON.parse(localStorage.getItem(key)||"[]");
      return Array.isArray(value)?value:[];
    }catch(e){return [];}
  }
  function write(key,value){
    localStorage.setItem(key,JSON.stringify(value));
  }
  function safe(tag,value,parent){
    const node=document.createElement(tag);
    node.textContent=value;
    parent.appendChild(node);
    return node;
  }
  function button(parent,label,action){
    const b=safe("button",label,parent);
    b.style.cssText="padding:7px 11px;margin:5px;border:0;border-radius:6px;background:#b42318;color:white;cursor:pointer";
    b.addEventListener("click",action);
    return b;
  }
  function loadSchool(){
    let s={};
    try{s=JSON.parse(localStorage.getItem(keys.school)||"{}")||{};}catch(e){}
    $("epaSchool").value=s.name||"";
    $("epaCode").value=s.code||"";
    $("epaCounty").value=s.county||"";
  }
  function render(){
    const teachers=read(keys.teachers);
    const learners=read(keys.learners);
    const results=read(keys.results);
    $("epaTeacherCount").textContent=teachers.length;
    $("epaLearnerCount").textContent=learners.length;
    $("epaExamCount").textContent=results.length;
    const average=results.length?
      Math.round(results.reduce((sum,r)=>sum+Number(r.percentage||0),0)/results.length):0;
    $("epaAverage").textContent=average+"%";

    const tl=$("epaTeacherList");
    tl.replaceChildren();
    teachers.forEach(t=>{
      const row=document.createElement("div");
      row.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      safe("span",t.name+" – "+t.subject,row);
      button(row,"Delete",()=>{
        if(confirm("Delete this teacher record?")){
          write(keys.teachers,teachers.filter(x=>x.id!==t.id));render();
        }
      });
      tl.appendChild(row);
    });

    const ll=$("epaLearnerList");
    ll.replaceChildren();
    learners.forEach(l=>{
      const row=document.createElement("div");
      row.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      safe("span",l.name+" – "+l.grade+" – "+l.admission,row);
      button(row,"Delete",()=>{
        if(confirm("Delete this learner record?")){
          write(keys.learners,learners.filter(x=>x.id!==l.id));render();
        }
      });
      ll.appendChild(row);
    });

    const area=$("epaResults");
    area.replaceChildren();
    const table=document.createElement("table");
    table.style.cssText="width:100%;border-collapse:collapse;text-align:left";
    const head=document.createElement("tr");
    ["Date","Curriculum","Grade","Subject","Score","Percentage"].forEach(x=>{
      const th=safe("th",x,head);
      th.style.cssText="padding:9px;border-bottom:2px solid #0756a6";
    });
    table.appendChild(head);
    results.forEach(r=>{
      const tr=document.createElement("tr");
      [r.date,r.curriculum,r.grade,r.subject,r.score+"/"+r.total,r.percentage+"%"].forEach(x=>{
        const td=safe("td",String(x??""),tr);
        td.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      });
      table.appendChild(tr);
    });
    area.appendChild(table);
    if(!results.length)safe("p","No examination attempts have been recorded in this browser.",area);
  }

  $("epaSaveSchool").addEventListener("click",()=>{
    try{
      write(keys.school,{
        name:$("epaSchool").value.trim(),
        code:$("epaCode").value.trim(),
        county:$("epaCounty").value.trim()
      });
      $("epaSchoolMessage").textContent="School details saved.";
    }catch(e){$("epaSchoolMessage").textContent="Unable to save details.";}
  });

  $("epaAddTeacher").addEventListener("click",()=>{
    const name=$("epaTeacherName").value.trim();
    const subject=$("epaTeacherSubject").value.trim();
    if(!name||!subject){alert("Enter the teacher's name and subjects.");return;}
    const records=read(keys.teachers);
    records.push({
      id:Date.now().toString()+Math.random(),
      name,subject,tsc:$("epaTeacherTsc").value.trim()
    });
    try{
      write(keys.teachers,records);
      $("epaTeacherName").value="";
      $("epaTeacherSubject").value="";
      $("epaTeacherTsc").value="";
      render();
    }catch(e){alert("Unable to save teacher record.");}
  });

  $("epaAddLearner").addEventListener("click",()=>{
    const name=$("epaLearnerName").value.trim();
    const admission=$("epaAdmission").value.trim();
    if(!name||!admission){alert("Enter the learner's name and admission number.");return;}
    const records=read(keys.learners);
    if(records.some(x=>x.admission.toLowerCase()===admission.toLowerCase())){
      alert("That admission number already exists.");return;
    }
    records.push({
      id:Date.now().toString()+Math.random(),
      name,admission,grade:$("epaLearnerGrade").value
    });
    try{
      write(keys.learners,records);
      $("epaLearnerName").value="";
      $("epaAdmission").value="";
      render();
    }catch(e){alert("Unable to save learner record.");}
  });

  $("epaRefresh").addEventListener("click",render);
  $("epaExport").addEventListener("click",()=>{
    const results=read(keys.results);
    if(!results.length){alert("There are no results to export.");return;}
    const fields=["date","curriculum","grade","subject","score","total","percentage"];
    const quote=value=>'"'+String(value??"").replace(/"/g,'""')+'"';
    const csv=[fields.join(","),...results.map(r=>fields.map(f=>quote(r[f])).join(","))].join("\r\n");
    const blob=new Blob([csv],{type:"text/csv;charset=utf-8"});
    const url=URL.createObjectURL(blob);
    const a=document.createElement("a");
    a.href=url;a.download="elimuplex-examination-results.csv";
    a.click();URL.revokeObjectURL(url);
  });

  loadSchool();
  render();
})();
</script>

<section id="elimuplex-admin" style="max-width:1150px;margin:25px auto;padding:24px;background:#f2f7ff;border-radius:18px;font-family:Arial,sans-serif;color:#17345f">
  <h2 style="color:#0756a6">ELIMUPLEX – School Administrator Dashboard</h2>
  <p>Manage your school's basic records and monitor examination performance.</p>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>School information</h3>
    <input id="epaSchool" placeholder="School name" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <input id="epaCode" placeholder="School code (optional)" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <input id="epaCounty" placeholder="County" style="width:100%;box-sizing:border-box;padding:11px;margin:6px 0">
    <button id="epaSaveSchool" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Save school details</button>
    <p id="epaSchoolMessage" role="status"></p>
  </div>

  <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:12px;margin-bottom:18px">
    <div style="background:white;padding:17px;border-radius:12px"><small>Teachers</small><h2 id="epaTeacherCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Learners</small><h2 id="epaLearnerCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Exam attempts</small><h2 id="epaExamCount">0</h2></div>
    <div style="background:white;padding:17px;border-radius:12px"><small>Average score</small><h2 id="epaAverage">0%</h2></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>Register a teacher</h3>
    <input id="epaTeacherName" placeholder="Teacher's full name" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaTeacherTsc" placeholder="TSC number (optional)" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaTeacherSubject" placeholder="Teaching subjects" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <button id="epaAddTeacher" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Add teacher</button>
    <div id="epaTeacherList"></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px;margin-bottom:18px">
    <h3>Register a learner</h3>
    <input id="epaLearnerName" placeholder="Learner's full name" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <input id="epaAdmission" placeholder="Admission number" style="width:100%;box-sizing:border-box;padding:10px;margin:6px 0">
    <select id="epaLearnerGrade" style="width:100%;padding:11px;margin:6px 0">
      <option>Play Group</option><option>PP1</option><option>PP2</option>
      <option>Grade 1</option><option>Grade 2</option><option>Grade 3</option>
      <option>Grade 4</option><option>Grade 5</option><option>Grade 6</option>
      <option>Grade 7</option><option>Grade 8</option><option>Grade 9</option>
      <option>Grade 10</option><option>Grade 11</option><option>Grade 12</option>
      <option>Class 1</option><option>Class 2</option><option>Class 3</option>
      <option>Class 4</option><option>Class 5</option><option>Class 6</option>
      <option>Class 7</option><option>Class 8</option>
      <option>Form 1</option><option>Form 2</option><option>Form 3</option><option>Form 4</option>
    </select>
    <button id="epaAddLearner" style="background:#0756a6;color:white;padding:11px 18px;border:0;border-radius:7px">Register learner</button>
    <div id="epaLearnerList"></div>
  </div>

  <div style="background:white;padding:18px;border-radius:12px">
    <h3>Examination performance records</h3>
    <button id="epaRefresh" style="background:#0756a6;color:white;padding:10px 16px;border:0;border-radius:7px">Refresh records</button>
    <button id="epaExport" style="background:#087443;color:white;padding:10px 16px;border:0;border-radius:7px">Download results CSV</button>
    <div id="epaResults" style="overflow-x:auto;margin-top:15px"></div>
  </div>
  <p style="font-size:12px;color:#64748b">Demonstration dashboard: records are stored in this browser only. Do not enter sensitive personal information into this demo.</p>
</section>

<script>
(function(){
  const $=id=>document.getElementById(id);
  const keys={
    school:"elimuplexSchoolDetails",
    teachers:"elimuplexTeachers",
    learners:"elimuplexLearners",
    results:"elimuplexLearnerResults"
  };
  function read(key){
    try{
      const value=JSON.parse(localStorage.getItem(key)||"[]");
      return Array.isArray(value)?value:[];
    }catch(e){return [];}
  }
  function write(key,value){
    localStorage.setItem(key,JSON.stringify(value));
  }
  function safe(tag,value,parent){
    const node=document.createElement(tag);
    node.textContent=value;
    parent.appendChild(node);
    return node;
  }
  function button(parent,label,action){
    const b=safe("button",label,parent);
    b.style.cssText="padding:7px 11px;margin:5px;border:0;border-radius:6px;background:#b42318;color:white;cursor:pointer";
    b.addEventListener("click",action);
    return b;
  }
  function loadSchool(){
    let s={};
    try{s=JSON.parse(localStorage.getItem(keys.school)||"{}")||{};}catch(e){}
    $("epaSchool").value=s.name||"";
    $("epaCode").value=s.code||"";
    $("epaCounty").value=s.county||"";
  }
  function render(){
    const teachers=read(keys.teachers);
    const learners=read(keys.learners);
    const results=read(keys.results);
    $("epaTeacherCount").textContent=teachers.length;
    $("epaLearnerCount").textContent=learners.length;
    $("epaExamCount").textContent=results.length;
    const average=results.length?
      Math.round(results.reduce((sum,r)=>sum+Number(r.percentage||0),0)/results.length):0;
    $("epaAverage").textContent=average+"%";

    const tl=$("epaTeacherList");
    tl.replaceChildren();
    teachers.forEach(t=>{
      const row=document.createElement("div");
      row.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      safe("span",t.name+" – "+t.subject,row);
      button(row,"Delete",()=>{
        if(confirm("Delete this teacher record?")){
          write(keys.teachers,teachers.filter(x=>x.id!==t.id));render();
        }
      });
      tl.appendChild(row);
    });

    const ll=$("epaLearnerList");
    ll.replaceChildren();
    learners.forEach(l=>{
      const row=document.createElement("div");
      row.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      safe("span",l.name+" – "+l.grade+" – "+l.admission,row);
      button(row,"Delete",()=>{
        if(confirm("Delete this learner record?")){
          write(keys.learners,learners.filter(x=>x.id!==l.id));render();
        }
      });
      ll.appendChild(row);
    });

    const area=$("epaResults");
    area.replaceChildren();
    const table=document.createElement("table");
    table.style.cssText="width:100%;border-collapse:collapse;text-align:left";
    const head=document.createElement("tr");
    ["Date","Curriculum","Grade","Subject","Score","Percentage"].forEach(x=>{
      const th=safe("th",x,head);
      th.style.cssText="padding:9px;border-bottom:2px solid #0756a6";
    });
    table.appendChild(head);
    results.forEach(r=>{
      const tr=document.createElement("tr");
      [r.date,r.curriculum,r.grade,r.subject,r.score+"/"+r.total,r.percentage+"%"].forEach(x=>{
        const td=safe("td",String(x??""),tr);
        td.style.cssText="padding:9px;border-bottom:1px solid #ddd";
      });
      table.appendChild(tr);
    });
    area.appendChild(table);
    if(!results.length)safe("p","No examination attempts have been recorded in this browser.",area);
  }

  $("epaSaveSchool").addEventListener("click",()=>{
    try{
      write(keys.school,{
        name:$("epaSchool").value.trim(),
        code:$("epaCode").value.trim(),
        county:$("epaCounty").value.trim()
      });
      $("epaSchoolMessage").textContent="School details saved.";
    }catch(e){$("epaSchoolMessage").textContent="Unable to save details.";}
  });

  $("epaAddTeacher").addEventListener("click",()=>{
    const name=$("epaTeacherName").value.trim();
    const subject=$("epaTeacherSubject").value.trim();
    if(!name||!subject){alert("Enter the teacher's name and subjects.");return;}
    const records=read(keys.teachers);
    records.push({
      id:Date.now().toString()+Math.random(),
      name,subject,tsc:$("epaTeacherTsc").value.trim()
    });
    try{
      write(keys.teachers,records);
      $("epaTeacherName").value="";
      $("epaTeacherSubject").value="";
      $("epaTeacherTsc").value="";
      render();
    }catch(e){alert("Unable to save teacher record.");}
  });

  $("epaAddLearner").addEventListener("click",()=>{
    const name=$("epaLearnerName").value.trim();
    const admission=$("epaAdmission").value.trim();
    if(!name||!admission){alert("Enter the learner's name and admission number.");return;}
    const records=read(keys.learners);
    if(records.some(x=>x.admission.toLowerCase()===admission.toLowerCase())){
      alert("That admission number already exists.");return;
    }
    records.push({
      id:Date.now().toString()+Math.random(),
      name,admission,grade:$("epaLearnerGrade").value
    });
    try{
      write(keys.learners,records);
      $("epaLearnerName").value="";
      $("epaAdmission").value="";
      render();
    }catch(e){alert("Unable to save learner record.");}
  });

  $("epaRefresh").addEventListener("click",render);
  $("epaExport").addEventListener("click",()=>{
    const results=read(keys.results);
    if(!results.length){alert("There are no results to export.");return;}
    const fields=["date","curriculum","grade","subject","score","total","percentage"];
    const quote=value=>'"'+String(value??"").replace(/"/g,'""')+'"';
    const csv=[fields.join(","),...results.map(r=>fields.map(f=>quote(r[f])).join(","))].join("\r\n");
    const blob=new Blob([csv],{type:"text/csv;charset=utf-8"});
    const url=URL.createObjectURL(blob);
    const a=document.createElement("a");
    a.href=url;a.download="elimuplex-examination-results.csv";
    a.click();URL.revokeObjectURL(url);
  });

  loadSchool();
  render();
})();
</script>

</body>
</html>
