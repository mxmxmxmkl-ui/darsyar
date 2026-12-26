# darsyar 
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#7052df">
<meta name="description" content="درس‌یار؛ مجموعه ابزارهای رایگان برای برنامه‌ریزی و موفقیت تحصیلی">
<title>درس‌یار | همراه هوشمند دانش‌آموز</title>

<style>
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  font-family: Tahoma, Arial, sans-serif;
  background: #f5f3ff;
  color: #282344;
}
header {
  background: linear-gradient(135deg,#5840bd,#9678fa);
  color: white;
  padding: 35px 20px;
  text-align: center;
  border-radius: 0 0 30px 30px;
}
header h1 {
  font-size: 32px;
  margin: 0 0 12px;
}
header p {
  margin: 0;
  line-height: 2;
}
main {
  max-width: 600px;
  margin: 25px auto;
  padding: 0 15px;
}
nav {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 10px;
  margin-bottom: 20px;
}
nav button {
  margin: 0;
  background: white;
  color: #674acb;
  border: 1px solid #e6e0ff;
}
nav button.active {
  background: #7052df;
  color: white;
}
.card {
  background: white;
  padding: 22px;
  border-radius: 20px;
  margin-bottom: 18px;
  box-shadow: 0 5px 24px #30206012;
}
h2 {
  margin-top: 0;
  font-size: 21px;
}
h3 {
  font-size: 16px;
}
label {
  display: block;
  margin: 17px 0 8px;
  font-size: 14px;
  font-weight: bold;
}
input {
  width: 100%;
  padding: 14px;
  border: 1px solid #ddd7f5;
  border-radius: 12px;
  font-size: 16px;
  background: #fcfbff;
}
button {
  width: 100%;
  border: 0;
  padding: 14px;
  border-radius: 12px;
  background: #7052df;
  color: white;
  font-size: 15px;
  font-weight: bold;
  margin-top: 15px;
  cursor: pointer;
}
button:active {
  opacity: .8;
}
.result {
  display: none;
  margin-top: 18px;
  padding: 16px;
  background: #f0edff;
  border-radius: 13px;
  line-height: 2;
  overflow-wrap: anywhere;
}
.small {
  color: #89839e;
  font-size: 12px;
  line-height: 2;
}
.tool {
  display: none;
}
.tool.active {
  display: block;
}
.task {
  background: #f7f5ff;
  padding: 12px;
  border-radius: 10px;
  margin-top: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}
.task button {
  width: auto;
  margin: 0;
  padding: 8px 12px;
  background: #e8e2ff;
  color: #674acb;
}
#timer {
  font-size: 48px;
  text-align: center;
  font-weight: bold;
  padding: 20px;
  color: #7052df;
  direction: ltr;
}
footer {
  text-align: center;
  padding: 30px 15px;
  color: #77718d;
  font-size: 13px;
  line-height: 2.2;
}
footer strong {
  color: #7052df;
}
</style>
</head>

<body>

<header>
  <h1>📚 درس‌یار</h1>
  <p>همراه هوشمند تو برای موفقیت در درس‌ها</p>
  <p class="small" style="color:#eee">برنامه‌ریزی بهتر، مطالعه بهتر، نتیجه بهتر</p>
</header>

<main>

<nav>
  <button class="active" onclick="showTool('grade',this)">🧮 ماشین حساب نمره</button>
  <button onclick="showTool('planner',this)">📝 برنامه‌ریز درسی</button>
  <button onclick="showTool('timerTool',this)">⏱ تایمر مطالعه</button>
  <button onclick="showTool('exam',this)">📅 شمارش امتحان</button>
</nav>

