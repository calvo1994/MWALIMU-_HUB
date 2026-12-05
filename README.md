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
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#123b63">
<title>MWALIMU HUB | Kenyan Learning Resources</title>
<style>
:root{--navy:#123b63;--blue:#1769aa;--gold:#f4b942;--bg:#f3f6fa;--ink:#182536;--muted:#64748b;--white:#fff}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--ink);line-height:1.55}
header{background:linear-gradient(120deg,#102f50,#1769aa);color:white;padding:25px 16px}
.wrap{max-width:1100px;margin:auto;padding:0 15px}
.brand{display:flex;align-items:center;gap:12px}.logo{background:var(--gold);color:#102f50;font-weight:900;border-radius:12px;padding:10px 12px;font-size:22px}
h1{font-size:clamp(25px,5vw,38px);margin:0}header p{margin:7px 0 0;color:#e4effa}
nav{background:#0d2741;color:#fff;padding:10px 0}nav .wrap{display:flex;gap:9px;flex-wrap:wrap}
button,.btn{border:0;border-radius:8px;padding:10px 14px;background:var(--blue);color:#fff;font-weight:700;cursor:pointer}
nav button{background:#244765}button:hover{filter:brightness(1.1)}button.active{background:var(--gold);color:#172b40}
main{padding:20px 0 45px}.panel,.card,.lesson{background:white;border-radius:13px;padding:17px;box-shadow:0 2px 9px #102f5010;margin-bottom:15px}
.controls{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:11px}
label{display:block;font-weight:700;font-size:14px;margin-bottom:5px}
select,input{width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:8px;background:white;font-size:16px}
h2{color:var(--navy);margin:0 0 10px}h3{color:var(--navy);margin:0 0 7px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:13px}
.card{margin:0;border:1px solid #e5edf5}.card p{color:var(--muted);margin:5px 0 12px}
.tag{display:inline-block;background:#e8f2fc;color:#14558a;padding:3px 8px;border-radius:20px;font-size:12px;font-weight:700;margin:2px}
.lesson{border-left:5px solid var(--gold)}.lesson h3{margin-bottom:8px}.lesson ul{padding-left:22px}
.muted{color:var(--muted)}.hidden{display:none!important}.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
.secondary{background:#e7eef6;color:#173b5c}.notice{background:#fff7df;border-left:4px solid var(--gold);padding:12px;border-radius:8px;margin:12px 0}
footer{text-align:center;background:#102f50;color:#dbeafe;padding:20px}
small{color:var(--muted)}.empty{padding:25px;text-align:center;color:var(--muted)}
@media print{header,nav,.controls,.actions,footer,.no-print{display:none!important}body{background:white}.panel,.lesson{box-shadow:none;border:1px solid #ddd;break-inside:avoid}}
</style>
</head>
<body>
<header><div class="wrap">
  <div class="brand"><div class="logo">MH</div><div><h1>MWALIMU HUB</h1><p>Kenyan CBC and 8-4-4 learning resources</p></div></div>
  <p>Learn • Revise • Practise • Succeed</p>
</div></header>
<nav><div class="wrap">
  <button class="active" data-view="learn">Learning materials</button>
  <button data-view="revision">Revision questions</button>
  <button data-view="about">About the hub</button>
</div></nav>
<main class="wrap">
<section id="learnView">
  <div class="panel">
    <h2>Find learning materials</h2>
    <div class="controls">
      <div><label for="curriculum">Curriculum</label><select id="curriculum"><option value="CBC">CBC – Competency Based Curriculum</option><option value="844">8-4-4 Curriculum</option></select></div>
      <div><label for="level">Grade / Class</label><select id="level"></select></div>
      <div><label for="subject">Learning area / Subject</label><select id="subject"></select></div>
      <div><label for="search">Search notes</label><input id="search" type="search" placeholder="e.g. safety, fractions, environment"></div>
    </div>
  </div>
  <div id="subjectCards" class="grid"></div>
  <div id="lessonArea"></div>
</section>
<section id="revisionView" class="hidden">
  <div class="panel"><h2>Revision questions</h2><p class="muted">Choose a level and subject to practise. Answers are provided for self-checking.</p>
    <div class="controls">
      <div><label for="qLevel">Grade / Class</label><select id="qLevel"></select></div>
      <div><label for="qSubject">Learning area / Subject</label><select id="qSubject"></select></div>
    </div>
  </div>
  <div id="questionArea"></div>
</section>
<section id="aboutView" class="hidden">
 <div class="panel"><h2>About MWALIMU HUB</h2>
 <p>MWALIMU HUB is a learning-resource portal designed to help Kenyan learners, teachers and parents find notes and practise questions in one place.</p>
 <div class="notice"><b>Curriculum note:</b> Learning areas and subject names can differ by grade, pathway and curriculum revision. Teachers should confirm coverage against the current KICD curriculum designs and school scheme of work.</div>
 <p><b>Current version:</b> This is a starter resource library. It contains introductory notes and sample revision questions across the listed learning areas. It is not yet a complete textbook or an official KICD publication.</p>
 </div>
</section>
</main>
<footer>MWALIMU HUB • Supporting learning across Kenya</footer>
<script>
const juniorSubjects = [
"English","Kiswahili","Mathematics","Integrated Science","Health Education",
"Pre-Technical Studies","Social Studies","Christian Religious Education",
"Islamic Religious Education","Hindu Religious Education","Agriculture",
"Creative Arts","Sports and Physical Education","Life Skills Education",
"Computer Science","Business Studies"
];
const primarySubjects = ["English","Kiswahili","Mathematics","Science and Technology","Social Studies","Religious Education","Agriculture","Creative Arts","Physical and Health Education"];
const secondarySubjects = ["English","Kiswahili","Mathematics","Biology","Chemistry","Physics","History and Government","Geography","Christian Religious Education","Islamic Religious Education","Business Studies","Agriculture","Computer Studies","Home Science","Art and Design","French"];
const notes = {
"English":{title:"Communication and language skills",points:["Language is used to communicate ideas, feelings, information and instructions.","The four main language skills are listening, speaking, reading and writing.","A sentence normally expresses a complete thought and begins with a capital letter.","A paragraph develops one main idea using related supporting sentences."],example:"Example: A clear paragraph has a topic sentence, supporting details and a concluding sentence.",questions:[["Name two language skills.","Listening and speaking. (Reading and writing are also correct.)"],["What is a paragraph?","A group of related sentences that develops one main idea."]]},
"Kiswahili":{title:"Mawasiliano na matumizi ya lugha",points:["Mawasiliano ni njia ya kupashana habari, mawazo na hisia.","Stadi kuu za lugha ni kusikiliza, kuzungumza, kusoma na kuandika.","Nomino ni jina la mtu, mahali, kitu au hali.","Kitenzi huonyesha tendo au hali."],example:"Mfano: Asha anasoma kitabu. 'Asha' ni nomino na 'anasoma' ni kitenzi.",questions:[["Taja stadi mbili za lugha.","Kusikiliza na kuzungumza. Kusoma na kuandika pia ni sahihi."],["Nomino ni nini?","Ni jina la mtu, mahali, kitu au hali."]]},
"Mathematics":{title:"Numbers and basic operations",points:["A digit is a symbol used to write numbers; the decimal system uses digits 0–9.","The four basic operations are addition, subtraction, multiplication and division.","A fraction represents part of a whole. Its numerator is above the fraction bar and its denominator is below.","Always show working when solving mathematical problems."],example:"Example: 3/4 + 1/4 = 4/4 = 1. The denominators are equal, so add the numerators.",questions:[["Calculate 25 + 17.","42."],["What does the denominator show?","It shows the number of equal parts into which the whole is divided."]]},
"Integrated Science":{title:"Introduction to scientific learning",points:["Science involves observing, asking questions, investigating and explaining the natural world.","A fair investigation changes one factor at a time while keeping other relevant factors constant.","Laboratory safety includes following instructions, wearing appropriate protective equipment and reporting accidents.","Living things carry out life processes such as nutrition, respiration, growth, excretion and reproduction."],example:"Example: When testing how light affects plant growth, keep water, soil and plant type the same.",questions:[["State two laboratory safety rules.","Follow instructions and report spills or accidents. Other suitable safety rules are acceptable."],["What is an observation?","Information collected using the senses or suitable instruments."]]},
"Health Education":{title:"Personal hygiene and healthy living",points:["Personal hygiene helps prevent the spread of disease.","Wash hands with soap and clean running water, especially before eating and after using the toilet.","A balanced diet contains different nutrients in appropriate amounts.","Physical activity, adequate rest and clean surroundings support good health."],example:"A healthy daily routine includes handwashing, nutritious meals, physical activity and enough sleep.",questions:[["Why is handwashing important?","It removes germs and helps prevent the spread of infections."],["Name two components of a healthy lifestyle.","Balanced diet and regular physical activity."]]},
"Pre-Technical Studies":{title:"Safety, tools and materials",points:["Pre-technical learning develops problem-solving, creativity, practical and design skills.","Identify hazards before beginning practical work and follow the teacher's safety instructions.","Choose tools according to the task and use them correctly.","Materials have different properties, such as strength, flexibility, hardness and durability."],example:"When making a simple model, plan the design, select suitable materials, use tools safely and evaluate the finished product.",questions:[["Why should tools be used for their intended purpose?","To work accurately and reduce the risk of injury or damage."],["Name two properties of materials.","Strength and flexibility. Hardness and durability are also correct."]]},
"Social Studies":{title:"People, places and the environment",points:["Social Studies helps learners understand people, communities, history, geography and citizenship.","A map represents places using symbols, direction and scale.","The environment includes living and non-living things around us.","Responsible citizens respect others, obey just laws and participate positively in community life."],example:"A map key explains the symbols used on a map.",questions:[["What is a map key?","A guide explaining the symbols used on a map."],["Give one responsibility of a good citizen.","Respecting others, obeying the law or protecting public property."]]},
"Christian Religious Education":{title:"Christian values and the Bible",points:["The Bible is the sacred book of Christians and contains the Old and New Testaments.","Christian teachings encourage love, honesty, forgiveness, kindness and respect.","The Ten Commandments guide moral conduct in the biblical tradition.","Jesus taught people to love God and their neighbours."],example:"Luke 10:27 teaches love for God and love for one's neighbour.",questions:[["Name the two main divisions of the Bible.","The Old Testament and the New Testament."],["Mention one Christian value.","Love, honesty, forgiveness, kindness or respect."]]},
"Islamic Religious Education":{title:"Islamic values and practice",points:["The Qur'an is the holy book of Islam.","Muslims believe in one God, Allah, and regard Prophet Muhammad as His messenger.","The Five Pillars are the declaration of faith, prayer, zakat, fasting in Ramadan and pilgrimage for those able.","Islam teaches honesty, charity, respect and responsibility."],example:"Zakat is obligatory giving to eligible recipients under Islamic teachings.",questions:[["Name the holy book of Islam.","The Qur'an."],["Name one of the Five Pillars of Islam.","Shahada, salah, zakat, sawm or hajj."]]},
"Hindu Religious Education":{title:"Hindu beliefs and values",points:["Hinduism is a diverse religious tradition with many schools, practices and forms of worship.","Dharma refers broadly to duty, right conduct and living responsibly.","Karma concerns the moral significance of actions and their consequences.","Respect, truthfulness, self-discipline and compassion are important values."],example:"Showing compassion by helping someone in need is an example of caring conduct.",questions:[["What does dharma broadly refer to?","Duty, right conduct and responsible living."],["Name one value encouraged in Hindu traditions.","Truthfulness, compassion, respect or self-discipline."]]},
"Agriculture":{title:"Introduction to agriculture",points:["Agriculture involves crop production, livestock keeping and the management of agricultural resources.","Crops need suitable soil, water, air, light and nutrients to grow.","Soil preparation helps create suitable conditions for planting and root development.","Farm hygiene and proper care help reduce pests and diseases."],example:"Before planting, a farmer can clear the plot safely, prepare the soil and select healthy seeds.",questions:[["Name two things plants need to grow.","Water and sunlight. Air, nutrients and suitable soil are also needed."],["Why is weeding important?","It reduces competition for water, light, nutrients and space."]]},
"Creative Arts":{title:"Elements of art and design",points:["Creative Arts develops imagination, communication and practical artistic skills.","Elements of art include line, shape, colour, texture, form and space.","A design process may involve generating ideas, planning, creating and evaluating.","Respect other people's creative work and acknowledge sources of inspiration."],example:"A poster can use colour, lettering and images to communicate a clear message.",questions:[["Name two elements of art.","Line and colour. Shape, texture, form and space are also correct."],["What is the purpose of evaluating artwork?","To identify strengths and areas that can be improved."]]},
"Sports and Physical Education":{title:"Physical fitness and safety",points:["Physical education develops movement skills, fitness, teamwork and healthy habits.","Warm up before vigorous activity and cool down afterwards.","Fitness includes endurance, strength, flexibility, balance and coordination.","Follow rules, respect opponents and use safe playing areas."],example:"A warm-up may include light jogging and gentle dynamic movements.",questions:[["Why do we warm up before exercise?","To prepare the body for activity and reduce the risk of injury."],["Name two components of fitness.","Endurance and strength."]]},
"Life Skills Education":{title:"Self-awareness and decision-making",points:["Life skills help people deal effectively with everyday challenges.","Self-awareness means understanding one's strengths, feelings, values and areas for growth.","Good decision-making involves identifying a problem, considering options and consequences, then choosing responsibly.","Communication includes listening respectfully and expressing ideas clearly."],example:"When facing peer pressure, pause, consider the consequences and make a safe decision.",questions:[["What is self-awareness?","Understanding one's own strengths, feelings, values and areas for growth."],["Give one step in responsible decision-making.","Identify the problem, consider options or consequences, and choose responsibly."]]},
"Computer Science":{title:"Digital devices and safe use",points:["A computer system accepts data, processes it, stores it and produces information.","Hardware refers to physical parts of a computer; software refers to programs and instructions.","Use strong, unique passwords and never share private login details.","Treat others respectfully online and verify information before sharing it."],example:"A keyboard is an input device; a monitor is an output device.",questions:[["What is hardware?","The physical parts of a computer system."],["Give one way to stay safe online.","Use strong passwords, protect personal information or verify links and messages."]]},
"Business Studies":{title:"Introduction to business",points:["A business provides goods or services to meet people's needs and wants.","An entrepreneur identifies an opportunity and organises resources to start or operate a business.","Revenue is money earned from sales; profit is what remains after expenses are subtracted from revenue.","Good customer care builds trust and encourages repeat business."],example:"If sales revenue is KSh 5,000 and expenses are KSh 3,500, profit is KSh 1,500.",questions:[["What is a business?","An activity or organisation that provides goods or services."],["Calculate profit when revenue is KSh 800 and expenses are KSh 500.","KSh 300."]]},
"Science and Technology":{title:"Scientific inquiry",points:["Science and technology help people understand the world and solve practical problems.","Observe carefully, ask questions, make predictions and test ideas safely.","Keep a record of methods, observations and results.","Use technology responsibly and protect the environment."],example:"A simple investigation can compare how quickly different materials absorb water.",questions:[["Name one stage of scientific investigation.","Observation, question, prediction, experiment or conclusion."],["Why record results?","To keep evidence that can be examined and compared."]]},
"Biology":{title:"Cells and living organisms",points:["Biology is the study of living organisms.","The cell is the basic structural and functional unit of life.","Many plant cells have a cell wall and chloroplasts; animal cells do not have these structures.","Organisms are organised into levels, including cells, tissues, organs and organ systems."],example:"The human heart is an organ made of different tissues working together.",questions:[["What is the basic unit of life?","The cell."],["Name one structure found in plant cells but not animal cells.","A cell wall or chloroplast."]]},
"Chemistry":{title:"Matter and its properties",points:["Chemistry is the study of substances, their properties and how they change.","Matter has mass and occupies space.","The three common states of matter are solid, liquid and gas.","A physical change does not form a new substance; a chemical change forms one or more new substances."],example:"Melting ice is a physical change because the substance remains water.",questions:[["Name the three common states of matter.","Solid, liquid and gas."],["Is melting ice a physical or chemical change?","A physical change."]]},
"Physics":{title:"Measurement and forces",points:["Physics studies matter, energy, forces and how they interact.","Measurements should use suitable instruments and standard units.","A force is a push or a pull that can change an object's motion or shape.","Speed is distance travelled divided by time taken."],example:"If a learner travels 100 metres in 20 seconds, average speed is 5 m/s.",questions:[["What is a force?","A push or pull."],["Calculate speed for 60 metres travelled in 10 seconds.","6 metres per second (6 m/s)."]]},
"History and Government":{title:"Studying the past and governance",points:["History studies and interprets evidence about past human experiences.","Sources of historical information include oral accounts, written records and archaeological evidence.","Government organises public affairs and provides leadership and services.","Citizens have rights and responsibilities under the Constitution and laws."],example:"An archaeologist may study pottery remains to learn about past communities.",questions:[["Name two sources of historical information.","Oral accounts and written records. Archaeological evidence is also correct."],["State one role of government.","Providing public services, maintaining law and order or protecting rights."]]},
"Geography":{title:"The physical and human environment",points:["Geography studies places, people, environments and relationships between them.","Physical features include mountains, rivers, plains and valleys.","Weather describes short-term atmospheric conditions; climate describes long-term patterns.","Maps help represent and understand the distribution of features."],example:"A weather report describes conditions expected today, while climate describes typical patterns over many years.",questions:[["Differentiate weather from climate.","Weather is short-term atmospheric conditions; climate is the long-term pattern."],["Name one physical feature.","Mountain, river, plain or valley."]]},
"Computer Studies":{title:"Computer fundamentals",points:["A computer processes data to produce information.","Input devices enter data; output devices present processed information.","An operating system manages computer hardware and software resources.","Back up important files and use secure passwords."],example:"A mouse is an input device, while a printer is an output device.",questions:[["Give one input device.","Keyboard, mouse, scanner or microphone."],["What is an operating system?","System software that manages computer resources and provides services for applications."]]},
"French":{title:"Basic French greetings",points:["Bonjour means hello or good morning.","Bonsoir means good evening.","Merci means thank you.","Je m'appelle… means my name is…"],example:"Bonjour! Je m'appelle Amina. = Hello! My name is Amina.",questions:[["What does merci mean?","Thank you."],["Translate bonjour.","Hello / good morning."]]},
"Home Science":{title:"Food, nutrition and home care",points:["Food provides energy and nutrients needed for growth, repair and good health.","A balanced diet includes a variety of foods in suitable proportions.","Keep food preparation areas, utensils and hands clean.","Plan household tasks and use resources carefully."],example:"Wash fruits and vegetables with clean water before eating or preparing them.",questions:[["Why is a balanced diet important?","It supplies nutrients needed for energy, growth, repair and health."],["Name one food hygiene practice.","Wash hands, clean utensils or store food safely."]]},
"Art and Design":{title:"Drawing and visual communication",points:["Art and Design communicates ideas through visual forms.","Elements include line, tone, colour, texture, shape and space.","Sketching helps explore ideas before producing a final artwork.","Use and store art materials safely."],example:"A tonal drawing uses light and dark areas to suggest form and depth.",questions:[["Name two elements of design.","Line and colour. Tone, texture, shape and space are also correct."],["Why make a sketch first?","To plan and test ideas before making the final artwork."]]}
};
const cbcLevels=["Grade 7","Grade 8","Grade 9"];
const levels844=["Primary Class 1","Primary Class 2","Primary Class 3","Primary Class 4","Primary Class 5","Primary Class 6","Primary Class 7","Primary Class 8","Secondary Form 1","Secondary Form 2","Secondary Form 3","Secondary Form 4"];
const $=id=>document.getElementById(id);
let currentView="learn";
function subjectsFor(curriculum,level){
 if(curriculum==="CBC") return juniorSubjects;
 if(level.includes("Secondary")) return secondarySubjects;
 return primarySubjects;
}
function fillLevels(select,curr){select.innerHTML=(curr==="CBC"?cbcLevels:levels844).map(x=>`<option>${x}</option>`).join("");}
function fillSubjects(select,curr,level){select.innerHTML=subjectsFor(curr,level).map(x=>`<option>${x}</option>`).join("");}
function getCurr(){return $("curriculum").value}
function render(){
 const curr=getCurr(),level=$("level").value,sub=$("subject").value,term=$("search").value.trim().toLowerCase();
 const filtered=subjectsFor(curr,level).filter(s=>!term||s.toLowerCase().includes(term)||(notes[s]&&JSON.stringify(notes[s]).toLowerCase().includes(term)));
 $("subjectCards").innerHTML=filtered.map(s=>`<article class="card"><span class="tag">${curr}</span><h3>${s}</h3><p>${notes[s]?notes[s].title:"Learning area resource section"}</p><button onclick="openLesson('${s.replace(/'/g,"\\'")}')">Open notes</button></article>`).join("")||'<div class="empty">No matching learning area. Try another search.</div>';
 if(filtered.includes(sub)) openLesson(sub); else $("lessonArea").innerHTML="";
}
function openLesson(subject){
 const data=notes[subject];
 if(!data){$("lessonArea").innerHTML=`<div class="lesson"><h2>${subject}</h2><p>Resources for this learning area are being prepared. Add teacher-approved notes and activities here as the library grows.</p></div>`;return;}
 $("lessonArea").innerHTML=`<article class="lesson"><span class="tag">${$("level").value}</span><span class="tag">${subject}</span><h2>${data.title}</h2><h3>Learning notes</h3><ul>${data.points.map(p=>`<li>${p}</li>`).join("")}</ul><h3>Worked example</h3><p>${data.example}</p><div class="actions no-print"><button onclick="window.print()">Print / Save as PDF</button><button class="secondary" onclick="copyLesson('${subject.replace(/'/g,"\\'")}')">Copy notes</button></div><small>Use these introductory notes alongside your teacher's current curriculum design and class materials.</small></article>`;
}
function copyLesson(subject){const d=notes[subject];const t=subject+"\n"+d.title+"\n\n"+d.points.join("\n")+"\n\nExample: "+d.example;navigator.clipboard?.writeText(t).then(()=>alert("Notes copied." )).catch(()=>alert("Copy is not available in this browser. Use Print / Save as PDF."));}
function setupRevision(){
 const curr=getCurr(),level=$("qLevel").value;fillSubjects($("qSubject"),curr,level);renderQuestions();
}
function renderQuestions(){
 const subject=$("qSubject").value,d=notes[subject];
 $("questionArea").innerHTML=d?`<div class="lesson"><h2>${subject}: Practice</h2>${d.questions.map((q,i)=>`<div class="card" style="margin:10px 0"><b>${i+1}. ${q[0]}</b><details><summary>Show answer</summary><p>${q[1]}</p></details></div>`).join("")}</div>`:'<div class="empty">Choose a subject to see practice questions.</div>';
}
$("curriculum").addEventListener("change",()=>{fillLevels($("level"),getCurr());fillSubjects($("subject"),getCurr(),$("level").value);render();});
$("level").addEventListener("change",()=>{fillSubjects($("subject"),getCurr(),$("level").value);render();});
$("subject").addEventListener("change",()=>openLesson($("subject").value));
$("search").addEventListener("input",render);
$("qLevel").addEventListener("change",setupRevision);$("qSubject").addEventListener("change",renderQuestions);
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>{
 document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));b.classList.add("active");
 ["learn","revision","about"].forEach(v=>$(v+"View").classList.toggle("hidden",v!==b.dataset.view));currentView=b.dataset.view;
}));
fillLevels($("level"),"CBC");fillSubjects($("subject"),"CBC",$("level").value);render();
fillLevels($("qLevel"),"CBC");fillSubjects($("qSubject"),"CBC",$("qLevel").value);renderQuestions();
</script>
</body></html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MWALIMU HUB | Grade 7 Learning Library</title>
<style>
:root{--navy:#123b63;--blue:#1769aa;--gold:#f4b942;--bg:#f3f6fa;--ink:#182536}
*{box-sizing:border-box}body{margin:0;font:16px/1.6 Arial,sans-serif;background:var(--bg);color:var(--ink)}
header{background:linear-gradient(120deg,#102f50,#1769aa);color:white;padding:24px 16px}
.wrap{max-width:1100px;margin:auto;padding:0 15px}.brand{display:flex;gap:12px;align-items:center}.logo{background:var(--gold);color:#102f50;padding:9px 12px;border-radius:10px;font-weight:bold}
h1{font-size:clamp(25px,5vw,36px);margin:0}header p{margin:5px 0}
nav{background:#0d2741;padding:10px 0}nav .wrap{display:flex;gap:8px;flex-wrap:wrap}
button{border:0;border-radius:8px;padding:10px 14px;background:var(--blue);color:white;font-weight:bold;cursor:pointer}
nav button{background:#244765}button.active{background:var(--gold);color:#172b40}
main{padding:20px 0 45px}.panel,.card,.lesson{background:white;border-radius:12px;padding:17px;box-shadow:0 2px 9px #102f5010;margin-bottom:14px}
.controls{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:12px}
label{display:block;font-weight:bold;margin-bottom:5px}select,input{width:100%;padding:12px;border:1px solid #cbd5e1;border-radius:8px;font-size:16px;background:white}
h2,h3{color:var(--navy);margin-top:0}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.card{margin:0;border:1px solid #e5edf5}.card p,.muted{color:#64748b}.tag{display:inline-block;background:#e8f2fc;color:#14558a;padding:3px 8px;border-radius:20px;font-size:12px;font-weight:bold;margin:2px}
.lesson{border-left:5px solid var(--gold)}.lesson h3{margin:18px 0 6px}.lesson li{margin:5px 0}.topic{border-top:1px solid #e5edf5;padding-top:12px;margin-top:14px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}.secondary{background:#e7eef6;color:#173b5c}
details{background:#f6f9fc;padding:10px;border-radius:8px;margin:8px 0}summary{cursor:pointer;font-weight:bold}
.notice{background:#fff7df;border-left:4px solid var(--gold);padding:12px;border-radius:8px;margin:12px 0}
.hidden{display:none!important}footer{text-align:center;background:#102f50;color:#dbeafe;padding:18px}
@media print{header,nav,.controls,.actions,footer,.no-print{display:none!important}body{background:white}.panel,.lesson{box-shadow:none}}
</style>
</head>
<body>
<header><div class="wrap"><div class="brand"><div class="logo">MH</div><div><h1>MWALIMU HUB</h1><p>Grade 7 CBC Learning Library</p></div></div><p>Learn • Practise • Revise • Succeed</p></div></header>
<nav><div class="wrap">
<button class="active" data-view="library">Learning library</button>
<button data-view="revision">Revision practice</button>
<button data-view="guide">Learner guide</button>
</div></nav>
<main class="wrap">
<section id="libraryView">
<div class="panel"><h2>Grade 7 learning materials</h2><div class="controls">
<div><label for="subject">Learning area</label><select id="subject"></select></div>
<div><label for="search">Search a topic or keyword</label><input id="search" placeholder="e.g. fractions, safety, communication"></div>
</div>
<p class="muted">Choose a learning area to open its topic notes. Use the print button to save a topic as PDF.</p></div>
<div id="topicCards" class="grid"></div><div id="lessonArea"></div>
</section>
<section id="revisionView" class="hidden"><div class="panel"><h2>Grade 7 revision practice</h2><label for="qSubject">Choose learning area</label><select id="qSubject"></select></div><div id="questions"></div></section>
<section id="guideView" class="hidden"><div class="panel"><h2>How to use this library</h2>
<ol><li>Select a learning area.</li><li>Read the topic notes and examples.</li><li>Write the activities in your exercise book.</li><li>Attempt the revision questions before revealing the answers.</li><li>Ask your teacher to clarify any point you do not understand.</li></ol>
<div class="notice"><b>Curriculum reminder:</b> This is a learning support resource, not an official KICD publication. Teachers and learners should compare topic coverage with the current Grade 7 KICD curriculum design and the school's scheme of work. The library will be expanded in packages; it should not yet be treated as a complete syllabus.</div></div></section>
</main><footer>MWALIMU HUB • Kenyan learning resources</footer>
<script>
const library = {
"Mathematics":[
{title:"Whole numbers and place value",objectives:["Read, write and compare whole numbers.","Explain the value of a digit according to its position."],notes:["Our number system is a base-ten system. It uses the digits 0, 1, 2, 3, 4, 5, 6, 7, 8 and 9.","Each place is ten times the value of the place immediately to its right. From right to left, places include ones, tens, hundreds, thousands and ten-thousands.","The value of a digit depends on its place. In 45,208, the digit 5 represents 5,000 while the digit 2 represents 200.","To compare whole numbers, first compare the number of digits. If the number of digits is equal, compare digits from left to right."],example:"In 63,417: 6 = 60,000; 3 = 3,000; 4 = 400; 1 = 10; 7 = 7.",activity:"Write 82,506 in words. State the place value of 2 and expand the number.",questions:[["What is the value of 7 in 37,412?","7,000."],["Arrange 4,205, 4,520 and 4,052 in ascending order.","4,052; 4,205; 4,520."]]},
{title:"Factors, multiples and divisibility",objectives:["Identify factors and multiples.","Apply divisibility tests to whole numbers."],notes:["A factor of a number divides it exactly without leaving a remainder. For example, 1, 2, 3 and 6 are factors of 6.","A multiple is obtained by multiplying a number by a whole number. Multiples of 4 include 4, 8, 12, 16 and 20.","A prime number has exactly two factors: 1 and itself. Examples include 2, 3, 5, 7 and 11. The number 1 is neither prime nor composite.","A composite number has more than two factors.","Divisibility tests: a number divisible by 2 ends in 0, 2, 4, 6 or 8; by 5 ends in 0 or 5; by 10 ends in 0; by 3 has digits whose sum is divisible by 3."],example:"36 is divisible by 3 because 3 + 6 = 9, and 9 is divisible by 3. Its factors include 1, 2, 3, 4, 6, 9, 12, 18 and 36.",activity:"List all factors of 24. Find the first five positive multiples of 7.",questions:[["Is 29 prime or composite?","Prime: its only factors are 1 and 29."],["Give the first four positive multiples of 6.","6, 12, 18 and 24."]]},
{title:"Fractions",objectives:["Identify numerator and denominator.","Add and subtract fractions with related denominators."],notes:["A fraction represents equal parts of a whole or a collection. It is written as a/b, where a is the numerator and b is the denominator; b cannot be zero.","The denominator tells how many equal parts make the whole. The numerator tells how many of those parts are being considered.","Equivalent fractions have the same value. For example, 1/2 = 2/4 = 3/6.","To add or subtract fractions with the same denominator, add or subtract the numerators and keep the denominator. Simplify the answer where possible.","For unlike denominators, find a common denominator before adding or subtracting."],example:"1/4 + 2/4 = 3/4. Also, 3/4 − 1/4 = 2/4 = 1/2.",activity:"Draw a rectangle, divide it into 8 equal parts and shade 3/8. Find two fractions equivalent to 1/2.",questions:[["In 5/8, what is the numerator?","5."],["Calculate 2/7 + 3/7.","5/7."]]}
],
"English":[
{title:"Listening and speaking skills",objectives:["Identify effective listening behaviours.","Use appropriate language in conversations."],notes:["Listening is the active process of receiving, understanding and responding to spoken messages. Hearing is the physical ability to perceive sound; listening requires attention and interpretation.","Good listeners maintain suitable eye contact, avoid interrupting, show interest and ask relevant questions.","Speaking clearly involves appropriate volume, pronunciation, pace and choice of words. The situation and audience influence the language used.","Turn-taking allows participants to contribute without dominating a conversation. Respectful disagreement focuses on ideas rather than attacking people.","Non-verbal communication includes facial expressions, gestures, posture and eye contact."],example:"In a group discussion, listen to a classmate's point, wait for them to finish, then respond politely: 'I understand your view. I would also like to add…'",activity:"In pairs, discuss ways learners can keep the school environment clean. Each learner should summarise the partner's main point.",questions:[["State two qualities of a good listener.","Paying attention and not interrupting. Asking relevant questions is also correct."],["What is turn-taking?","Allowing participants to speak in an orderly way without interrupting or dominating."]]},
{title:"Reading comprehension",objectives:["Identify the main idea and supporting details.","Use context to work out unfamiliar vocabulary."],notes:["Reading comprehension means understanding, interpreting and evaluating a text, not simply saying the words aloud.","The main idea is the central point a passage communicates. Supporting details explain, describe or provide evidence for that point.","Skimming means reading quickly to get the general idea. Scanning means looking quickly for specific information such as a name, date or figure.","Context clues are words or sentences around an unfamiliar word that help a reader infer its meaning.","After reading, summarise the text using your own words and distinguish facts from opinions."],example:"If a passage describes how trees provide shade, protect soil and support wildlife, its main idea may be the importance of trees.",activity:"Read a short newspaper article. Write its main idea and three supporting details.",questions:[["What is the main idea?","The central point or message of a text."],["Differentiate skimming and scanning.","Skimming gets the general idea; scanning searches for specific information."]]},
{title:"Grammar: parts of speech and sentences",objectives:["Recognise common parts of speech.","Construct clear sentences."],notes:["A noun names a person, place, thing or idea: teacher, Nairobi, desk, honesty.","A verb expresses an action or state: run, think, is, seem. An adjective describes a noun: careful, bright, tall.","An adverb modifies a verb, adjective or another adverb; it may tell how, when, where or to what extent an action occurs.","A pronoun takes the place of a noun: I, you, she, they, it. A preposition shows a relationship, often of place or time: in, on, under, before.","A complete sentence normally contains a subject and a predicate and expresses a complete thought. Begin a sentence with a capital letter and use appropriate end punctuation."],example:"The diligent learner completed the assignment carefully. 'Learner' is a noun, 'completed' is a verb, 'diligent' is an adjective and 'carefully' is an adverb.",activity:"Write five sentences about your school. Underline the nouns and circle the verbs.",questions:[["Identify the verb in 'The children played outside.'","Played."],["What does an adjective do?","It describes or gives more information about a noun or pronoun."]]}
],
"Kiswahili":[
{title:"Mawasiliano ya kila siku",objectives:["Kueleza maana ya mawasiliano.","Kutumia lugha ya heshima katika mazungumzo."],notes:["Mawasiliano ni mchakato wa kutuma na kupokea ujumbe kati ya watu wawili au zaidi.","Mawasiliano yanaweza kuwa ya mazungumzo, maandishi, ishara au picha.","Mzungumzaji bora huzingatia mada, hadhira, mazingira na matumizi ya lugha inayofaa.","Msikilizaji mzuri huwa makini, hamkatizi mzungumzaji na huuliza maswali yanayohusiana na mada.","Lugha ya heshima hujenga uhusiano mwema. Ni muhimu kutumia maneno ya adabu kama tafadhali, samahani na asante."],example:"Mwanafunzi anaweza kusema: 'Samahani mwalimu, naomba ufafanuzi kuhusu swali la pili.'",activity:"Fanyeni mazungumzo ya jozi kuhusu umuhimu wa kutunza mazingira ya shule.",questions:[["Mawasiliano ni nini?","Ni mchakato wa kutuma na kupokea ujumbe."],["Taja maneno mawili ya adabu.","Tafadhali na asante. Samahani pia ni sahihi."]]},
{title:"Sarufi: nomino na vitenzi",objectives:["Kutambua nomino katika sentensi.","Kutambua vitenzi na matumizi yake."],notes:["Nomino ni neno linalotaja mtu, mahali, kitu, hali au dhana. Mifano: mtoto, shule, kitabu, furaha.","Nomino za pekee hutaja majina maalumu kama Amina, Kisumu na Kenya. Huandikwa kwa herufi kubwa mwanzoni.","Kitenzi ni neno linaloonyesha tendo au hali. Mifano: soma, cheza, imba, lala na kuwa.","Katika sentensi, kitenzi huweza kuonyesha wakati. Mfano: Asha anasoma (wakati uliopo); Asha alisoma (wakati uliopita).","Sentensi inapaswa kuwa na maana kamili na mpangilio unaoeleweka."],example:"'Juma anacheza mpira.' Juma ni nomino ya pekee; anacheza ni kitenzi; mpira ni nomino.",activity:"Andika sentensi tano. Pigia mstari nomino na duara vitenzi.",questions:[["Nomino ni nini?","Ni neno linalotaja mtu, mahali, kitu, hali au dhana."],["Taja kitenzi katika sentensi 'Mama anapika chakula.'","Anapika."]]},
{title:"Ufahamu wa kusoma",objectives:["Kusoma kifungu kwa makini.","Kubainisha wazo kuu na maelezo muhimu."],notes:["Ufahamu ni uwezo wa kusoma au kusikiliza ujumbe na kuelewa maana yake.","Wazo kuu ni ujumbe muhimu unaozungumziwa katika kifungu.","Maelezo saidizi hufafanua au kutoa mifano inayounga mkono wazo kuu.","Msomaji anapaswa kutambua maana ya msamiati kwa kutumia muktadha wa sentensi.","Majibu ya maswali ya ufahamu yanapaswa kutokana na habari iliyotolewa katika kifungu."],example:"Kifungu kinachozungumzia faida za miti kinaweza kuwa na wazo kuu: miti ni muhimu kwa maisha na mazingira.",activity:"Soma kifungu kifupi kutoka kitabu chako. Taja wazo kuu na maelezo matatu saidizi.",questions:[["Wazo kuu ni nini?","Ni ujumbe au jambo kuu linalozungumziwa katika kifungu."],["Maelezo saidizi hufanya kazi gani?","Hufafanua au kuunga mkono wazo kuu."]]}
],
"Pre-Technical Studies":[
{title:"Usalama katika karakana na mazingira ya kazi",objectives:["Kutambua hatari katika eneo la kazi.","Kueleza kanuni za usalama wakati wa kutumia vifaa."],notes:["Pre-Technical Studies hujenga ubunifu, utatuzi wa matatizo na stadi za kutumia vifaa na nyenzo kwa usalama.","Hatari ni kitu au hali inayoweza kusababisha madhara. Hatari zinaweza kutokana na vifaa vyenye ncha kali, sakafu yenye utelezi, umeme au kemikali.","Kabla ya kazi, kagua eneo, tambua hatari na ufuate maelekezo ya mwalimu. Tumia vifaa vya kujikinga vinavyofaa kwa kazi husika.","Tumia kila kifaa kwa kazi iliyokusudiwa. Usicheze na vifaa, usikimbie karakana na usitumie kifaa kilichoharibika.","Ripoti ajali, jeraha au kifaa kilichoharibika mara moja. Weka eneo la kazi safi na vifaa mahali pake baada ya matumizi."],example:"Wakati wa kukata karatasi kwa kifaa maalumu, tumia sehemu salama ya kukatia, elekeza makali mbali na mwili na fuata maelekezo ya mwalimu.",activity:"Chora jedwali lenye safu tatu: hatari, madhara yanayoweza kutokea na njia ya kuzuia.",questions:[["Taja hatari mbili katika karakana.","Vifaa vyenye ncha kali na sakafu yenye utelezi. Umeme usio salama pia ni sahihi."],["Kwa nini ajali inapaswa kuripotiwa mara moja?","Ili mtu apate msaada na hatari zaidi zizuiwe."]]},
{title:"Zana, vifaa na matumizi yake",objectives:["Kutofautisha zana na nyenzo.","Kuchagua zana inayofaa kwa kazi."],notes:["Zana ni vifaa vinavyotumiwa kutekeleza kazi, kwa mfano rula, mkasi, nyundo na bisibisi.","Nyenzo ni vitu vinavyotumika kutengeneza bidhaa au modeli, kama karatasi, mbao, plastiki, chuma na kitambaa.","Chagua zana kulingana na kazi. Rula husaidia kupima na kuchora mistari iliyonyooka; mkasi hukata karatasi au kitambaa kinachofaa; bisibisi hukaza au kulegeza skrubu.","Kagua zana kabla ya matumizi. Zana yenye mpini uliolegea au sehemu iliyovunjika inaweza kusababisha ajali.","Baada ya matumizi, safisha zana inapohitajika na ihifadhi mahali salama."],example:"Unapotaka kupima urefu wa meza, tumia tepu ya kupimia badala ya kukisia kwa macho.",activity:"Orodhesha zana tano zinazopatikana shuleni na uandike kazi ya kila moja.",questions:[["Tofautisha zana na nyenzo.","Zana hutumika kufanya kazi; nyenzo ni vitu vinavyotumika kutengeneza bidhaa."],["Ni zana gani hutumika kukaza skrubu?","Bisibisi."]]},
{title:"Sifa za nyenzo na mchakato wa usanifu",objectives:["Kueleza sifa za kawaida za nyenzo.","Kufuata hatua za kutengeneza modeli rahisi."],notes:["Nyenzo zina sifa tofauti. Ugumu ni uwezo wa kustahimili kukwaruzwa au kubonyea; unyumbufu ni uwezo wa kupinda bila kuvunjika; uimara ni uwezo wa kudumu katika matumizi.","Chagua nyenzo kulingana na matumizi ya bidhaa, gharama, upatikanaji, usalama na athari kwa mazingira.","Mchakato wa usanifu huanza kwa kutambua hitaji au tatizo, kutafiti, kutoa mawazo, kuchora mpango, kuchagua nyenzo, kutengeneza na kutathmini.","Tathmini bidhaa kwa kuangalia kama inatimiza kusudi, ni salama, imara na inatumia nyenzo vizuri.","Tumia tena na rejeleza nyenzo inapowezekana ili kupunguza taka."],example:"Kwa modeli ya daraja dogo la karatasi, fikiria uzito litakaobeba, aina ya karatasi, umbo na namna ya kuunganisha sehemu.",activity:"Buni kishikio cha kalamu kwa kutumia nyenzo salama zinazoweza kupatikana. Chora muundo na ueleze kwa nini umechagua nyenzo hizo.",questions:[["Taja sifa mbili za nyenzo.","Ugumu na unyumbufu. Uimara pia ni sahihi."],["Taja hatua mbili za mchakato wa usanifu.","Kutambua tatizo na kuchora mpango. Hatua nyingine ni kutafiti, kuchagua nyenzo, kutengeneza na kutathmini."]]}
]
};
const $=id=>document.getElementById(id);
const subjects=Object.keys(library);
function fill(select){select.innerHTML=subjects.map(s=>`<option>${s}</option>`).join("")}
function renderCards(){
 const s=$("subject").value, term=$("search").value.toLowerCase().trim();
 const topics=library[s].filter(t=>(t.title+" "+t.notes.join(" ")+" "+t.objectives.join(" ")).toLowerCase().includes(term));
 $("topicCards").innerHTML=topics.map((t,i)=>`<article class="card"><span class="tag">Grade 7</span><span class="tag">${s}</span><h3>${t.title}</h3><p>${t.objectives[0]}</p><button onclick="openTopic(${library[s].indexOf(t)})">Read topic</button></article>`).join("")||'<div class="panel">No matching topics. Try another keyword.</div>';
 if(topics.length) openTopic(library[s].indexOf(topics[0])); else $("lessonArea").innerHTML="";
}
function openTopic(i){
 const s=$("subject").value,t=library[s][i];
 $("lessonArea").innerHTML=`<article class="lesson"><span class="tag">Grade 7</span><span class="tag">${s}</span><h2>${t.title}</h2><h3>Learning objectives</h3><ul>${t.objectives.map(x=>`<li>${x}</li>`).join("")}</ul><h3>Detailed notes</h3><ol>${t.notes.map(x=>`<li>${x}</li>`).join("")}</ol><h3>Worked example</h3><p>${t.example}</p><h3>Learning activity</h3><p>${t.activity}</p><div class="actions no-print"><button onclick="window.print()">Print / Save as PDF</button></div><small>Read, discuss and complete the activity in your exercise book.</small></article>`;
}
function renderQuestions(){
 const s=$("qSubject").value;
 $("questions").innerHTML=library[s].map(t=>`<div class="lesson"><h3>${t.title}</h3>${t.questions.map((q,i)=>`<details><summary>${i+1}. ${q[0]}</summary><p><b>Suggested answer:</b> ${q[1]}</p></details>`).join("")}</div>`).join("");
}
$("subject").addEventListener("change",renderCards);$("search").addEventListener("input",renderCards);$("qSubject").addEventListener("change",renderQuestions);
document.querySelectorAll("nav button").forEach(b=>b.addEventListener("click",()=>{document.querySelectorAll("nav button").forEach(x=>x.classList.remove("active"));b.classList.add("active");["library","revision","guide"].forEach(v=>$(v+"View").classList.toggle("hidden",v!==b.dataset.view));}));
fill($("subject"));fill($("qSubject"));renderCards();renderQuestions();
</script>
</body></html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#123b32">
<title>MWALIMU HUB | Kenyan Learning Centre</title>
<style>
:root{--green:#123b32;--green2:#1d6652;--gold:#f2bd55;--paper:#f5f7f4;--ink:#1c2925;--muted:#64736d;--line:#dce5df;--white:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--paper);color:var(--ink);font:16px/1.55 system-ui,-apple-system,Segoe UI,Roboto,Arial}
header{background:linear-gradient(120deg,var(--green),var(--green2));color:white;padding:26px 16px}
.wrap{max-width:1100px;margin:auto;padding:0 14px}
.brand{display:flex;align-items:center;gap:12px}.logo{width:48px;height:48px;border-radius:14px;background:var(--gold);color:var(--green);display:grid;place-items:center;font-weight:900;font-size:22px}
h1{font-size:clamp(25px,5vw,38px);line-height:1.1;margin:0}.tag{margin:7px 0 0;color:#e2eee8}
nav{display:flex;gap:8px;flex-wrap:wrap;margin-top:20px}
button,.btn{border:0;border-radius:10px;padding:10px 14px;background:var(--green2);color:white;font-weight:650;cursor:pointer}
nav button{background:#ffffff1c;border:1px solid #ffffff40}nav button.active{background:var(--gold);color:var(--green);border-color:var(--gold)}
main{padding:20px 0 50px}.hero,.panel,.lesson,.stat{background:white;border:1px solid var(--line);border-radius:16px;padding:18px;margin-bottom:15px}
.hero{background:#eaf3ed}.hero h2{margin:0 0 6px}.muted{color:var(--muted)}
.controls{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;margin:14px 0}
input,select{width:100%;padding:12px;border:1px solid #cbd8d0;border-radius:10px;background:white;font:inherit}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.tile{border:1px solid var(--line);border-radius:14px;padding:15px;background:#fff;text-align:left;color:var(--ink);width:100%}
.tile strong{display:block;font-size:17px;color:var(--green)}.tile small{color:var(--muted)}
h2,h3{color:var(--green)}h2{margin-top:0}.lesson h2{margin-bottom:4px}.lesson h3{margin:18px 0 5px}
.pill{display:inline-block;background:#eaf3ed;color:var(--green);border-radius:20px;padding:3px 9px;font-size:12px;font-weight:700;margin:2px}
ul,ol{padding-left:22px}.question{border-top:1px solid var(--line);padding:12px 0}.answer{display:none;background:#eef6f0;padding:10px;border-radius:9px;margin-top:7px}.answer.show{display:block}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:15px}.secondary{background:#e8efea;color:var(--green)}.gold{background:var(--gold);color:var(--green)}
footer{text-align:center;padding:24px;color:var(--muted);font-size:13px}
.hidden{display:none!important}.notice{border-left:4px solid var(--gold);padding:10px 13px;background:#fff8e9;border-radius:8px}
.progressbar{height:9px;background:#e7eee9;border-radius:9px;overflow:hidden}.progressbar span{display:block;height:100%;background:var(--green2);width:0}
@media print{header,nav,.controls,.actions,footer,.no-print{display:none!important}body{background:white}.panel,.lesson{border:0;break-inside:avoid;padding:0}.answer{display:block!important}}
</style>
</head>
<body>
<header><div class="wrap">
 <div class="brand"><div class="logo">MH</div><div><h1>MWALIMU HUB</h1><div class="tag">Kenyan learning materials • CBC • 8-4-4</div></div></div>
 <nav>
  <button class="active" data-page="home">Home</button><button data-page="materials">Learning materials</button><button data-page="revision">Revision & marking</button><button data-page="progress">Learner progress</button><button data-page="about">About</button>
 </nav>
</div></header>
<main class="wrap">
<section id="home" class="page">
 <div class="hero"><h2>Learn. Practise. Improve.</h2><p>Choose a curriculum, grade or class, and subject to access learning notes and revision activities.</p>
 <div class="actions"><button class="gold" onclick="showPage('materials')">Open learning materials</button><button class="secondary" onclick="showPage('revision')">Practise questions</button></div></div>
 <div class="grid">
  <div class="stat"><span class="pill">CBC</span><h3>Junior School</h3><p>Grades 7, 8 and 9 learning areas.</p></div>
  <div class="stat"><span class="pill">8-4-4</span><h3>Primary & Secondary</h3><p>Primary classes and secondary school subjects.</p></div>
  <div class="stat"><span class="pill">Study tools</span><h3>Practice & print</h3><p>Search notes, reveal answers and print study pages.</p></div>
 </div>
 <div class="notice"><strong>Curriculum note:</strong> This is an expandable study hub with foundational notes and practice content. It is not yet a complete official KICD syllabus or a replacement for current approved curriculum designs, textbooks and teacher guidance. Topics should be checked and expanded term by term.</div>
</section>

<section id="materials" class="page hidden">
 <div class="panel"><h2>Learning materials</h2><p class="muted">Select the curriculum and class. Use search to find a topic or keyword.</p>
  <div class="controls">
   <select id="curriculum"><option value="CBC">CBC – Junior School</option><option value="844P">8-4-4 – Primary</option><option value="844S">8-4-4 – Secondary</option></select>
   <select id="grade"></select>
   <select id="subject"></select>
   <input id="search" placeholder="Search notes, topic or keyword…">
  </div>
  <div id="lessonList" class="grid"></div>
 </div>
 <article id="lessonView" class="lesson hidden"></article>
</section>

<section id="revision" class="page hidden">
 <div class="panel"><h2>Revision questions & marking</h2><p>Choose a level and practise. Tap “Show answer” to reveal the suggested answer and marks.</p>
 <div class="controls"><select id="quizLevel"><option value="Grade 7">CBC Grade 7</option><option value="Grade 8">CBC Grade 8</option><option value="Grade 9">CBC Grade 9</option><option value="Primary">8-4-4 Primary</option><option value="Secondary">8-4-4 Secondary</option></select><select id="quizSubject"><option>Mathematics</option><option>English</option><option>Kiswahili</option><option>Science</option><option>Social Studies</option><option>Pre-Technical Studies</option><option>History & Government</option><option>CRE</option></select></div>
 <div id="quizList"></div></div>
</section>

<section id="progress" class="page hidden">
 <div class="panel"><h2>Learner progress</h2><p>Your completed lesson count is saved on this device/browser.</p><div class="progressbar"><span id="progressFill"></span></div><p id="progressText">0 lessons completed</p><button class="secondary" onclick="resetProgress()">Reset progress on this device</button></div>
</section>
<section id="about" class="page hidden"><div class="panel"><h2>About MWALIMU HUB</h2><p>MWALIMU HUB is a Kenyan educational resource project designed to organise learning notes, revision practice and teacher-supported study for CBC and 8-4-4 learners.</p><p><strong>How to use:</strong> Choose your curriculum, class and subject. Open a lesson, study the notes, complete the activities, then mark it complete. Use the revision section to practise and reveal suggested marking points.</p><p class="notice">For accurate classroom use, teachers should align every lesson with the current KICD curriculum design, school scheme of work and the learner's level. This starter edition contains representative foundational content; it does not claim that every topic in every class has been covered.</p></div></section>
</main>
<footer>MWALIMU HUB • Kenyan learning support • Keep learning every day</footer>
<script>
const lessons = [
{level:"Grade 7",curr:"CBC",subject:"Mathematics",title:"Whole numbers and place value",objective:"Read, write, compare and perform operations with whole numbers.",notes:["A digit's value depends on its position. In 45,672, 4 represents 40,000, 5 represents 5,000, 6 represents 600, 7 represents 70 and 2 represents 2.","To add or subtract, align digits according to place value. Regroup when a column total is ten or more, or when borrowing is needed.","Multiplication is repeated addition. Division shares a quantity equally or groups it into equal sets.","A factor divides a number exactly. A multiple is the result of multiplying a number by a whole number."],example:"Example: 3,456 + 2,789 = 6,245. Example: 48 × 6 = 288. Example: 84 ÷ 7 = 12.",activity:"Write 62,405 in expanded form. Find the factors of 24. Estimate 398 × 21 before calculating.",questions:[["What is the value of 7 in 47,219?","7,000. (1 mark)"],["Calculate 2,468 + 1,357.","3,825. (2 marks)"],["State two factors of 18.","Any two of 1, 2, 3, 6, 9 or 18. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Mathematics",title:"Fractions, decimals and percentages",objective:"Represent and compare fractions, decimals and percentages.",notes:["A fraction represents part of a whole. The numerator counts selected parts and the denominator shows equal parts in the whole.","Equivalent fractions have the same value. Multiply or divide numerator and denominator by the same non-zero number to make an equivalent fraction.","To add fractions with unlike denominators, first find a common denominator.","A percentage means out of 100. Convert a percentage to a fraction over 100 or a decimal by dividing by 100."],example:"3/4 = 75/100 = 75% = 0.75. One quarter of 80 is 80 ÷ 4 = 20.",activity:"Convert 0.35 to a percentage. Find 2/5 of 60. Arrange 0.6, 1/2 and 65% in ascending order.",questions:[["Convert 0.4 to a percentage.","40%. (1 mark)"],["Find 3/5 of 50.","30. (2 marks)"],["Simplify 12/18.","2/3. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Mathematics",title:"Measurement: length, mass and time",objective:"Use standard units and solve everyday measurement problems.",notes:["Length is measured in millimetres (mm), centimetres (cm), metres (m) and kilometres (km). 100 cm = 1 m and 1,000 m = 1 km.","Mass is commonly measured in grams (g) and kilograms (kg). 1,000 g = 1 kg.","Time is measured in seconds, minutes, hours, days and years. 60 seconds = 1 minute; 60 minutes = 1 hour.","Always convert quantities to the same unit before adding, subtracting or comparing them."],example:"2.5 m = 250 cm. 3 kg 250 g = 3,250 g. From 8:35 a.m. to 9:20 a.m. is 45 minutes.",activity:"Convert 4.2 km to metres and 750 g to kilograms. Work out the time from 10:15 to 11:05.",questions:[["How many centimetres are in 2 metres?","200 cm. (1 mark)"],["Convert 3,500 g to kilograms.","3.5 kg. (1 mark)"]]},
{level:"Grade 7",curr:"CBC",subject:"English",title:"Parts of speech",objective:"Identify nouns, pronouns, verbs, adjectives and adverbs in sentences.",notes:["A noun names a person, place, animal, thing or idea. Examples: teacher, Kisumu, goat, desk, honesty.","A pronoun replaces a noun. Examples: I, you, she, they, ours.","A verb expresses an action or state. Examples: run, write, is, were.","An adjective describes a noun or pronoun. An adverb modifies a verb, adjective or another adverb, often explaining how, when or where."],example:"In “The careful learner wrote neatly,” careful is an adjective, learner is a noun, wrote is a verb and neatly is an adverb.",activity:"Identify the parts of speech in: “Our young team played confidently yesterday.”",questions:[["Give one example of a pronoun.","Examples: he, she, it, they, we, I. (1 mark)"],["Identify the verb in “Birds fly high.”","fly. (1 mark)"]]},
{level:"Grade 7",curr:"CBC",subject:"English",title:"Reading comprehension",objective:"Read a passage and answer questions using evidence from the text.",notes:["Read the title and predict what the passage may discuss. Read the whole passage to understand its main idea.","Read each question carefully and identify whether it asks who, what, where, when, why or how.","Use evidence from the passage. For an inference, combine clues in the text with logical understanding.","Answer in clear sentences and use your own words unless the question requests a quotation."],example:"If a passage says Amina carried an umbrella because dark clouds gathered, a reasonable inference is that she expected rain.",activity:"Read a short newspaper report. Write its main idea and three supporting details.",questions:[["What is a main idea?","The central point or most important message of a text. (2 marks)"],["What is an inference?","A conclusion drawn from clues and evidence in a text. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"English",title:"Paragraph writing",objective:"Write a coherent paragraph with a topic sentence and supporting details.",notes:["A paragraph develops one main idea. Begin with a topic sentence that introduces the idea.","Supporting sentences explain, describe or give examples. Arrange ideas in a logical order.","Use linking words such as first, next, because, however and therefore.","End with a concluding sentence. Check spelling, punctuation, grammar and sentence boundaries."],example:"Topic: Keeping the school clean. Topic sentence: Everyone has a role in keeping our school clean. Supporting details can describe bins, sweeping and avoiding litter.",activity:"Write one paragraph of 80–100 words about a helpful community member.",questions:[["Name two features of a good paragraph.","A clear topic sentence and relevant supporting details; also logical order or a conclusion. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Kiswahili",title:"Aina za maneno",objective:"Kutambua nomino, vitenzi, vivumishi na vielezi.",notes:["Nomino ni majina ya watu, vitu, mahali au hali. Mfano: mtoto, shule, meza, furaha.","Kitenzi huonyesha tendo au hali. Mfano: soma, cheza, lala, kuwa.","Kivumishi hueleza nomino. Mfano: mtoto mzuri, nyumba kubwa.","Kielezi hueleza jinsi, wakati au mahali tendo linavyofanyika. Mfano: anakimbia haraka."],example:"Katika sentensi “Mtoto mdogo anasoma vizuri”, mtoto ni nomino, mdogo ni kivumishi, anasoma ni kitenzi na vizuri ni kielezi.",activity:"Taja aina za maneno katika sentensi: “Wanafunzi watatu waliimba kwa furaha.”",questions:[["Taja mfano mmoja wa kitenzi.","Mfano: soma, cheza au imba. (alama 1)"],["Kivumishi ni nini?","Neno linaloeleza nomino. (alama 2)"]]},
{level:"Grade 7",curr:"CBC",subject:"Kiswahili",title:"Ufahamu",objective:"Kusoma kifungu na kujibu maswali kwa usahihi.",notes:["Soma kichwa cha habari na kifungu chote ili kuelewa ujumbe mkuu.","Soma kila swali kwa makini na utafute jibu katika kifungu.","Jibu kwa sentensi kamili na utumie lugha yako pale inapofaa.","Maana ya neno katika muktadha hutegemea jinsi lilivyotumiwa katika sentensi."],example:"Ikiwa kifungu kinasema “Asha alibeba mwavuli kwa sababu mawingu yalikuwa meusi”, tunaweza kukisia kuwa alitarajia mvua.",activity:"Soma habari fupi ya gazeti kisha uandike wazo kuu na hoja tatu zinazoliunga mkono.",questions:[["Ufahamu ni nini?","Ni uwezo wa kusoma, kuelewa na kujibu maswali kuhusu kifungu. (alama 2)"]]},
{level:"Grade 7",curr:"CBC",subject:"Kiswahili",title:"Insha ya maelezo",objective:"Kuandika insha yenye utangulizi, mwili na hitimisho.",notes:["Insha huwa na utangulizi unaotambulisha mada.","Mwili wa insha huwa na aya zinazofafanua hoja kwa mpangilio.","Hitimisho hufunga mawazo muhimu. Epuka kuanzisha hoja mpya katika hitimisho.","Tumia alama za uandishi, msamiati unaofaa na sentensi zilizo sahihi."],example:"Mada: Siku yangu ya kwanza shuleni. Eleza maandalizi, safari, watu uliokutana nao na hisia zako.",activity:"Andika insha ya maneno 100–150 kuhusu umuhimu wa usafi.",questions:[["Taja sehemu tatu kuu za insha.","Utangulizi, mwili na hitimisho. (alama 3)"]]},
{level:"Grade 7",curr:"CBC",subject:"Pre-Technical Studies",title:"Safety in the workshop",objective:"Explain workshop hazards and safe working practices.",notes:["A hazard is anything that can cause harm, such as sharp tools, electricity, dust, spills or moving machinery.","Wear suitable personal protective equipment (PPE), such as safety goggles, gloves or an apron where required.","Keep walkways clear, store tools safely and follow the teacher's instructions.","Report accidents, damaged tools and unsafe conditions immediately. Do not operate equipment without permission and training."],example:"A wet floor can cause slipping. The safe response is to warn others, restrict access and clean it using the correct procedure.",activity:"Draw a simple workshop safety poster showing five rules.",questions:[["State two workshop hazards.","Examples: sharp tools, wet floors, electricity, dust or moving machinery. (2 marks)"],["Why should tools be stored safely?","To prevent injury, damage and loss, and to keep the workplace organised. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Pre-Technical Studies",title:"Materials and their properties",objective:"Classify common materials and relate properties to uses.",notes:["Materials may be grouped as metals, plastics, wood, glass, ceramics, textiles and composites.","Properties include strength, hardness, flexibility, toughness, transparency, conductivity and resistance to corrosion.","The choice of material depends on the purpose, cost, availability, safety and environmental impact.","Reuse and recycling reduce waste and conserve resources."],example:"Copper is used in electrical wiring because it conducts electricity well and can be drawn into wires.",activity:"List five objects at home, identify their materials and explain why each material is suitable.",questions:[["Name two properties of a good electrical conductor.","It allows electric current to pass through; examples include copper and aluminium. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Pre-Technical Studies",title:"Drawing and design basics",objective:"Use simple drawing conventions to communicate an idea.",notes:["A design begins by identifying a need or problem and considering possible solutions.","A sketch is a quick drawing used to communicate an idea. A labelled drawing identifies important parts.","Use a ruler for straight lines and include a clear title and labels. Neatness improves communication.","Evaluate a design by considering function, safety, strength, cost and appearance."],example:"A design for a classroom dustbin should show its shape, opening, material and a suitable handle or lid.",activity:"Sketch and label a simple desk organiser made from reusable materials.",questions:[["Give two reasons for labelling a design drawing.","To identify parts clearly and communicate how the design works. (2 marks)"]]},
{level:"Grade 7",curr:"CBC",subject:"Integrated Science",title:"Scientific investigation",objective:"Describe fair tests and basic laboratory safety.",notes:["Science uses observation, questions, investigations and evidence to explain the natural world.","A fair test changes one factor (independent variable), measures the outcome (dependent variable) and keeps other conditions constant.","Record observations honestly in tables, diagrams or written notes. Repeat measurements when possible.","Never taste chemicals, smell them directly or handle apparatus without instruction. Report spills and breakages."],example:"To test whether light affects plant growth, keep plant type, water and soil similar while changing the light exposure.",activity:"Plan a fair test to compare how quickly two materials absorb water.",questions:[["What is an independent variable?","The factor deliberately changed in an investigation. (2 marks)"],["State one laboratory safety rule.","Any valid rule, e.g. do not taste chemicals. (1 mark)"]]},
{level:"Grade 7",curr:"CBC",subject:"Social Studies",title:"Maps and map skills",objective:"Interpret basic map features and use direction and scale.",notes:["A map is a representation of an area as viewed from above. A title tells what the map shows.","A key or legend explains symbols. A compass rose shows direction: north, south, east and west.","A map scale relates distance on the map to actual ground distance.","Grid references help locate places. Follow the map's stated convention when reading coordinates."],example:"If a map s

</body>

</html>

