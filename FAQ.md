<h1>❓ Frequently Asked Questions</h1>

<hr>

<h2>🌐 General</h2>

<details>
  <summary><strong>Does this slow down my internet?</strong></summary>
  <p>No. GoodbyeDPI only modifies the <strong>very first packet</strong> of each TLS connection. Your download speed, upload speed, and ping are unaffected.</p>
</details>

<details>
  <summary><strong>Will it affect online games?</strong></summary>
  <p>No. Games primarily use <strong>UDP</strong>, which GoodbyeDPI doesn't touch. Even games using TCP see no measurable impact.</p>
</details>

<details>
  <summary><strong>Does it work with streaming (YouTube, Twitch, Netflix)?</strong></summary>
  <p>Yes. All traffic flows normally — only the initial handshake is modified.</p>
</details>

<details>
  <summary><strong>Is it really free?</strong></summary>
  <p>Yes. GoodByeDPI GUI is <strong>MIT-licensed open source</strong>, permanently free.</p>
  <p>If it helps you, consider <a href="https://github.com/ZvanTors/GoodByeDPI-GUI#-support-the-project">supporting the project</a> 💝</p>
</details>

<hr>

<h2>🔒 Privacy &amp; Security</h2>

<details>
  <summary><strong>Does it send my data anywhere?</strong></summary>
  <p><strong>No.</strong> The app runs entirely on your machine. There are:</p>
  <ul>
    <li>❌ No analytics</li>
    <li>❌ No telemetry</li>
    <li>❌ No servers</li>
    <li>❌ No logs sent anywhere</li>
  </ul>
  <p>The only network request is the <strong>update check</strong> (a GET to GitHub's releases page).</p>
</details>

<details>
  <summary><strong>Does it hide my IP address?</strong></summary>
  <p><strong>No.</strong> GoodbyeDPI is not a VPN. Your ISP still sees your IP — they just can't <strong>filter by content</strong> anymore.</p>
</details>

<details>
  <summary><strong>Can my ISP detect I'm using it?</strong></summary>
  <p>Possibly. But GoodbyeDPI's traffic modifications are designed to <strong>look like normal fragmented TLS traffic</strong> — indistinguishable from legitimate network behavior.</p>
</details>

<details>
  <summary><strong>Is it legal?</strong></summary>
  <p>This tool is provided for <strong>educational and personal use</strong>. Legality depends on your country. Check your local laws.</p>
</details>

<hr>

<h2>🆚 Comparison</h2>

<details>
  <summary><strong>How is it different from a VPN?</strong></summary>
  <table>
    <thead>
      <tr><th></th><th>GoodByeDPI GUI</th><th>VPN</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Speed impact</strong></td><td>None</td><td>10-40% slower</td></tr>
      <tr><td><strong>Hides IP</strong></td><td>❌ No</td><td>✅ Yes</td></tr>
      <tr><td><strong>Encrypts traffic</strong></td><td>❌ No (already TLS)</td><td>✅ Yes</td></tr>
      <tr><td><strong>Bypasses DPI</strong></td><td>✅ Yes</td><td>✅ Yes</td></tr>
      <tr><td><strong>Servers needed</strong></td><td>❌ No</td><td>✅ Yes</td></tr>
      <tr><td><strong>Free</strong></td><td>✅ Yes</td><td>Usually paid</td></tr>
    </tbody>
  </table>
  <p><strong>TL;DR:</strong> GoodbyeDPI is <strong>lighter, faster, and free</strong> — but doesn't hide your IP.</p>
</details>

<details>
  <summary><strong>Can I use it WITH a VPN?</strong></summary>
  <p>Technically yes, but it's <strong>usually unnecessary</strong>. If the VPN already bypasses filtering, stop GoodbyeDPI to save resources.</p>
  <p>If your VPN doesn't bypass DPI (rare), running both <strong>may</strong> help — but they can also conflict.</p>
</details>

<details>
  <summary><strong>What's the difference between Fast and Compatible?</strong></summary>
  <p>See <a href="Modes-Explained"><strong>Modes Explained</strong></a>. Short version:</p>
  <ul>
    <li>⚡ <strong>Fast</strong> — reverse fragmentation + fake SEQ (aggressive)</li>
    <li>🛡 <strong>Compatible</strong> — auto-TTL (gentler)</li>
  </ul>
</details>

<hr>

<h2>💻 Platform</h2>

<details>
  <summary><strong>Does it work on Windows 7/8?</strong></summary>
  <p><strong>No.</strong> Only <strong>Windows 10 and Windows 11</strong> are officially supported. Older versions lack required APIs.</p>
</details>

<details>
  <summary><strong>Does it work on macOS or Linux?</strong></summary>
  <p><strong>No.</strong> GoodbyeDPI is a Windows-only tool — it uses the <strong>WinDivert</strong> driver, which is Windows-specific.</p>
</details>

<details>
  <summary><strong>Does it work in a VM?</strong></summary>
  <p>Sometimes. Requires:</p>
  <ul>
    <li>✅ Bridged network (not NAT)</li>
    <li>✅ Admin privileges</li>
    <li>✅ Host to allow WinDivert access</li>
  </ul>
  <p>VM support isn't officially tested.</p>
</details>

<details>
  <summary><strong>Do I need Python installed?</strong></summary>
  <p><strong>No.</strong> The released EXE is fully self-contained. Python is only needed if you're <a href="Build-from-Source">building from source</a>.</p>
</details>

<hr>

<h2>⚙️ Usage</h2>

<details>
  <summary><strong>Do I need to keep the window open?</strong></summary>
  <p>Not necessarily. Close the window and choose <strong>Minimize to Tray</strong> — the app keeps running in the background.</p>
  <p>But you <strong>do</strong> need the app running for GoodbyeDPI to work. It's the launcher.</p>
</details>

<details>
  <summary><strong>Can I close the app and still have DPI bypassed?</strong></summary>
  <p><strong>No.</strong> The app launches and controls <code>goodbyedpi.exe</code>. Close the app → the process is killed → DPI filtering resumes.</p>
  <p>For persistent bypass, enable <strong>Run on Windows startup</strong>.</p>
</details>

<details>
  <summary><strong>How do I know which mode is best for me?</strong></summary>
  <p>Start with ⚡ <strong>Fast</strong>. If it works, you're done. If not, try 🛡 <strong>Compatible</strong>. If neither works, go 🔧 <strong>Custom</strong>.</p>
  <p>See <a href="Modes-Explained"><strong>Modes Explained</strong></a> for a flowchart.</p>
</details>

<details>
  <summary><strong>What happens if I close the window?</strong></summary>
  <p>An <strong>Exit Options</strong> dialog appears:</p>
  <table>
    <thead>
      <tr><th>Option</th><th>Result</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Exit</strong></td><td>Fully quits</td></tr>
      <tr><td><strong>Minimize to Tray</strong></td><td>Runs in background</td></tr>
      <tr><td><strong>Cancel</strong></td><td>Keeps window open</td></tr>
    </tbody>
  </table>
</details>

<hr>

<h2>🔧 Custom Arguments</h2>

<details>
  <summary><strong>What arguments should I use?</strong></summary>
  <p>Start with the <strong>Arguments Guide</strong> (the <strong>?</strong> button). If you want ready-made combos, see <a href="Custom-Arguments"><strong>Custom Arguments</strong></a>.</p>
</details>

<details>
  <summary><strong>Why does the field show a warning icon?</strong></summary>
  <p>The <strong>live validator</strong> found something suspicious:</p>
  <ul>
    <li>🟡 <strong>Yellow ⚠</strong> — warning (still runs)</li>
    <li>🔴 <strong>Red ✕</strong> — error (will warn before starting)</li>
  </ul>
  <p>Hover over the indicator to see details.</p>
</details>

<details>
  <summary><strong>Can I save my arguments as a preset?</strong></summary>
  <p>Not yet — this feature is <strong>planned</strong> for a future version. For now, copy your args to a text file.</p>
</details>

<hr>

<h2>🔄 Updates</h2>

<details>
  <summary><strong>How do I update?</strong></summary>
  <p><strong>Automatic:</strong> The app checks on every launch.</p>
  <p><strong>Manual:</strong> Click <strong>🔄 Check for updates</strong> at the bottom-left.</p>
  <p>If a new version exists, an <strong>Update dialog</strong> appears with a Download button.</p>
</details>

<details>
  <summary><strong>Does it auto-update itself?</strong></summary>
  <p><strong>No.</strong> Currently you download the new EXE and replace the old one. <strong>Self-updating</strong> is planned for a future version.</p>
</details>

<details>
  <summary><strong>How often are updates released?</strong></summary>
  <p><strong>Irregularly.</strong> When there are meaningful improvements or bug fixes. Watch the repo for notifications:</p>
  <p><a href="https://github.com/ZvanTors/GoodByeDPI-GUI/subscription"><strong>👁 Watch releases</strong></a></p>
</details>

<hr>

<h2>🤝 Contributing</h2>

<details>
  <summary><strong>Can I contribute?</strong></summary>
  <p><strong>Absolutely!</strong> See:</p>
  <ul>
    <li><a href="https://github.com/ZvanTors/GoodByeDPI-GUI#-contributing">Contributing guide</a></li>
    <li><a href="Architecture"><strong>Architecture</strong></a> for code structure</li>
    <li><a href="Build-from-Source"><strong>Build from Source</strong></a> to test locally</li>
  </ul>
</details>

<details>
  <summary><strong>I found a bug. What do I do?</strong></summary>
  <p><a href="https://github.com/ZvanTors/GoodByeDPI-GUI/issues/new"><strong>Open an issue</strong></a> with:</p>
  <ul>
    <li>Windows version</li>
    <li>App version</li>
    <li>Steps to reproduce</li>
    <li>Log output (Copy button)</li>
    <li>Screenshots if helpful</li>
  </ul>
</details>

<details>
  <summary><strong>Can I request a feature?</strong></summary>
  <p>Yes! <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/discussions"><strong>Open a discussion</strong></a> or an issue with the <code>enhancement</code> label.</p>
  <p><strong>Already on the roadmap:</strong></p>
  <ul>
    <li>Self-updater (in-app download &amp; replace)</li>
    <li>Named profile presets</li>
    <li>Quick connection test</li>
    <li>Advanced mode picker</li>
    <li>Single instance lock</li>
    <li>Keyboard shortcuts</li>
  </ul>
</details>

<hr>

<h2>💝 Support</h2>

<details>
  <summary><strong>How can I support the project?</strong></summary>
  <ul>
    <li>⭐ <strong>Star the repo</strong> — helps others find it</li>
    <li>🐛 <strong>Report bugs</strong> — improves quality</li>
    <li>📢 <strong>Share with friends</strong> — grows the community</li>
    <li>💝 <a href="https://github.com/ZvanTors/GoodByeDPI-GUI#-support-the-project"><strong>Donate</strong></a> — fuels development</li>
  </ul>
</details>

<hr>

<div align="center">
  <p>
    <strong>Question not answered?</strong>
    <a href="https://github.com/ZvanTors/GoodByeDPI-GUI/discussions">Ask in Discussions</a> 💬
  </p>
</div>