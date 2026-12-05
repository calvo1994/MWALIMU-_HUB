
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#103b70">
<meta name="description" content="ELIMUPLEX - Kenya's digital learning platform for CBC and 8-4-4 education.">
<title>ELIMUPLEX | Learn. Grow. Succeed.</title>

<style>
:root {
  --blue:#1259a7;
  --dark:#10345e;
  --light:#eaf3ff;
  --white:#ffffff;
  --text:#183653;
  --muted:#71839a;
  --border:#e2eaf3;
  --shadow:0 8px 28px rgba(20,65,110,.08);
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f5f8fc;color:var(--text)}
button,a{font:inherit}
a{text-decoration:none;color:inherit}
header{
 background:white;padding:15px 6%;display:flex;
 justify-content:space-between;align-items:center;
 border-bottom:1px solid var(--border);position:sticky;
 top:0;z-index:10;
}
.logo{font-size:25px;font-weight:800;color:var(--blue)}
.logo span{color:#36a4e8}
nav{display:flex;gap:22px;align-items:center}
nav a{font-size:14px;font-weight:600}
nav a:hover{color:var(--blue)}
.btn{
 border:0;background:var(--blue);color:white;
 padding:12px 19px;border-radius:9px;
 font-weight:bold;cursor:pointer;
}
.btn:hover{background:var(--dark)}
.menu{display:none;background:none;border:0;font-size:26px}
.hero{
 margin:25px 6%;padding:55px 7%;
 border-radius:20px;background:linear-gradient(120deg,#10345e,#176bc1);
 color:white;display:grid;grid-template-columns:1.5fr 1fr;
 align-items:center;gap:25px;
}
.hero h1{font-size:43px;line-height:1.15;margin-bottom:17px}
.hero p{line-height:1.8;color:#dceaff;margin-bottom:23px}
.hero .btn{background:white;color:var(--blue)}
.hero-visual{
 background:rgba(255,255,255,.12);padding:30px;
 border:1px solid rgba(255,255,255,.2);border-radius:18px;
 text-align:center;font-size:75px;
}
.container{padding:25px 6%}
.section-title{margin-bottom:20px}
.section-title h2{font-size:25px;margin-bottom:7px}
.section-title p{color:var(--muted);font-size:14px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.card{
 background:white;padding:23px;border:1px solid var(--border);
 border-radius:15px;box-shadow:var(--shadow);
}
.card .icon{font-size:34px;margin-bottom:14px}
.card h3{margin-bottom:9px;font-size:18px}
.card p{font-size:14px;color:var(--muted);line-height:1.6;margin-bottom:16px}
.card a{color:var(--blue);font-size:14px;font-weight:bold}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin:25px 0}
.stat{background:white;padding:20px;border-radius:12px;border:1px solid var(--border)}
.stat strong{font-size:25px;color:var(--blue);display:block;margin-bottom:7px}
.stat small{color:var(--muted)}
.panel{
 background:white;padding:25px;border:1px solid var(--border);
 border-radius:15px;max-width:650px;margin:20px auto;
}
input,select{
 width:100%;padding:13px;margin:8px 0 15px;
 border:1px solid var(--border);border-radius:8px;
 font-size:15px;background:white;
}
label{font-size:14px;font-weight:bold}
.hidden{display:none!important}
.notice{background:#eaf3ff;padding:15px;border-radius:9px;margin:15px 0;font-size:14px}
footer{background:var(--dark);color:white;padding:30px 6%;margin-top:45px}
footer p{color:#c8dcf3;font-size:13px;margin-top:10px}
@media(max-width:800px){
 nav{display:none;position:absolute;top:65px;left:0;width:100%;
 background:white;padding:20px;flex-direction:column;align-items:flex-start}
 nav.open{display:flex}
 .menu{display:block}
 .hero{grid-template-columns:1fr;padding:35px 25px}
 .hero h1{font-size:34px}
 .hero-visual{font-size:55px}
 .grid{grid-template-columns:1fr 1fr}
 .stats{grid-template-columns:1fr 1fr}
}
@media(max-width:480px){
 .grid{grid-template-columns:1fr}
 .hero h1{font-size:30px}
 header{padding:14px 5%}
}
</style>
</head>

<body>

<header>
 <a href="#" class="logo">ELIMU<span>PLEX</span></a>
 <button class="menu" onclick="toggleMenu()">☰</button>
 <nav id="navigation">
  <a href="#" onclick="showPage('home')">Home</a>
  <a href="#curriculum">Curriculum</a>
  <a href="#learning">Learning Areas</a>
  <a href="#about">About</a>
  <button class="btn" onclick="showPage('login')">Sign In</button>
 </nav>
</header>

<main id="homePage">
 <section class="hero">
  <div>
   <h1>Learn. Grow.<br>Succeed.</h1>
   <p>Welcome to ELIMUPLEX, your digital learning destination. Access educational resources, revision materials and learning support for Kenyan learners.</p>
   <button class="btn" onclick="showPage('curriculumPage')">Explore Learning</button>
  </div>
  <div class="hero-visual">🎓📚</div>
 </section>

 <section class="container">
  <div class="section-title">
   <h2>Welcome to ELIMUPLEX</h2>
   <p>Education made accessible, engaging and simple.</p>
  </div>
  <div class="stats">
   <div class="stat"><strong>CBC</strong><small>Competency Based Curriculum</small></div>
   <div class="stat"><strong>8-4-4</strong><small>Traditional curriculum resources</small></div>
   <div class="stat"><strong>24/7</strong><small>Learning access</small></div>
   <div class="stat"><strong>All</strong><small>Learners welcome</small></div>
  </div>
 </section>

 <section class="container" id="curriculum">
  <div class="section-title">
   <h2>Choose your curriculum</h2>
   <p>Start your learning journey.</p>
  </div>
  <div class="grid">
   <div class="card">
    <div class="icon">📘</div>
    <h3>CBC Curriculum</h3>
    <p>Access Competency Based Curriculum learning resources.</p>
    <a href="#" onclick="showPage('curriculumPage')">Explore CBC →</a>
   </div>
   <div class="card">
    <div class="icon">📗</div>
    <h3>8-4-4 Curriculum</h3>
    <p>Learning resources and revision support for 8-4-4 learners.</p>
    <a href="#" onclick="showPage('curriculumPage')">Explore 8-4-4 →</a>
   </div>
   <div class="card">
    <div class="icon">📝</div>
    <h3>Exams & Revision</h3>
    <p>Practice questions and prepare for your assessments.</p>
    <a href="#" onclick="showPage('curriculumPage')">Start revision →</a>
   </div>
  </div>
 </section>

 <section class="container" id="learning">
  <div class="section-title">
   <h2>Learning Areas</h2>
   <p>Explore key areas of learning.</p>
  </div>
  <div class="grid">
   <div class="card"><div class="icon">🔬</div><h3>Sciences</h3><p>Explore scientific knowledge and practical skills.</p></div>
   <div class="card"><div class="icon">🔢</div><h3>Mathematics</h3><p>Build numerical and problem-solving skills.</p></div>
   <div class="card"><div class="icon">🌍</div><h3>Social Studies</h3><p>Understand society, history and the environment.</p></div>
   <div class="card"><div class="icon">📖</div><h3>Languages</h3><p>Develop communication and literacy skills.</p></div>
   <div class="card"><div class="icon">💻</div><h3>Technology</h3><p>Develop digital and technological skills.</p></div>
   <div class="card"><div class="icon">🎨</div><h3>Creative Arts</h3><p>Discover creativity and artistic expression.</p></div>
  </div>
 </section>

 <section class="container" id="about">
  <div class="card">
   <h2>About ELIMUPLEX</h2>
   <p>ELIMUPLEX is a digital education platform designed to support Kenyan learners and teachers through accessible educational resources.</p>
  </div>
 </section>
</main>

<section id="curriculumPage" class="container hidden">
 <div class="section-title"><h2>Learning Centre</h2><p>Select your learning programme.</p></div>
 <div class="grid">
  <div class="card">
   <div class="icon">🎒</div><h3>Junior School</h3>
   <p>Grade 7, Grade 8 and Grade 9 learning resources.</p>
   <button class="btn" onclick="showGrades()">View Grades</button>
  </div>
  <div class="card">
   <div class="icon">📚</div><h3>8-4-4</h3>
   <p>Primary and secondary school learning resources.</p>
   <button class="btn" onclick="alert('8-4-4 resources are being developed.')">Explore</button>
  </div>
  <div class="card">
   <div class="icon">📝</div><h3>Revision</h3>
   <p>Prepare for assessments and examinations.</p>
   <button class="btn" onclick="alert('Revision resources are coming soon.')">Explore</button>
  </div>
 </div>
 <div id="grades" class="grid hidden" style="margin-top:25px">
  <div class="card"><h3>Grade 7</h3><p>Junior School</p><button class="btn" onclick="alert('Grade 7 materials will be added next.')">Open</button></div>
  <div class="card"><h3>Grade 8</h3><p>Junior School</p><button class="btn" onclick="alert('Grade 8 materials will be added next.')">Open</button></div>
  <div class="card"><h3>Grade 9</h3><p>Junior School</p><button class="btn" onclick="alert('Grade 9 materials will be added next.')">Open</button></div>
 </div>
 <button class="btn" onclick="showPage('home')" style="margin-top:25px">Back Home</button>
</section>

<section id="loginPage" class="container hidden">
 <div class="panel">
  <h2>Welcome Back</h2>
  <p style="color:#71839a;margin:10px 0 20px">Access your ELIMUPLEX learning account.</p>
  <form onsubmit="login(event)">
   <label>Email address</label>
   <input type="email" id="email" placeholder="Enter your email" required>
   <label>Password</label>
   <input type="password" id="password" placeholder="Enter password" required>
   <button class="btn" style="width:100%">Sign In</button>
  </form>
  <div class="notice">Account authentication will be connected in the next development stage. This demonstration does not create or verify accounts.</div>
  <button class="btn" onclick="showPage('home')">Back Home</button>
 </div>
</section>

<section id="dashboardPage" class="container hidden">
 <div class="section-title"><h2>Welcome to your dashboard</h2><p id="welcome"></p></div>
 <div class="grid">
  <div class="card"><div class="icon">📚</div><h3>My Learning</h3><p>Access learning resources.</p></div>
  <div class="card"><div class="icon">📝</div><h3>My Revision</h3><p>Prepare for examinations.</p></div>
  <div class="card"><div class="icon">📊</div><h3>My Progress</h3><p>Track your learning journey.</p></div>
 </div>
 <button class="btn" onclick="showPage('home')" style="margin-top:20px">Home</button>
</section>

<footer>
 <h2>ELIMUPLEX</h2>
 <p>Learn. Grow. Succeed.</p>
 <p>Supporting learners and teachers through digital education.</p>
 <p>© 2026 ELIMUPLEX. All rights reserved.</p>
</footer>

<script>
function toggleMenu(){
 document.getElementById('navigation').classList.toggle('open');
}
function showPage(page){
 ['homePage','curriculumPage','loginPage','dashboardPage'].forEach(id=>{
  document.getElementById(id).classList.add('hidden');
 });
 let target=page==='home'?'homePage':
 page==='login'?'loginPage':
 page==='curriculumPage'?'curriculumPage':'dashboardPage';
 document.getElementById(target).classList.remove('hidden');
 document.getElementById('navigation').classList.remove('open');
 window.scrollTo(0,0);
}
function showGrades(){
 document.getElementById('grades').classList.remove('hidden');
}
function login(event){
 event.preventDefault();
 alert('Sign-in is not connected yet. Secure account authentication will be added in a later stage.');
}
</script>

</body>
</html>
