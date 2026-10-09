<h1>🎛 Modes Explained</h1>

<p>
  GoodByeDPI GUI offers three modes. This page explains <strong>what each does</strong>,
  <strong>when to use it</strong>, and <strong>how they differ</strong>.
</p>

<hr>

<h2>🧠 Background: What is DPI?</h2>

<p>
  <strong>Deep Packet Inspection (DPI)</strong> is a technology ISPs use to inspect
  the contents of your internet traffic. It's often used to:
</p>

<ul>
  <li>🚫 Block specific websites</li>
  <li>🐢 Throttle certain services</li>
  <li>📊 Log traffic patterns</li>
</ul>

<p>
  GoodbyeDPI <strong>doesn't encrypt your traffic</strong> (that's a VPN's job).
  Instead, it <strong>tricks DPI systems</strong> by fragmenting the very first packet
  of each connection, so the DPI filter can't identify what you're connecting to.
</p>

<hr>

<h2>⚡ Mode 1: Fast <em>(Recommended)</em></h2>

<table>
  <tbody>
    <tr><td><strong>Flag</strong></td><td><code>-6</code></td></tr>
    <tr><td><strong>Technique</strong></td><td>Reverse fragmentation + fake SEQ</td></tr>
    <tr><td><strong>Best for</strong></td><td>Most ISPs worldwide</td></tr>
    <tr><td><strong>Success rate</strong></td><td>⭐⭐⭐⭐⭐ (highest)</td></tr>
  </tbody>
</table>

<h3>How it works</h3>
<p>
  Splits the TLS Client Hello packet into fragments and sends them
  <strong>in reverse order</strong>, plus injects a <strong>fake packet</strong>
  with a wrong TCP sequence number that the DPI sees first.
</p>

<h3>When to use</h3>
<p>
  <strong>Start here.</strong> It's the default for a reason — works on most ISPs
  and gives the best speed.
</p>

<hr>

<h2>🛡 Mode 2: Compatible <em>(Fallback)</em></h2>

<table>
  <tbody>
    <tr><td><strong>Flag</strong></td><td><code>-5</code></td></tr>
    <tr><td><strong>Technique</strong></td><td>Auto-TTL detection + gentler fragmentation</td></tr>
    <tr><td><strong>Best for</strong></td><td>ISPs where Fast mode causes issues</td></tr>
    <tr><td><strong>Success rate</strong></td><td>⭐⭐⭐⭐</td></tr>
  </tbody>
</table>

<h3>How it works</h3>
<p>
  Uses <strong>automatic TTL detection</strong> to figure out how far the fake packet
  needs to travel, then fragments more conservatively.
</p>

<h3>When to use</h3>
<p>Try this if:</p>
<ul>
  <li>Fast mode causes <strong>slow loading</strong> or <strong>hanging connections</strong></li>
  <li>Some sites work but others don't</li>
  <li>You're on a <strong>mobile hotspot</strong> or unusual network</li>
</ul>

<hr>

<h2>🔧 Mode 3: Custom</h2>

<table>
  <tbody>
    <tr><td><strong>Flag</strong></td><td><em>(your choice)</em></td></tr>
    <tr><td><strong>Technique</strong></td><td>Anything GoodbyeDPI supports</td></tr>
    <tr><td><strong>Best for</strong></td><td>Power users, troubleshooting, edge cases</td></tr>
    <tr><td><strong>Success rate</strong></td><td>Depends entirely on your flags</td></tr>
  </tbody>
</table>

<h3>How it works</h3>
<p>
  You supply the arguments yourself. The app passes them straight to <code>goodbyedpi.exe</code>.
</p>

<h3>When to use</h3>
<ul>
  <li>Fast &amp; Compatible both fail</li>
  <li>You want to test a specific combination</li>
  <li>You're following a tutorial for your ISP</li>
  <li>You want a highly-specific setup</li>
</ul>

<h3>Example combinations</h3>

<p><strong>For stubborn ISPs:</strong></p>
<pre><code>-f 2 -e 40 --native-frag --reverse-frag --max-payload</code></pre>

