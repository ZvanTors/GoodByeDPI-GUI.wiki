<h1>📘 User Guide</h1>

<p>
  A complete walkthrough of every part of the <strong>GoodByeDPI GUI</strong> interface.
</p>

<hr>

<h2>🖼 Interface Overview</h2>

<p>The window is divided into six sections:</p>

<pre><code>┌──────────────────────────────────────────────┐
│  🛡  GoodByeDPI GUI          [v1.2.0]  ← Header
├──────────────────────────────────────────────┤
│  DPI Circumvention Settings                  │
│  ┌────────┐ ┌────────┐ ┌────────┐           │
│  │ Fast   │ │Compat. │ │Custom  │  ← Mode Cards
│  └────────┘ └────────┘ └────────┘           │
│  ☐ Run on Windows startup                    │
├──────────────────────────────────────────────┤
│  [▶ Start]  [⏹ Stop]   ● Stopped  ⏱ 00:00:00 │  ← Controls
├──────────────────────────────────────────────┤
│  Output                            ← Log Area │
│  ─── GoodbyeDPI started ───                  │
│  ...                                         │
│                          [Clear] [Copy]      │
├──────────────────────────────────────────────┤
│  [🔄 Check for updates]      ❤ Made with ... │  ← Footer
└──────────────────────────────────────────────┘</code></pre>

<hr>

<h2>🎛 Mode Cards</h2>

<p>Three cards let you choose how GoodByeDPI runs:</p>

<table>
  <thead>
    <tr><th>Card</th><th>Args</th><th>When to use</th></tr>
  </thead>
  <tbody>
    <tr><td>⚡ <strong>Fast</strong></td><td><code>-6</code></td><td>Default. Works for most users.</td></tr>
    <tr><td>🛡 <strong>Compatible</strong></td><td><code>-5</code></td><td>If Fast mode causes websites to hang.</td></tr>
    <tr><td>🔧 <strong>Custom</strong></td><td><em>(your own)</em></td><td>Advanced users. Full control.</td></tr>
  </tbody>
</table>

<p>
  <strong>Click any card to select it.</strong> The selected card gets a blue border and a tinted background.
</p>

<blockquote>
  <p>🔧 <strong>Custom</strong> reveals an extra input field for your own arguments — see <a href="Custom-Arguments"><strong>Custom Arguments</strong></a>.</p>
</blockquote>

<h3>🎞 Smooth Resize</h3>

<p>
  When you switch to <strong>Custom</strong>, the window <strong>grows smoothly</strong> to fit the extra input field.
  When you switch back, it shrinks. No jarring jumps.
</p>

<hr>

<h2>🔧 Custom Arguments Field</h2>

<p><em>Only visible when the <strong>Custom</strong> card is selected.</em></p>

<p>
  The input field accepts any valid <strong>GoodbyeDPI</strong> command-line arguments.
</p>

<p><strong>Example:</strong></p>
<pre><code>-f 2 -e 40 --native-frag --reverse-frag --max-payload</code></pre>

<h3>✅ Live Validation</h3>

<p>
  As you type, a status line appears <strong>under the field</strong>:
</p>

<table>
  <thead>
    <tr><th>Indicator</th><th>Meaning</th></tr>
  </thead>
  <tbody>
    <tr><td>✓ <em>Arguments look valid</em></td><td>No problems detected</td></tr>
    <tr><td>⚠ <em>Warning message</em></td><td>Unusual combo — will still run</td></tr>
    <tr><td>✕ <em>Error message</em></td><td>Typo or missing value — will warn before start</td></tr>
  </tbody>
</table>

<p>
  Hover over the status line to see <strong>all</strong> errors and warnings in a tooltip.
</p>

<h3>📖 Arguments Guide</h3>

<p>
  Click the <strong>?</strong> button next to the field to open the <strong>Arguments Guide</strong>
  — a tabbed reference of every flag with:
</p>

<ul>
  <li>🔍 <strong>Live search</strong> across all flags</li>
  <li>➕ <strong>One-click add</strong> (appends to your args)</li>
  <li>🎯 <strong>Presets tab</strong> (replaces the whole line)</li>
  <li>🏷 <strong>Badges</strong>: <code>RECOMMENDED</code>, <code>DANGEROUS</code>, <code>DEFAULT</code></li>
</ul>

<hr>

<h2>▶️ Start / ⏹ Stop</h2>

<table>
  <thead>
    <tr><th>Button</th><th>What it does</th></tr>
  </thead>
  <tbody>
    <tr><td>▶ <strong>Start</strong></td><td>Launches <code>goodbyedpi.exe</code> with the current mode's arguments</td></tr>
    <tr><td>⏹ <strong>Stop</strong></td><td>Kills the process (graceful, no orphan processes)</td></tr>
  </tbody>
</table>

<p>
  <strong>Before starting</strong>, if you're in Custom mode with invalid args, a
  <strong>confirmation dialog</strong> will appear.
</p>

<hr>

<h2>📊 Status Pill &amp; Uptime Chip</h2>

