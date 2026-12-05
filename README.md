# MWALIMU-_HUB
Kenyan CBC and 8-4-4 learning platform 
<!DOCTYPE html>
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

</body>
</html>

