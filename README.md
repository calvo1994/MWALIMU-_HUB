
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

</body>
</html>
