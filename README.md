<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Body OS | Keepin' You Sorted</title>

<style>
/* ========================== THEME ========================== */
:root{
  --accent:#00ffcc;
  --warning:#ff4757;
  --bg:#0d1117;
  --panel:#11161d;
  --card:#161b22;
  --border:#30363d;
  --text:#edf2f7;
  --text-soft:#9aa5b1;
  --green:#00ff88;
  --red:#ff4b4b;
}

*{box-sizing:border-box}
body{
  margin:0;display:flex;height:100vh;background:var(--bg);
  font-family:"Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif;color:var(--text);overflow:hidden;
}

/* ======================== SIDEBAR ========================= */
nav{
  width:260px;background:var(--panel);border-right:1px solid var(--border);
  display:flex;flex-direction:column;flex-shrink:0;z-index:5;
}
.nav-header{
  padding:22px;border-bottom:1px solid var(--border);
  font-weight:900;font-size:1.3rem;color:var(--accent);letter-spacing:.5px;
}
.nav-scroll{flex:1;overflow-y:auto}
.cat-label{
  padding:18px 20px 6px;color:var(--accent);font-size:.7rem;text-transform:uppercase;letter-spacing:2px;opacity:.75;
}
.menu-btn{
  width:100%;background:none;border:none;color:var(--text-soft);
  padding:12px 20px;text-align:left;cursor:pointer;font-size:.95rem;border-left:3px solid transparent;display:flex;gap:8px;align-items:center;justify-content:space-between;
}
.menu-btn:hover{background:rgba(255,255,255,.05)}
.menu-btn.done{color:var(--accent);border-left-color:var(--accent)}
.dot{display:inline-block;width:6px;height:6px;border-radius:50%;background:#30363d;margin-left:auto}

/* Reset */
.btn-reset{
  margin:16px 20px 20px;padding:10px;border:1px solid var(--warning);color:var(--warning);
  background:transparent;border-radius:6px;cursor:pointer;font-size:.7rem;opacity:.7;
}
.btn-reset:hover{opacity:1}

/* ========================= MAIN ========================== */
main{flex:1;position:relative;background-size:cover;background-position:center}
.bg-overlay{position:absolute;inset:0;background:rgba(0,0,0,.65);backdrop-filter:blur(6px);z-index:1;}

header{
  position:relative;z-index:2;padding:12px 18px;display:flex;align-items:center;gap:16px;
  border-bottom:1px solid var(--border);background:rgba(0,0,0,.35);flex-wrap:wrap;
}
#active-title{font-size:.8rem;color:#9aa5b1;letter-spacing:2px;font-weight:700;margin-right:auto}

.header-right{display:flex;align-items:center;gap:14px}

/* Level badge + animation */
.level-badge{
  position:relative;min-width:56px;height:56px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;background:#0f1720;border:1px solid var(--border);
  box-shadow:inset 0 0 0 2px rgba(0,255,204,.06);
  font-weight:800;color:#fff
}
.level-badge.pop{
  animation:badge-pop 450ms cubic-bezier(.2,.9,.2,1) both;
  box-shadow:0 0 24px rgba(0,255,204,.6), inset 0 0 0 2px rgba(0,255,204,.15);
}
@keyframes badge-pop{
  0%{transform:scale(1)}
  30%{transform:scale(1.18)}
  60%{transform:scale(0.96)}
  100%{transform:scale(1)}
}
#level-num{font-size:1rem}

/* Progress bar */
.progress-wrap{display:flex;align-items:center;gap:10px;min-width:220px}
.progress-text{font-size:.8rem;color:var(--text-soft)}
.progress-bar{
  width:180px;height:8px;background:#0f1720;border:1px solid var(--border);border-radius:999px;overflow:hidden;
}
.progress-fill{
  height:100%;width:0;background:linear-gradient(90deg,var(--accent),#7fffd4);
  box-shadow:0 0 12px rgba(0,255,204,.5);transition:width .35s ease;
}

/* Display area */
#display-area{position:relative;z-index:2;padding:20px;overflow-y:auto;max-height:calc(100vh - 70px)}
.card{
  background:var(--card);border:1px solid var(--border);border-radius:10px;padding:18px;margin-bottom:18px;box-shadow:0 10px 30px rgba(0,0,0,.35);
}
h2{margin:0 0 6px 0}
.card-label{display:block;font-size:.65rem;color:var(--accent);text-transform:uppercase;font-weight:800;letter-spacing:1px;margin-bottom:8px}

/* ----------------- THREE BOX GRID ----------------- */
.info-grid{
  display:grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap:14px;
  margin-top:12px;
}

.info-box{
  background:#1b222b;
  border:1px solid var(--border);
  border-radius:10px;
  padding:14px;
  box-shadow:0 6px 18px rgba(0,0,0,.25);
}

.info-title{
  font-weight:800;
  color:var(--accent);
  margin-bottom:8px;
}

.info-body{
  color:var(--text-soft);
  line-height:1.6;
}

/* Start Question button */
.start-btn{
  margin-top:14px;
  display:inline-flex;
  align-items:center;
  gap:8px;
  background:transparent;
  color:var(--accent);
  border:1px solid var(--accent);
  padding:10px 14px;
  border-radius:8px;
  cursor:pointer;
  font-weight:700;
  letter-spacing:.3px;
}
.start-btn:hover{
  background:rgba(0,255,204,.08);
}

/* --------- ANSWER BUTTON VISUAL UPGRADE --------- */
.answers{
  display:grid;grid-template-columns:1fr;gap:10px;margin-top:12px;
}
.ans-btn {
  width:100%;
  text-align:left;
  padding:16px;
  background:#1b222b;
  border:2px solid var(--border);
  color:#fff;
  border-radius:10px;
  cursor:pointer;
  font-size:1.05rem;
  transition:0.25s ease;
}
.ans-btn:hover {
  border-color:var(--accent);
  background:#1e2b33;
}
.ans-btn.correct {
  background:rgba(0,255,140,0.18);
  border-color:var(--green);
  color:var(--green);
  box-shadow:0 0 15px rgba(0,255,140,0.45);
  font-weight:700;
}
.ans-btn.incorrect {
  background:rgba(255,60,60,0.18);
  border-color:var(--red);
  color:var(--red);
  box-shadow:0 0 12px rgba(255,60,60,0.4);
  font-weight:700;
}

/* --------- CORRECT ANSWER OVERLAY --------- */
.answers-card { position: relative; } /* to contain overlay */

.answer-overlay {
  position:absolute;
  inset:0;
  display:none;              /* toggled to flex */
  align-items:center;
  justify-content:center;
  background:rgba(0,0,0,0.55);
  backdrop-filter: blur(4px);
  z-index:10;
}

.overlay-box{
  background:#0f1720;
  border:2px solid var(--green);
  box-shadow:0 0 24px rgba(0,255,140,0.35);
  border-radius:12px;
  padding:18px 20px;
  max-width:560px;
  width:min(92%, 560px);
  text-align:left;
}
.overlay-title{
  font-weight:900;
  font-size:1.2rem;
  color:var(--green);
  letter-spacing:0.5px;
  margin-bottom:10px;
}
.overlay-msg{
  color:var(--text-soft);
  line-height:1.5;
}
.overlay-section{ margin-top:8px; }
.overlay-section b{ color:var(--text); }

.overlay-close{
  margin-top:14px;
  display:inline-block;
  padding:8px 14px;
  background:#14232b;
  color:#fff;
  border:1px solid var(--green);
  border-radius:8px;
  cursor:pointer;
}
.overlay-close:hover{ background:#16333d; }

/* Level-up particles */
.particle{
  position:fixed;width:8px;height:8px;border-radius:2px;background:var(--accent);pointer-events:none;z-index:9999;
  filter:drop-shadow(0 0 6px rgba(0,255,204,.8));
}

/* Mobile */
@media(max-width:900px){
  nav{width:210px}
  .progress-wrap{min-width:160px}
  .progress-bar{width:140px}
  #display-area{padding:16px}
  .info-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<!-- ============ SIDEBAR ============ -->
<nav>
  <div class="nav-header">BODY <span style="color:#fff">OS</span> – Keepin' You Sorted</div>
  <div id="nav-list" class="nav-scroll"></div>
  <button id="reset-trigger" class="btn-reset">BIN ALL PROGRESS</button>
</nav>

<!-- ============= MAIN ============= -->
<main id="main-bg">
  <div class="bg-overlay"></div>

  <header>
    <span id="active-title">READY TO LEARN</span>

    <div class="header-right">
      <div class="level-badge" id="level-badge" title="Your Level">
        Lv&nbsp;<span id="level-num">1</span>
      </div>

      <div class="progress-wrap" title="Overall progress">
        <div class="progress-bar"><div id="progress-fill" class="progress-fill"></div></div>
        <div class="progress-text">SORTED: <span id="stat-pct">0</span>%</div>
      </div>
    </div>
  </header>

  <div id="display-area"></div>
</main>

<!-- Single, valid audio element -->
<audio id="levelUpSound" src="Powerup5.wav" preload="auto"></audio>

<script>
/* ============================================================
   DATASET – easier everyday language
   ============================================================ */
const database = [
    // SKIN & SHIELD
    {
        cat: "Skin & Shield",
        title: "Hand Washing",
        bg: "https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1000",
        what: "Your skin's got tiny grooves, like tyre treads. Soap grabs the grease and dirt and pulls the germs out of those grooves.",
        why: "It actually gets rid of the germs instead of just spreading them around with water.",
        fail: "Germs stay hidden in the grooves and can make you poorly easier.",
        q: "Why do we need soap when washing our hands?",
        answers: [
            {text: "Soap lifts germs off your skin properly.", correct: true},
            {text: "Soap melts dirt with heat.", correct: false},
            {text: "Soap freezes germs so they drop off.", correct: false},
            {text: "Soap just makes bubbles to look clean.", correct: false}
        ]
    },
    {
        cat: "Skin & Shield",
        title: "Body Washing",
        bg: "https://images.unsplash.com/photo-1559592481-74488ea56143?auto=format&fit=crop&q=80&w=1000",
        what: "You lose lots of dead skin cells every day — about 40,000 an hour. They mix with sweat and block your pores (your skin's tiny vents).",
        why: "Washing clears the pores so your skin can breathe and stay fresh.",
        fail: "Blocked pores mean more sweat builds up, more smell, and spotty skin.",
        q: "What does having a shower actually help with?",
        answers: [
            {text: "It washes off sweat and dead skin so your pores stay clear.", correct: true},
            {text: "It makes your skin waterproof.", correct: false},
            {text: "It boosts your skin's electric charge.", correct: false},
            {text: "It kills all bacteria forever.", correct: false}
        ]
    },
    {
        cat: "Skin & Shield",
        title: "Deodorant",
        bg: "https://images.unsplash.com/photo-1619451427882-6aaaded0cc61?auto=format&fit=crop&q=80&w=1000",
        what: "Bacteria on your skin eat sweat and give off a smelly gas — that's what makes your pits smell.",
        why: "Deodorant stops the bacteria from spreading and making the smell stronger.",
        fail: "The bacteria keep multiplying and give off more gases casuing body odour.",
        q: "What actually causes armpit smell?",
        answers: [
            {text: "Bacteria break down sweat and dead skin cells that make the smell.", correct: true},
            {text: "Your sweat comes out already smelly.", correct: false},
            {text: "It's just air trapped under your arms.", correct: false},
            {text: "Your skin gets too hot and smells.", correct: false}
        ]
    },
    {
        cat: "Skin & Shield",
        title: "Sunscreen",
        bg: "https://images.unsplash.com/photo-1521223344201-d169129f7b7d?auto=format&fit=crop&q=80&w=1000",
        what: "Sun rays are like invisible damage that harms your skin cells over time.",
        why: "Sunscreen blocks or soaks up those rays so your skin doesn't get burned or damaged long-term.",
        fail: "Burns now, and bigger skin problems later.",
        q: "What does sunscreen mainly protect you from?",
        answers: [
            {text: "It blocks harmful sun rays that hurt your skin.", correct: true},
            {text: "It helps your skin take in more heat.", correct: false},
            {text: "It cools your skin by freezing the sun.", correct: false},
            {text: "It fixes damaged skin straight away.", correct: false}
        ]
    },

    // DENTAL LAB
    {
        cat: "Dental Lab",
        title: "Brushing",
        bg: "https://images.unsplash.com/photo-1588943211346-0908a1fb0b01?auto=format&fit=crop&q=80&w=1000",
        what: "Bacteria build up a sticky layer (plaque) on your teeth. They eat sugar and make acid that eats away at your tooth's hard outer layer.",
        why: "Brushing gets rid of the plaque before the acid can do damage.",
        fail: "Holes in your teeth and toothache coming.",
        q: "Why do we need to brush our teeth?",
        answers: [
            {text: "To get rid of plaque before it hurts your teeth.", correct: true},
            {text: "To make your teeth shiny for better grip.", correct: false},
            {text: "To sharpen your teeth edges.", correct: false},
            {text: "To make teeth harder every day.", correct: false}
        ]
    },
    {
        cat: "Dental Lab",
        title: "Flossing",
        bg: "https://images.unsplash.com/photo-1606811841689-23dfddce3e95?auto=format&fit=crop&q=80&w=1000",
        what: "Your brush misses gaps between your teeth. Food gets stuck there and rots, feeding more bacteria and acid.",
        why: "Flossing cleans those gaps where most gum trouble starts.",
        fail: "Gums get sore and weak, teeth can get loose.",
        q: "Why is flossing important?",
        answers: [
            {text: "It cleans between teeth where your brush can't reach.", correct: true},
            {text: "It sharpens your teeth.", correct: false},
            {text: "It adds minerals to your gums.", correct: false},
            {text: "It makes teeth grow faster.", correct: false}
        ]
    },

    // MAINTENANCE
    {
        cat: "Maintenance",
        title: "Screen Time",
        bg: "https://images.unsplash.com/photo-1547082299-de196ea013d6?auto=format&fit=crop&q=80&w=1000",
        what: "Screens give off blue light that tricks your brain into thinking it's still daytime.",
        why: "Cutting screens an hour before bed lets your brain wind down properly for sleep.",
        fail: "Harder to fall asleep, and you feel tired for the next day.",
        q: "How does screen time before bed affect your brain?",
        answers: [
            {text: "Blue light makes it harder for your brain to switch off and sleep.", correct: true},
            {text: "It drains your eyes like a battery.", correct: false},
            {text: "It builds pressure in your head straight away.", correct: false},
            {text: "It keeps your brain awake for safety.", correct: false}
        ]
    },
    {
        cat: "Maintenance",
        title: "Clean Bedroom",
        bg: "https://images.unsplash.com/photo-1522771739844-6a9f6d5f14af?auto=format&fit=crop&q=80&w=1000",
        what: "Mess and dust make the air stuffy and your mind busier when you're trying to relax.",
        why: "A tidy room means cleaner air and less stress so you rest better.",
        fail: "More stress and rubbish sleep.",
        q: "Why is it helpful to keep your bedroom clean?",
        answers: [
            {text: "It cuts stress and gives you cleaner air to breathe.", correct: true},
            {text: "It makes the room look bigger.", correct: false},
            {text: "It boosts your energy automatically.", correct: false},
            {text: "It gets rid of germs in the air forever.", correct: false}
        ]
    },
    {
        cat: "Maintenance",
        title: "Going to the Gym",
        bg: "https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&q=80&w=1000",
        what: "Your muscles need use or they get weak and floppy.",
        why: "Exercise pushes your body to get stronger and work better.",
        fail: "You end up feeling weak and less steady.",
        q: "Why is going to the gym or exercising important?",
        answers: [
            {text: "It makes your muscles stronger and keeps your body working well.", correct: true},
            {text: "It burns water out of your muscles.", correct: false},
            {text: "It stops bones growing too long.", correct: false},
            {text: "It speeds up your metabolism forever overnight.", correct: false}
        ]
    },
    {
        cat: "Maintenance",
        title: "Posture Check",
        bg: "https://images.unsplash.com/photo-1518458028785-8fbcd101ebb9?auto=format&fit=crop&q=80&w=1000",
        what: "Slouching squashes your nerves and cuts how much air your lungs can take — up to 30% less.",
        why: "Standing or sitting straight keeps nerves happy and lungs full.",
        fail: "Back pain, pinched nerves, and feeling short of breath.",
        q: "Why does good posture matter?",
        answers: [
            {text: "It helps your nerves and lungs do their job properly.", correct: true},
            {text: "It makes you look shorter.", correct: false},
            {text: "It stops bones bending forward for good.", correct: false},
            {text: "It adds strength to your spine automatically.", correct: false}
        ]
    },

    // THE ENGINE
    {
        cat: "The Engine",
        title: "Deep Sleep",
        bg: "https://images.unsplash.com/photo-1511295742364-91190082da12?auto=format&fit=crop&q=80&w=1000",
        what: "When you're in deep sleep, your brain washes out all the waste and junk that built up during the day.",
        why: "It clears your head so you think sharp and feel good tomorrow.",
        fail: "You wake up foggy, forgetful, and in a bad mood.",
        q: "What does your brain do during deep sleep?",
        answers: [
            {text: "It cleans out waste so you think better the next day.", correct: true},
            {text: "It switches off completely to save power.", correct: false},
            {text: "It stores dreams in your skin.", correct: false},
            {text: "It reboots all memories at once.", correct: false}
        ]
    },
    {
        cat: "The Engine",
        title: "Hydration",
        bg: "https://images.unsplash.com/photo-1548839140-29a749e1cf4d?auto=format&fit=crop&q=80&w=1000",
        what: "Your blood is mostly water. When you're low on water, blood gets thick and your brain shrinks a tiny bit.",
        why: "Plenty of water keeps everything flowing smooth — oxygen gets to your brain fast.",
        fail: "Thick blood, headaches, and low energy.",
        q: "Why can being dehydrated give you headaches?",
        answers: [
            {text: "Your brain shrinks a bit and pulls on your skull.", correct: true},
            {text: "Your skull gets too heavy for your neck.", correct: false},
            {text: "Your eyes heat up and push the brain.", correct: false},
            {text: "Your brain loses power and shuts down.", correct: false}
        ]
    },

    // FUEL INTAKE
    {
        cat: "Fuel Intake",
        title: "Protein Levels",
        bg: "https://images.unsplash.com/photo-1532550907401-a500c9a57435?auto=format&fit=crop&q=80&w=1000",
        what: "Protein gives your body the building blocks to fix and repair muscles, skin, hair — everything.",
        why: "It's what your body uses to rebuild after wear and tear.",
        fail: "Slow healing and losing muscle over time.",
        q: "Why does your body need protein?",
        answers: [
            {text: "It gives quick energy bursts.", correct: false},
            {text: "It makes your heart beat faster forever.", correct: false},
            {text: "It gives your body parts to repair and build itself.", correct: true},
            {text: "It powers your lungs like a battery.", correct: false}
        ]
    },
    {
        cat: "Fuel Intake",
        title: "Sugar Spikes",
        bg: "https://images.unsplash.com/photo-1594911772125-07fc7a2d8d9f?auto=format&fit=crop&q=80&w=1000",
        what: "Too much sugary stuff gives a fast energy high, then a big drop — like a rollercoaster.",
        why: "Steady energy is better — no crashes, no brain fog.",
        fail: "You crash hard, feel tired, moody, and store more fat.",
        q: "Why is it better to avoid big sugar highs and crashes?",
        answers: [
            {text: "They give energy spikes then big crashes.", correct: true},
            {text: "They slow your blood down.", correct: false},
            {text: "They overheat your brain fast.", correct: false},
            {text: "They make your heart skip on purpose.", correct: false}
        ]
    }
];

/* ============================================================
   STATE & ELEMENT REFERENCES
   ============================================================ */
const STORAGE_KEY = "body_os_v14";
let progress = JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
const navList = document.getElementById("nav-list");
const displayArea = document.getElementById("display-area");
const mainBg = document.getElementById("main-bg");
const statPct = document.getElementById("stat-pct");
const progressFill = document.getElementById("progress-fill");
const levelBadge = document.getElementById("level-badge");
const levelNumEl = document.getElementById("level-num");
const levelUpAudio = document.getElementById("levelUpSound");
const MODULES_PER_LEVEL = 3;

let currentItem = null;

/* ============================================================
   BUILD NAV
   ============================================================ */
function buildNav(){
  navList.innerHTML = "";
  const groups = {};
  database.forEach(i => { if(!groups[i.cat]) groups[i.cat]=[]; groups[i.cat].push(i); });

  for(const cat in groups){
    const label = document.createElement("div");
    label.className = "cat-label";
    label.textContent = cat;
    navList.appendChild(label);

    groups[cat].forEach(item=>{
      const btn = document.createElement("button");
      btn.className = `menu-btn ${progress.includes(item.title)?"done":""}`;
      btn.innerHTML = `<span>${item.title}</span><span class="dot"></span>`;
      btn.addEventListener("click", ()=> showModule(item));
      navList.appendChild(btn);
    });
  }
  updateProgressUI();
}

/* ============================================================
   SHUFFLE (Fisher–Yates)
   ============================================================ */
function shuffle(arr){
  const a = [...arr];
  for(let i=a.length-1;i>0;i--){
    const j = Math.floor(Math.random()*(i+1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

/* ============================================================
   NEXT MODULE HELPERS
   ============================================================ */
function getNextItem(item){
  const idx = database.findIndex(d => d.title === item.title);
  if (idx === -1) return null;
  const nextIdx = (idx + 1) % database.length;
  return database[nextIdx];
}
function goToNextFrom(item){
  const next = getNextItem(item);
  if (next) showModule(next);
}

/* ============================================================
   RENDER MODULE
   ============================================================ */
function showModule(item){
  currentItem = item;
  document.getElementById("active-title").innerText = item.title.toUpperCase();
  mainBg.style.backgroundImage = `url('${item.bg}')`;
  displayArea.innerHTML = "";

  const card = document.createElement("div");
  card.className = "card";

  const cl = document.createElement("span");
  cl.className = "card-label";
  cl.textContent = "How It Works";

  const h2 = document.createElement("h2");
  h2.textContent = item.title;

  const grid = document.createElement("div"); grid.className = "info-grid";
  grid.appendChild(infoBox("🧠 How It Works", item.what));
  grid.appendChild(infoBox("⚙️ Why It Matters", item.why));
  grid.appendChild(infoBox("⚠️ If You Skip It", item.fail));

  const startBtn = document.createElement("button");
  startBtn.className = "start-btn";
  startBtn.type = "button";
  startBtn.innerHTML = `▶ Let's Do the Question`;
  startBtn.addEventListener("click", ()=>{
    questionWrap.style.display = "block";
    card.classList.add("answers-card");
    questionWrap.scrollIntoView({behavior:"smooth", block:"start"});
    const firstAns = questionWrap.querySelector(".ans-btn");
    if (firstAns) firstAns.focus();
  });

  const questionWrap = document.createElement("div");
  questionWrap.style.display = "none";

  const qLabel = document.createElement("span");
  qLabel.className = "card-label";
  qLabel.textContent = `Question on ${item.title}`;

  const qH3 = document.createElement("h3");
  qH3.textContent = item.q;

  const answersWrap = document.createElement("div"); answersWrap.className = "answers";
  shuffle(item.answers).forEach(ans=>{
    const ab = document.createElement("button");
    ab.className = "ans-btn";
    ab.textContent = ans.text;
    ab.addEventListener("click", ()=> checkAnswer(ans.correct, item.title, ab, card, item));
    answersWrap.appendChild(ab);
  });

  const fb = document.createElement("div"); fb.id = "feedback-log"; fb.style.display = "none";

  const overlay = document.createElement("div");
  overlay.className = "answer-overlay";
  overlay.setAttribute('role','dialog');
  overlay.setAttribute('aria-modal','true');
  overlay.innerHTML = `
    <div class="overlay-box">
      <div class="overlay-title">Spot On!</div>
      <div class="overlay-msg">
        <div class="overlay-section"><b>Why it works:</b> <span class="ov-reason"></span></div>
        <div class="overlay-section"><b>If you skip it:</b> <span class="ov-cons"></span></div>
      </div>
      <button class="overlay-close" type="button">Got It – Next</button>
    </div>
  `;
  overlay.addEventListener('click', (e)=>{ if (e.target === overlay) hideOverlay(overlay); });
  overlay.querySelector('.overlay-close').addEventListener('click', ()=> hideOverlay(overlay));

  card.appendChild(cl);
  card.appendChild(h2);
  card.appendChild(grid);
  card.appendChild(startBtn);

  questionWrap.appendChild(qLabel);
  questionWrap.appendChild(qH3);
  questionWrap.appendChild(answersWrap);
  questionWrap.appendChild(fb);

  card.appendChild(questionWrap);
  card.appendChild(overlay);

  displayArea.appendChild(card);
}

function infoBox(titleText, bodyText){
  const box = document.createElement("div"); box.className = "info-box";
  const title = document.createElement("div"); title.className = "info-title"; title.textContent = titleText;
  const body = document.createElement("div"); body.className = "info-body"; body.textContent = bodyText;
  box.appendChild(title); box.appendChild(body);
  return box;
}

/* ============================================================
   OVERLAY HELPERS
   ============================================================ */
function showOverlay(overlay, onClose){
  overlay.style.display = 'flex';
  const closeBtn = overlay.querySelector('.overlay-close');
  if (closeBtn) closeBtn.focus();

  const escHandler = (e)=>{
    if(e.key === 'Escape' && overlay.style.display === 'flex'){
      hideOverlay(overlay);
    }
  };
  overlay._escHandler = escHandler;
  document.addEventListener('keydown', escHandler);

  overlay._onClose = onClose || null;
}
function hideOverlay(overlay){
  overlay.style.display = 'none';
  if (overlay._escHandler){
    document.removeEventListener('keydown', overlay._escHandler);
    overlay._escHandler = null;
  }
  if (typeof overlay._onClose === 'function'){
    const cb = overlay._onClose;
    overlay._onClose = null;
    cb();
  }
}

/* ============================================================
   ANSWER CHECKING + LEVEL-UP
   ============================================================ */
function checkAnswer(isCorrect, title, btn, card, itemRef){
  const fb = card.querySelector("#feedback-log");
  const overlay = card.querySelector(".answer-overlay");

  const levelBefore = getLevel(progress.length);
  card.querySelectorAll(".ans-btn").forEach(b=>b.classList.remove("correct","incorrect"));

  if(isCorrect){
    btn.classList.add("correct");

    const reasonEl = overlay.querySelector(".ov-reason");
    const consEl   = overlay.querySelector(".ov-cons");
    if (reasonEl) reasonEl.textContent = itemRef.why;
    if (consEl)   consEl.textContent   = itemRef.fail;

    showOverlay(overlay, ()=> { goToNextFrom(itemRef); });

    fb.style.display = "none";

    if(!progress.includes(title)){
      progress.push(title);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
      buildNav();

      const levelAfter = getLevel(progress.length);
      if(levelAfter > levelBefore){ doLevelUp(levelAfter); }
    }
  } else {
    btn.classList.add("incorrect");
    fb.style.display = "block";
    fb.textContent = "✗ Wrong – have another go.";
  }
}

/* ============================================================
   PROGRESS + LEVEL SYSTEM
   ============================================================ */
function getLevel(completed){
  return Math.floor(completed / MODULES_PER_LEVEL) + 1;
}

function updateProgressUI(){
  const pct = Math.round((progress.length / database.length) * 100);
  statPct.textContent = pct;
  progressFill.style.width = pct + "%";
  levelNumEl.textContent = getLevel(progress.length);
}

function doLevelUp(newLevel){
  levelBadge.classList.add("pop");
  setTimeout(()=>levelBadge.classList.remove("pop"),600);
  spawnParticles(levelBadge, 26);
  playLevelUpSound();
}

/* ============================================================
   PARTICLE EFFECT
   ============================================================ */
function spawnParticles(targetEl, count=26){
  const rect=targetEl.getBoundingClientRect();
  const cx=rect.left+rect.width/2;
  const cy=rect.top+rect.height/2;

  for(let i=0;i<count;i++){
    const p=document.createElement("span");
    p.className="particle";
    p.style.left=cx+"px";
    p.style.top=cy+"px";
    document.body.appendChild(p);

    const angle=Math.PI*2*(i/count)+Math.random()*0.3;
    const dist=60+Math.random()*60;
    const dx=Math.cos(angle)*dist;
    const dy=Math.sin(angle)*dist;

    p.animate([
      {transform:"translate(0,0) scale(1)", opacity:1},
      {transform:`translate(\( {dx}px, \){dy}px) scale(0)`, opacity:0}
    ],{duration:800+Math.random()*400, easing:"cubic-bezier(.2,.7,.2,1)"})
    .onfinish=()=>p.remove();
  }
}

/* ============================================================
   SOUND
   ============================================================ */
function playLevelUpSound(){
  try{
    const snd = levelUpAudio.cloneNode();
    snd.volume = 0.8;
    snd.play();
  }catch(e){
    console.log("Audio didn't play – that's okay");
  }
}

/* ============================================================
   RESET DATA
   ============================================================ */
document.getElementById("reset-trigger").onclick=()=>{
  if(confirm("Bin all your progress?")){
    localStorage.removeItem(STORAGE_KEY);
    progress=[];
    buildNav();
    displayArea.innerHTML="";
    document.getElementById("active-title").innerText="READY TO LEARN";
  }
};

/* ============================================================
   START
   ============================================================ */
buildNav();
if (database.length) showModule(database[0]);
</script>
</body>
</html> 
