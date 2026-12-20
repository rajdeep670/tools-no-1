<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="google-site-verification" content="1TleYq7rC5C1MsBKbklZz0RDjnUkVHyYTtxweJ1ykK4" />
  <title>iOS Toolkit – All-in-One Web Utilities, QR, Speed Test & Diagnostics</title>
  <meta name="description" content="iOS Toolkit হলো একটি ফ্রি ওপেন-সোর্স অল-ইন-ওয়ান ওয়েব সফটওয়্যার। Device Info, Quick Diagnostics, QR Code Generator, Password Generator, Internet Speed Test এবং Word Counter ব্যবহার করুন।" />
  <meta name="keywords" content="iOS Toolkit, QR Code Generator, Password Generator, Speed Test, Device Info Checker, Word Counter, rajdeep670" />
  <meta name="author" content="rajdeep670" />
  <meta name="robots" content="index, follow" />
  <meta property="og:title" content="iOS Toolkit – All-in-One Web Utilities" />
  <meta property="og:description" content="৮টি স্মার্ট ওয়েব ইউটিলিটি টুল এক জায়গায় — দ্রুত, ফ্রি এবং নিরাপদ।" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://rajdeep670.github.io/tools-no-1/" />
  <style>
    :root {
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #475569;
      --border: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
    }
    body.dark {
      --bg: #0b1120;
      --card: #1e293b;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --border: #334155;
      --primary: #3b82f6;
      --primary-hover: #2563eb;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans Bengali", sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; transition: 0.25s; }
    header { background: linear-gradient(135deg, #0f172a, #2563eb); color: #fff; text-align: center; padding: 3.5rem 1.5rem; position: relative; }
    .theme-btn { position: absolute; top: 1rem; right: 1rem; background: rgba(255,255,255,0.18); color: #fff; border: 1px solid rgba(255,255,255,0.3); padding: 0.45rem 0.9rem; border-radius: 20px; cursor: pointer; font-size: 0.9rem; }
    header h1 { font-size: 2.3rem; margin-bottom: 0.7rem; }
    header p { font-size: 1.05rem; max-width: 650px; margin: 0 auto 1.4rem; color: #e2e8f0; }
    .btn { display: inline-block; background: #fff; color: #1d4ed8; font-weight: 600; padding: 0.7rem 1.5rem; border-radius: 8px; text-decoration: none; border: none; cursor: pointer; font-size: 0.98rem; }
    .container { max-width: 1050px; margin: 0 auto; padding: 2.5rem 1.5rem; }
    h2 { text-align: center; font-size: 1.7rem; margin-bottom: 1.8rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1.4rem; }
    .card { background: var(--card); border: 1px solid var(--border); padding: 1.4rem; border-radius: 12px; box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05); display: flex; flex-direction: column; justify-content: space-between; }
    .card h3 { color: var(--primary); margin-bottom: 0.5rem; font-size: 1.15rem; }
    .card p { font-size: 0.92rem; margin-bottom: 1.1rem; color: var(--muted); }
    .tool-btn { background: var(--primary); color: #fff; padding: 0.6rem 1rem; border-radius: 6px; border: none; cursor: pointer; font-weight: 500; width: 100%; }
    .tool-btn:hover { background: var(--primary-hover); }
    #result-panel { display: none; background: #0f172a; color: #f8fafc; padding: 1.5rem; border-radius: 12px; margin-top: 2rem; border: 1px solid #334155; }
    #result-panel h3 { color: #38bdf8; margin-bottom: 0.8rem; }
    #result-content { white-space: pre-wrap; line-height: 1.8; font-size: 0.95rem; font-family: monospace; }
    #qr-box { margin-top: 1rem; text-align: center; }
    #qr-box img { background: #fff; padding: 10px; border-radius: 8px; max-width: 200px; }
    .steps { background: var(--card); border: 1px solid var(--border); padding: 1.8rem; border-radius: 12px; }
    .steps ol { padding-left: 1.5rem; }
    .steps li { margin-bottom: 0.7rem; }
    .download-box { text-align: center; background: var(--card); padding: 2.2rem 1.5rem; border-radius: 12px; margin-top: 2.5rem; border: 1px solid var(--border); }
    .download-box .btn { background: var(--primary); color: #fff; margin-top: 1rem; }
    footer { text-align: center; padding: 1.5rem; color: var(--muted); font-size: 0.9rem; border-top: 1px solid var(--border); margin-top: 2rem; }
  </style>
</head>
<body>
  <header>
    <button class="theme-btn" onclick="toggleTheme()">🌙 Dark / Light</button>
    <h1>iOS Toolkit – All-in-One Web Utilities</h1>
    <p>৮টি স্মার্ট ওয়েব টুল এক জায়গায় — Device Info, Diagnostics, QR Generator, Password Generator, Speed Test ও আরও অনেক কিছু।</p>
    <a href="#tools" class="btn">টুলস ব্যবহার করুন</a>
  </header>
  <main class="container">
    <section id="tools">
      <h2>সকল স্মার্ট টুলস (8 Interactive Tools)</h2>
      <div class="grid">
        <div class="card">
          <div>
            <h3>1. Device Info Checker</h3>
            <p>আপনার iPhone, Android বা ব্রাউজারের OS, স্ক্রিন সাইজ ও টাচ সাপোর্ট দেখুন।</p>
          </div>
          <button class="tool-btn" onclick="checkDeviceInfo()">তথ্য দেখুন</button>
        </div>
        <div class="card">
          <div>
            <h3>2. Quick Diagnostics</h3>
            <p>ইন্টারনেট স্ট্যাটাস, কানেকশন টাইপ ও CPU কোর পারফরম্যান্স চেক করুন।</p>
          </div>
          <button class="tool-btn" onclick="runDiagnostics()">ডায়াগনস্টিকস চালান</button>
        </div>
        <div class="card">
          <div>
            <h3>3. Battery &amp; Power</h3>
            <p>ডিভাইসের বর্তমান ব্যাটারি চার্জ এবং চার্জিং স্ট্যাটাস পরীক্ষা করুন।</p>
          </div>
          <button class="tool-btn" onclick="checkBattery()">ব্যাটারি চেক করুন</button>
        </div>
        <div class="card">
          <div>
            <h3>4. Quick Note / Clipboard</h3>
            <p>তাৎক্ষণিক যেকোনো টেক্সট নোট সেভ ও ক্লিপবোর্ডে কপি করুন।</p>
          </div>
          <button class="tool-btn" onclick="openQuickNote()">নোট খুলুন</button>
        </div>
        <div class="card">
          <div>
            <h3>5. QR Code Generator</h3>
            <p>যেকোনো ওয়েবসাইট লিংক বা লেখা থেকে সাথে সাথে QR কোড তৈরি করুন।</p>
          </div>
          <button class="tool-btn" onclick="generateQR()">QR তৈরি করুন</button>
        </div>
        <div class="card">
          <div>
            <h3>6. Password Generator</h3>
            <p>হ্যাক-প্রুফ শক্তিশালী র‍্যান্ডম পাসওয়ার্ড তৈরি ও এক ক্লিকে কপি করুন।</p>
          </div>
          <button class="tool-btn" onclick="generatePassword()">পাসওয়ার্ড তৈরি করুন</button>
        </div>
        <div class="card">
          <div>
            <h3>7. Ping &amp; Speed Test</h3>
            <p>আপনার বর্তমান ইন্টারনেট কানেকশনের Ping ও রেসপন্স স্পিড পরীক্ষা করুন।</p>
          </div>
          <button class="tool-btn" onclick="testSpeed()">স্পিড টেস্ট করুন</button>
        </div>
        <div class="card">
          <div>
            <h3>8. Text &amp; Word Counter</h3>
            <p>যেকোনো অনুচ্ছেদের মোট শব্দ (Words), অক্ষর ও পড়ার সময় গণনা করুন।</p>
          </div>
          <button class="tool-btn" onclick="countWords()">শব্দ গণনা করুন</button>
        </div>
      </div>
      <div id="result-panel">
        <h3 id="result-title">ফলাফল:</h3>
        <div id="result-content"></div>
        <div id="qr-box"></div>
      </div>
    </section>
    <section style="margin-top: 3rem;">
      <h2>ব্যবহারের নির্দেশনা (How to Use)</h2>
      <div class="steps">
        <ol>
          <li><strong>Step 1:</strong> উপরের ৮টি টুলের মধ্যে আপনার প্রয়োজনীয় টুলটির বাটনে ক্লিক করুন।</li>
          <li><strong>Step 2:</strong> কোনো অ্যাপ ইনস্টল ছাড়াই সরাসরি ব্রাউজারে তাৎক্ষণিক ফলাফল দেখুন।</li>
          <li><strong>Step 3:</strong> উপরে ডানদিকের বাটনে ক্লিক করে Dark বা Light মোড পরিবর্তন করুন।</li>
        </ol>
      </div>
    </section>
    <section id="download" class="download-box">
      <h2>Source Code &amp; GitHub Repository</h2>
      <p>সম্পূর্ণ প্রজেক্টের সোর্স কোড দেখতে বা কাস্টমাইজ করতে GitHub ভিজিট করুন।</p>
      <a href="https://github.com/rajdeep670/tools-no-1" class="btn" target="_blank" rel="noopener">GitHub রিপোজিটরি দেখুন</a>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 iOS Toolkit | Built with ❤️ by rajdeep670</p>
  </footer>
  <script>
    const panel = document.getElementById('result-panel');
    const titleEl = document.getElementById('result-title');
    const contentEl = document.getElementById('result-content');
    const qrBox = document.getElementById('qr-box');

    function toggleTheme() {
      document.body.classList.toggle('dark');
    }

    function showResult(title, text, qrHtml = '') {
      panel.style.display = 'block';
      titleEl.innerText = title;
      contentEl.innerText = text;
      qrBox.innerHTML = qrHtml;
      panel.scrollIntoView({ behavior: 'smooth' });
    }

    function checkDeviceInfo() {
      const info = [
        `• Browser: ${navigator.userAgent}`,
        `• Platform: ${navigator.platform || 'Unknown'}`,
        `• Language: ${navigator.language}`,
        `• Screen: ${window.screen.width} x ${window.screen.height} px`,
        `• Viewport: ${window.innerWidth} x ${window.innerHeight} px`,
        `• Touch Support: ${'ontouchstart' in window ? 'Yes' : 'No'}`
      ].join('\n');
      showResult('📱 Device & Browser Info:', info);
    }

    function runDiagnostics() {
      const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
      const netType = conn ? conn.effectiveType.toUpperCase() : 'Standard';
      const diag = [
        `• Internet Status: ${navigator.onLine ? '🟢 Online' : '🔴 Offline'}`,
        `• Connection Type: ${netType}`,
        `• CPU Cores: ${navigator.hardwareConcurrency || 'N/A'}`,
        `• Device Memory: ${navigator.deviceMemory ? navigator.deviceMemory + ' GB' : 'Protected'}`,
        `• Cookies Enabled: ${navigator.cookieEnabled ? 'Yes' : 'No'}`
      ].join('\n');
      showResult('⚡ Quick System Diagnostics:', diag);
    }

    function checkBattery() {
      if ('getBattery' in navigator) {
        navigator.getBattery().then(b => {
          showResult('🔋 Battery Status:', `• Level: ${Math.round(b.level * 100)}%\n• Charging: ${b.charging ? '⚡ Yes' : '🔋 No'}`);
        });
      } else {
        showResult('🔋 Battery Status:', 'iOS Safari নিরাপত্তার কারণে সরাসরি ব্যাটারি তথ্য দেয় না, তবে Chrome/Android-এ এটি কাজ করবে।');
      }
    }

    function openQuickNote() {
      const note = prompt('আপনার নোট বা টেক্সট লিখুন:');
      if (note) {
        navigator.clipboard.writeText(note).catch(() => {});
        showResult('📋 Quick Note (Copied):', `"${note}"`);
      }
    }

    function generateQR() {
      const text = prompt('QR কোডের জন্য লিংক বা টেক্সট লিখুন:', 'https://rajdeep670.github.io/tools-no-1/');
      if (text) {
        const url = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${encodeURIComponent(text)}`;
        showResult('📷 QR Code Generated:', `Content: ${text}`, `<img src="${url}" alt="QR Code" />`);
      }
    }

    function generatePassword() {
      const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()_+';
      let pass = '';
      for (let i = 0; i < 16; i++) pass += chars.charAt(Math.floor(Math.random() * chars.length));
      navigator.clipboard.writeText(pass).catch(() => {});
      showResult('🔐 Strong Password (16 Characters):', `${pass}\n\n(পাসওয়ার্ডটি স্বয়ংক্রিয়ভাবে ক্লিপবোর্ডে কপি করা হয়েছে!)`);
    }

    async function testSpeed() {
      showResult('🚀 Speed & Ping Test:', 'ইন্টারনেট স্পিড পরীক্ষা করা হচ্ছে, অনুগ্রহ করে অপেক্ষা করুন...');
      const start = performance.now();
      try {
        await fetch('https://www.google.com/favicon.ico?' + Date.now(), { mode: 'no-cors' });
        const ping = Math.round(performance.now() - start);
        const conn = navigator.connection || {};
        const downlink = conn.downlink ? `${conn.downlink} Mbps (Estimated)` : 'Active & Stable';
        showResult('🚀 Internet Ping & Speed Result:', `• Latency (Ping): ${ping} ms\n• Connection Speed: ${downlink}\n• Status: ${ping < 150 ? '🟢 Fast' : '🟡 Moderate'}`);
      } catch (e) {
        showResult('🚀 Speed Test:', 'নেটওয়ার্ক পরীক্ষা করতে সমস্যা হয়েছে। আপনার ইন্টারনেট সংযোগ চেক করুন।');
      }
    }

    function countWords() {
      const txt = prompt('শব্দ গণনা করার জন্য আপনার লেখাটি পেস্ট করুন:');
      if (txt !== null) {
        const trimmed = txt.trim();
        const words = trimmed ? trimmed.split(/\s+/).length : 0;
        const chars = txt.length;
        const readTime = Math.max(1, Math.ceil(words / 200));
        showResult('📝 Text & Word Count:', `• Total Words: ${words}\n• Total Characters: ${chars}\n• Estimated Reading Time: ~${readTime} min`);
      }
    }
  </script>
</body>
</html>

