<table>
  <thead>
    <tr><th>Element</th><th>Meaning</th></tr>
  </thead>
  <tbody>
    <tr><td>🔴 <strong>● Stopped</strong></td><td>GoodByeDPI is not running</td></tr>
    <tr><td>🟢 <strong>● Running</strong> <em>(pulsing)</em></td><td>GoodByeDPI is active</td></tr>
    <tr><td>⏱ <strong>00:00:00</strong></td><td>Session timer — appears only when running</td></tr>
  </tbody>
</table>

<hr>

<h2>📋 Output Log</h2>

<p>
  Real-time output from <code>goodbyedpi.exe</code>, with <strong>color coding</strong>:
</p>

<table>
  <thead>
    <tr><th>Color</th><th>Meaning</th></tr>
  </thead>
  <tbody>
    <tr><td>🟢 Green</td><td>Normal output</td></tr>
    <tr><td>🔴 Red</td><td>Errors</td></tr>
    <tr><td>🟡 Yellow</td><td>Warnings</td></tr>
    <tr><td>🔵 Blue</td><td>Separators (<code>───</code> lines)</td></tr>
  </tbody>
</table>

<p><strong>Buttons:</strong></p>
<ul>
  <li><strong>Clear</strong> — empty the log</li>
  <li><strong>Copy</strong> — copy entire log to clipboard <em>(shows a toast)</em></li>
</ul>

<hr>

<h2>🚀 Auto-Start with Windows</h2>

<p>
  Tick <strong>Run on Windows startup (Task Scheduler)</strong> to launch GoodByeDPI GUI
  automatically at login.
</p>

<p>
  This creates a Windows Task named <strong><code>GoodbyeDPIManager</code></strong> with
  <strong>highest privileges</strong>.
</p>

<p><strong>To verify or remove manually:</strong></p>
<ol>
  <li>Open <strong>Task Scheduler</strong> (<code>taskschd.msc</code>)</li>
  <li>Look for <strong><code>GoodbyeDPIManager</code></strong></li>
  <li>Check <strong>"Run with highest privileges"</strong> is enabled</li>
</ol>

<blockquote>
  <p>⚠️ If you move the EXE to a new folder, <strong>disable and re-enable</strong> the option to update the path.</p>
</blockquote>

<hr>

<h2>🔔 System Tray</h2>

<p>Closing the window shows an <strong>Exit Options</strong> dialog:</p>

<table>
  <thead>
    <tr><th>Button</th><th>Result</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Exit</strong></td><td>Fully quits the app</td></tr>
    <tr><td><strong>Minimize to Tray</strong></td><td>Hides the window; app keeps running</td></tr>
    <tr><td><strong>Cancel</strong></td><td>Keeps the window open</td></tr>
  </tbody>
</table>

<p><strong>From the tray icon you can:</strong></p>
<ul>
  <li>▶ Start</li>
  <li>⏹ Stop</li>
  <li>See current status</li>
  <li>Exit</li>
</ul>

<p><strong>Double-click</strong> the tray icon to restore the window.</p>

<hr>

<h2>🍞 Toast Notifications</h2>

<p>
  Small, self-dismissing notifications appear at the <strong>bottom-right</strong> corner:
</p>

<table>
  <thead>
    <tr><th>Type</th><th>When</th></tr>
  </thead>
  <tbody>
    <tr><td>ℹ <strong>Info</strong></td><td>Neutral updates</td></tr>
    <tr><td>✓ <strong>Success</strong></td><td>Something worked (e.g., task created)</td></tr>
    <tr><td>⚠ <strong>Warning</strong></td><td>Attention needed</td></tr>
    <tr><td>✕ <strong>Error</strong></td><td>Something failed</td></tr>
  </tbody>
</table>

<p>
  <strong>Click a toast</strong> to dismiss it immediately. They also fade out on their own after a few seconds.
</p>

<hr>

<h2>🔄 Update Checker</h2>

<p><strong>Automatic:</strong> runs silently on every launch.</p>

<p><strong>Manual:</strong> click <strong>🔄 Check for updates</strong> at the bottom-left.</p>

<ul>
  <li>If a new version exists → <strong>Update Available</strong> dialog with a Download button</li>
  <li>If you're current → toast: <em>"You're on the latest version"</em></li>
  <li>If offline → warning toast</li>
</ul>

<hr>

<h2>ℹ️ About Dialog</h2>

<p>
  Click the <strong>v1.2.0</strong> badge in the header (top-right) to see:
</p>

<ul>
  <li>App version</li>
  <li>Powered-by libraries (clickable links)</li>
  <li>Author credits</li>
  <li>GitHub button</li>
</ul>

<hr>

<h2>💾 Persistence</h2>

<p>These are <strong>remembered between sessions</strong>:</p>

<ul>
  <li>✅ Selected mode</li>
  <li>✅ Custom arguments</li>
  <li>✅ Window position &amp; size</li>
  <li>✅ Auto-start setting <em>(via Task Scheduler)</em></li>
</ul>

<p>No manual save needed.</p>

<hr>

<div align="center">
  <p>
    <strong>Still have questions?</strong> Check <a href="FAQ"><strong>FAQ</strong></a>
    or <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/discussions">open a discussion</a> 💬
  </p>
</div>