<p><strong>Aggressive bypass:</strong></p>
<pre><code>-9 --fake-gen 5 --fake-resend 2 --auto-ttl --min-ttl 3</code></pre>

<p><strong>With DNS redirection:</strong></p>
<pre><code>-6 --dns-addr 1.1.1.1 --dns-port 53 --dnsv6-addr ::1 --dnsv6-port 53</code></pre>

<blockquote>
  <p>📖 See <a href="Custom-Arguments"><strong>Custom Arguments</strong></a> for the full reference.</p>
</blockquote>

<hr>

<h2>🎯 Which Mode Should I Pick?</h2>

<pre><code>        ┌─────────────────────────┐
        │   Websites not opening? │
        └────────────┬────────────┘
                     │
                     ▼
        ┌─────────────────────────┐
        │  Try  ⚡ Fast  first.    │
        └────────────┬────────────┘
                     │
         ┌───────────┴────────────┐
         │                        │
      Works ✅               Doesn't work ❌
         │                        │
         ▼                        ▼
     🎉 Done!         ┌──────────────────────┐
                      │  Try 🛡 Compatible.   │
                      └──────────┬───────────┘
                                 │
                     ┌───────────┴──────────┐
                     │                      │
                  Works ✅              Doesn't work ❌
                     │                      │
                     ▼                      ▼
                 🎉 Done!        ┌──────────────────────┐
                                 │  Go 🔧 Custom mode.   │
                                 │  See Custom Args.     │
                                 └──────────────────────┘</code></pre>

<hr>

<h2>⚖️ Side-by-Side Comparison</h2>

<table>
  <thead>
    <tr>
      <th>Aspect</th>
      <th>⚡ Fast</th>
      <th>🛡 Compatible</th>
      <th>🔧 Custom</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><strong>Complexity</strong></td><td>Simple</td><td>Simple</td><td>Advanced</td></tr>
    <tr><td><strong>Speed impact</strong></td><td>None</td><td>None</td><td>Depends</td></tr>
    <tr><td><strong>Compatibility</strong></td><td>High</td><td>Higher</td><td>Varies</td></tr>
    <tr><td><strong>Good for</strong></td><td>Most users</td><td>Fallback</td><td>Experts</td></tr>
    <tr><td><strong>Args</strong></td><td><code>-6</code></td><td><code>-5</code></td><td>Your choice</td></tr>
    <tr><td><strong>Default?</strong></td><td>✅ Yes</td><td>—</td><td>—</td></tr>
  </tbody>
</table>

<hr>

<h2>🔬 Technical Details</h2>

<p>
  Both Fast and Compatible use GoodbyeDPI's <strong>built-in mode shortcuts</strong>:
</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Internal preset</th></tr>
  </thead>
  <tbody>
    <tr><td><code>-5</code></td><td><code>--auto-ttl --min-ttl 3 --set-ttl 4</code></td></tr>
    <tr><td><code>-6</code></td><td><code>--set-ttl 4 --wrong-seq</code></td></tr>
    <tr><td><code>-9</code></td><td>Full suite (default GoodbyeDPI behavior)</td></tr>
  </tbody>
</table>

<p>
  The presets are documented in the
  <a href="https://github.com/ValdikSS/GoodbyeDPI">official GoodbyeDPI README</a>.
</p>

<hr>

<h2>💡 Pro Tips</h2>

<ul>
  <li>🔄 <strong>Always try Fast first.</strong> It solves 90% of cases.</li>
  <li>🎯 <strong>Don't stack modesets.</strong> Using <code>-6 -5</code> together is undefined behavior.</li>
  <li>📝 <strong>Save your working args.</strong> If a Custom combo works, copy it somewhere safe.</li>
  <li>🧪 <strong>Test after 30 seconds.</strong> Give pages time to fully load before concluding it doesn't work.</li>
  <li>🚫 <strong>No VPN simultaneously.</strong> They'll fight each other.</li>
</ul>

<hr>

<div align="center">
  <p>
    <strong>Next:</strong> Learn about flags in
    <a href="Custom-Arguments"><strong>Custom Arguments</strong></a> 🔧
  </p>
</div>