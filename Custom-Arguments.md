<h1>🔧 Custom Arguments Reference</h1>

<p>
  Complete reference for <strong>Custom</strong> mode in GoodByeDPI GUI — every flag,
  what it does, and when to use it.
</p>

<hr>

<h2>📖 Overview</h2>

<p>
  In <strong>Custom</strong> mode, you supply your own arguments. These are passed
  directly to <code>goodbyedpi.exe</code>.
</p>

<p><strong>Format:</strong> flags separated by spaces, like a normal command line:</p>
<pre><code>-f 2 -e 40 --native-frag --reverse-frag</code></pre>

<hr>

<h2>🎯 Mode Shortcuts (Presets)</h2>

<p>
  Simplest way to get started — a single number enables a whole preset.
</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Description</th><th>Badge</th></tr>
  </thead>
  <tbody>
    <tr><td><code>-1</code></td><td>Legacy: most compatible</td><td></td></tr>
    <tr><td><code>-2</code></td><td>Legacy: better HTTPS speed</td><td></td></tr>
    <tr><td><code>-3</code></td><td>Legacy: HTTP + HTTPS</td><td></td></tr>
    <tr><td><code>-4</code></td><td>Legacy: best speed</td><td></td></tr>
    <tr><td><code>-5</code></td><td>Modern: auto-TTL, stable</td><td>⭐ Recommended</td></tr>
    <tr><td><code>-6</code></td><td>Modern: fake SEQ, fast</td><td>⭐ Recommended</td></tr>
    <tr><td><code>-7</code></td><td>Modern: fake checksum</td><td></td></tr>
    <tr><td><code>-8</code></td><td>Modern: fake SEQ + checksum</td><td></td></tr>
    <tr><td><code>-9</code></td><td>Modern: full suite (default)</td><td>🎯 Default</td></tr>
  </tbody>
</table>

<blockquote>
  <p>⚠️ <strong>Don't combine multiple modesets.</strong> Pick <strong>one</strong>.</p>
</blockquote>

<hr>

<h2>⚙️ Basic Flags</h2>

<table>
  <thead>
    <tr><th>Flag</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td><code>-p</code></td><td>Block passive DPI</td></tr>
    <tr><td><code>-q</code></td><td>Block QUIC / HTTP3</td></tr>
    <tr><td><code>-r</code></td><td>Replace <code>Host</code> header with <code>hoSt</code></td></tr>
    <tr><td><code>-s</code></td><td>Remove space after <code>Host:</code> header</td></tr>
    <tr><td><code>-m</code></td><td>Mix <code>Host</code> header case</td></tr>
    <tr><td><code>-w</code></td><td>Find HTTP on all processed ports</td></tr>
    <tr><td><code>--max-payload</code></td><td>Skip payloads larger than 1200 bytes <em>(recommended)</em></td></tr>
  </tbody>
</table>

<hr>

<h2>✂️ Fragmentation Flags</h2>

<p>Control <strong>how packets are split</strong> to evade DPI.</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Description</th><th>Badge</th></tr>
  </thead>
  <tbody>
    <tr><td><code>-f &lt;n&gt;</code></td><td>HTTP fragmentation value</td><td></td></tr>
    <tr><td><code>-k &lt;n&gt;</code></td><td>HTTP keep-alive fragmentation</td><td></td></tr>
    <tr><td><code>-n</code></td><td>Don't wait for first ACK (needs <code>-k</code>)</td><td></td></tr>
    <tr><td><code>-e &lt;n&gt;</code></td><td>HTTPS fragmentation value</td><td></td></tr>
    <tr><td><code>--native-frag</code></td><td>Split packets, don't shrink window</td><td>⭐ Recommended</td></tr>
    <tr><td><code>--reverse-frag</code></td><td>Send fragments in reverse order</td><td>⭐ Recommended</td></tr>
    <tr><td><code>--frag-by-sni</code></td><td>Fragment right before SNI value</td><td></td></tr>
  </tbody>
</table>

