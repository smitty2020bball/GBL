
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Goons Basketball League</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@500;600;700;800;900&family=Inter:wght@400;500;600;700;800&display=swap');

:root {
  --orange:#ff6b18;
  --dark:#101010;
  --panel:#191919;
  --line:#303030;
}

* { box-sizing:border-box; }

body {
  margin:0;
  background:var(--dark);
  color:white;
  font-family:Inter,Arial,sans-serif;
}

header {
  padding:34px 20px 25px;
  text-align:center;
  background:linear-gradient(135deg,#171717,#090909);
  border-bottom:3px solid var(--orange);
}

.logo {
  font-family:'Barlow Condensed',sans-serif;
  font-size:clamp(40px,9vw,76px);
  font-weight:900;
  letter-spacing:2px;
  line-height:.95;
}

.logo span { color:var(--orange); }

.subtitle {
  color:#aaa;
  letter-spacing:4px;
  font-size:11px;
  margin-top:12px;
  font-weight:700;
}

nav {
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:8px;
  padding:15px 10px;
  background:#141414;
  position:sticky;
  top:0;
  z-index:10;
  border-bottom:1px solid var(--line);
}

nav button {
  background:#242424;
  border:1px solid #333;
  color:white;
  padding:10px 15px;
  border-radius:7px;
  font-weight:800;
  cursor:pointer;
}

nav button.active,
nav button:hover {
  background:var(--orange);
  border-color:var(--orange);
  color:#111;
}

main {
  max-width:1050px;
  margin:auto;
  padding:22px 15px 55px;
}

.page { display:none; }
.page.active { display:block; }

.section-title {
  font-family:'Barlow Condensed',sans-serif;
  font-size:34px;
  font-weight:900;
  text-transform:uppercase;
  margin:8px 0 18px;
  border-left:5px solid var(--orange);
  padding-left:12px;
}

.hero {
  background:linear-gradient(120deg,#252525,#151515);
  border:1px solid #333;
  border-radius:13px;
  padding:25px;
  margin-bottom:25px;
}

.hero h2 {
  font-family:'Barlow Condensed',sans-serif;
  font-size:36px;
  margin:0 0 8px;
}

.hero p {
  color:#aaa;
  margin:0;
  line-height:1.6;
}

.stats {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin:20px 0;
}

.stat {
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:10px;
  padding:17px;
  text-align:center;
}

.stat strong {
  display:block;
  font-family:'Barlow Condensed',sans-serif;
  font-size:34px;
  color:var(--orange);
}

.stat small {
  color:#aaa;
  font-weight:700;
}

.grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
  gap:13px;
}

.card {
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:11px;
  padding:17px;
}

.team-number {
  color:var(--orange);
  font-size:11px;
  letter-spacing:2px;
  font-weight:900;
}

.card h3 {
  font-family:'Barlow Condensed',sans-serif;
  font-size:27px;
  margin:5px 0 10px;
  text-transform:uppercase;
}

.player {
  padding:8px 0;
  border-top:1px solid #303030;
  color:#ccc;
  font-size:14px;
}

.conference {
  color:var(--orange);
  font-size:11px;
  font-weight:900;
  letter-spacing:2px;
  margin:25px 0 12px;
}

table {
  width:100%;
  border-collapse:collapse;
  background:var(--panel);
  border-radius:10px;
  overflow:hidden;
  font-size:13px;
}

th {
  background:#292929;
  color:var(--orange);
  text-align:left;
  padding:13px 10px;
  font-size:11px;
  letter-spacing:1px;
}

td {
  padding:12px 10px;
  border-bottom:1px solid #303030;
}

tr:last-child td { border-bottom:none; }

.rank {
  color:var(--orange);
  font-weight:900;
}

.playoff-qualifier {
  color:#ffb17d;
  font-weight:800;
}

.game {
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:10px;
  padding:15px;
  margin-bottom:11px;
}

.game-top {
  display:flex;
  justify-content:space-between;
  gap:10px;
  flex-wrap:wrap;
  color:#aaa;
  font-size:11px;
  font-weight:800;
  letter-spacing:1px;
  margin-bottom:12px;
}

.flex-tag { color:var(--orange); }
.saturday-tag { color:white; }

.matchup {
  display:grid;
  grid-template-columns:1fr auto 1fr;
  align-items:center;
  gap:10px;
  font-family:'Barlow Condensed',sans-serif;
  font-size:23px;
  font-weight:800;
}

.matchup div:last-child { text-align:right; }
.vs { color:#666; font-size:15px; }

.score-entry {
  display:flex;
  align-items:center;
  gap:8px;
  margin-top:13px;
}

.score-entry input {
  width:60px;
  background:#292929;
  color:white;
  border:1px solid #444;
  border-radius:6px;
  padding:9px;
  text-align:center;
  font-size:16px;
}

.score-entry button {
  background:var(--orange);
  color:#111;
  border:0;
  padding:10px 13px;
  border-radius:6px;
  font-weight:900;
  cursor:pointer;
}

.result {
  color:#aaa;
  font-size:12px;
  margin-top:10px;
}

.note {
  color:#999;
  font-size:12px;
  line-height:1.6;
  margin-top:15px;
}

.playoff-round {
  border-left:3px solid var(--orange);
  padding:13px 15px;
  background:var(--panel);
  margin-bottom:12px;
  border-radius:0 9px 9px 0;
}

.playoff-round h3 {
  font-family:'Barlow Condensed',sans-serif;
  font-size:23px;
  margin:0 0 5px;
}

footer {
  text-align:center;
  padding:25px;
  border-top:1px solid var(--line);
  color:#777;
  font-size:11px;
  letter-spacing:2px;
}

@media(max-width:500px) {
  .stats { grid-template-columns:1fr 1fr; }
  .matchup { font-size:19px; }
  table { font-size:11px; }
  th,td { padding:10px 6px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">GOONS <span>BASKETBALL</span> LEAGUE</div>
  <div class="subtitle">GBL • 2026–2027 SEASON</div>
</header>

<nav>
  <button class="active" onclick="showPage('home',this)">HOME</button>
  <button onclick="showPage('teams',this)">TEAMS</button>
  <button onclick="showPage('schedule',this)">SCHEDULE</button>
  <button onclick="showPage('standings',this)">STANDINGS</button>
  <button onclick="showPage('playoffs',this)">PLAYOFFS</button>
</nav>

<main>

<section id="home" class="page active">

  <div class="hero">
    <h2>THE SEASON STARTS HERE.</h2>
    <p>Six teams. Two conferences. One championship. Welcome to the Goons Basketball League.</p>
  </div>

  <div class="stats">
    <div class="stat">
      <strong>6</strong>
      <small>TEAMS</small>
    </div>
    <div class="stat">
      <strong>2</strong>
      <small>CONFERENCES</small>
    </div>
    <div class="stat">
      <strong>7</strong>
      <small>GAMES PER TEAM</small>
    </div>
  </div>

  <h2 class="section-title">League Format</h2>

  <div class="card">
    <p>• 6 teams split into Eastern and Western Conferences.</p>
    <p>• Each team plays 7 regular-season games.</p>
    <p>• Each team plays conference opponents twice.</p>
    <p>• Each team plays every opposite-conference team once.</p>
    <p>• Top 2 teams in each conference qualify for playoffs.</p>
    <p>• Four playoff teams compete for the GBL Championship.</p>
  </div>

  <h2 class="section-title">League Teams</h2>
  <div class="grid" id="homeTeams"></div>

</section>

<section id="teams" class="page">

  <h2 class="section-title">League Teams</h2>

  <div class="conference">EASTERN CONFERENCE</div>
  <div class="grid" id="eastTeams"></div>

  <div class="conference">WESTERN CONFERENCE</div>
  <div class="grid" id="westTeams"></div>

</section>

<section id="schedule" class="page">

  <h2 class="section-title">Regular Season Schedule</h2>

  <div class="card" style="margin-bottom:15px">
    <strong style="color:var(--orange)">SCHEDULE RULES</strong>
    <p class="note">
      Saturday games have fixed dates. Every non-Saturday game is a flex
      game and can be played anytime during its listed week.
    </p>
  </div>

  <div id="games"></div>

  <p class="note">
    Enter both scores and press SAVE SCORE. Scores are saved in this
    browser on this device. They do not automatically sync to other devices.
  </p>

</section>

<section id="standings" class="page">

  <h2 class="section-title">League Standings</h2>

  <div class="conference">EASTERN CONFERENCE</div>
  <div id="eastStandings"></div>

  <div class="conference">WESTERN CONFERENCE</div>
  <div id="westStandings"></div>

  <p class="note">
    The top two teams in each conference qualify for playoffs.
    Standings sort by wins, then point differential.
  </p>

</section>

<section id="playoffs" class="page">

  <h2 class="section-title">Road to the Championship</h2>

  <div class="hero">
    <h2>THE GBL PLAYOFFS</h2>
    <p>
      Only the top two teams from each conference qualify.
      Four teams. Two semifinals. One champion.
    </p>
  </div>

  <div class="playoff-round">
    <h3>GBL SEMIFINALS</h3>
    <p>Eastern #1 vs Western #2</p>
    <p>Western #1 vs Eastern #2</p>
  </div>

  <div class="playoff-round">
    <h3>GBL CHAMPIONSHIP</h3>
    <p>Semifinal Winner 1 vs Semifinal Winner 2</p>
  </div>

  <p class="note">
    The top two teams in each conference qualify based on regular-season standings.
  </p>

</section>

</main>

<footer>
  GOONS BASKETBALL LEAGUE • EST. 2026
</footer>

<script>

const teams = [
  {
    id:1,
    name:"Team 1",
    conference:"West",
    players:["Nathan Boyd","Matt Boyd","Eli","Colin"]
  },
  {
    id:2,
    name:"Team 2",
    conference:"East",
    players:["Jonah","Decklan","Evan","Cooper"]
  },
  {
    id:3,
    name:"Bagwells Balls",
    conference:"East",
    players:["Lawson Smith","Bryce","Wyatt","Aaron"]
  },
  {
    id:4,
    name:"Team 4",
    conference:"East",
    players:["Nathan Kosierb","Matthew B","Jack","Easton"]
  },
  {
    id:5,
    name:"Team 5",
    conference:"West",
    players:["Tyler","Noah White","Liam Roberson","Lawton"]
  },
  {
    id:6,
    name:"Team 6",
    conference:"West",
    players:["Liam Holden","Jett","Aidan","Leo"]
  }
];

// 21 games total.
// Every team plays 7 games.
// Saturdays have fixed dates.
// All other games are weekly flex games.

const games = [

  // FLEX GAMES • DECEMBER 28 – JANUARY 4
  ["FLEX GAME • DEC 28 – JAN 4",4,6],
  ["FLEX GAME • DEC 28 – JAN 4",2,5],
  ["FLEX GAME • DEC 28 – JAN 4",3,1],
  ["FLEX GAME • DEC 28 – JAN 4",1,5],
  ["FLEX GAME • DEC 28 – JAN 4",2,4],
  ["FLEX GAME • DEC 28 – JAN 4",3,6],

  // SATURDAY • JANUARY 9
  ["SATURDAY • JAN 9, 2027",2,3],
  ["SATURDAY • JAN 9, 2027",1,6],
  ["SATURDAY • JAN 9, 2027",3,4],

  // FLEX GAMES • JANUARY 11–15
  ["FLEX GAME • JAN 11 – JAN 15",4,1],
  ["FLEX GAME • JAN 11 – JAN 15",2,6],
  ["FLEX GAME • JAN 11 – JAN 15",5,6],

  // SATURDAY • JANUARY 16
  ["SATURDAY • JAN 16, 2027",2,4],
  ["SATURDAY • JAN 16, 2027",1,5],
  ["SATURDAY • JAN 16, 2027",3,5],

  // FLEX GAMES • JANUARY 18–22
  ["FLEX GAME • JAN 18 – JAN 22",3,4],
  ["FLEX GAME • JAN 18 – JAN 22",1,6],
  ["FLEX GAME • JAN 18 – JAN 22",5,6],

  // SATURDAY • JANUARY 23
  ["SATURDAY • JAN 23, 2027",2,1],
  ["SATURDAY • JAN 23, 2027",4,5],
  ["SATURDAY • JAN 23, 2027",3,2]

];

const storageKey = "gbl_scores_v4";

let scores = {};

try {
  scores = JSON.parse(localStorage.getItem(storageKey)) || {};
} catch(e) {
  scores = {};
}

function team(id) {
  return teams.find(t => t.id === id);
}

function saveScores() {
  localStorage.setItem(storageKey,JSON.stringify(scores));
}

function showPage(page,button) {

  document.querySelectorAll(".page").forEach(p => {
    p.classList.remove("active");
  });

  document.getElementById(page).classList.add("active");

  document.querySelectorAll("nav button").forEach(b => {
    b.classList.remove("active");
  });

  button.classList.add("active");

  if(page === "standings") {
    renderStandings();
  }

}

function teamCard(t) {

  return `
    <div class="card">
      <div class="team-number">
        ${t.conference.toUpperCase()} CONFERENCE • TEAM ${t.id}
      </div>

      <h3>${t.name}</h3>

      ${t.players.map(p => `
        <div class="player">${p}</div>
      `).join("")}

    </div>
  `;

}

function renderTeams() {

  document.getElementById("homeTeams").innerHTML =
    teams.map(teamCard).join("");

  document.getElementById("eastTeams").innerHTML =
    teams.filter(t => t.conference === "East").map(teamCard).join("");

  document.getElementById("westTeams").innerHTML =
    teams.filter(t => t.conference === "West").map(teamCard).join("");

}

function renderGames() {

  document.getElementById("games").innerHTML = games.map((g,i) => {

    const a = team(g[1]);
    const b = team(g[2]);
    const s = scores[i];

    const isSaturday = g[0].startsWith("SATURDAY");

    return `
      <div class="game">

        <div class="game-top">

          <span class="${isSaturday ? "saturday-tag" : "flex-tag"}">
            ${g[0]}
          </span>

          <span>GAME ${i+1}</span>

        </div>

        <div class="matchup">
          <div>${a.name}</div>
          <div class="vs">VS</div>
          <div>${b.name}</div>
        </div>

        <div class="score-entry">

          <input
            type="number"
            min="0"
            step="1"
            id="a${i}"
            placeholder="${a.id}"
            value="${s ? s.a : ""}"
            aria-label="${a.name} score"
          >

          <span>–</span>

          <input
            type="number"
            min="0"
            step="1"
            id="b${i}"
            placeholder="${b.id}"
            value="${s ? s.b : ""}"
            aria-label="${b.name} score"
          >

          <button onclick="saveGame(${i})">
            SAVE SCORE
          </button>

        </div>

        <div class="result" id="result${i}">
          ${s
            ? `${a.name} ${s.a} – ${s.b} ${b.name}`
            : "Awaiting result"}
        </div>

      </div>
    `;

  }).join("");

}

function saveGame(i) {

  const a = document.getElementById("a"+i).value;
  const b = document.getElementById("b"+i).value;

  if(a === "" || b === "") {
    alert("Enter both team scores first.");
    return;
  }

  if(!Number.isInteger(Number(a)) || !Number.isInteger(Number(b))) {
    alert("Scores must be whole numbers.");
    return;
  }

  if(Number(a) < 0 || Number(b) < 0) {
    alert("Scores cannot be negative.");
    return;
  }

  if(Number(a) === Number(b)) {
    alert("Basketball games cannot end in a tie. Enter the final score.");
    return;
  }

  scores[i] = {
    a:Number(a),
    b:Number(b)
  };

  saveScores();
  renderGames();
  renderStandings();

}

function getStandings(conference) {

  const list = teams
    .filter(t => t.conference === conference)
    .map(t => ({
      ...t,
      w:0,
      l:0,
      pf:0,
      pa:0,
      played:0
    }));

  games.forEach((g,i) => {

    const s = scores[i];

    if(!s) return;

    const a = list.find(t => t.id === g[1]);
    const b = list.find(t => t.id === g[2]);

    if(a) {
      a.played++;
      a.pf += s.a;
      a.pa += s.b;

      if(s.a > s.b) a.w++;
      else a.l++;
    }

    if(b) {
      b.played++;
      b.pf += s.b;
      b.pa += s.a;

      if(s.b > s.a) b.w++;
      else b.l++;
    }

  });

  return list.sort((a,b) =>
    b.w-a.w ||
    (b.pf-b.pa)-(a.pf-a.pa) ||
    b.pf-a.pf
  );

}

function standingsTable(list) {

  return `
    <table>

      <thead>
        <tr>
          <th>#</th>
          <th>TEAM</th>
          <th>W</th>
          <th>L</th>
          <th>PF</th>
          <th>PA</th>
          <th>DIFF</th>
        </tr>
      </thead>

      <tbody>

        ${list.map((t,i) => `
          <tr>
            <td class="rank">${i+1}</td>
            <td class="${i < 2 ? "playoff-qualifier" : ""}">
              ${t.name} ${i < 2 ? "★" : ""}
            </td>
            <td>${t.w}</td>
            <td>${t.l}</td>
            <td>${t.pf}</td>
            <td>${t.pa}</td>
            <td>
              ${t.pf-t.pa > 0 ? "+" : ""}
              ${t.pf-t.pa}
            </td>
          </tr>
        `).join("")}

      </tbody>

    </table>
  `;

}

function renderStandings() {

  document.getElementById("eastStandings").innerHTML =
    standingsTable(getStandings("East"));

  document.getElementById("westStandings").innerHTML =
    standingsTable(getStandings("West"));

}

renderTeams();
renderGames();
renderStandings();

</script>

</body>
</html>
