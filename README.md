<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JobSathi AI</title>
  <style>
    :root {
      --navy: #0b1f3a;
      --green: #10b981;
      --grey: #f4f6f8;
      --line: #e2e8f0;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: var(--grey);
      color: var(--navy);
      padding-bottom: 76px;
    }
    header {
      background: var(--navy);
      color: #fff;
      padding: 20px 16px 24px;
    }
    header h1 { margin: 0; font-size: 24px; }
    header p { margin: 4px 0 14px; color: var(--green); font-weight: bold; font-size: 14px; }
    .search {
      width: 100%;
      padding: 12px 14px;
      border: none;
      border-radius: 10px;
      font-size: 16px;
    }
    main { padding: 16px; max-width: 600px; margin: 0 auto; }
    h2 { font-size: 18px; margin: 20px 0 10px; }
    .card {
      background: #fff;
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 10px;
    }
    .card h3 { margin: 0 0 4px; font-size: 16px; }
    .card p { margin: 0; font-size: 14px; color: #475569; }
    .shortcut {
      display: block;
      width: 100%;
      text-align: left;
      font: inherit;
      color: var(--navy);
      cursor: pointer;
      min-height: 56px;
    }
    .chips { display: flex; flex-wrap: wrap; gap: 8px; }
    .chip {
      background: #fff;
      border: 1px solid var(--green);
      color: var(--navy);
      padding: 8px 14px;
      border-radius: 20px;
      font-size: 14px;
    }
    .demo {
      display: inline-block;
      background: #fef3c7;
      color: #92400e;
      font-size: 12px;
      font-weight: bold;
      padding: 2px 8px;
      border-radius: 6px;
      margin-bottom: 6px;
    }
    .empty { text-align: center; color: #475569; padding: 28px 12px; }
    .tab { display: none; }
    .tab.active { display: block; }
    nav {
      position: fixed;
      bottom: 0; left: 0; right: 0;
      display: flex;
      background: #fff;
      border-top: 1px solid var(--line);
      padding-bottom: env(safe-area-inset-bottom);
    }
    nav button {
      flex: 1;
      border: none;
      background: none;
      padding: 14px 4px;
      font-size: 14px;
      color: #64748b;
      min-height: 56px;
    }
    nav button.active {
      color: var(--navy);
      font-weight: bold;
      border-top: 3px solid var(--green);
    }
  </style>
</head>
<body>
  <header>
    <h1>JobSathi AI</h1>
    <p>Your Career. Your Opportunity.</p>
    <input class="search" type="search" placeholder="Search jobs (coming soon)" disabled>
  </header>

  <main>
    <section id="home" class="tab active">
      <h2>Quick actions</h2>
      <button class="card shortcut" onclick="alert('Eligibility checker is coming in a later stage.')">
        <h3>Check eligibility</h3>
        <p>Coming soon</p>
      </button>
      <button class="card shortcut" onclick="showTab('prepare')">
        <h3>Test preparation</h3>
        <p>Practise subject-wise MCQs (coming soon)</p>
      </button>
      <button class="card shortcut" onclick="showTab('saved')">
        <h3>Saved jobs</h3>
        <p>Jobs you save will appear here</p>
      </button>

      <h2>Recruitment organizations</h2>
      <div class="chips">
        <span class="chip">FPSC</span>
        <span class="chip">SPSC</span>
        <span class="chip">STS</span>
        <span class="chip">IBA Sukkur</span>
        <span class="chip">NTS</span>
      </div>

      <h2>Latest verified jobs</h2>
      <div class="card">
        <span class="demo">DEMO DATA</span>
        <h3>Example Post Title</h3>
        <p>Example Organization. This is not a real vacancy. It only shows how a job card will look.</p>
      </div>
      <div class="empty">No verified jobs added yet. Real jobs will appear only after checking official sources.</div>
    </section>

    <section id="jobs" class="tab">
      <h2>Jobs</h2>
      <div class="empty">The job directory is coming in Stage 2.</div>
    </section>

    <section id="prepare" class="tab">
      <h2>Prepare</h2>
      <div class="card"><h3>English</h3></div>
      <div class="card"><h3>Mathematics</h3></div>
      <div class="card"><h3>General Science</h3></div>
      <div class="card"><h3>General Knowledge</h3></div>
      <div class="card"><h3>Pakistan Studies</h3></div>
      <div class="card"><h3>Islamiat</h3></div>
      <div class="card"><h3>Computer</h3></div>
      <div class="card"><h3>Reasoning</h3></div>
      <div class="card"><h3>Sindhi</h3></div>
      <div class="empty">MCQs are coming in Stage 5.</div>
    </section>

    <section id="saved" class="tab">
      <h2>Saved jobs</h2>
      <div class="empty">You have not saved any jobs yet.</div>
    </section>
  </main>

  <nav>
    <button id="btn-home" class="active" onclick="showTab('home')">Home</button>
    <button id="btn-jobs" onclick="showTab('jobs')">Jobs</button>
    <button id="btn-prepare" onclick="showTab('prepare')">Prepare</button>
    <button id="btn-saved" onclick="showTab('saved')">Saved</button>
  </nav>

  <script>
    function showTab(name) {
      var tabs = document.querySelectorAll('.tab');
      var buttons = document.querySelectorAll('nav button');
      for (var i = 0; i < tabs.length; i++) { tabs[i].classList.remove('active'); }
      for (var j = 0; j < buttons.length; j++) { buttons[j].classList.remove('active'); }
      document.getElementById(name).classList.add('active');
      document.getElementById('btn-' + name).classList.add('active');
      window.scrollTo(0, 0);
    }
  </script>
</body>
</html>