<blockquote>
  <p>💡 <strong>Typical combination:</strong> <code>-f 2 -e 40 --native-frag --reverse-frag</code></p>
</blockquote>

<hr>

<h2>🎭 Fake Request Flags</h2>

<p>Send <strong>fake packets</strong> to confuse DPI before the real one arrives.</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Description</th><th>Badge</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--wrong-seq</code></td><td>Fake packet with past SEQ/ACK</td><td>⭐ Recommended</td></tr>
    <tr><td><code>--wrong-chksum</code></td><td>Fake packet with bad TCP checksum</td><td></td></tr>
    <tr><td><code>--set-ttl &lt;n&gt;</code></td><td>Fake request with fixed TTL</td><td>⚠ Dangerous</td></tr>
    <tr><td><code>--auto-ttl</code></td><td>Auto-detect TTL</td><td>⚠ Dangerous</td></tr>
    <tr><td><code>--min-ttl &lt;n&gt;</code></td><td>Min TTL distance for fake request</td><td></td></tr>
    <tr><td><code>--fake-gen &lt;n&gt;</code></td><td>N random fake packets (max 30)</td><td></td></tr>
    <tr><td><code>--fake-resend &lt;n&gt;</code></td><td>Send each fake packet N times</td><td></td></tr>
    <tr><td><code>--fake-with-sni &lt;domain&gt;</code></td><td>Fake Firefox TLS with given SNI</td><td></td></tr>
  </tbody>
</table>

<hr>

<h2>🧪 Advanced Flags</h2>

<p>For power users and edge cases.</p>

<table>
  <thead>
    <tr><th>Flag</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td><code>--port &lt;n&gt;</code></td><td>Fragment additional TCP port</td></tr>
    <tr><td><code>--ip-id &lt;n&gt;</code></td><td>Handle additional IP ID</td></tr>
    <tr><td><code>--blacklist &lt;file&gt;</code></td><td>Apply tricks only to hosts in file</td></tr>
    <tr><td><code>--allow-no-sni</code></td><td>Apply tricks even if SNI not detected</td></tr>
    <tr><td><code>--dns-addr &lt;ip&gt;</code></td><td>Redirect UDP DNS to IP</td></tr>
    <tr><td><code>--dns-port &lt;n&gt;</code></td><td>Redirect UDP DNS to port</td></tr>
    <tr><td><code>--dnsv6-addr &lt;ip&gt;</code></td><td>Redirect UDPv6 DNS to IPv6</td></tr>
    <tr><td><code>--dnsv6-port &lt;n&gt;</code></td><td>Redirect UDPv6 DNS to port</td></tr>
    <tr><td><code>--dns-verb</code></td><td>Verbose DNS redirection logs</td></tr>
  </tbody>
</table>

<hr>

<h2>🍳 Ready-to-Use Recipes</h2>

<h3>🥇 The Classic (most common)</h3>
<pre><code>-6</code></pre>

<h3>🥈 Fragmentation Combo</h3>
<pre><code>-f 2 -e 40 --native-frag --reverse-frag --max-payload</code></pre>

<h3>🥉 Aggressive Bypass</h3>
<pre><code>-9 --fake-gen 5 --fake-resend 2 --auto-ttl --min-ttl 3</code></pre>

<h3>🔒 With Custom DNS (Cloudflare)</h3>
<pre><code>-6 --dns-addr 1.1.1.1 --dns-port 53 --dnsv6-addr 2606:4700:4700::1111 --dnsv6-port 53</code></pre>

<h3>🎯 SNI-Targeted</h3>
<pre><code>-f 2 -e 40 --frag-by-sni --reverse-frag</code></pre>

<h3>🚀 Maximum Compatibility</h3>
<pre><code>-f 2 -e 40 -k 2 -n --native-frag --reverse-frag --wrong-seq --max-payload</code></pre>

<hr>

<h2>✅ Live Validation</h2>

<p>
  While you type, GoodByeDPI GUI checks your arguments in real time.
</p>

<h3>What it catches</h3>

