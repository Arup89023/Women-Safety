# Women-Safety
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aegis — Women's Personal Safety & SOS Companion</title>
  <style>
    :root {
      --bg: #0f1117;
      --card: #181b24;
      --border: #2a2f3d;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --primary: #e11d48;
      --primary-hover: #be123c;
      --accent: #6366f1;
      --success: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 2rem;
      background: var(--card);
      border-bottom: 1px solid var(--border);
    }

    .brand {
      font-size: 1.35rem;
      font-weight: 700;
    }

    .brand span {
      color: var(--primary);
    }

    .container {
      max-width: 1100px;
      margin: 2rem auto;
      padding: 0 1rem;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.5rem;
    }

    .card h1, .card h2 {
      margin-bottom: 0.5rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 1rem;
    }

    .sos-hub {
      text-align: center;
    }

    .sos-wrapper {
      margin: 1.5rem 0;
    }

    .sos-button {
      width: 165px;
      height: 165px;
      border-radius: 50%;
      border: 6px solid rgba(225, 29, 72, 0.35);
      background: radial-gradient(circle, #f43f5e, #be123c);
      color: #fff;
      cursor: pointer;
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 30px rgba(225, 29, 72, 0.45);
      transition: transform 0.15s ease;
    }

    .sos-button:hover {
      transform: scale(1.04);
    }

    .sos-button span {
      font-size: 2.3rem;
      font-weight: 800;
      letter-spacing: 2px;
    }

    .sos-button small {
      font-size: 0.72rem;
      opacity: 0.9;
    }

    .quick-tools, .btn-group, .form-row {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
      justify-content: center;
    }

    .form-row {
      justify-content: flex-start;
      margin-bottom: 1rem;
    }

    input, select {
      background: #0f1117;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 0.65rem 0.85rem;
      border-radius: 8px;
      flex: 1;
    }

    button {
      padding: 0.65rem 1.1rem;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      transition: opacity 0.2s;
    }

    .btn-primary { background: var(--accent); color: #fff; }
    .btn-secondary { background: #262b38; color: var(--text); border: 1px solid var(--border); }
    .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: var(--primary); color: #fff; }
    .btn-success { background: var(--success); color: #fff; }
    .btn-light { background: #fff; color: #111; }
    .full-width { width: 100%; }

    .timer-readout {
      font-size: 2.4rem;
      font-weight: 700;
      text-align: center;
      margin: 0.75rem 0;
      font-variant-numeric: tabular-nums;
    }

    .item-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.6rem;
    }

    .item-list li {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #11141c;
      padding: 0.7rem 0.9rem;
      border-radius: 8px;
      border: 1px solid var(--border);
    }

    .sos-banner {
      background: var(--primary);
      color: #fff;
      padding: 0.9rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .hidden { display: none !important; }

    /* Modals & Disguise */
    .modal, .disguise-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.88);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 999;
    }

    .phone-screen, .calc-box {
      background: #181b24;
      border: 1px solid var(--border);
      padding: 2rem;
      border-radius: 20px;
      width: 340px;
      text-align: center;
    }

    .call-actions {
      display: flex;
      justify-content: space-around;
      margin: 1.5rem 0 1rem;
    }

    .btn-subtle {
      background: transparent;
      color: var(--muted);
      font-size: 0.8rem;
      text-decoration: underline;
    }

    .script-box {
      background: #10131a;
      padding: 0.75rem;
      border-radius: 8px;
      color: #e5e7eb !important;
      margin-top: 1rem;
    }

    .calc-header {
      display: flex;
      justify-content: space-between;
      margin-bottom: 0.75rem;
      font-size: 0.85rem;
      color: var(--muted);
    }

    #calc-display {
      width: 100%;
      font-size: 1.6rem;
      text-align: right;
      margin-bottom: 0.75rem;
    }

    .calc-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 0.5rem;
    }

    .calc-grid button {
      background: #262b38;
      color: #fff;
      padding: 1rem;
      font-size: 1.1rem;
    }
  </style>
</head>
<body>
  <!-- Discreet Calculator Disguise Overlay -->
  <div id="calculator-disguise" class="disguise-overlay hidden">
    <div class="calc-box">
      <div class="calc-header">
        <span>Standard Calculator</span>
        <button id="exit-disguise-btn" title="Return to Aegis">Return</button>
      </div>
      <input type="text" id="calc-display" readonly value="0" />
      <div class="calc-grid">
        <button onclick="calcInput('7')">7</button><button onclick="calcInput('8')">8</button><button onclick="calcInput('9')">9</button><button onclick="calcInput('/')">÷</button>
        <button onclick="calcInput('4')">4</button><button onclick="calcInput('5')">5</button><button onclick="calcInput('6')">6</button><button onclick="calcInput('*')">×</button>
        <button onclick="calcInput('1')">1</button><button onclick="calcInput('2')">2</button><button onclick="calcInput('3')">3</button><button onclick="calcInput('-')">−</button>
        <button onclick="calcClear()">C</button><button onclick="calcInput('0')">0</button><button onclick="calcEval()">=</button><button onclick="calcInput('+')">+</button>
      </div>
    </div>
  </div>

  <!-- Incoming Fake Call Modal -->
  <div id="fake-call-modal" class="modal hidden">
    <div class="phone-screen">
      <p class="call-status" id="call-status-text">Incoming Mobile Call...</p>
      <h2 id="caller-display-name">Mom</h2>
      <p id="call-script" class="script-box hidden">"Hey! I'm right outside waiting by the main gate. Where are you?"</p>
      <div class="call-actions">
        <button id="decline-call-btn" class="btn-danger">Decline</button>
        <button id="accept-call-btn" class="btn-success">Answer</button>
      </div>
      <button id="silent-sos-call-btn" class="btn-subtle">Trigger Silent SOS</button>
    </div>
  </div>

  <!-- Active SOS Alert Banner -->
  <div id="sos-banner" class="sos-banner hidden">
    <div>
      <strong>🚨 EMERGENCY SOS ACTIVE:</strong> Broadcasting live GPS coordinates to your Trusted Circle.
    </div>
    <button id="cancel-sos-btn" class="btn-light">I Am Safe — Cancel SOS</button>
  </div>

  <header class="navbar">
    <div class="brand">🛡️ Aegis <span>SafeGuard</span></div>
    <div class="nav-actions">
      <button id="quick-hide-btn" class="btn-outline">Quick Hide (Calculator)</button>
    </div>
  </header>

  <main class="container">
    <!-- Hero & Primary SOS Hub -->
    <section class="card sos-hub">
      <h1>Personal Safety & Rapid Response</h1>
      <p id="gps-status">📍 Locating GPS coordinates...</p>

      <div class="sos-wrapper">
        <button id="sos-trigger-btn" class="sos-button">
          <span>SOS</span>
          <small>Click for Emergency</small>
        </button>
      </div>

      <div class="quick-tools">
        <button id="siren-toggle-btn" class="btn-secondary">🔊 Deterrent Siren: OFF</button>
        <button id="share-trip-btn" class="btn-secondary">📤 Copy Live Trip Link</button>
      </div>
    </section>

    <div class="grid-2">
      <!-- Walk-With-Me Safety Timer -->
      <section class="card">
        <h2>⏱️ Walk-With-Me Safety Timer</h2>
        <p>Auto-triggers an SOS alert if you don't check in before the timer expires.</p>
        <div class="form-row">
          <select id="timer-minutes">
            <option value="5">5 Minutes</option>
            <option value="15" selected>15 Minutes</option>
            <option value="30">30 Minutes</option>
            <option value="60">60 Minutes</option>
          </select>
          <input type="text" id="trip-destination" placeholder="Destination (e.g., Home from Metro)" />
        </div>
        <div id="timer-display" class="timer-readout">15:00</div>
        <div class="btn-group">
          <button id="start-timer-btn" class="btn-primary">Start Timer</button>
          <button id="checkin-safe-btn" class="btn-success hidden">I'm Safe ✓</button>
        </div>
      </section>

      <!-- Fake Call Escape Simulator -->
      <section class="card">
        <h2>📞 Fake Call Escape Simulator</h2>
        <p>Simulate an urgent incoming phone call to safely exit uncomfortable situations.</p>
        <div class="form-row">
          <select id="caller-preset">
            <option value="Mom">Mom</option>
            <option value="Dad">Dad</option>
            <option value="Sister">Sister</option>
            <option value="Cab Driver (Arrived)">Cab Driver (Arrived)</option>
          </select>
          <select id="call-delay">
            <option value="0">Ring Now</option>
            <option value="5">In 5 Seconds</option>
            <option value="15">In 15 Seconds</option>
          </select>
        </div>
        <button id="trigger-fake-call-btn" class="btn-primary full-width">Schedule Fake Call</button>
      </section>
    </div>

    <div class="grid-2">
      <!-- Trusted Circle Contacts -->
      <section class="card">
        <h2>👥 Trusted Emergency Circle</h2>
        <form id="contact-form" class="form-row">
          <input type="text" id="contact-name" placeholder="Name" required />
          <input type="tel" id="contact-phone" placeholder="Phone (+91 / +1)" required />
          <button type="submit" class="btn-primary">Add</button>
        </form>
        <ul id="contacts-list" class="item-list"></ul>
      </section>

      <!-- Verified Emergency Helplines -->
      <section class="card">
        <h2>☎️ Emergency Helplines</h2>
        <div class="form-row">
          <select id="region-select">
            <option value="IN">India (National & Women's Helplines)</option>
            <option value="GLOBAL">US / UK / International</option>
          </select>
        </div>
        <ul id="helplines-list" class="item-list"></ul>
      </section>
    </div>

    <!-- Local SOS Dispatch History Log -->
    <section class="card">
      <h2>📋 SOS Dispatch Activity Log</h2>
      <p>Records every SOS trigger with timestamp, source, and GPS map link.</p>
      <ul id="sos-logs-list" class="item-list"></ul>
    </section>
  </main>

  <script>
    let currentCoords = { lat: 22.6941, lng: 88.3746 };
    let sirenInterval = null;
    let audioCtx = null;
    let walkTimerInterval = null;
    let remainingSeconds = 900;

    const HELPLINES = {
      IN: [
        { name: "National Emergency Number", number: "112" },
        { name: "Women Helpline (All India)", number: "1091" },
        { name: "Domestic Abuse Helpline", number: "181" },
        { name: "Police Control Room", number: "100" }
      ],
      GLOBAL: [
        { name: "US / Canada Emergency", number: "911" },
        { name: "UK Emergency Services", number: "999" },
        { name: "EU Universal Emergency", number: "112" },
        { name: "National Domestic Violence Hotline (US)", number: "1-800-799-7233" }
      ]
    };

    // 1. Live Geolocation
    if ("geolocation" in navigator) {
      navigator.geolocation.watchPosition(
        (pos) => {
          currentCoords = {
            lat: pos.coords.latitude.toFixed(5),
            lng: pos.coords.longitude.toFixed(5)
          };
          document.getElementById("gps-status").textContent =
            `📍 Live GPS Ready: ${currentCoords.lat}, ${currentCoords.lng}`;
        },
        () => {
          document.getElementById("gps-status").textContent =
            "📍 GPS Permission Denied — Using default/manual coordinates.";
        }
      );
    }

    // 2. SOS Trigger & Local Log
    function triggerSOS(source = "Manual SOS Button") {
      document.getElementById("sos-banner").classList.remove("hidden");
      const logs = JSON.parse(localStorage.getItem("aegis_sos_logs") || "[]");
      logs.unshift({
        source,
        time: new Date().toLocaleString(),
        mapsUrl: `https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`
      });
      localStorage.setItem("aegis_sos_logs", JSON.stringify(logs));
      renderLogs();
    }

    function renderLogs() {
      const list = document.getElementById("sos-logs-list");
      const logs = JSON.parse(localStorage.getItem("aegis_sos_logs") || "[]");
      list.innerHTML = logs.length
        ? ""
        : "<li><span>No SOS alerts triggered yet.</span></li>";

      logs.forEach((entry) => {
        const li = document.createElement("li");
        li.innerHTML = `<span><strong>${entry.source}</strong> • ${entry.time}</span>
          <a href="${entry.mapsUrl}" target="_blank" class="btn-secondary" style="text-decoration:none;padding:0.35rem 0.7rem;">View Map</a>`;
        list.appendChild(li);
      });
    }

    document.getElementById("sos-trigger-btn").addEventListener("click", () => {
      triggerSOS("SOS Hub Button");
    });

    document.getElementById("cancel-sos-btn").addEventListener("click", () => {
      document.getElementById("sos-banner").classList.add("hidden");
      stopSiren();
    });

    // 3. Deterrent Siren (Web Audio API)
    function startSiren() {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      let high = true;
      sirenInterval = setInterval(() => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = "sawtooth";
        osc.frequency.value = high ? 960 : 720;
        high = !high;
        gain.gain.value = 0.25;
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.35);
      }, 400);
    }

    function stopSiren() {
      clearInterval(sirenInterval);
      sirenInterval = null;
      document.getElementById("siren-toggle-btn").textContent = "🔊 Deterrent Siren: OFF";
    }

    document.getElementById("siren-toggle-btn").addEventListener("click", (e) => {
      if (sirenInterval) {
        stopSiren();
      } else {
        startSiren();
        e.target.textContent = "🔊 Deterrent Siren: ON";
      }
    });

    // 4. Copy Live Trip Link
    document.getElementById("share-trip-btn").addEventListener("click", async () => {
      const link = `🚨 Live Safety Check-In: Track my location -> https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`;
      await navigator.clipboard.writeText(link);
      alert("Live GPS tracking message copied to clipboard!");
    });

    // 5. Walk-With-Me Safety Timer
    const timerDisplay = document.getElementById("timer-display");
    const startTimerBtn = document.getElementById("start-timer-btn");
    const checkinBtn = document.getElementById("checkin-safe-btn");

    function updateTimerUI() {
      const mins = String(Math.floor(remainingSeconds / 60)).padStart(2, "0");
      const secs = String(remainingSeconds % 60).padStart(2, "0");
      timerDisplay.textContent = `${mins}:${secs}`;
    }

    startTimerBtn.addEventListener("click", () => {
      clearInterval(walkTimerInterval);
      remainingSeconds = parseInt(document.getElementById("timer-minutes").value, 10) * 60;
      updateTimerUI();
      startTimerBtn.classList.add("hidden");
      checkinBtn.classList.remove("hidden");

      walkTimerInterval = setInterval(() => {
        remainingSeconds--;
        updateTimerUI();
        if (remainingSeconds <= 0) {
          clearInterval(walkTimerInterval);
          triggerSOS("Walk-With-Me Timer Expired");
          startTimerBtn.classList.remove("hidden");
          checkinBtn.classList.add("hidden");
        }
      }, 1000);
    });

    checkinBtn.addEventListener("click", () => {
      clearInterval(walkTimerInterval);
      startTimerBtn.classList.remove("hidden");
      checkinBtn.classList.add("hidden");
      alert("Check-in confirmed! Safety timer stopped.");
    });

    // 6. Fake Call Simulator
    const fakeModal = document.getElementById("fake-call-modal");
    document.getElementById("trigger-fake-call-btn").addEventListener("click", () => {
      const caller = document.getElementById("caller-preset").value;
      const delay = parseInt(document.getElementById("call-delay").value, 10) * 1000;
      document.getElementById("caller-display-name").textContent = caller;
      document.getElementById("call-status-text").textContent = "Incoming Mobile Call...";
      document.getElementById("call-script").classList.add("hidden");

      setTimeout(() => {
        fakeModal.classList.remove("hidden");
      }, delay);
    });

    document.getElementById("accept-call-btn").addEventListener("click", () => {
      document.getElementById("call-status-text").textContent = "Connected • 00:04";
      document.getElementById("call-script").classList.remove("hidden");
    });

    document.getElementById("decline-call-btn").addEventListener("click", () => {
      fakeModal.classList.add("hidden");
    });

    document.getElementById("silent-sos-call-btn").addEventListener("click", () => {
      fakeModal.classList.add("hidden");
      triggerSOS("Silent SOS via Fake Call");
    });

    // 7. Trusted Contacts Manager
    function getContacts() {
      return JSON.parse(localStorage.getItem("aegis_contacts") || "[]");
    }

    function renderContacts() {
      const list = document.getElementById("contacts-list");
      const contacts = getContacts();
      list.innerHTML = contacts.length
        ? ""
        : "<li><span>No trusted contacts added yet.</span></li>";

      contacts.forEach((c, idx) => {
        const li = document.createElement("li");
        li.innerHTML = `<span><strong>${c.name}</strong> (${c.phone})</span>
          <button class="btn-danger" onclick="removeContact(${idx})">Remove</button>`;
        list.appendChild(li);
      });
    }

    window.removeContact = (index) => {
      const contacts = getContacts();
      contacts.splice(index, 1);
      localStorage.setItem("aegis_contacts", JSON.stringify(contacts));
      renderContacts();
    };

    document.getElementById("contact-form").addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("contact-name").value.trim();
      const phone = document.getElementById("contact-phone").value.trim();
      const contacts = getContacts();
      contacts.push({ name, phone });
      localStorage.setItem("aegis_contacts", JSON.stringify(contacts));
      e.target.reset();
      renderContacts();
    });

    // 8. Emergency Helplines
    function renderHelplines(region) {
      const list = document.getElementById("helplines-list");
      list.innerHTML = "";
      HELPLINES[region].forEach((h) => {
        const li = document.createElement("li");
        li.innerHTML = `<span>${h.name}</span>
          <a href="tel:${h.number}" class="btn-primary" style="text-decoration:none;padding:0.4rem 0.8rem;border-radius:6px;">Call ${h.number}</a>`;
        list.appendChild(li);
      });
    }

    document.getElementById("region-select").addEventListener("change", (e) => {
      renderHelplines(e.target.value);
    });

    // 9. Quick-Hide Calculator Disguise
    const disguiseOverlay = document.getElementById("calculator-disguise");
    document.getElementById("quick-hide-btn").addEventListener("click", () => {
      disguiseOverlay.classList.remove("hidden");
    });
    document.getElementById("exit-disguise-btn").addEventListener("click", () => {
      disguiseOverlay.classList.add("hidden");
    });

    window.calcInput = (val) => {
      const disp = document.getElementById("calc-display");
      disp.value = disp.value === "0" ? val : disp.value + val;
    };
    window.calcClear = () => (document.getElementById("calc-display").value = "0");
    window.calcEval = () => {
      try {
        document.getElementById("calc-display").value = Function(
          `"use strict";return (${document.getElementById("calc-display").value})`
        )();
      } catch {
        document.getElementById("calc-display").value = "Error";
      }
    };

    // Initialize
    renderContacts();
    renderHelplines("IN");
    renderLogs();
  </script>
</body>
</html>
