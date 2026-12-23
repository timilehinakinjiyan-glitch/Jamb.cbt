<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>2027 JAMB Syllabus-Aligned Diagnostic CBT</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background: #eef2f7;
    color: #1f2937;
  }
  header {
    background: #0f3d6e;
    color: white;
    padding: 12px 18px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
  }
  header h1 { font-size: 16px; margin: 0; }
  .timer {
    background: #fff;
    color: #0f3d6e;
    padding: 6px 12px;
    border-radius: 6px;
    font-weight: bold;
    min-width: 90px;
    text-align: center;
  }
  .layout {
    display: grid;
    grid-template-columns: 1fr 280px;
    gap: 16px;
    padding: 16px;
    max-width: 1200px;
    margin: auto;
  }
  .card {
    background: white;
    border-radius: 10px;
    padding: 18px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  }
  .section-label {
    color: #0f3d6e;
    font-weight: bold;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 8px;
  }
  .question-no {
    font-weight: bold;
    margin-bottom: 8px;
    color: #374151;
  }
  .question-text {
    font-size: 16px;
    line-height: 1.6;
    margin-bottom: 16px;
  }
  blockquote {
    border-left: 4px solid #0f3d6e;
    margin: 10px 0;
    padding: 8px 12px;
    background: #f8fafc;
    font-size: 14px;
  }
  .option {
    display: block;
    border: 1px solid #d1d5db;
    border-radius: 8px;
    padding: 10px 12px;
    margin-bottom: 8px;
    cursor: pointer;
    transition: 0.15s;
  }
  .option:hover { background: #f3f6fb; }
  .option input { margin-right: 8px; }
  .option.correct { border-color: #16a34a; background: #dcfce7; }
  .option.wrong { border-color: #dc2626; background: #fee2e2; }
  .nav-buttons {
    display: flex;
    gap: 10px;
    margin-top: 18px;
    flex-wrap: wrap;
  }
  button {
    border: none;
    border-radius: 8px;
    padding: 10px 14px;
    font-weight: bold;
    cursor: pointer;
    background: #0f3d6e;
    color: white;
  }
  button.secondary { background: #64748b; }
  button.success { background: #15803d; }
  button:disabled { opacity: 0.5; cursor: not-allowed; }
  .palette {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 8px;
  }
  .qbtn {
    padding: 8px 0;
    border-radius: 6px;
    background: #e5e7eb;
    color: #111827;
    font-weight: bold;
    text-align: center;
    cursor: pointer;
    border: 2px solid transparent;
  }
  .qbtn.answered { background: #bfdbfe; }
  .qbtn.current { border-color: #0f3d6e; }
  .qbtn.correct { background: #86efac; }
  .qbtn.wrong { background: #fca5a5; }
  .legend {
    font-size: 12px;
    color: #475569;
    margin-top: 12px;
    line-height: 1.6;
  }
  #result {
    display: none;
    margin-top: 16px;
    padding: 14px;
    border-radius: 8px;
    background: #f8fafc;
    border: 1px solid #cbd5e1;
  }
  .explanation {
    margin-top: 14px;
    padding: 12px;
    border-left: 4px solid #0f3d6e;
    background: #f1f5f9;
    font-size: 14px;
    line-height: 1.6;
  }
  .note {
    font-size: 12px;
    color: #64748b;
    margin-top: 10px;
  }
  @media (max-width: 800px) {
    .layout { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<header>
  <h1>2027 JAMB Syllabus-Aligned Diagnostic CBT</h1>
  <div class="timer" id="timer">35:00</div>
</header>

<div class="layout">
  <main class="card">
    <div class="section-label" id="sectionLabel"></div>
    <div class="question-no" id="questionNo"></div>
    <div class="question-text" id="questionText"></div>
    <div id="options"></div>
    <div id="explanation" class="explanation" style="display:none;"></div>

    <div class="nav-buttons">
      <button class="secondary" id="prevBtn">Previous</button>
      <button id="nextBtn">Next</button>
      <button class="success" id="submitBtn">Submit</button>
      <button class="secondary" id="restartBtn" style="display:none;">Restart</button>
    </div>

    <div id="result"></div>
    <p class="note">
      Unofficial diagnostic test based on the provided syllabi. Not an official JAMB CBT.
    </p>
  </main>

  <aside class="card">
    <h3 style="margin-top:0;">Question Palette</h3>
    <div class="palette" id="palette"></div>
    <div class="legend">
      <div>⬜ Not answered</div>
      <div>🟦 Answered</div>
      <div>🟩 Correct after submission</div>
      <div>🟥 Wrong after submission</div>
    </div>
  </aside>
</div>

<script>
const questions = [
  // LITERATURE
  { section: "Literature in English", text: "A play in which the protagonist suffers a downfall mainly because of a tragic flaw is called a ______.", options: ["comedy", "tragedy", "farce", "melodrama"], answer: 1, explanation: "A tragedy typically presents a protagonist whose downfall is caused by a tragic flaw or fate." },
  { section: "Literature in English", text: "A dramatic technique in which a character speaks alone on stage and reveals his innermost thoughts is ______.", options: ["dialogue", "aside", "soliloquy", "flashback"], answer: 2, explanation: "A soliloquy is a solo speech revealing a character's private thoughts." },
  { section: "Literature in English", text: "In prose fiction, a narrator who knows the thoughts and feelings of all characters is using ______.", options: ["first-person narration", "omniscient point of view", "stream of consciousness", "second-person narration"], answer: 1, explanation: "An omniscient narrator knows all characters' thoughts and events." },
  { section: "Literature in English", text: "A literary work that combines fact and fiction is called ______.", options: ["faction", "novella", "memoir", "autobiography"], answer: 0, explanation: "Faction is a blend of fact and fiction." },
  { section: "Literature in English", text: "A poem that mourns the death of a person or reflects on death is an ______.", options: ["ode", "epic", "elegy", "ballad"], answer: 2, explanation: "An elegy is a poem of mourning or reflection on death." },
  { section: "Literature in English", text: "The repetition of initial consonant sounds in nearby words is called ______.", options: ["onomatopoeia", "alliteration", "pun", "synecdoche"], answer: 1, explanation: "Alliteration is the repetition of initial consonant sounds." },
  { section: "Literature in English", text: "Which of the following is an African prescribed poem in the syllabus?", options: ["She Walks in Beauty", "The Telephone Call", "Once Upon a Time", "The Stone"], answer: 2, explanation: "Gabriel Okara's Once Upon a Time is listed as an African prescribed poem." },
  { section: "Literature in English", text: "Antony and Cleopatra is a prescribed ______.", options: ["African drama", "non-African drama", "African prose text", "non-African prose text"], answer: 1, explanation: "Shakespeare's Antony and Cleopatra is listed under non-African drama." },
  { section: "Literature in English", text: "The character who opposes the protagonist is the ______.", options: ["foil", "antagonist", "hero", "narrator"], answer: 1, explanation: "The antagonist opposes the protagonist." },
  { section: "Literature in English", text: "“His eyes widened, his lips parted in ragged gasp, and his face stretched taut.” The dominant literary device here is ______.", options: ["imagery", "irony", "paradox", "metonymy"], answer: 0, explanation: "The description appeals to visual and sensory details, creating imagery." },

  // GOVERNMENT
  { section: "Government", text: "The supreme and final power of the state is known as ______.", options: ["authority", "legitimacy", "sovereignty", "influence"], answer: 2, explanation: "Sovereignty is the supreme and final power of the state." },
  { section: "Government", text: "A major feature of federalism is ______.", options: ["concentration of all power in the centre", "division of powers between central and regional governments", "absence of a written constitution", "rule by traditional rulers"], answer: 1, explanation: "Federalism divides powers between central and component governments." },
  { section: "Government", text: "The principle that the legislature, executive and judiciary should perform separate functions is called ______.", options: ["rule of law", "separation of powers", "federal character", "political socialization"], answer: 1, explanation: "Separation of powers allocates functions to separate arms." },
  { section: "Government", text: "The rule of law implies that ______.", options: ["the president is above the law", "all citizens are equal before the law", "only judges are subject to the law", "laws apply only to public officers"], answer: 1, explanation: "The rule of law requires equality before the law and due process." },
  { section: "Government", text: "The 1922 constitution in Nigeria is known as the ______.", options: ["Richards Constitution", "Clifford Constitution", "Macpherson Constitution", "Lyttleton Constitution"], answer: 1, explanation: "The Clifford Constitution was introduced in 1922." },
  { section: "Government", text: "The British colonial policy of indirect rule is most associated with ______.", options: ["Lord Lugard", "Hugh Clifford", "Arthur Richards", "John Macpherson"], answer: 0, explanation: "Lord Lugard is associated with indirect rule in Northern Nigeria." },
  { section: "Government", text: "In the First Republic, the political party dominant in Northern Nigeria was the ______.", options: ["NCNC", "Action Group", "NPC", "NEPU"], answer: 2, explanation: "The Northern People's Congress (NPC) dominated Northern Nigeria." },
  { section: "Government", text: "One major objective of ECOWAS is to ______.", options: ["promote economic integration in West Africa", "administer colonial rule", "replace the United Nations", "control OPEC oil prices"], answer: 0, explanation: "ECOWAS promotes economic integration and cooperation in West Africa." },
  { section: "Government", text: "Which of the following is a factor that often leads to military intervention in politics?", options: ["Strong democratic institutions", "Corruption and inefficiency in government", "Regular free and fair elections", "Judicial independence"], answer: 1, explanation: "Corruption and inefficiency are commonly cited factors for military intervention." },
  { section: "Government", text: "A public corporation is best described as ______.", options: ["a private company owned by shareholders", "a government-owned business organisation", "a political party", "a pressure group"], answer: 1, explanation: "A public corporation is a government-owned business organisation." },

  // USE OF ENGLISH
  { section: "Use of English", text: `<blockquote>We had just gotten to the Accident and Emergency Unit of the hospital when my uncle, Uncle Deji, shouted those words. It was on a Monday morning as we embarked on a trip to the zoo with my uncle and my dad who was driving. My father’s seizure caught us off guard. His eyes widened, his lips parted in ragged gasp, and his face stretched taut, muscles rigid with desperation.</blockquote> The narrator’s mood in the passage is best described as ______.`, options: ["cheerful", "terrified and anxious", "indifferent", "humorous"], answer: 1, explanation: "The narrator describes terror, panic and anxiety during the father's seizure." },
  { section: "Use of English", text: "The expression “caught us off guard” means ______.", options: ["surprised us", "protected us", "entertained us", "delayed us"], answer: 0, explanation: "To catch someone off guard is to surprise them unexpectedly." },
  { section: "Use of English", text: "In the passage, “taut” means ______.", options: ["relaxed", "tight or stretched", "pale", "weak"], answer: 1, explanation: "Taut means tightly stretched or tense." },
  { section: "Use of English", text: "The passage is mainly ______.", options: ["argumentative", "narrative", "expository", "persuasive"], answer: 1, explanation: "It tells a story of events, so it is narrative." },
  { section: "Use of English", text: "Choose the option nearest in meaning to “serenaded” as used in “the road stretched before us, serenaded with the drone of the engine.”", options: ["accompanied", "blocked", "repaired", "abandoned"], answer: 0, explanation: "Serenaded here means accompanied by sound." },
  { section: "Use of English", text: "Choose the correct option: “Neither the nurses nor the doctor ______ present when the seizure began.”", options: ["were", "was", "are", "have been"], answer: 1, explanation: "With neither...nor, the verb agrees with the nearer subject: doctor = was." },
  { section: "Use of English", text: "Choose the correct option: “He drove ______ an insane speed to the nearest hospital.”", options: ["in", "on", "at", "by"], answer: 2, explanation: "The correct preposition is 'at' an insane speed." },
  { section: "Use of English", text: "The idiom “lose my cool” means to ______.", options: ["become agitated or upset", "feel cold", "become famous", "lose money"], answer: 0, explanation: "To lose one's cool means to become angry or agitated." },
  { section: "Use of English", text: "Which word has the same vowel sound as “bird”?", options: ["heard", "bread", "beard", "board"], answer: 0, explanation: "Heard and bird share the /ɜː/ vowel sound." },
  { section: "Use of English", text: "In the word “hospital”, the primary stress is on the ______ syllable.", options: ["first", "second", "third", "fourth"], answer: 0, explanation: "HOS-pi-tal: primary stress is on the first syllable." }
];

const TOTAL_TIME = 35 * 60;
let timeLeft = TOTAL_TIME;
let current = 0;
let submitted = false;
let answers = Array(questions.length).fill(null);
let timerId = null;

const timerEl = document.getElementById("timer");
const sectionLabel = document.getElementById("sectionLabel");
const questionNo = document.getElementById("questionNo");
const questionText = document.getElementById("questionText");
const optionsEl = document.getElementById("options");
const explanationEl = document.getElementById("explanation");
const paletteEl = document.getElementById("palette");
const prevBtn = document.getElementById("prevBtn");
const nextBtn = document.getElementById("nextBtn");
const submitBtn = document.getElementById("submitBtn");
const restartBtn = document.getElementById("restartBtn");
const resultEl = document.getElementById("result");

function updateTimer() {
  const min = Math.floor(timeLeft / 60);
  const sec = timeLeft % 60;
  timerEl.textContent = `${String(min).padStart(2, "0")}:${String(sec).padStart(2, "0")}`;
}

function startTimer() {
  timerId = setInterval(() => {
    if (submitted) return;
    timeLeft--;
    updateTimer();
    if (timeLeft <= 0) {
      clearInterval(timerId);
      submitExam(true);
    }
  }, 1000);
}

function renderPalette() {
  paletteEl.innerHTML = "";
  questions.forEach((q, i) => {
    const btn = document.createElement("button");
    btn.className = "qbtn";
    btn.textContent = i + 1;
    if (answers[i] !== null) btn.classList.add("answered");
    if (i === current) btn.classList.add("current");
    if (submitted) {
      if (answers[i] === q.answer) btn.classList.add("correct");
      else btn.classList.add("wrong");
    }
    btn.onclick = () => {
      current = i;
      renderQuestion();
      renderPalette();
    };
    paletteEl.appendChild(btn);
  });
}

function renderQuestion() {
  const q = questions[current];
  sectionLabel.textContent = q.section;
  questionNo.textContent = `Question ${current + 1} of ${questions.length}`;
  questionText.innerHTML = q.text;

  optionsEl.innerHTML = "";
  q.options.forEach((opt, i) => {
    const label = document.createElement("label");
    label.className = "option";
    const input = document.createElement("input");
    input.type = "radio";
    input.name = "opt";
    input.value = i;
    input.checked = answers[current] === i;
    input.disabled = submitted;

    if (submitted) {
      if (i === q.answer) label.classList.add("correct");
      if (answers[current] === i && i !== q.answer) label.classList.add("wrong");
    }

    input.addEventListener("change", () => {
      answers[current] = i;
      renderPalette();
    });

    label.appendChild(input);
    label.appendChild(document.createTextNode(`${String.fromCharCode(65 + i)}. ${opt}`));
    optionsEl.appendChild(label);
  });

  if (submitted) {
    const selected = answers[current];
    const selectedText = selected === null ? "Not answered" : `${String.fromCharCode(65 + selected)}. ${q.options[selected]}`;
    explanationEl.style.display = "block";
    explanationEl.innerHTML = `
      <strong>Your answer:</strong> ${selectedText}<br>
      <strong>Correct answer:</strong> ${String.fromCharCode(65 + q.answer)}. ${q.options[q.answer]}<br>
      <strong>Explanation:</strong> ${q.explanation}
    `;
  } else {
    explanationEl.style.display = "none";
    explanationEl.innerHTML = "";
  }

  prevBtn.disabled = current === 0;
  nextBtn.disabled = current === questions.length - 1;
}

function submitExam(auto = false) {
  if (submitted) return;

  if (!auto) {
    const unanswered = answers.filter(a => a === null).length;
    const message = unanswered > 0
      ? `You have ${unanswered} unanswered question(s). Submit anyway?`
      : "Submit your answers now?";
    if (!confirm(message)) return;
  }

  submitted = true;
  clearInterval(timerId);
  submitBtn.disabled = true;
  restartBtn.style.display = "inline-block";

  let score = 0;
  const sectionStats = {};

  questions.forEach((q, i) => {
    if (!sectionStats[q.section]) sectionStats[q.section] = { correct: 0, total: 0 };
    sectionStats[q.section].total++;
    if (answers[i] === q.answer) {
      score++;
      sectionStats[q.section].correct++;
    }
  });

  const percentage = Math.round((score / questions.length) * 100);
  let feedback = "";
  if (score >= 25) feedback = "Strong syllabus coverage. Focus on timed practice and weak areas.";
  else if (score >= 18) feedback = "Developing. Revise the topics where you missed questions.";
  else feedback = "Weak. Begin with the syllabus topics and prescribed texts systematically.";

  let breakdown = "";
  for (const sec in sectionStats) {
    breakdown += `<div>${sec}: <strong>${sectionStats[sec].correct}/${sectionStats[sec].total}</strong></div>`;
  }

  resultEl.style.display = "block";
  resultEl.innerHTML = `
    <h3 style="margin-top:0;">Result</h3>
    <p><strong>Score:</strong> ${score} / ${questions.length} (${percentage}%)</p>
    <p><strong>Feedback:</strong> ${feedback}</p>
    <p><strong>Section breakdown:</strong></p>
    ${breakdown}
  `;

  renderPalette();
  renderQuestion();
}

prevBtn.addEventListener("click", () => {
  if (current > 0) {
    current--;
    renderQuestion();
    renderPalette();
  }
});

nextBtn.addEventListener("click", () => {
  if (current < questions.length - 1) {
    current++;
    renderQuestion();
    renderPalette();
  }
});

submitBtn.addEventListener("click", () => submitExam(false));
restartBtn.addEventListener("click", () => location.reload());

updateTimer();
renderPalette();
renderQuestion();
startTimer();
</script>
</body>
</html>
