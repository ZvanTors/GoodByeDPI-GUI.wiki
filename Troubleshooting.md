<h1>🩺 Troubleshooting</h1>

<p>
  Solutions to the most common issues. If your problem isn't here, please
  <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/issues/new"><strong>open an issue</strong></a>.
</p>

<hr>

<h2>🚨 App won't start / keeps asking for admin</h2>

<p><strong>Symptom:</strong> Double-clicking the EXE shows a UAC prompt, then the app closes or does nothing.</p>

<p><strong>Cause:</strong> The app <strong>must</strong> run with administrator privileges — it needs to modify network packets at a low level.</p>

<p><strong>Fix:</strong></p>
<ol>
  <li><strong>Right-click</strong> the EXE</li>
  <li>Choose <strong>Run as administrator</strong></li>
  <li>Accept the UAC prompt</li>
</ol>

<p><strong>Permanent fix:</strong></p>
<ol>
  <li>Right-click EXE → <strong>Properties</strong></li>
  <li><strong>Compatibility</strong> tab → check <strong>Run this program as an administrator</strong></li>
  <li>Click <strong>Apply</strong></li>
</ol>

<hr>

<h2>🦠 Antivirus flags WinDivert.dll</h2>

<p><strong>Symptom:</strong> Windows Defender or your antivirus marks <code>WinDivert.dll</code> / <code>WinDivert64.sys</code> as suspicious.</p>

<p><strong>Cause:</strong> This is a <strong>false positive</strong>. WinDivert is a legitimate packet-filtering library used by many network tools.</p>

<p><strong>Fix:</strong></p>
<ol>
  <li>Open your antivirus <strong>Exclusions</strong> settings</li>
  <li>Add the <strong>entire folder</strong> where <code>GoodByeDPI.GUI.exe</code> lives</li>
  <li>Restore the file if it was quarantined</li>
</ol>

<blockquote>
  <p>📖 WinDivert is used by tools like <a href="https://github.com/henrypp/simplewall">Simplewall</a>, <a href="https://jagt.github.io/clumsy/">clumsy</a>, and many others.</p>
</blockquote>

<hr>

<h2>🌐 Websites still don't open</h2>

<p><strong>Symptom:</strong> You click Start, status shows Running, but sites still don't load.</p>

<p><strong>Try these steps in order:</strong></p>

<h3>1. Switch mode</h3>
<ul>
  <li>From ⚡ <strong>Fast</strong> → 🛡 <strong>Compatible</strong></li>
  <li>If that fails → 🔧 <strong>Custom</strong></li>
</ul>

<h3>2. Try a known-good Custom combo</h3>
<pre><code>-f 2 -e 40 --native-frag --reverse-frag --max-payload</code></pre>

<h3>3. Disable VPN</h3>
<p>
  VPNs and GoodbyeDPI <strong>conflict</strong>. Turn off the VPN, restart GoodByeDPI, and try again.
</p>

<h3>4. Try a different browser</h3>
<p>
  Some browsers use <strong>QUIC/HTTP3</strong> (UDP-based) which GoodbyeDPI doesn't touch by default. Try:
</p>
<ul>
  <li><strong>Firefox</strong> (uses TLS by default)</li>
  <li><strong>Chrome</strong> with <code>chrome://flags</code> → disable QUIC</li>
</ul>

<h3>5. Flush DNS</h3>
<p>Open CMD as admin:</p>
<pre><code>ipconfig /flushdns</code></pre>

<h3>6. Restart your network adapter</h3>
<pre><code>netsh winsock reset
netsh int ip reset</code></pre>
<p><strong>Then reboot.</strong></p>

<h3>7. ISP uses a different filtering method</h3>
<p>
  Some ISPs (especially in certain countries) use advanced filtering beyond DPI. In this case:
</p>
<ul>
  <li>Try <a href="https://1.1.1.1/"><strong>Cloudflare WARP</strong></a></li>
  <li>Or a VPN — GoodbyeDPI isn't always enough</li>
</ul>

<hr>

<h2>🖥 Auto-start isn't working</h2>

<p><strong>Symptom:</strong> You enabled "Run on Windows startup" but the app doesn't launch at login.</p>

<p><strong>Steps to fix:</strong></p>

<ol>
  <li>Open <strong>Task Scheduler</strong> (<code>taskschd.msc</code>)</li>
  <li>Find the task named <strong><code>GoodbyeDPIManager</code></strong></li>
  <li><strong>Right-click</strong> → <strong>Properties</strong></li>
  <li>Under <strong>General</strong>:
    <ul>
      <li>✅ Check <strong>Run with highest privileges</strong></li>
      <li>✅ Check <strong>Run whether user is logged on or not</strong></li>
    </ul>
  </li>
  <li>Under <strong>Triggers</strong>: verify it says <strong>At log on</strong></li>
  <li>Click <strong>OK</strong></li>
</ol>

<p><strong>If the task doesn't exist:</strong></p>
<ul>
  <li>In the GUI, <strong>untick</strong> then <strong>re-tick</strong> the option</li>
