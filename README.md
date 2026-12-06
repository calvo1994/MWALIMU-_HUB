<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#103b70">
<meta name="description" content="Every learning area in Kenya, in one index. CBC notes for Early Childhood through Junior School.">
<title>ELIMUPLEX · Kenya CBC Learning</title>

<style>
:root{
  --blue:#1259a7;--dark:#10345e;--light:#eaf3ff;
  --bg:#f4f7fc;--text:#193451;--muted:#71839a;--border:#e3eaf3;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,-apple-system,Arial,sans-serif;background:var(--bg);color:var(--text);line-height:1.65}
button,input,select{font:inherit}
button{cursor:pointer}
a{color:var(--blue)}

header{
  background:#fff;padding:14px 5%;display:flex;align-items:center;
  justify-content:space-between;border-bottom:1px solid var(--border);
  position:sticky;top:0;z-index:20;gap:14px;flex-wrap:wrap;
}
.logo{font-size:22px;font-weight:900;color:var(--blue);cursor:pointer;background:none;border:0}
.logo span{color:#35a3e5}
#search{
  flex:1;min-width:180px;max-width:520px;padding:10px 14px;
  border:1px solid var(--border);border-radius:24px;background:var(--light);
}
#search:focus{outline:2px solid var(--blue);background:#fff}

.breadcrumb{padding:14px 5% 0;font-size:14px;color:var(--muted);max-width:1100px;margin:0 auto}
.breadcrumb button{background:none;border:0;color:var(--blue);font-weight:600;padding:0}
.breadcrumb span{margin:0 6px;color:var(--muted)}

main{padding:18px 5% 40px;max-width:1100px;margin:0 auto}
h1{font-size:26px;margin-bottom:6px}
h2{font-size:20px;margin:24px 0 12px}
.subtitle{color:var(--muted);margin-bottom:20px}

.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
.card{
  background:#fff;border:1px solid var(--border);border-radius:12px;
  padding:16px;text-align:left;transition:.15s;width:100%;
}
.card:hover{border-color:var(--blue);transform:translateY(-2px)}
.card strong{display:block;font-size:15px;margin-bottom:4px;color:var(--text)}
.card small{color:var(--muted);font-size:13px}

.pill{
  display:inline-block;background:var(--light);color:var(--blue);
  border-radius:20px;padding:4px 10px;font-size:12px;font-weight:600;margin:2px 4px 2px 0;
}

.lesson{
  background:#fff;border:1px solid var(--border);border-left:5px solid var(--blue);
  border-radius:12px;padding:20px;margin-bottom:16px;
}
.lesson h3{color:var(--blue);margin-bottom:6px;font-size:18px}
.lesson h4{margin:14px 0 6px;font-size:14px;color:var(--dark)}
.lesson ul{padding-left:22px}
.lesson li{margin:5px 0}
.lesson .q{margin:6px 0}
.answer-box{display:none;background:var(--light);padding:12px;margin-top:10px;border-radius:8px}
.answer-box.open{display:block}

.btn{
  background:var(--blue);color:#fff;border:0;border-radius:8px;
  padding:9px 15px;font-weight:600;margin-top:10px;
}
.btn:hover{background:var(--dark)}
.btn.secondary{background:var(--light);color:var(--blue)}
.back-btn{background:none;border:1px solid var(--border);border-radius:8px;
  padding:8px 14px;color:var(--text);margin-bottom:14px}
.back-btn:hover{border-color:var(--blue);color:var(--blue)}

.empty{color:var(--muted);padding:20px;text-align:center}
.notice{background:var(--light);padding:14px;border-radius:9px;margin:15px 0;font-size:13px;line-height:1.6}

footer{background:var(--dark);color:#c8dcf3;padding:30px 5%;margin-top:40px;text-align:center;font-size:13px}
footer strong{color:#fff;display:block;margin-bottom:8px;font-size:16px}

@media(max-width:520px){
  header{padding:12px 4%}
  main{padding:14px 4% 30px}
  .breadcrumb{padding:12px 4% 0}
  h1{font-size:22px}
}

/* ---- Print styles ---- */
@media print{
  header,.breadcrumb,.back-btn,.btn,.answer-toggle,footer,#search{display:none!important}
  body{background:#fff}
  main{padding:0;max-width:none}
  .lesson{border:1px solid #999;page-break-inside:avoid;margin-bottom:12px}
  .answer-box{display:block!important;background:#f5f5f5}
  .grid{display:none}
}
</style>
</head>
<body>

<header>
  <button class="logo" id="homeBtn">ELIMU<span>PLEX</span></button>
  <input id="search" type="search" placeholder="Search any topic, subject, or grade…" aria-label="Search lessons">
</header>

<nav class="breadcrumb" id="crumbs" aria-label="Breadcrumb"></nav>
<main id="view" aria-live="polite"></main>

<footer>
  <strong>ELIMUPLEX</strong>
  Learn. Grow. Succeed.<br>
  Supporting learners and teachers across Kenya.<br>
  <span style="opacity:.7;font-size:12px">© 2026 ELIMUPLEX</span>
</footer>

<script>
/* =========================================================================
   STEP 1 — PASTE YOUR LESSONS HERE
   =========================================================================
   Copy the contents of your four legacy arrays (notes, lessons, lessons, lessons)
   into RAW below. Each object must have these keys:

     g  = grade        (e.g. "Grade 7", "PP1")
     a  = subject      (e.g. "Mathematics")
     t  = topic        (e.g. "Fractions")
     o  = objectives   (string)
     n  = notes        (array of strings)
     e  = examples     (array of strings)
     act= activity     (string)
     q  = questions    (array of strings)
     ans= answers      (array of strings)

   The converter below normalises everything and derives `level` from `g`,
   so you don't need to fill in level yourself.

   If you have a different key naming (grade/subject/topic/notes/...), the
   converter also accepts those — see normalise() below.
   ========================================================================= */

const RAW = [
  // ===== PASTE YOUR LESSONS HERE =====
  // Example (delete once you paste yours):
  {
    g:"Grade 4", a:"Mathematics", t:"Fractions and Decimals",
    o:"Represent fractions and relate simple fractions to decimals.",
    n:["A fraction represents part of a whole.",
       "The numerator is the number above the fraction line.",
       "One half is equal to 0.5 and one quarter is equal to 0.25."],
    e:["1/2 = 0.5","1/4 = 0.25","2/4 = 1/2"],
    act:"Fold paper into equal parts and shade different fractions.",
    q:["What is a numerator?","Write one half as a decimal."],
    ans:["The number above the fraction line.","0.5."]
  }
  // ===== END PASTE =====
];

/* =========================================================================
   STEP 2 — Everything below runs automatically. You should not need to edit.
   ========================================================================= */

const LEVELS = {
  "Early Childhood": ["Play Group","PP1","PP2"],
  "Lower Primary":   ["Grade 1","Grade 2","Grade 3"],
  "Upper Primary":   ["Grade 4","Grade 5","Grade 6"],
  "Junior School":   ["Grade 7","Grade 8","Grade 9"],
  "Senior School":   ["Grade 10","Grade 11","Grade 12"]
};

function levelOf(grade){
  const g = String(grade||"");
  if (["Play Group","PP1","PP2"].includes(g)) return "Early Childhood";
  const n = parseInt((g.match(/\d+/)||[0])[0],10);
  if (n>=1 && n<=3) return "Lower Primary";
  if (n>=4 && n<=6) return "Upper Primary";
  if (n>=7 && n<=9) return "Junior School";
  if (n>=10 && n<=12) return "Senior School";
  return "Other";
}

function normalise(x, i){
  const grade    = x.grade    ?? x.g ?? "";
  const subject  = x.subject  ?? x.a ?? x.area ?? "";
  const topic    = x.topic    ?? x.t ?? "";
  const level    = levelOf(grade);
  return {
    id: `${level.toLowerCase().replace(/\s+/g,"-")}-${String(i+1).padStart(3,"0")}`,
    level, grade, subject, topic,
    objectives: x.objectives ?? x.o ?? "",
    notes:      x.notes      ?? x.n ?? x.content ?? [],
    examples:   x.examples   ?? x.e ?? [],
    activity:   x.activity   ?? x.act ?? "",
    questions:  x.questions  ?? x.q ?? [],
    answers:    x.answers    ?? x.ans ?? []
  };
}

const LESSONS = RAW.map(normalise);

// ---------- DOM refs ----------
const view    = document.getElementById("view");
const crumbs  = document.getElementById("crumbs");
const searchEl= document.getElementById("search");
const homeBtn = document.getElementById("homeBtn");

// ---------- helpers ----------
const esc = s => String(s).replace(/[&<>"']/g, c =>
  ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));

const byLevel    = lvl => LESSONS.filter(x => x.level === lvl);
const gradesFor  = lvl => [...new Set(byLevel(lvl).map(x => x.grade))];
const subjectsFor= (lvl, gr) =>
  [...new Set(LESSONS.filter(x => x.level===lvl && x.grade===gr).map(x => x.subject))];

function setCrumbs(parts){
  crumbs.innerHTML = parts.map((p,i)=>{
    const sep = i ? "<span>›</span>" : "";
    return p.onClick
      ? `${sep}<button data-i="${i}">${esc(p.label)}</button>`
      : `${sep}<span>${esc(p.label)}</span>`;
  }).join("");
  crumbs.querySelectorAll("button").forEach(b => {
    b.onclick = () => parts[Number(b.dataset.i)].onClick();
  });
}

// ---------- views ----------
function viewLevels(){
  setCrumbs([{ label: "All levels" }]);
  const levels = Object.keys(LEVELS);
  view.innerHTML = `
    <h1>Every learning area in Kenya, in one index.</h1>
    <p class="subtitle">Start with a level, or search any subject above.</p>
    <div class="grid">
      ${levels.map(l => {
        const count = byLevel(l).length;
        return `<button class="card" data-level="${esc(l)}" ${count?'':'disabled style="opacity:.5"'}>
          <strong>${esc(l)}</strong>
          <small>${count ? count + " lesson(s)" : "Coming soon"}</small>
        </button>`;
      }).join("")}
    </div>`;
  view.querySelectorAll("[data-level]").forEach(b =>
    b.onclick = () => viewGrades(b.dataset.level));
}

function viewGrades(level){
  setCrumbs([
    { label: "All levels", onClick: viewLevels },
    { label: level }
  ]);
  const grades = gradesFor(level);
  view.innerHTML = `
    <button class="back-btn" id="back">← Back to levels</button>
    <h1>${esc(level)}</h1>
    <p class="subtitle">Choose a grade or class.</p>
    <div class="grid">
      ${grades.map(g => `
        <button class="card" data-grade="${esc(g)}">
          <strong>${esc(g)}</strong>
          <small>${byLevel(level).filter(x=>x.grade===g).length} lesson(s)</small>
        </button>`).join("") || '<p class="empty">No lessons yet for this level.</p>'}
    </div>`;
  document.getElementById("back").onclick = viewLevels;
  view.querySelectorAll("[data-grade]").forEach(b =>
    b.onclick = () => viewSubjects(level, b.dataset.grade));
}

function viewSubjects(level, grade){
  setCrumbs([
    { label: "All levels", onClick: viewLevels },
    { label: level, onClick: () => viewGrades(level) },
    { label: grade }
  ]);
  const subjects = subjectsFor(level, grade);
  view.innerHTML = `
    <button class="back-btn" id="back">← Back to ${esc(level)}</button>
    <h1>${esc(grade)}</h1>
    <p class="subtitle">${esc(level)} · choose a learning area.</p>
    <div class="grid">
      ${subjects.map(s => `
        <button class="card" data-subject="${esc(s)}">
          <strong>${esc(s)}</strong>
          <small>${LESSONS.filter(x=>x.level===level&&x.grade===grade&&x.subject===s).length} lesson(s)</small>
        </button>`).join("") || '<p class="empty">No subjects yet for this grade.</p>'}
    </div>`;
  document.getElementById("back").onclick = () => viewGrades(level);
  view.querySelectorAll("[data-subject]").forEach(b =>
    b.onclick = () => viewLessons(level, grade, b.dataset.subject));
}

function viewLessons(level, grade, subject){
  setCrumbs([
    { label: "All levels", onClick: viewLevels },
    { label: level, onClick: () => viewGrades(level) },
    { label: grade, onClick: () => viewSubjects(level, grade) },
    { label: subject }
  ]);
  const lessons = LESSONS.filter(x =>
    x.level===level && x.grade===grade && x.subject===subject);
  view.innerHTML = `
    <button class="back-btn" id="back">← Back to ${esc(grade)}</button>
    <h1>${esc(subject)}</h1>
    <p class="subtitle">${esc(grade)} · ${esc(level)}</p>
    ${lessons.map(renderLesson).join("") || '<p class="empty">No lessons yet.</p>'}`;
  document.getElementById("back").onclick = () => viewSubjects(level, grade);
  bindToggles();
}

// ---------- one renderer for all lessons ----------
function renderLesson(x){
  return `
    <article class="lesson">
      <span class="pill">${esc(x.grade)}</span>
      <span class="pill">${esc(x.subject)}</span>
      <h3>${esc(x.topic)}</h3>
      <h4>Learning objectives</h4>
      <p>${esc(x.objectives)}</p>
      <h4>Detailed notes</h4>
      <ul>${x.notes.map(n => `<li>${esc(n)}</li>`).join("")}</ul>
      <h4>Examples</h4>
      <ul>${x.examples.map(e => `<li>${esc(e)}</li>`).join("")}</ul>
      <h4>Learning activity</h4>
      <p>${esc(x.activity)}</p>
      <h4>Revision questions</h4>
      ${x.questions.map((q,i) => `<p class="q">${i+1}. ${esc(q)}</p>`).join("")}
      <button class="btn secondary answer-toggle">Show answers</button>
      <div class="answer-box">
        ${x.answers.map((a,i) => `<p>${i+1}. ${esc(a)}</p>`).join("")}
      </div>
    </article>`;
}

function bindToggles(){
  view.querySelectorAll(".answer-toggle").forEach(btn => {
    btn.onclick = () => {
      const box = btn.nextElementSibling;
      const open = box.classList.toggle("open");
      btn.textContent = open ? "Hide answers" : "Show answers";
    };
  });
}

// ---------- search ----------
function viewSearch(q){
  const needle = q.toLowerCase().trim();
  if (!needle) return viewLevels();
  const hits = LESSONS.filter(x =>
    [x.grade, x.subject, x.topic, x.objectives,
     ...x.notes, ...x.examples].join(" ").toLowerCase().includes(needle)
  );
  setCrumbs([
    { label: "All levels", onClick: () => { searchEl.value = ""; viewLevels(); } },
    { label: `Search: "${q}"` }
  ]);
  view.innerHTML = `
    <h1>Search results</h1>
    <p class="subtitle">${hits.length} lesson(s) match "${esc(q)}".</p>
    ${hits.map(renderLesson).join("") || '<p class="empty">No matches. Try a different word.</p>'}`;
  bindToggles();
}

let searchTimer;
searchEl.addEventListener("input", e => {
  clearTimeout(searchTimer);
  searchTimer = setTimeout(() => {
    const q = e.target.value;
    q.trim() ? viewSearch(q) : viewLevels();
  }, 180);
});

homeBtn.onclick = () => { searchEl.value = ""; viewLevels(); };

// ---------- boot ----------
viewLevels();
</script>
</body>
</html>