<!-- ماشین حساب نمره -->
<section id="grade" class="tool active">
  <div class="card">
    <h2>🧮 ماشین حساب نمره</h2>
    <p>نمره موردنیاز برای رسیدن به هدف خودت را محاسبه کن.</p>

    <label for="gradeInput">میانگین نمره قبلی (از ۲۰)</label>
    <input id="gradeInput" type="number" min="0" max="20" step="0.01" placeholder="مثلاً ۱۶">

    <label for="weightInput">درصد سهم نمره قبلی</label>
    <input id="weightInput" type="number" min="1" max="99" placeholder="مثلاً ۴۰">

    <label for="targetInput">نمره نهایی دلخواه</label>
    <input id="targetInput" type="number" min="0" max="20" step="0.01" placeholder="مثلاً ۱۸">

    <button onclick="calculateGrade()">محاسبه نمره</button>
    <div id="gradeResult" class="result" aria-live="polite"></div>
    <p class="small">محاسبه بر اساس میانگین وزنی دو بخش انجام می‌شود.</p>
  </div>
</section>

<!-- برنامه ریز -->
<section id="planner" class="tool">
  <div class="card">
    <h2>📝 برنامه‌ریز درسی</h2>
    <p>کارهای درسی خودت را ثبت کن.</p>

    <label for="taskInput">نام درس یا فعالیت</label>
    <input id="taskInput" type="text" maxlength="100" placeholder="مثلاً مطالعه ریاضی">

    <button onclick="addTask()">افزودن به برنامه</button>

    <h3>برنامه من</h3>
    <div id="taskList"></div>
    <p class="small">برنامه‌ها روی همین دستگاه ذخیره می‌شوند.</p>
  </div>
</section>

<!-- تایمر -->
<section id="timerTool" class="tool">
  <div class="card">
    <h2>⏱ تایمر مطالعه</h2>
    <p>زمان مطالعه خودت را مدیریت کن.</p>

    <div id="timer">25:00</div>

    <button onclick="startTimer()">شروع مطالعه</button>
    <button onclick="pauseTimer()" style="background:#9a91b8">توقف</button>
    <button onclick="resetTimer()" style="background:#e8e2ff;color:#674acb">شروع دوباره</button>
  </div>
</section>

<!-- امتحانات -->
<section id="exam" class="tool">
  <div class="card">
    <h2>📅 شمارش معکوس امتحان</h2>
    <p>تاریخ امتحانت را انتخاب کن.</p>

    <label for="examName">نام امتحان</label>
    <input id="examName" type="text" maxlength="80" placeholder="مثلاً امتحان علوم">

    <label for="examDate">تاریخ امتحان</label>
    <input id="examDate" type="date">

    <button onclick="calculateExam()">محاسبه زمان باقی‌مانده</button>
    <div id="examResult" class="result" aria-live="polite"></div>
  </div>
</section>

</main>

<footer>
  <strong>درس‌یار</strong><br>
  طراحی و توسعه توسط<br>
  <strong>محمد مهدی حمیدیان</strong><br>
  © 2026 Darsyar
</footer>

<script>

// تغییر ابزارها
function showTool(id, button) {
  document.querySelectorAll('.tool').forEach(function(el) {
    el.classList.remove('active');
  });
  document.querySelectorAll('nav button').forEach(function(el) {
    el.classList.remove('active');
  });
  document.getElementById(id).classList.add('active');
  button.classList.add('active');
}

// ماشین حساب نمره
function calculateGrade() {
  const grade = Number(document.getElementById('gradeInput').value);
  const weight = Number(document.getElementById('weightInput').value);
  const target = Number(document.getElementById('targetInput').value);
  const result = document.getElementById('gradeResult');

  result.style.display = 'block';

  if (
    document.getElementById('gradeInput').value === '' ||
    document.getElementById('weightInput').value === '' ||
    document.getElementById('targetInput').value === '' ||
    !Number.isFinite(grade) ||
    !Number.isFinite(weight) ||
    !Number.isFinite(target) ||
    grade < 0 || grade > 20 ||
    target < 0 || target > 20 ||
    weight <= 0 || weight >= 100
  ) {
    result.textContent = 'لطفاً نمره‌های بین صفر تا ۲۰ و درصد بین ۱ تا ۹۹ وارد کن.';
    return;
  }

  const needed = (target * 100 - grade * weight) / (100 - weight);

  if (needed > 20) {
    result.textContent = 'با این شرایط حتی نمره ۲۰ هم برای رسیدن به هدفت کافی نیست.';
  } else if (needed <= 0) {
    result.textContent = 'تبریک! حتی با نمره صفر هم به هدف تعیین‌شده می‌رسی.';
  } else {
    result.innerHTML = '🎯 نمره موردنیاز تو:<br><strong>' + needed.toFixed(2) + ' از ۲۰</strong>';
  }
}