<table>
  <thead>
    <tr><th>Type</th><th>Example</th></tr>
  </thead>
  <tbody>
    <tr><td>❌ <strong>Typos</strong></td><td><code>--wrong-seqq</code> instead of <code>--wrong-seq</code></td></tr>
    <tr><td>❌ <strong>Missing values</strong></td><td><code>-f</code> with no number after it</td></tr>
    <tr><td>❌ <strong>Unknown flags</strong></td><td><code>--doesnt-exist</code></td></tr>
    <tr><td>⚠ <strong>Redundant combos</strong></td><td><code>-a -s</code> together</td></tr>
    <tr><td>⚠ <strong>Conflicts</strong></td><td><code>--wrong-seq --wrong-chksum --set-ttl</code></td></tr>
    <tr><td>⚠ <strong>Ineffective flags</strong></td><td><code>-n</code> without <code>-k</code></td></tr>
  </tbody>
</table>

<p><strong>Indicator colors:</strong></p>
<ul>
  <li>🟢 <strong>✓</strong> — All good</li>
  <li>🟡 <strong>⚠</strong> — Warnings only</li>
  <li>🔴 <strong>✕</strong> — Errors</li>
</ul>

<p>Hover over the indicator for the full list.</p>

<blockquote>
  <p>💡 Even with errors, you can still click <strong>Start</strong> — a confirmation dialog will appear.</p>
</blockquote>

<hr>

<h2>📖 Built-in Arguments Guide</h2>

<p>
  Click <strong>?</strong> next to the Custom args field to open the <strong>Arguments Guide</strong>:
</p>

<ul>
  <li><strong>5 tabs</strong>: Presets, Basic, Fragmentation, Fake Request, Advanced</li>
  <li><strong>Live search</strong>: type to filter all flags</li>
  <li><strong>One-click add</strong>: press <strong>+</strong> to append a flag</li>
  <li><strong>Presets tab</strong>: <strong>+</strong> replaces the entire line</li>
  <li><strong>Badges</strong> tell you which flags are recommended / dangerous</li>
</ul>

<hr>

<h2>🧪 Testing Strategy</h2>

<p>When trying a new Custom combination:</p>

<ol>
  <li><strong>Stop</strong> GoodByeDPI</li>
  <li><strong>Enter</strong> your new arguments</li>
  <li><strong>Start</strong></li>
  <li><strong>Open a browser</strong> and visit a previously blocked site</li>
  <li><strong>Wait 10-15 seconds</strong> — TLS handshakes can be slow on first connect</li>
  <li>If it fails → check the <strong>log</strong> for errors</li>
  <li><strong>Try a different combination</strong></li>
</ol>

<hr>

<h2>🚫 Common Mistakes</h2>

<table>
  <thead>
    <tr><th>❌ Don't</th><th>✅ Do</th></tr>
  </thead>
  <tbody>
    <tr><td>Combine <code>-5 -6 -9</code></td><td>Pick <strong>one</strong> modeset</td></tr>
    <tr><td>Forget the value: <code>-f</code></td><td>Always: <code>-f 2</code></td></tr>
    <tr><td>Use <code>--set-ttl</code> <strong>and</strong> <code>--auto-ttl</code></td><td>Pick one</td></tr>
    <tr><td>Add <code>--dns-port</code> without <code>--dns-addr</code></td><td>Pair them</td></tr>
    <tr><td>Run <strong>with a VPN</strong></td><td>Disable VPN first</td></tr>
  </tbody>
</table>

<hr>

<h2>🔗 External Reference</h2>

<ul>
  <li><a href="https://github.com/ValdikSS/GoodbyeDPI">Official GoodbyeDPI README</a> — source of truth</li>
  <li><a href="https://github.com/ValdikSS/GoodbyeDPI/issues">GoodbyeDPI Issues</a> — community troubleshooting</li>
</ul>

<hr>

<div align="center">
  <p>
    <strong>Next:</strong> Run into a problem? See
    <a href="Troubleshooting"><strong>Troubleshooting</strong></a> 🩺
  </p>
</div>