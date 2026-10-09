<h1>🛠 Build from Source</h1>

<p>
  Want to build the EXE yourself, contribute to the code, or customize the app?
  This guide walks you through every step.
</p>

<blockquote>
  <p>💡 <strong>Just want to use the app?</strong> Skip this and download the ready-made EXE from the
  <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/releases/latest">Releases page</a>.</p>
</blockquote>

<hr>

<h2>✅ Prerequisites</h2>

<table>
  <thead>
    <tr><th></th><th>Requirement</th></tr>
  </thead>
  <tbody>
    <tr><td>🐍</td><td><strong>Python 3.8 or newer</strong> — <a href="https://www.python.org/downloads/">python.org</a></td></tr>
    <tr><td>🪟</td><td><strong>Windows 10 / 11 (64-bit)</strong></td></tr>
    <tr><td>📦</td><td><strong>Git</strong> — <a href="https://git-scm.com/download/win">git-scm.com</a></td></tr>
    <tr><td>💻</td><td><strong>VS Code</strong> (recommended) or any code editor</td></tr>
  </tbody>
</table>

<h3>Verify Python is installed</h3>
<pre><code>python --version</code></pre>
<p>Should output something like <code>Python 3.11.5</code>.</p>

<hr>

<h2>📥 Step 1 — Clone the Repository</h2>

<pre><code>git clone https://github.com/ZvanTors/GoodByeDPI-GUI.git
cd GoodByeDPI-GUI</code></pre>

<hr>

<h2>📦 Step 2 — Install Dependencies</h2>

<p><strong>Option A — From requirements file (recommended):</strong></p>
<pre><code>pip install -r requirements.txt</code></pre>

<p><strong>Option B — Manually:</strong></p>
<pre><code>pip install pyside6 pyinstaller</code></pre>

<blockquote>
  <p>💡 Using a virtual environment is recommended:</p>
  <pre><code>python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt</code></pre>
</blockquote>

<hr>

<h2>📁 Step 3 — Add GoodbyeDPI Binaries</h2>

<p>
  The GUI doesn't ship the engine — you need to provide it. Download the latest
  <a href="https://github.com/ValdikSS/GoodbyeDPI/releases">GoodbyeDPI release</a>
  and place these three files inside the <strong><code>bin/</code></strong> folder:
</p>

<table>
  <thead>
    <tr><th>File</th><th>Source</th></tr>
  </thead>
  <tbody>
    <tr><td><code>bin/goodbyedpi.exe</code></td><td>From GoodbyeDPI release</td></tr>
    <tr><td><code>bin/WinDivert.dll</code></td><td>From GoodbyeDPI release (x86_64 folder)</td></tr>
    <tr><td><code>bin/WinDivert64.sys</code></td><td>From GoodbyeDPI release (x86_64 folder)</td></tr>
  </tbody>
</table>

<p>Final structure should look like:</p>
<pre><code>GoodByeDPI-GUI/
├── main.py
├── requirements.txt
├── assets/
│   └── logo.ico
├── bin/
│   ├── goodbyedpi.exe
│   ├── WinDivert.dll
│   └── WinDivert64.sys
└── app/
    └── ...</code></pre>

<blockquote>
  <p>⚠️ Make sure you use the <strong>64-bit</strong> versions of the DLL and SYS files.</p>
</blockquote>

<hr>

<h2>🎨 Step 4 — Add an Icon <em>(optional)</em></h2>

<p>
  If you want a custom icon, place <code>logo.ico</code> inside the <strong><code>assets/</code></strong> folder.
</p>

<p>If you don't have one, <strong>skip this step</strong> — the app will run fine without it.</p>

<hr>

<h2>🧪 Step 5 — Test Before Building</h2>

<p><strong>Always run the app from source first</strong> to catch errors early:</p>

<pre><code>python main.py</code></pre>

<p>
  <strong>Run it as Administrator</strong> — the app requires it and will refuse to start otherwise.
</p>