</ul>

<p><strong>If you moved the EXE:</strong></p>
<ul>
  <li>Same fix — re-toggle the setting so the task points to the new path</li>
</ul>

<hr>

<h2>🔄 Update dialog doesn't appear</h2>

<p><strong>Symptom:</strong> You click "Check for updates" but nothing happens.</p>

<p><strong>Cause:</strong> The check runs <strong>silently</strong>. If you're up to date, you'll see a <strong>toast</strong> (not a dialog).</p>

<p><strong>Fix:</strong> Look at the <strong>bottom-right corner</strong> of the window — a toast should appear:</p>
<ul>
  <li>🟢 <em>"You're on the latest version"</em> — you're up to date</li>
  <li>⚠ <em>"Couldn't check for updates"</em> — offline or GitHub is blocked</li>
</ul>

<hr>

<h2>🐛 <code>ModuleNotFoundError: No module named 'app'</code></h2>

<p><strong>Symptom:</strong> You run <code>python main.py</code> from source and it crashes immediately.</p>

<p><strong>Cause:</strong> You're running from the wrong directory.</p>

<p><strong>Fix:</strong> Always run from the <strong>project root</strong>:</p>
<pre><code>cd GoodByeDPI-GUI
python main.py</code></pre>
<p>Not from inside <code>app/</code> or any subfolder.</p>

<hr>

<h2>🔌 Port already in use / "Failed to start"</h2>

<p><strong>Symptom:</strong> Start fails with an error about ports.</p>

<p><strong>Cause:</strong> Another instance of GoodbyeDPI or a similar tool is running.</p>

<p><strong>Fix:</strong></p>
<ol>
  <li>Open <strong>Task Manager</strong> (<code>Ctrl+Shift+Esc</code>)</li>
  <li>Find and <strong>End Task</strong> on <code>goodbyedpi.exe</code></li>
  <li>Also close any other DPI-bypassing tools</li>
  <li>Restart GoodByeDPI GUI</li>
</ol>

<hr>

<h2>🎨 Dark title bar not showing</h2>

<p><strong>Symptom:</strong> The window title bar is white/light instead of dark.</p>

<p><strong>Cause:</strong> Older Windows 10 builds (&lt; 1809) don't support the <code>DWMWA_USE_IMMERSIVE_DARK_MODE</code> attribute.</p>

<p><strong>Fix:</strong> Update Windows. This feature works on:</p>
<ul>
  <li>Windows 10 v1809+</li>
  <li>Windows 11 (all versions)</li>
</ul>

<hr>

<h2>📉 Very slow loading after Start</h2>

<p><strong>Symptom:</strong> Websites eventually load, but take 10-30 seconds.</p>

<p><strong>Cause:</strong> Fast mode's aggressive fragmentation is being filtered.</p>

<p><strong>Fix:</strong></p>
<ol>
  <li>Stop GoodByeDPI</li>
  <li>Switch to 🛡 <strong>Compatible</strong></li>
  <li>Start again</li>
</ol>

<p>If still slow, try a Custom combo:</p>
<pre><code>-f 2 -e 40 --native-frag</code></pre>
<p><em>(without <code>--reverse-frag</code>)</em></p>

<hr>

<h2>💥 App crashes on start</h2>

<p><strong>Symptom:</strong> The window opens briefly then closes.</p>

<p><strong>Steps:</strong></p>
<ol>
  <li>Run the EXE from <strong>CMD</strong> (as admin) to see the error output:
    <pre><code>"GoodByeDPI.GUI.exe"</code></pre>
  </li>
  <li>Copy the error message</li>
  <li><a href="https://github.com/ZvanTors/GoodByeDPI-GUI/issues/new"><strong>Open an issue</strong></a> with:
    <ul>
      <li>Windows version (<code>winver</code>)</li>
      <li>The error message</li>
      <li>Steps you took before the crash</li>
    </ul>
  </li>
</ol>

<hr>

<h2>🔍 Still stuck?</h2>

<p>Try these in order:</p>

<ol>
  <li><strong>Search existing issues</strong> — someone may have hit it already:
    <br>👉 <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/issues">github.com/ZvanTors/GoodByeDPI-GUI/issues</a>
  </li>
  <li><strong>Ask in Discussions:</strong>
    <br>👉 <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/discussions">github.com/ZvanTors/GoodByeDPI-GUI/discussions</a>
  </li>
  <li><strong>Open a new issue</strong> with:
    <ul>
      <li>✅ Windows version</li>
      <li>✅ App version</li>
      <li>✅ Selected mode</li>
      <li>✅ Custom args (if any)</li>
      <li>✅ The <strong>log output</strong> (use the Copy button)</li>
      <li>✅ What you tried</li>
    </ul>
  </li>
</ol>

<hr>

<div align="center">
  <p><strong>Also check:</strong> <a href="FAQ"><strong>FAQ</strong></a> ❓</p>
</div>