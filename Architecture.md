<h1>🏗 Architecture</h1>

<p>
  A technical overview of the <strong>GoodByeDPI GUI</strong> codebase — for contributors
  and anyone curious about how it's built.
</p>

<hr>

<h2>🎯 Design Principles</h2>

<p>The codebase follows three simple rules:</p>

<table>
  <thead>
    <tr><th>Principle</th><th>Why</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>UI is pure</strong></td>
      <td>Widgets only emit signals. They never perform business logic.</td>
    </tr>
    <tr>
      <td><strong>Core is testable</strong></td>
      <td>No direct dependency on widgets. Logic can be unit-tested in isolation.</td>
    </tr>
    <tr>
      <td><strong>Controller wires everything</strong></td>
      <td>A single object connects UI signals to business logic to side-effects.</td>
    </tr>
  </tbody>
</table>

<p>This separation means you can redesign the UI without touching business logic — and vice versa.</p>

<hr>

<h2>📁 Project Layout</h2>

<pre><code>GoodByeDPI-GUI/
├── main.py                     ← entry point
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── assets/                     ← visual resources
│   ├── logo.ico
│   └── Screenshot.png
│
├── bin/                        ← runtime binaries &amp; drivers
│   ├── goodbyedpi.exe
│   ├── WinDivert.dll
│   └── WinDivert64.sys
│
└── app/                        ← application package
    ├── __init__.py
    ├── constants.py            ← all app constants &amp; mode presets
    ├── settings.py             ← QSettings wrapper
    ├── utils.py                ← helpers (paths, admin check, versions)
    ├── validator.py            ← custom-arguments validator
    │
    ├── core/                   ← business logic
    │   ├── __init__.py
    │   ├── controller.py       ← wires UI, tray, settings, updater
    │   └── updater.py          ← GitHub release checker (QThread)
    │
    └── ui/                     ← presentation layer
        ├── __init__.py
        ├── main_window.py      ← MainWindow (signals only)
        ├── dialogs.py          ← UpdateDialog, AboutDialog, Args Guide
        ├── widgets.py          ← StatusDot, StatusPill, UptimeChip,
        │                          ModeCard, ModeCardGroup,
        │                          Toast, ToastManager
        ├── theme.py            ← Catppuccin-inspired QSS
        └── tray.py             ← TrayManager (system tray)
</code></pre>

<hr>

<h2>🧩 Module Responsibilities</h2>

<h3>📍 <code>main.py</code> — Entry Point</h3>
<ul>
  <li>Creates <code>QApplication</code></li>
  <li>Checks admin privileges — refuses to start if not elevated</li>
  <li>Instantiates <code>AppController</code> and shows the window</li>
  <li>Runs the Qt event loop</li>
</ul>

<h3>📌 <code>app/constants.py</code></h3>
<ul>
  <li>App name, version, author</li>
  <li>GitHub repository info &amp; release URL builder</li>
  <li>Mode presets as <code>NamedTuple</code> (key, title, badge, icon, description, args, tooltip)</li>
  <li>Bundled resource paths (<code>DPI_EXE_REL</code>, <code>LOGO_ICO_REL</code>)</li>
</ul>

<h3>⚙️ <code>app/settings.py</code></h3>
<ul>
  <li>Thin wrapper around <code>QSettings</code></li>
  <li>Properties: <code>mode_index</code>, <code>custom_args</code>, <code>geometry</code></li>
  <li>Uses Windows registry under the hood</li>
</ul>

<h3>🛠 <code>app/utils.py</code></h3>
<ul>
  <li><code>resource_path()</code> — resolves bundled paths for both dev &amp; PyInstaller</li>
  <li><code>is_admin()</code> — checks via <code>ctypes.windll.shell32.IsUserAnAdmin</code></li>
  <li><code>executable_path()</code> — returns EXE path or <code>main.py</code> in dev</li>
  <li><code>parse_version()</code>, <code>is_newer_version()</code></li>
</ul>