<blockquote>
  <p>💡 <strong>Tip:</strong> In VS Code, open a <strong>Terminal</strong> (Ctrl+`) and make sure
  it's running as admin, or use an elevated PowerShell window.</p>
</blockquote>

<p>
  If everything works (window opens, mode cards appear, Start button works), you're ready to build.
</p>

<hr>

<h2>🏗 Step 6 — Build the EXE</h2>

<h3>One-line command (CMD)</h3>
<pre><code>pyinstaller --onefile --windowed --uac-admin --name "GoodByeDPI GUI" --add-data "assets;assets" --add-data "bin;bin" --icon=assets/logo.ico main.py</code></pre>

<h3>Multi-line command (CMD — with <code>^</code>)</h3>
<pre><code>pyinstaller --onefile --windowed --uac-admin --name "GoodByeDPI GUI" ^
  --add-data "assets;assets" ^
  --add-data "bin;bin" ^
  --icon=assets/logo.ico ^
  main.py</code></pre>

<h3>Multi-line command (PowerShell — with backtick)</h3>
<pre><code>pyinstaller --onefile --windowed --uac-admin --name "GoodByeDPI GUI" `
  --add-data "assets;assets" `
  --add-data "bin;bin" `
  --icon=assets/logo.ico `
  main.py</code></pre>

<h3>What each flag does</h3>
<table>
  <thead>
    <tr><th>Flag</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--onefile</code></td><td>Bundle everything into a single EXE</td></tr>
    <tr><td><code>--windowed</code></td><td>Hide the console window</td></tr>
    <tr><td><code>--uac-admin</code></td><td>Request admin privileges on launch</td></tr>
    <tr><td><code>--name</code></td><td>Name of the output EXE</td></tr>
    <tr><td><code>--add-data</code></td><td>Include <code>assets/</code> and <code>bin/</code> folders</td></tr>
    <tr><td><code>--icon</code></td><td>Set the EXE icon</td></tr>
  </tbody>
</table>

<blockquote>
  <p>⚠️ <strong>On Windows, the separator in <code>--add-data</code> is <code>;</code></strong>
  — not <code>:</code>. Using <code>:</code> will silently fail.</p>
</blockquote>

<hr>

<h2>📦 Step 7 — Find Your EXE</h2>

<p>After the build completes, PyInstaller creates a <code>dist/</code> folder:</p>

<pre><code>dist/
└── GoodByeDPI GUI.exe</code></pre>

<p><strong>Rename it</strong> to match the release convention used by the updater:</p>

<pre><code>dist/GoodByeDPI.GUI.exe</code></pre>

<blockquote>
  <p>💡 This name matters — the in-app updater looks for exactly
  <strong><code>GoodByeDPI.GUI.exe</code></strong> in GitHub releases.</p>
</blockquote>

<hr>

<h2>🚀 Step 8 — Test the Built EXE</h2>

<ol>
  <li><strong>Move the EXE</strong> to a different folder (e.g., Desktop) to test portability</li>
  <li><strong>Right-click</strong> → <strong>Run as administrator</strong></li>
  <li>Verify:
    <ul>
      <li>✅ Window opens</li>
      <li>✅ Icons and theme render correctly</li>
      <li>✅ Mode cards appear</li>
      <li>✅ Start/Stop works</li>
      <li>✅ Toasts appear at bottom-right</li>
    </ul>
  </li>
</ol>

<hr>

<h2>🧹 Step 9 — Clean Up <em>(optional)</em></h2>

<p>After a successful build, you can safely delete:</p>

<pre><code>build/
*.spec</code></pre>

<p>Only <code>dist/</code> and your source files matter.</p>

<hr>

<h2>🔁 Rebuilding After Changes</h2>

<p>Whenever you modify the source, just run the build command again. PyInstaller overwrites the old EXE.</p>

<blockquote>
  <p>💡 To keep builds clean, delete <code>build/</code> and <code>dist/</code> first:</p>
  <pre><code>rmdir /s /q build dist</code></pre>
</blockquote>

<hr>

<h2>🩺 Troubleshooting the Build</h2>

<h3>❌ <code>pyinstaller: command not found</code></h3>
<p>PyInstaller isn't installed or isn't on your PATH.</p>
<pre><code>pip install pyinstaller
python -m PyInstaller --version</code></pre>
<p>If that works, use <code>python -m PyInstaller</code> instead of <code>pyinstaller</code>.</p>

<h3>❌ <code>ModuleNotFoundError: No module named 'app'</code></h3>
<p>You're building from the wrong directory. Make sure you're in the project root:</p>
<pre><code>cd GoodByeDPI-GUI
pyinstaller ...</code></pre>

<h3>❌ Assets or binaries missing in the EXE</h3>
<p>Check your <code>--add-data</code> flags. The separator must be <code>;</code> on Windows.</p>
<p>Also verify the source folders actually exist:</p>
<pre><code>dir assets
dir bin</code></pre>

<h3>❌ EXE opens then closes immediately</h3>
<p>Run it from CMD to see the error:</p>
<pre><code>"dist\GoodByeDPI.GUI.exe"</code></pre>
<p>Common causes:</p>
<ul>
  <li>Missing <code>bin/goodbyedpi.exe</code></li>
  <li>Not running as admin</li>
  <li>Antivirus quarantined a bundled file</li>
</ul>

<h3>❌ Antivirus flags the built EXE</h3>
<p>
  PyInstaller EXEs are sometimes flagged as suspicious — a known false positive.
  Add the folder to your antivirus exclusions.
</p>

<h3>❌ Build takes forever</h3>
<p>Normal — first build can take 1-3 minutes. Subsequent builds are faster.</p>

<hr>

<h2>💡 Pro Tips</h2>

<ul>
  <li>🎯 <strong>Use a virtual environment</strong> — avoids polluting your global Python install</li>
  <li>🧹 <strong>Clean before rebuild</strong> — deletes stale artifacts</li>
  <li>📏 <strong>Check EXE size</strong> — a healthy build is ~40-60 MB</li>
  <li>🔒 <strong>Sign your EXE</strong> <em>(optional)</em> — reduces antivirus false positives
      (requires a code-signing certificate)</li>
  <li>📝 <strong>Version your build</strong> — bump <code>APP_VERSION</code> in
      <code>app/constants.py</code> before release</li>
</ul>

<hr>

<div align="center">
  <p>
    <strong>Next:</strong> Understand the codebase in
    <a href="Architecture"><strong>Architecture</strong></a> 🏗
  </p>
</div>