// ذخیره برنامه درسی
let tasks = [];
try {
  tasks = JSON.parse(localStorage.getItem('darsyarTasks') || '[]');
  if (!Array.isArray(tasks)) tasks = [];
} catch(e) {
  tasks = [];
}

function saveTasks() {
  try {
    localStorage.setItem('darsyarTasks', JSON.stringify(tasks));
  } catch(e) {}
}

function renderTasks() {
  const list = document.getElementById('taskList');
  list.innerHTML = '';

  tasks.forEach(function(task, index) {
    const row = document.createElement('div');
    row.className = 'task';

    const name = document.createElement('span');
    name.textContent = task;

    const remove = document.createElement('button');
    remove.textContent = 'حذف';
    remove.onclick = function() {
      tasks.splice(index, 1);
      saveTasks();
      renderTasks();
    };

    row.appendChild(name);
    row.appendChild(remove);
    list.appendChild(row);
  });

  if (tasks.length === 0) {
    list.textContent = 'هنوز برنامه‌ای ثبت نکرده‌ای.';
  }
}

function addTask() {
  const input = document.getElementById('taskInput');
  const value = input.value.trim();

  if (!value) {
    alert('اول نام درس را وارد کن.');
    return;
  }

  tasks.push(value);
  saveTasks();
  input.value = '';
  renderTasks();
}

renderTasks();

// تایمر مطالعه
let seconds = 25 * 60;
let timerInterval = null;

function updateTimer() {
  const minutes = Math.floor(seconds / 60);
  const rest = seconds % 60;
  document.getElementById('timer').textContent =
    String(minutes).padStart(2,'0') + ':' +
    String(rest).padStart(2,'0');
}

function startTimer() {
  if (timerInterval !== null) return;

  if (seconds <= 0) seconds = 25 * 60;

  timerInterval = setInterval(function() {
    seconds--;
    updateTimer();

    if (seconds <= 0) {
      clearInterval(timerInterval);
      timerInterval = null;
      alert('آفرین! زمان مطالعه به پایان رسید. کمی استراحت کن.');
    }
  }, 1000);
}

function pauseTimer() {
  clearInterval(timerInterval);
  timerInterval = null;
}

function resetTimer() {
  pauseTimer();
  seconds = 25 * 60;
  updateTimer();
}

// شمارش معکوس امتحان
function calculateExam() {
  const name = document.getElementById('examName').value.trim();
  const dateValue = document.getElementById('examDate').value;
  const result = document.getElementById('examResult');

  result.style.display = 'block';

  if (!name || !dateValue) {
    result.textContent = 'نام و تاریخ امتحان را وارد کن.';
    return;
  }

  const parts = dateValue.split('-').map(Number);
  const exam = new Date(parts[0], parts[1] - 1, parts[2]);
  const today = new Date();

  today.setHours(0,0,0,0);
  exam.setHours(0,0,0,0);

  const days = Math.round((exam - today) / 86400000);

  if (days < 0) {
    result.textContent = 'تاریخ این امتحان گذشته است.';
  } else if (days === 0) {
    result.textContent = '🎯 امتحان ' + name + ' امروز است!';
  } else {
    result.textContent = '📚 تا امتحان ' + name + '، ' + days + ' روز باقی مانده است.';
  }
}

updateTimer();

</script>
</body>
</html>
