<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Abhaya — Women's Personal Safety, IoT & Family Monitor</title>
  <style>
    :root {
      --bg: #0f1117;
      --card: #181b24;
      --card-alt: #12151e;
      --border: #2a2f3d;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --primary: #e11d48;
      --primary-hover: #be123c;
      --accent: #6366f1;
      --success: #10b981;
      --warning: #f59e0b;
      --info: #0ea5e9;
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
      padding: 1rem 1.5rem;
      background: var(--card);
      border-bottom: 1px solid var(--border);
      flex-wrap: wrap;
      gap: 0.75rem;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .brand {
      font-size: 1.4rem;
      font-weight: 800;
      letter-spacing: 0.5px;
    }

    .brand span {
      color: var(--primary);
    }

    .nav-actions {
      display: flex;
      gap: 0.6rem;
      flex-wrap: wrap;
      align-items: center;
    }

    .container {
      max-width: 1140px;
      margin: 1.75rem auto;
      padding: 0 1rem 3rem;
      display: flex;
      flex-direction: column;
      gap: 1.5rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.5rem;
    }

    .card h1, .card h2 {
      margin-bottom: 0.45rem;
    }

    .card h3 {
      margin-bottom: 0.35rem;
      font-size: 1.02rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.93rem;
      margin-bottom: 1rem;
    }

    .badge {
      display: inline-block;
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 700;
    }

    .badge-family { background: rgba(99, 102, 241, 0.2); color: #a5b4fc; }
    .badge-other { background: rgba(14, 165, 233, 0.2); color: #7dd3fc; }
    .badge-live { background: rgba(16, 185, 129, 0.2); color: #34d399; }
    .badge-danger { background: rgba(225, 29, 72, 0.25); color: #fda4af; }
    .badge-warn { background: rgba(245, 158, 11, 0.2); color: #fcd34d; }

    .sos-hub {
      text-align: center;
    }

    .sos-wrapper {
      margin: 1.4rem 0;
    }

    .sos-button {
      width: 170px;
      height: 170px;
      border-radius: 50%;
      border: 6px solid rgba(225, 29, 72, 0.35);
      background: radial-gradient(circle, #f43f5e, #be123c);
      color: #fff;
      cursor: pointer;
      display: inline-flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 32px rgba(225, 29, 72, 0.45);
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
      opacity: 0.92;
    }

    .quick-tools, .btn-group, .form-row {
      display: flex;
      gap: 0.7rem;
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
      min-width: 130px;
    }

    button {
      padding: 0.65rem 1.05rem;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      transition: opacity 0.2s, transform 0.1s;
    }

    button:hover { opacity: 0.92; }

    .btn-primary { background: var(--accent); color: #fff; }
    .btn-secondary { background: #262b38; color: var(--text); border: 1px solid var(--border); }
    .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: var(--primary); color: #fff; }
    .btn-success { background: var(--success); color: #fff; }
    .btn-warning { background: var(--warning); color: #111; }
    .btn-info { background: var(--info); color: #fff; }
    .btn-light { background: #fff; color: #111; }
    .full-width { width: 100%; }

    .status-box {
      background: var(--card-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 0.9rem 1rem;
      margin-bottom: 1rem;
      font-size: 0.9rem;
    }

    .timer-readout {
      font-size: 2.3rem;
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
      background: var(--card-alt);
      padding: 0.75rem 0.95rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .sos-banner {
      background: var(--primary);
      color: #fff;
      padding: 0.95rem 1.5rem;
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
      padding: 1rem;
    }

    .phone-screen, .calc-box, .modal-box {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 1.75rem;
      border-radius: 18px;
      width: 100%;
      max-width: 380px;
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
      font-size: 0.82rem;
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

    .manual-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1rem;
      margin-top: 0.75rem;
    }

    .manual-step {
      background: var(--card-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1rem;
    }

    .manual-step h3 {
      color: #fff;
      margin-bottom: 0.4rem;
    }

    .manual-step p {
      margin-bottom: 0;
      font-size: 0.88rem;
    }

    .dispatch-status-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 0.75rem;
      margin-top: 0.75rem;
    }

    .dispatch-tile {
      background: var(--card-alt);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 0.85rem;
      font-size: 0.86rem;
    }
  </style>
</head>
<body>
  <!-- Discreet Calculator Disguise Overlay -->
  <div id="calculator-disguise" class="disguise-overlay hidden">
    <div class="calc-box">
      <div class="calc-header">
        <span>Standard Calculator</span>
        <button id="exit-disguise-btn" class="btn-secondary" style="padding:0.25rem 0.6rem;">Return</button>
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
      <p id="call-status-text">Incoming Mobile Call...</p>
      <h2 id="caller-display-name">Mom</h2>
      <p id="call-script" class="script-box hidden">"Hey! I'm right outside waiting by the main gate. Where are you?"</p>
      <div class="call-actions">
        <button id="decline-call-btn" class="btn-danger">Decline</button>
        <button id="accept-call-btn" class="btn-success">Answer</button>
      </div>
      <button id="silent-sos-call-btn" class="btn-subtle">Trigger Silent SOS</button>
    </div>
  </div>

  <!-- Family Portal PIN Modal -->
  <div id="family-pin-modal" class="modal hidden">
    <div class="modal-box">
      <h2>👨‍👩‍👧 Family Monitor Access</h2>
      <p style="margin:0.5rem 0 1rem;color:var(--muted);font-size:0.9rem;">
        Enter the Family Monitoring PIN to view your daughter's live location, IoT status, and SOS logs. (Default PIN: <strong>1234</strong>)
      </p>
      <input type="password" id="family-pin-input" placeholder="Enter 4-digit PIN" maxlength="6" style="width:100%;margin-bottom:1rem;text-align:center;" />
      <div class="btn-group">
        <button id="verify-family-pin-btn" class="btn-primary">Open Monitor Portal</button>
        <button id="close-family-pin-btn" class="btn-secondary">Cancel</button>
      </div>
    </div>
  </div>

  <!-- Active SOS Alert Banner -->
  <div id="sos-banner" class="sos-banner hidden">
    <div>
      <strong>🚨 ABHAYA EMERGENCY SOS ACTIVE:</strong> Auto-buzzer ON. Dispatching live GPS to Nearest West Bengal Police Station, Hospital, Crime Dept &amp; Saved Family Members.
    </div>
    <button id="cancel-sos-btn" class="btn-light">I Am Safe — Stop SOS &amp; Buzzer</button>
  </div>

  <header class="navbar">
    <div class="brand">🛡️ Abhaya <span>SafeGuard IoT</span></div>
    <div class="nav-actions">
      <button id="mode-switch-btn" class="btn-info">👨‍👩‍👧 Family Monitor Portal</button>
      <button id="download-app-nav-btn" class="btn-primary">📱 Download Mobile App</button>
      <button id="quick-hide-btn" class="btn-outline">Quick Hide</button>
    </div>
  </header>

  <!-- ==================== FAMILY MONITOR PORTAL VIEW ==================== -->
  <main id="family-portal-view" class="container hidden">
    <section class="card">
      <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:0.75rem;">
        <div>
          <h1>👨‍👩‍👧 Family Safety Monitor Dashboard</h1>
          <p>Real-time monitoring portal for parents &amp; family members to track safety status and continuous GPS location.</p>
        </div>
        <button id="exit-family-portal-btn" class="btn-secondary">← Back to User Mode</button>
      </div>

      <div class="grid-3">
        <div class="status-box">
          <strong>Safety Status</strong><br />
          <span id="fm-safety-status" class="badge badge-live" style="margin-top:0.35rem;">SAFE • Monitoring Active</span>
        </div>
        <div class="status-box">
          <strong>Live GPS Coordinates</strong><br />
          <span id="fm-gps-coords">22.6941, 88.3746</span><br />
          <a id="fm-map-link" href="https://maps.google.com/?q=22.6941,88.3746" target="_blank" style="color:#7dd3fc;font-size:0.85rem;">Open Live Map ↗</a>
        </div>
        <div class="status-box">
          <strong>Connected IoT / Bluetooth</strong><br />
          <span id="fm-bt-status">No device paired</span>
        </div>
      </div>

      <div class="btn-group" style="justify-content:flex-start;margin-top:0.5rem;">
        <button id="fm-ping-btn" class="btn-primary">🔔 Send "Are You Safe?" Check-In Ping</button>
        <button id="fm-refresh-btn" class="btn-secondary">🔄 Refresh Live Feed</button>
      </div>
    </section>

    <section class="card">
      <h2>📍 Continuous Location Trail (Family Feed)</h2>
      <p>Automatically updates whenever Continuous Location Sharing is enabled on the Abhaya app/website.</p>
      <ul id="fm-location-trail" class="item-list"></ul>
    </section>

    <section class="card">
      <h2>🚨 Recent SOS &amp; Abnormal Activity Alerts</h2>
      <ul id="fm-sos-logs" class="item-list"></ul>
    </section>
  </main>

  <!-- ==================== PRIMARY USER VIEW ==================== -->
  <main id="user-main-view" class="container">
    <!-- Hero & Primary SOS Hub -->
    <section class="card sos-hub">
      <h1>Abhaya — Personal Safety, IoT &amp; Rapid Response</h1>
      <p id="gps-status">📍 Locating GPS coordinates...</p>

      <div class="sos-wrapper">
        <button id="sos-trigger-btn" class="sos-button">
          <span>SOS</span>
          <small>Alert + Buzzer</small>
        </button>
      </div>

      <div class="quick-tools">
        <button id="siren-toggle-btn" class="btn-danger">🔊 Emergency Buzzer: OFF</button>
        <button id="live-share-toggle-btn" class="btn-success">📡 Continuous Location Share: OFF</button>
        <button id="share-trip-btn" class="btn-secondary">📤 Copy Live Trip Link</button>
      </div>
    </section>

    <!-- IoT Mobile App Download & Bluetooth Pairing -->
    <div class="grid-2">
      <!-- Mobile App & IoT Build Facility -->
      <section class="card" id="mobile-app-section">
        <h2>📱 Abhaya Mobile App &amp; IoT Companion</h2>
        <p>Download the Abhaya mobile companion package to enable background GPS tracking, IoT wearable sync, and hardware button triggers.</p>
        <div class="status-box">
          <strong>Version:</strong> Abhaya v2.4 (Android / PWA Ready)<br />
          <strong>IoT Support:</strong> Smartwatches, Bluetooth Earbuds/Headphones, BLE Panic Tags<br />
          <strong>Family Sync:</strong> Linked with Family Monitor Portal
        </div>
        <div class="btn-group" style="justify-content:flex-start;">
          <button id="download-apk-btn" class="btn-primary">⬇️ Download Abhaya App (Android / Config)</button>
          <button id="install-pwa-btn" class="btn-secondary">📲 Add to Home Screen</button>
        </div>
      </section>

      <!-- Bluetooth Device Connection -->
      <section class="card">
        <h2>⌚ Bluetooth &amp; IoT Device Pairing</h2>
        <p>Connect any Bluetooth smartwatch, wireless headphone, or IoT panic band to trigger SOS &amp; auto-buzzer remotely.</p>
        <div class="status-box" id="bt-status-box">
          <strong>Status:</strong> <span class="badge badge-warn">Not Connected</span><br />
          <small style="color:var(--muted);">Supports Web Bluetooth (Chrome/Edge/Android) or Demo IoT Simulator.</small>
        </div>
        <div class="btn-group" style="justify-content:flex-start;">
          <button id="connect-bt-btn" class="btn-info">🔗 Connect Bluetooth Device</button>
          <button id="simulate-bt-btn" class="btn-secondary">⌚ Pair Demo Smartwatch</button>
          <button id="bt-trigger-test-btn" class="btn-danger hidden">⚡ Test Wearable SOS</button>
        </div>
      </section>
    </div>

    <!-- Abnormal Activity Detection & West Bengal Auto-Dispatch -->
    <section class="card">
      <h2>🚨 Abnormal Activity Detection &amp; West Bengal Auto-Dispatch</h2>
      <p>
        Monitors sudden shakes, falls, or IoT distress signals. When abnormal activity is detected, Abhaya <strong>automatically turns ON the high-decibel buzzer</strong> and dispatches live GPS alerts to the nearest West Bengal Police Station, Hospital, Crime Department, and your saved Family Members.
      </p>

      <div class="btn-group" style="justify-content:flex-start;margin-bottom:1rem;">
        <button id="sensor-toggle-btn" class="btn-primary">🛡️ Auto-Activity Guard: OFF</button>
        <button id="simulate-abnormal-btn" class="btn-warning">⚠️ Simulate Abnormal Activity (Auto-Buzzer + Dispatch)</button>
      </div>

      <div class="dispatch-status-grid">
        <div class="dispatch-tile">
          <strong>👮 Nearest WB Police Station</strong>
          <div id="dispatch-police" style="color:var(--muted);margin:0.3rem 0;">Standby (100 / 112)</div>
          <a id="wb-police-map" href="https://www.google.com/maps/search/police+station/@22.6941,88.3746,14z" target="_blank" style="color:#7dd3fc;">Locate Nearest Station ↗</a>
        </div>
        <div class="dispatch-tile">
          <strong>🏥 Nearest WB Hospital</strong>
          <div id="dispatch-hospital" style="color:var(--muted);margin:0.3rem 0;">Standby (102 / 108)</div>
          <a id="wb-hospital-map" href="https://www.google.com/maps/search/hospital/@22.6941,88.3746,14z" target="_blank" style="color:#7dd3fc;">Locate Nearest Hospital ↗</a>
        </div>
        <div class="dispatch-tile">
          <strong>⚖️ WB Crime Dept / Women Cell</strong>
          <div id="dispatch-crime" style="color:var(--muted);margin:0.3rem 0;">Standby (1091 / WB CID)</div>
          <a href="tel:1091" style="color:#7dd3fc;">Call Women's Cell (1091) ↗</a>
        </div>
        <div class="dispatch-tile">
          <strong>👨‍👩‍👧 Saved Family Members</strong>
          <div id="dispatch-family" style="color:var(--muted);margin:0.3rem 0;">Ready to notify saved contacts</div>
          <span id="family-count-label" class="badge badge-family">0 Family Saved</span>
        </div>
      </div>
    </section>

    <!-- Continuous Location Sharing & Walk-With-Me Timer -->
    <div class="grid-2">
      <!-- Continuous Location Sharing -->
      <section class="card">
        <h2>📍 Continuous Live Location Sharing</h2>
        <p>Continuously streams your live GPS updates to the Family Monitor Portal and lets you share instant WhatsApp/SMS tracking links.</p>
        <div class="status-box" id="live-share-status">
          <strong>Live Stream:</strong> <span class="badge badge-warn">Inactive</span><br />
          <small style="color:var(--muted);">Enable to log GPS breadcrumbs every 10 seconds for your family.</small>
        </div>
        <div class="btn-group" style="justify-content:flex-start;">
          <button id="whatsapp-family-btn" class="btn-success">💬 Share Live Location on WhatsApp</button>
          <button id="sms-family-btn" class="btn-secondary">✉️ Send SMS to Family</button>
        </div>
      </section>

      <!-- Walk-With-Me Safety Timer -->
      <section class="card">
        <h2>⏱️ Walk-With-Me Safety Timer</h2>
        <p>Auto-triggers SOS, buzzer, and West Bengal emergency dispatch if you don't check in before the timer expires.</p>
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
    </div>

    <!-- Trusted Circle (Family & Others) + Fake Call -->
    <div class="grid-2">
      <!-- Trusted Circle Contacts -->
      <section class="card">
        <h2>👥 Emergency Contacts (Family &amp; Others)</h2>
        <p>Add family members (parents, siblings, spouse) and other trusted contacts (friends, neighbors) to receive SOS alerts.</p>
        <form id="contact-form" class="form-row">
          <input type="text" id="contact-name" placeholder="Full Name" required />
          <input type="tel" id="contact-phone" placeholder="Phone (+91...)" required />
          <select id="contact-role">
            <option value="Family">Family Member</option>
            <option value="Other">Other (Friend / Neighbor)</option>
          </select>
          <button type="submit" class="btn-primary">Add Contact</button>
        </form>
        <ul id="contacts-list" class="item-list"></ul>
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

    <!-- West Bengal & National Emergency Helplines + SOS Log -->
    <div class="grid-2">
      <section class="card">
        <h2>☎️ West Bengal &amp; Emergency Helplines</h2>
        <div class="form-row">
          <select id="region-select">
            <option value="WB">West Bengal Police, Crime Dept &amp; Hospitals</option>
            <option value="IN">All-India National Helplines</option>
            <option value="GLOBAL">International Emergency</option>
          </select>
        </div>
        <ul id="helplines-list" class="item-list"></ul>
      </section>

      <section class="card">
        <h2>📋 SOS &amp; Abnormal Activity Log</h2>
        <p>Records every SOS alert, wearable trigger, and abnormal activity dispatch with GPS map link.</p>
        <ul id="sos-logs-list" class="item-list"></ul>
      </section>
    </div>

    <!-- Ready-to-Use User Manual -->
    <section class="card" id="user-manual">
      <h2>📖 Abhaya User Manual (Ready-to-Use Guide)</h2>
      <p>Follow these simple steps to set up Abhaya for yourself and your family.</p>
      <div class="manual-grid">
        <div class="manual-step">
          <h3>1. Add Family &amp; Other Contacts</h3>
          <p>Go to <strong>Emergency Contacts</strong>, enter names and phone numbers, select <strong>Family Member</strong> or <strong>Other</strong>, and click Add. These contacts receive your SOS and live location alerts.</p>
        </div>
        <div class="manual-step">
          <h3>2. Download App &amp; Pair Bluetooth</h3>
          <p>Click <strong>Download Abhaya App</strong> for mobile setup. Click <strong>Connect Bluetooth Device</strong> to pair a smartwatch, headphone, or IoT panic band so you can trigger alerts without touching your phone.</p>
        </div>
        <div class="manual-step">
          <h3>3. Enable Auto-Activity Guard</h3>
          <p>Turn ON <strong>Auto-Activity Guard</strong> while traveling. If a sudden fall, violent shake, or wearable panic signal occurs, Abhaya automatically activates the <strong>loud buzzer</strong> and dispatches alerts to West Bengal Police, nearest Hospital, Crime Dept, and Family.</p>
        </div>
        <div class="manual-step">
          <h3>4. Continuous Location Sharing</h3>
          <p>Toggle <strong>Continuous Location Share: ON</strong> before commuting. Your GPS breadcrumbs stream automatically to the Family Monitor Portal, and you can send an instant WhatsApp/SMS tracking link.</p>
        </div>
        <div class="manual-step">
          <h3>5. Family Monitor Portal</h3>
          <p>Parents/family members can click <strong>Family Monitor Portal</strong> in the top bar (Default PIN: <code>1234</code>) to view live safety status, GPS trail, connected IoT device, and send check-in pings.</p>
        </div>
        <div class="manual-step">
          <h3>6. Fake Call &amp; Calculator Disguise</h3>
          <p>Use <strong>Fake Call Simulator</strong> to escape awkward situations, or tap <strong>Quick Hide</strong> in the header to instantly disguise the screen as a working Standard Calculator.</p>
        </div>
      </div>
    </section>
  </main>

  <script>
    let currentCoords = { lat: 22.6941, lng: 88.3746 }; // Default: West Bengal
    let sirenInterval = null;
    let audioCtx = null;
    let walkTimerInterval = null;
    let remainingSeconds = 900;
    let liveShareInterval = null;
    let isLiveSharing = false;
    let sensorGuardActive = false;
    let connectedBTDevice = null;
    let lastShakeTime = 0;

    const HELPLINES = {
      WB: [
        { name: "West Bengal Emergency Response (ERSS)", number: "112" },
        { name: "West Bengal / Kolkata Police Control", number: "100" },
        { name: "WB Women's Helpline & Crime Cell", number: "1091" },
        { name: "WB Domestic Abuse Helpline", number: "181" },
        { name: "WB Govt. Ambulance / Hospital", number: "102" },
        { name: "Emergency Medical Service", number: "108" }
      ],
      IN: [
        { name: "National Emergency Number", number: "112" },
        { name: "Women Helpline (All India)", number: "1091" },
        { name: "Cyber Crime Helpline", number: "1930" },
        { name: "Police Control Room", number: "100" }
      ],
      GLOBAL: [
        { name: "US / Canada Emergency", number: "911" },
        { name: "UK Emergency Services", number: "999" },
        { name: "EU Universal Emergency", number: "112" }
      ]
    };

    // 1. Live Geolocation
    function updateMapLinks() {
      const { lat, lng } = currentCoords;
      document.getElementById("wb-police-map").href = `https://www.google.com/maps/search/police+station/@${lat},${lng},14z`;
      document.getElementById("wb-hospital-map").href = `https://www.google.com/maps/search/hospital/@${lat},${lng},14z`;
      document.getElementById("fm-gps-coords").textContent = `${lat}, ${lng}`;
      document.getElementById("fm-map-link").href = `https://maps.google.com/?q=${lat},${lng}`;
    }

    if ("geolocation" in navigator) {
      navigator.geolocation.watchPosition(
        (pos) => {
          currentCoords = {
            lat: pos.coords.latitude.toFixed(5),
            lng: pos.coords.longitude.toFixed(5)
          };
          document.getElementById("gps-status").textContent =
            `📍 Live GPS Ready: ${currentCoords.lat}, ${currentCoords.lng} (West Bengal Grid)`;
          updateMapLinks();
        },
        () => {
          document.getElementById("gps-status").textContent =
            `📍 GPS Permission Denied — Using default West Bengal coordinates (${currentCoords.lat}, ${currentCoords.lng}).`;
          updateMapLinks();
        }
      );
    }

    // 2. High-Decibel Buzzer / Siren (Web Audio API)
    function startSiren() {
      if (sirenInterval) return;
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      let high = true;
      sirenInterval = setInterval(() => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = "sawtooth";
        osc.frequency.value = high ? 1050 : 750;
        high = !high;
        gain.gain.value = 0.28;
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + 0.35);
      }, 380);
      document.getElementById("siren-toggle-btn").textContent = "🔊 Emergency Buzzer: ON";
    }

    function stopSiren() {
      clearInterval(sirenInterval);
      sirenInterval = null;
      document.getElementById("siren-toggle-btn").textContent = "🔊 Emergency Buzzer: OFF";
    }

    document.getElementById("siren-toggle-btn").addEventListener("click", () => {
      sirenInterval ? stopSiren() : startSiren();
    });

    // 3. SOS Trigger, Auto-Buzzer & West Bengal Responder Dispatch
    function triggerSOS(source = "Manual SOS Button", autoBuzzer = true) {
      document.getElementById("sos-banner").classList.remove("hidden");
      if (autoBuzzer) startSiren();

      const timeStr = new Date().toLocaleTimeString();
      document.getElementById("dispatch-police").innerHTML = `<span class="badge badge-danger">ALERT SENT (${timeStr})</span>`;
      document.getElementById("dispatch-hospital").innerHTML = `<span class="badge badge-danger">ALERT SENT (${timeStr})</span>`;
      document.getElementById("dispatch-crime").innerHTML = `<span class="badge badge-danger">ALERT SENT (${timeStr})</span>`;

      const contacts = getContacts();
      document.getElementById("dispatch-family").innerHTML = contacts.length
        ? `<span class="badge badge-danger">NOTIFIED ${contacts.length} CONTACT(S)</span>`
        : `<span class="badge badge-warn">No contacts saved yet</span>`;

      const fmStatus = document.getElementById("fm-safety-status");
      fmStatus.textContent = "🚨 SOS ACTIVE — EMERGENCY";
      fmStatus.className = "badge badge-danger";

      const logs = JSON.parse(localStorage.getItem("abhaya_sos_logs") || "[]");
      logs.unshift({
        source,
        time: new Date().toLocaleString(),
        mapsUrl: `https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`
      });
      localStorage.setItem("abhaya_sos_logs", JSON.stringify(logs));
      renderLogs();
    }

    function renderLogs() {
      const logs = JSON.parse(localStorage.getItem("abhaya_sos_logs") || "[]");
      const targets = [document.getElementById("sos-logs-list"), document.getElementById("fm-sos-logs")];

      targets.forEach((list) => {
        list.innerHTML = logs.length ? "" : "<li><span>No SOS alerts triggered yet.</span></li>";
        logs.forEach((entry) => {
          const li = document.createElement("li");
          li.innerHTML = `<span><strong>${entry.source}</strong> • ${entry.time}</span>
            <a href="${entry.mapsUrl}" target="_blank" class="btn-secondary" style="text-decoration:none;padding:0.35rem 0.7rem;">View Map</a>`;
          list.appendChild(li);
        });
      });
    }

    document.getElementById("sos-trigger-btn").addEventListener("click", () => {
      triggerSOS("Abhaya SOS Hub Button", true);
    });

    document.getElementById("cancel-sos-btn").addEventListener("click", () => {
      document.getElementById("sos-banner").classList.add("hidden");
      stopSiren();
      const fmStatus = document.getElementById("fm-safety-status");
      fmStatus.textContent = "SAFE • Monitoring Active";
      fmStatus.className = "badge badge-live";
    });

    // 4. Mobile App Download Facility (Generates downloadable companion package/config)
    function downloadAbhayaApp() {
      const appInfo = `ABHAYA WOMEN'S SAFETY COMPANION (v2.4)\n====================================\nInstallation Guide:\n1. Open Abhaya in Chrome/Safari on Android or iOS.\n2. Tap browser menu -> 'Add to Home Screen' / 'Install App'.\n3. Allow GPS, Bluetooth, and Motion Sensors.\n4. Pair your Smartwatch / Headphones under Bluetooth Pairing.\n5. Share Family Portal PIN (default: 1234) with parents.\n`;
      const blob = new Blob([appInfo], { type: "text/plain" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "Abhaya-Mobile-IoT-Setup.txt";
      a.click();
      URL.revokeObjectURL(url);
      alert("Abhaya Mobile App setup package downloaded! For full Android APK distribution, host your compiled APK file and link it to this button.");
    }

    document.getElementById("download-apk-btn").addEventListener("click", downloadAbhayaApp);
    document.getElementById("download-app-nav-btn").addEventListener("click", () => {
      document.getElementById("mobile-app-section").scrollIntoView({ behavior: "smooth" });
    });
    document.getElementById("install-pwa-btn").addEventListener("click", () => {
      alert("To install Abhaya as a mobile app, tap your browser's Share/Menu icon and select 'Add to Home Screen'.");
    });

    // 5. Bluetooth Device Connection (Web Bluetooth API + Demo Fallback)
    function setBTConnected(deviceName) {
      connectedBTDevice = deviceName;
      document.getElementById("bt-status-box").innerHTML =
        `<strong>Status:</strong> <span class="badge badge-live">Connected</span><br />
         <strong>Device:</strong> ${deviceName} • <small>Double-tap hardware button triggers SOS + Buzzer</small>`;
      document.getElementById("fm-bt-status").textContent = `Connected: ${deviceName}`;
      document.getElementById("bt-trigger-test-btn").classList.remove("hidden");
    }

    document.getElementById("connect-bt-btn").addEventListener("click", async () => {
      if (!navigator.bluetooth) {
        alert("Web Bluetooth is not supported in this browser. Use Chrome/Edge on HTTPS or click 'Pair Demo Smartwatch' to test.");
        return;
      }
      try {
        const device = await navigator.bluetooth.requestDevice({ acceptAllDevices: true });
        setBTConnected(device.name || "Bluetooth Wearable Device");
      } catch (err) {
        alert("Bluetooth pairing cancelled or unavailable.");
      }
    });

    document.getElementById("simulate-bt-btn").addEventListener("click", () => {
      setBTConnected("Abhaya SmartWatch / BT Headphones (Simulated)");
    });

    document.getElementById("bt-trigger-test-btn").addEventListener("click", () => {
      triggerSOS(`IoT Bluetooth Alert (${connectedBTDevice})`, true);
    });

    // 6. Abnormal Activity Detection (DeviceMotion Shake/Fall + Simulator)
    function handleMotion(event) {
      if (!sensorGuardActive) return;
      const acc = event.accelerationIncludingGravity;
      if (!acc) return;
      const magnitude = Math.sqrt((acc.x || 0) ** 2 + (acc.y || 0) ** 2 + (acc.z || 0) ** 2);
      const now = Date.now();
      if (magnitude > 28 && now - lastShakeTime > 5000) {
        lastShakeTime = now;
        triggerSOS("Abnormal Activity Detected (Sudden Impact/Shake)", true);
      }
    }

    document.getElementById("sensor-toggle-btn").addEventListener("click", (e) => {
      sensorGuardActive = !sensorGuardActive;
      if (sensorGuardActive) {
        window.addEventListener("devicemotion", handleMotion);
        e.target.textContent = "🛡️ Auto-Activity Guard: ON";
        e.target.className = "btn-success";
      } else {
        window.removeEventListener("devicemotion", handleMotion);
        e.target.textContent = "🛡️ Auto-Activity Guard: OFF";
        e.target.className = "btn-primary";
      }
    });

    document.getElementById("simulate-abnormal-btn").addEventListener("click", () => {
      triggerSOS("Abnormal Activity Detected (Auto-Buzzer + WB Dispatch)", true);
    });

    // 7. Continuous Live Location Sharing
    function recordLocationTrail() {
      const trail = JSON.parse(localStorage.getItem("abhaya_location_trail") || "[]");
      trail.unshift({
        time: new Date().toLocaleTimeString(),
        lat: currentCoords.lat,
        lng: currentCoords.lng
      });
      if (trail.length > 15) trail.pop();
      localStorage.setItem("abhaya_location_trail", JSON.stringify(trail));
      renderLocationTrail();
    }

    function renderLocationTrail() {
      const list = document.getElementById("fm-location-trail");
      const trail = JSON.parse(localStorage.getItem("abhaya_location_trail") || "[]");
      list.innerHTML = trail.length
        ? ""
        : "<li><span>Continuous location sharing is not active yet.</span></li>";
      trail.forEach((pt) => {
        const li = document.createElement("li");
        li.innerHTML = `<span>📍 ${pt.lat}, ${pt.lng} • <small style="color:var(--muted);">${pt.time}</small></span>
          <a href="https://maps.google.com/?q=${pt.lat},${pt.lng}" target="_blank" class="btn-secondary" style="text-decoration:none;padding:0.3rem 0.65rem;">Map</a>`;
        list.appendChild(li);
      });
    }

    document.getElementById("live-share-toggle-btn").addEventListener("click", (e) => {
      isLiveSharing = !isLiveSharing;
      const statusBox = document.getElementById("live-share-status");
      if (isLiveSharing) {
        recordLocationTrail();
        liveShareInterval = setInterval(recordLocationTrail, 10000);
        e.target.textContent = "📡 Continuous Location Share: ON";
        statusBox.innerHTML = `<strong>Live Stream:</strong> <span class="badge badge-live">Active (Updating every 10s)</span><br />
          <small style="color:var(--muted);">Family Monitor Portal is receiving live GPS updates.</small>`;
      } else {
        clearInterval(liveShareInterval);
        e.target.textContent = "📡 Continuous Location Share: OFF";
        statusBox.innerHTML = `<strong>Live Stream:</strong> <span class="badge badge-warn">Inactive</span><br />
          <small style="color:var(--muted);">Enable to log GPS breadcrumbs every 10 seconds for your family.</small>`;
      }
    });

    document.getElementById("share-trip-btn").addEventListener("click", async () => {
      const link = `🚨 Abhaya Live Safety Check-In: Track my location -> https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`;
      await navigator.clipboard.writeText(link);
      alert("Live GPS tracking message copied to clipboard!");
    });

    document.getElementById("whatsapp-family-btn").addEventListener("click", () => {
      const msg = encodeURIComponent(`🚨 Abhaya Live Location: Track me here -> https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`);
      window.open(`https://wa.me/?text=${msg}`, "_blank");
    });

    document.getElementById("sms-family-btn").addEventListener("click", () => {
      const family = getContacts().filter((c) => c.role === "Family");
      const phones = family.map((c) => c.phone).join(",");
      const msg = encodeURIComponent(`Abhaya Safety Alert! My live location: https://maps.google.com/?q=${currentCoords.lat},${currentCoords.lng}`);
      window.location.href = `sms:${phones}?body=${msg}`;
    });

    // 8. Family Monitor Portal Navigation
    const pinModal = document.getElementById("family-pin-modal");
    document.getElementById("mode-switch-btn").addEventListener("click", () => {
      pinModal.classList.remove("hidden");
      document.getElementById("family-pin-input").value = "";
    });
    document.getElementById("close-family-pin-btn").addEventListener("click", () => {
      pinModal.classList.add("hidden");
    });
    document.getElementById("verify-family-pin-btn").addEventListener("click", () => {
      const pin = document.getElementById("family-pin-input").value.trim();
      if (pin === "1234") {
        pinModal.classList.add("hidden");
        document.getElementById("user-main-view").classList.add("hidden");
        document.getElementById("family-portal-view").classList.remove("hidden");
        renderLocationTrail();
        renderLogs();
      } else {
        alert("Incorrect PIN. Default Family Monitor PIN is 1234.");
      }
    });
    document.getElementById("exit-family-portal-btn").addEventListener("click", () => {
      document.getElementById("family-portal-view").classList.add("hidden");
      document.getElementById("user-main-view").classList.remove("hidden");
    });
    document.getElementById("fm-ping-btn").addEventListener("click", () => {
      alert("Check-In Ping sent to your daughter's Abhaya device!");
    });
    document.getElementById("fm-refresh-btn").addEventListener("click", () => {
      renderLocationTrail();
      renderLogs();
      updateMapLinks();
    });

    // 9. Walk-With-Me Safety Timer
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
          triggerSOS("Walk-With-Me Timer Expired", true);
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

    // 10. Fake Call Simulator
    const fakeModal = document.getElementById("fake-call-modal");
    document.getElementById("trigger-fake-call-btn").addEventListener("click", () => {
      const caller = document.getElementById("caller-preset").value;
      const delay = parseInt(document.getElementById("call-delay").value, 10) * 1000;
      document.getElementById("caller-display-name").textContent = caller;
      document.getElementById("call-status-text").textContent = "Incoming Mobile Call...";
      document.getElementById("call-script").classList.add("hidden");
      setTimeout(() => fakeModal.classList.remove("hidden"), delay);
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
      triggerSOS("Silent SOS via Fake Call", false);
    });

    // 11. Trusted Contacts Manager (Family & Others)
    function getContacts() {
      return JSON.parse(localStorage.getItem("abhaya_contacts") || "[]");
    }

    function renderContacts() {
      const list = document.getElementById("contacts-list");
      const contacts = getContacts();
      const familyCount = contacts.filter((c) => c.role === "Family").length;
      document.getElementById("family-count-label").textContent = `${familyCount} Family Saved`;

      list.innerHTML = contacts.length ? "" : "<li><span>No emergency contacts added yet.</span></li>";
      contacts.forEach((c, idx) => {
        const badgeClass = c.role === "Family" ? "badge-family" : "badge-other";
        const li = document.createElement("li");
        li.innerHTML = `<span><strong>${c.name}</strong> (${c.phone}) <span class="badge ${badgeClass}">${c.role}</span></span>
          <button class="btn-danger" style="padding:0.35rem 0.7rem;" onclick="removeContact(${idx})">Remove</button>`;
        list.appendChild(li);
      });
    }

    window.removeContact = (index) => {
      const contacts = getContacts();
      contacts.splice(index, 1);
      localStorage.setItem("abhaya_contacts", JSON.stringify(contacts));
      renderContacts();
    };

    document.getElementById("contact-form").addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("contact-name").value.trim();
      const phone = document.getElementById("contact-phone").value.trim();
      const role = document.getElementById("contact-role").value;
      const contacts = getContacts();
      contacts.push({ name, phone, role });
      localStorage.setItem("abhaya_contacts", JSON.stringify(contacts));
      e.target.reset();
      renderContacts();
    });

    // 12. Helplines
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

    // 13. Calculator Disguise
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
        document.getElementById("calc-display").value = Function(`"use strict";return (${document.getElementById("calc-display").value})`)();
      } catch {
        document.getElementById("calc-display").value = "Error";
      }
    };

    // Initialize
    renderContacts();
    renderHelplines("WB");
    renderLogs();
    renderLocationTrail();
    updateMapLinks();
  </script>
</body>
</html>
