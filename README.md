
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MY PAGE | CCTV Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>

<style>
* { box-sizing: border-box; }

:root {
  --bg: #050912;
  --panel: #111c2d;
  --border: #24344b;
  --blue: #3b82f6;
  --muted: #91a3ba;
}

body {
  margin: 0;
  padding: 12px 18px;
  height: 100vh;
  overflow: hidden;
  background: var(--bg);
  color: white;
  font-family: Arial, sans-serif;
}

/* HEADER */

header {
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 9px;
}

.logo {
  font-size: 20px;
  font-weight: bold;
  letter-spacing: 3px;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.status {
  color: #34d399;
  font-size: 11px;
}

button {
  cursor: pointer;
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 7px 12px;
  color: white;
  background: #1b2a40;
}

button:hover { background: #31517c; }

/* MAIN */

main {
  height: calc(100vh - 83px);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.camera-section {
  flex: 0 0 59%;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.section-title {
  color: var(--muted);
  font-size: 11px;
  letter-spacing: 1.5px;
  margin-bottom: 7px;
}

.camera-grid {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 8px;
}

.camera {
  position: relative;
  overflow: hidden;
  min-height: 0;
  background: #000;
  border: 1px solid var(--border);
  border-radius: 8px;
}

.camera video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.camera-label {
  position: absolute;
  z-index: 2;
  top: 8px;
  left: 8px;
  padding: 5px 9px;
  border-radius: 4px;
  background: #000b;
  color: #fff;
  font-size: 11px;
}

.live {
  color: #f87171;
}

/* LOWER INFORMATION PANEL */

.info-section {
  flex: 1;
  min-height: 0;
  position: relative;
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 10px 15px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.info-content {
  flex: 1;
  min-height: 0;
  display: none;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.info-content.active {
  display: flex;
  flex-direction: column;
  animation: appear .7s ease;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

/* CLOCK */

#time {
  font-size: clamp(55px, 9vw, 110px);
  font-weight: 700;
  letter-spacing: 4px;
  font-variant-numeric: tabular-nums;
}

#date {
  color: var(--muted);
  font-size: clamp(14px, 2vw, 21px);
  text-transform: capitalize;
}

/* WEATHER */

.weather-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

#temperature {
  font-size: clamp(50px, 7vw, 85px);
  font-weight: bold;
}

#weatherIcon {
  font-size: clamp(40px, 5vw, 65px);
}

.weather-details {
  text-align: left;
  color: #c0ccdc;
  line-height: 1.7;
  font-size: 14px;
}

/* NEWS */

#news {
  width: 100%;
  max-width: 1100px;
}

.news-item {
  font-size: clamp(16px, 2vw, 25px);
  line-height: 1.4;
  padding: 5px;
}

.news-item a {
  color: white;
  text-decoration: none;
}

.news-item small {
  display: block;
  color: var(--muted);
  font-size: 11px;
  margin-top: 5px;
}

/* NAVIGATION */

.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  padding-top: 5px;
}

.controls button {
  font-size: 10px;
}

.controls .selected {
  background: var(--blue);
  border-color: var(--blue);
}

#progress {
  height: 2px;
  width: 100%;
  background: #29374d;
  margin-top: 6px;
}

#progressBar {
  height: 100%;
  width: 0;
  background: var(--blue);
}

footer {
  height: 18px;
  text-align: center;
  padding-top: 4px;
  font-size: 9px;
  color: #596a82;
}

/* FULL SCREEN MODE */

body.fullscreen {
  padding: 7px;
}

body.fullscreen header,
body.fullscreen footer,
body.fullscreen .section-title,
body.fullscreen .controls,
body.fullscreen #progress {
  display: none;
}

body.fullscreen main {
  height: 100vh;
  gap: 8px;
}

body.fullscreen .camera-section {
  flex-basis: 65%;
}

body.fullscreen .info-section {
  padding: 5px;
}

body.fullscreen #time {
  font-size: clamp(65px, 11vw, 145px);
}

body.fullscreen #date {
  font-size: clamp(17px, 2vw, 25px);
}

body.fullscreen .weather-details {
  font-size: clamp(15px, 1.6vw, 22px);
}

/* RESPONSIVE */