<h3>✅ <code>app/validator.py</code></h3>
<ul>
  <li>Pure function <code>validate_args(args_str)</code></li>
  <li>Returns <code>ValidationResult</code> with <code>errors</code> &amp; <code>warnings</code></li>
  <li>No Qt imports — fully testable standalone</li>
  <li>Knows every GoodbyeDPI flag and cross-flag rules</li>
</ul>

<hr>

<h2>🧠 Core Layer — <code>app/core/</code></h2>

<h3>🎛 <code>controller.py</code> — <code>AppController</code></h3>
<p>The heart of the app. Wires everything together:</p>
<ul>
  <li>Owns <code>MainWindow</code>, <code>TrayManager</code>, <code>UpdateChecker</code></li>
  <li>Manages <code>QProcess</code> for launching <code>goodbyedpi.exe</code></li>
  <li>Persists state to <code>AppSettings</code></li>
  <li>Handles autostart via Windows Task Scheduler</li>
  <li>Displays dialogs (About, Update, Custom Args Help)</li>
</ul>

<h3>🔄 <code>updater.py</code></h3>
<p>Two classes:</p>
<ul>
  <li><code>_UpdateWorker(QThread)</code> — scrapes the <code>/releases/latest</code> redirect
      (GitHub API is avoided because it's blocked in some regions)</li>
  <li><code>UpdateChecker(QObject)</code> — public API with three signals:
      <code>update_available(str)</code>, <code>up_to_date()</code>, <code>error()</code></li>
</ul>

<blockquote>
  <p>💡 <strong>Why scrape instead of using the API?</strong> GitHub's <code>api.github.com</code>
  is blocked in certain countries. Following the redirect of <code>/releases/latest</code>
  gives us the version number using a domain that's more likely to be reachable.</p>
</blockquote>

<hr>

<h2>🎨 UI Layer — <code>app/ui/</code></h2>

<h3>🖼 <code>main_window.py</code> — <code>MainWindow</code></h3>
<ul>
  <li>Pure presentation — <strong>only emits signals</strong></li>
  <li>Signals: <code>start_clicked</code>, <code>stop_clicked</code>, <code>mode_changed(int)</code>,
      <code>custom_args_changed(str)</code>, etc.</li>
  <li>Contains zero business logic — the controller decides what happens</li>
  <li>Manages the <code>ToastManager</code> overlay</li>
  <li>Handles smooth window resize when switching modes</li>
  <li>Applies Windows dark title bar via <code>DwmSetWindowAttribute</code></li>
</ul>

<h3>📦 <code>widgets.py</code></h3>
<p>Custom, reusable widgets:</p>
<table>
  <thead>
    <tr><th>Widget</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><code>StatusDot</code></td><td>Animated colored dot (pulses when running)</td></tr>
    <tr><td><code>StatusPill</code></td><td>Pill combining dot + label</td></tr>
    <tr><td><code>UptimeChip</code></td><td>Live <code>HH:MM:SS</code> session timer</td></tr>
    <tr><td><code>ModeCard</code></td><td>Single selectable mode card</td></tr>
    <tr><td><code>ModeCardGroup</code></td><td>Radio-style group of ModeCards</td></tr>
    <tr><td><code>Toast</code></td><td>Self-dismissing notification card</td></tr>
    <tr><td><code>ToastManager</code></td><td>Stacks &amp; positions toasts</td></tr>
  </tbody>
</table>

<h3>💬 <code>dialogs.py</code></h3>
<ul>
  <li><code>UpdateDialog</code> — shows current vs. latest version cards</li>
  <li><code>AboutDialog</code> — app info, powered-by links, credits</li>
  <li><code>CustomArgsHelpDialog</code> — tabbed flag guide with live search</li>
</ul>

<h3>🎨 <code>theme.py</code></h3>
<ul>
  <li>Single global <code>DARK_QSS</code> string</li>
  <li>Catppuccin-inspired palette</li>
  <li>Applied to <code>MainWindow</code>; child widgets inherit</li>
</ul>

<h3>🔔 <code>tray.py</code> — <code>TrayManager</code></h3>
<ul>
  <li>Owns <code>QSystemTrayIcon</code> and its menu</li>
  <li>Signals: <code>start_requested</code>, <code>stop_requested</code>,
      <code>exit_requested</code>, <code>restore_requested</code></li>
  <li>Updates icon tooltip and menu state based on running status</li>
</ul>

<hr>

<h2>🔗 Signal Flow</h2>

<p>Here's how a user click travels through the app:</p>

<pre><code>┌──────────────────────────────────────────────────────────────┐
│  User clicks "▶ Start"                                       │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│  MainWindow.start_clicked  (Signal)                          │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│  AppController.start()  (Slot)                               │
│                                                              │
│  1. Reads current mode from window                           │
│  2. Validates custom args (if Custom mode)                   │
│  3. Checks DPI_EXE exists                                    │
│  4. Creates QProcess                                         │
│  5. Emits updates → window.set_running_state(True)           │
│  6. Emits updates → tray.set_running(True)                   │
│  7. Appends log separator                                    │
└──────────────────────────────────────────────────────────────┘</code></pre>

<p>
  The UI <strong>never</strong> decides what to do — it just says <em>"the user clicked Start"</em>
  and the controller figures out the rest.
</p>

<hr>

<h2>🎬 Process Lifecycle</h2>

<pre><code>Controller.start()
    │
    ▼
QProcess.start(goodbyedpi.exe, args)
    │
    ├─── readyReadStandardOutput ───→ window.append_log(text)
    │
    ├─── finished(exit_code) ───────→ _on_process_finished()
    │                                     │
    │                                     ├─→ window.set_running_state(False)
    │                                     ├─→ tray.set_running(False)
    │                                     └─→ process.deleteLater()
    │
    └─── errorOccurred(error) ──────→ _on_process_error()
                                          │
                                          └─→ window.append_log("[error] ...")

Controller.stop()
    │
    ▼
QProcess.kill() + waitForFinished(2000)
    │
    ▼
finished signal fires → same path as natural exit</code></pre>

<hr>

<h2>🧪 Adding a New Feature</h2>

<p>Say you want to add a <strong>"Restart" button</strong> next to Start/Stop. Here's the workflow:</p>

<h3>1. Add UI</h3>
<p>In <code>app/ui/main_window.py</code>:</p>
<ul>
  <li>Add <code>restart_clicked = Signal()</code></li>
  <li>Create the button, add to layout</li>
  <li>Wire: <code>self.restart_btn.clicked.connect(self.restart_clicked.emit)</code></li>
</ul>

<h3>2. Add Logic</h3>
<p>In <code>app/core/controller.py</code>:</p>
<ul>
  <li>Connect: <code>self.window.restart_clicked.connect(self.restart)</code></li>
  <li>Implement <code>restart(self)</code> slot: call <code>self.stop()</code> then <code>self.start()</code></li>
</ul>

<h3>3. Style It</h3>
<p>In <code>app/ui/theme.py</code>:</p>
<ul>
  <li>Add QSS for <code>QPushButton#restartBtn</code></li>
</ul>

<p><strong>No UI code needs to know how restart works. No core code needs to know the button exists.</strong></p>

<hr>

<h2>🧪 Testing Strategy</h2>

<table>
  <thead>
    <tr><th>Layer</th><th>How to Test</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>validator.py</code></td>
      <td><strong>Unit tests</strong> — pure function, no Qt needed</td>
    </tr>
    <tr>
      <td><code>utils.py</code></td>
      <td><strong>Unit tests</strong> — version parsing, path resolution</td>
    </tr>
    <tr>
      <td><code>core/</code></td>
      <td><strong>Integration</strong> — mock the UI, verify signal wiring</td>
    </tr>
    <tr>
      <td><code>ui/</code></td>
      <td><strong>Manual</strong> — run <code>python main.py</code> and interact</td>
    </tr>
  </tbody>
</table>

<p>
  Because the UI and core are decoupled, you can test business logic without ever
  showing a window.
</p>

<hr>

<h2>🎨 Theme System</h2>

<p>The entire visual style is one QSS string in <code>app/ui/theme.py</code>:</p>

<pre><code>DARK_QSS = """
QMainWindow { background: ...; }
QPushButton#startBtn { background-color: #a6e3a1; ... }
QFrame#modeCard[selected="true"] { border: 1px solid #89b4fa; ... }
..."""

# Applied once at window construction:
self.setStyleSheet(DARK_QSS)</code></pre>

<p>
  <strong>Dynamic states</strong> (like a selected mode card) use Qt properties:
</p>

<pre><code># In the widget:
self.setProperty("selected", True)
self.style().unpolish(self)
self.style().polish(self)</code></pre>

<p>QSS then matches via <code>[selected="true"]</code> selector.</p>

<hr>

<h2>📦 Bundled Resources</h2>

<p>
  <code>utils.resource_path()</code> handles both development and PyInstaller builds:
</p>

<pre><code>def resource_path(relative_path: str) -> str:
    if getattr(sys, "frozen", False):
        base_path = sys._MEIPASS        # PyInstaller temp dir
    else:
        base_path = project_root         # parent of app/
    return os.path.join(base_path, relative_path)</code></pre>

<p>
  This means <code>resource_path("bin/goodbyedpi.exe")</code> works
  identically whether you're running from source or from a bundled EXE.
</p>

<hr>

<h2>🔐 Admin Privileges</h2>

<p>Three layers enforce admin:</p>
<ol>
  <li><strong><code>main.py</code></strong> — exits with error dialog if not admin</li>
  <li><strong>PyInstaller <code>--uac-admin</code></strong> — triggers UAC on launch</li>
  <li><strong>Task Scheduler</strong> — created with <code>/rl highest</code> for autostart</li>
</ol>

<hr>

<h2>🧭 Where to Go Next</h2>

<table>
  <thead>
    <tr><th>I want to...</th><th>Look at</th></tr>
  </thead>
  <tbody>
    <tr><td>Change the visual style</td><td><code>app/ui/theme.py</code></td></tr>
    <tr><td>Add a button</td><td><code>app/ui/main_window.py</code> + <code>app/core/controller.py</code></td></tr>
    <tr><td>Add a GoodbyeDPI flag</td><td><code>app/validator.py</code> + <code>app/ui/dialogs.py</code></td></tr>
    <tr><td>Tweak update behavior</td><td><code>app/core/updater.py</code></td></tr>
    <tr><td>Add a setting</td><td><code>app/settings.py</code></td></tr>
    <tr><td>Add a mode preset</td><td><code>app/constants.py</code> (append to <code>MODE_PRESETS</code>)</td></tr>
  </tbody>
</table>

<hr>

<h2>🤝 Contributing Code</h2>

<ol>
  <li>Fork the repo</li>
  <li>Create a feature branch: <code>git checkout -b feature/amazing-feature</code></li>
  <li>Follow the <strong>UI ↔ Core separation</strong> — no business logic in widgets</li>
  <li>Comment non-obvious code</li>
  <li>Test manually with <code>python main.py</code></li>
  <li>Commit: <code>git commit -m "feat: add amazing feature"</code></li>
  <li>Push and open a <strong>Pull Request</strong></li>
</ol>

<blockquote>
  <p>💡 Prefer <a href="https://www.conventionalcommits.org/">Conventional Commits</a>:
  <code>feat:</code>, <code>fix:</code>, <code>refactor:</code>, <code>docs:</code>, <code>style:</code>.</p>
</blockquote>

<hr>

<div align="center">
  <p>
    <strong>Ready to build?</strong> See
    <a href="Build-from-Source"><strong>Build from Source</strong></a> 🛠
  </p>
  <p><sub>Happy hacking 🧑‍💻</sub></p>
</div>