@media(max-width: 650px) {
  body {
    padding: 5px;
  }

  header {
    height: 30px;
  }

  .camera-section {
    flex-basis: 52%;
  }

  #time {
    font-size: 45px;
  }

  .weather-details {
    font-size: 11px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">MY PAGE</div>

  <div class="header-right">
    <span class="status">● SYSTEM ONLINE</span>
    <button id="fullscreenButton" onclick="toggleFullscreen()">
      ⛶ FULL SCREEN
    </button>
  </div>
</header>

<main>

  <!-- CAMARAS FIJAS -->

  <section class="camera-section">

    <div class="section-title">
      <span class="live">● LIVE</span>
      &nbsp; CCTV MONITORING
    </div>

    <div class="camera-grid">

      <div class="camera">
        <div class="camera-label">CAM 01</div>
        <video id="cam1" autoplay muted playsinline></video>
      </div>

      <div class="camera">
        <div class="camera-label">CAM 02</div>
        <video id="cam2" autoplay muted playsinline></video>
      </div>

      <div class="camera">
        <div class="camera-label">CAM 03</div>
        <video id="cam3" autoplay muted playsinline></video>
      </div>

      <div class="camera">
        <div class="camera-label">CAM 04</div>
        <video id="cam4" autoplay muted playsinline></video>
      </div>

    </div>
  </section>

  <!-- INFORMACION ROTATIVA -->

  <section class="info-section">

    <div id="clockPanel" class="info-content active">
      <div id="time">00:00:00</div>
      <div id="date">Cargando fecha...</div>
    </div>

    <div id="weatherPanel" class="info-content">
      <h2>CLIMA ACTUAL</h2>
      <div class="weather-row">
        <div id="weatherIcon">☀️</div>
        <div id="temperature">--°</div>
        <div class="weather-details">
          <div id="condition">Cargando...</div>
          <div id="location">Clima local</div>
          <div id="humidity">Humedad: --%</div>
          <div id="wind">Viento: -- km/h</div>
        </div>
      </div>
    </div>

    <div id="newsPanel" class="info-content">
      <h2>ÚLTIMAS NOTICIAS</h2>
      <div id="news">Cargando noticias...</div>
    </div>

    <div class="controls">
      <button onclick="previousPanel()">◀</button>
      <button id="btn0" class="selected" onclick="showPanel(0)">RELOJ</button>
      <button id="btn1" onclick="showPanel(1)">CLIMA</button>
      <button id="btn2" onclick="showPanel(2)">NOTICIAS</button>
      <button onclick="nextPanel()">▶</button>
    </div>

    <div id="progress">
      <div id="progressBar"></div>
    </div>

  </section>

</main>

<footer>MY PAGE CCTV DASHBOARD © 2026</footer>

<script>

// ==================================
// FULL SCREEN
// ==================================

async function toggleFullscreen() {
  try {
    if (!document.fullscreenElement) {
      await document.documentElement.requestFullscreen();
    } else {
      await document.exitFullscreen();
    }
  } catch (error) {
    console.error("Fullscreen no disponible:", error);
  }
}

function updateFullscreenUI() {
  const active = !!document.fullscreenElement;

  document.body.classList.toggle("fullscreen", active);

  document.getElementById("fullscreenButton").textContent =
    active ? "⛶ SALIR FULL SCREEN" : "⛶ FULL SCREEN";
}

document.addEventListener("fullscreenchange", updateFullscreenUI);

// F para pantalla completa, ESC para salir
document.addEventListener("keydown", event => {
  if (
    event.key.toLowerCase() === "f" &&
    !["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)
  ) {
    toggleFullscreen();
  }
});


// ==================================
// CLOCK
// ==================================

function updateClock() {
  const now = new Date();

  document.getElementById("time").textContent =
    now.toLocaleTimeString("es-MX", {
      hour12: false
    });

  document.getElementById("date").textContent =
    now.toLocaleDateString("es-MX", {
      weekday: "long",
      year: "numeric",
      month: "long",
      day: "numeric"
    });
}

updateClock();
setInterval(updateClock, 1000);


// ==================================
// WEATHER
// ==================================

async function getWeather(lat = 35.2597, lon = -118.9143) {
  try {
    const url =
      `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&timezone=auto`;

    const response = await fetch(url);
    const data = await response.json();
    const w = data.current;

    document.getElementById("temperature").textContent =
      Math.round(w.temperature_2m) + "°";

    document.getElementById("humidity").textContent =
      "Humedad: " + w.relative_humidity_2m + "%";

    document.getElementById("wind").textContent =
      "Viento: " + w.wind_speed_10m + " km/h";

    const map = {
      0: ["Despejado", "☀️"],
      1: ["Mayormente despejado", "🌤️"],
      2: ["Parcialmente nublado", "⛅"],
      3: ["Nublado", "☁️"],
      45: ["Niebla", "🌫️"],
      48: ["Niebla", "🌫️"],
      51: ["Llovizna", "🌧️"],
      61: ["Lluvia", "🌧️"],
      63: ["Lluvia moderada", "🌧️"],
      65: ["Lluvia intensa", "🌧️"],
      71: ["Nieve", "❄️"],
      80: ["Chubascos", "🌦️"],
      95: ["Tormenta", "⛈️"]
    };

    const info = map[w.weather_code] ||
      ["Condición variable", "🌤️"];

    document.getElementById("condition").textContent = info[0];
    document.getElementById("weatherIcon").textContent = info[1];
    document.getElementById("location").textContent = "Clima local";

  } catch (error) {
    document.getElementById("condition").textContent =
      "Clima no disponible";
  }
}

function initWeather() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(
      p => getWeather(p.coords.latitude, p.coords.longitude),
      () => getWeather()
    );
  } else {
    getWeather();
  }
}

initWeather();
setInterval(initWeather, 15 * 60 * 1000);


// ==================================
// NEWS
// ==================================

async function loadNews() {
  const feed =
    "https://news.google.com/rss?hl=es-419&gl=US&ceid=US:es-419";

  const url =
    "https://api.rss2json.com/v1/api.json?rss_url=" +
    encodeURIComponent(feed);

  try {
    const response = await fetch(url);
    const data = await response.json();

    const container = document.getElementById("news");
    container.innerHTML = "";

    data.items.slice(0, 8).forEach(item => {
      const div = document.createElement("div");
      div.className = "news-item";

      const a = document.createElement("a");
      a.href = item.link;
      a.target = "_blank";
      a.rel = "noopener noreferrer";
      a.textContent = item.title;

      const date = document.createElement("small");
      date.textContent = item.pubDate || "";

      div.append(a, date);
      container.appendChild(div);
    });

  } catch (error) {
    document.getElementById("news").textContent =
      "Noticias no disponibles";
  }
}

loadNews();
setInterval(loadNews, 10 * 60 * 1000);


// ==================================
// ROTATING PANELS
// ==================================

const panels = [
  "clockPanel",
  "weatherPanel",
  "newsPanel"
];

let currentPanel = 0;
let elapsed = 0;
const duration = 12;

function showPanel(index) {
  currentPanel = (index + panels.length) % panels.length;
  elapsed = 0;

  panels.forEach((id, i) => {
    document.getElementById(id).classList.toggle(
      "active", i === currentPanel
    );

    document.getElementById("btn" + i).classList.toggle(
      "selected", i === currentPanel
    );
  });

  updateProgress();
}

function nextPanel() {
  showPanel(currentPanel + 1);
}

function previousPanel() {
  showPanel(currentPanel - 1);
}

function updateProgress() {
  document.getElementById("progressBar").style.width =
    (elapsed / duration * 100) + "%";
}

setInterval(() => {
  elapsed++;

  if (elapsed >= duration) {
    nextPanel();
  } else {
    updateProgress();
  }
}, 1000);


// ==================================
// CAMERAS
// ==================================

// Coloca aquí tus direcciones HLS o MP4.

const cameras = [
  "", // Front Yard
  "", // Back Yard
  "", // Driveway
  ""  // CAMARA 4
];

function loadCamera(id, source) {
  if (!source) return;

  const video = document.getElementById(id);

  if (source.includes(".m3u8") && Hls.isSupported()) {
    const hls = new Hls();
    hls.loadSource(source);
    hls.attachMedia(video);
  } else {
    video.src = source;
  }

  video.play().catch(() => {});
}

cameras.forEach((url, i) => {
  loadCamera("cam" + (i + 1), url);
});

</script>

</body>
</html>
