<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>The Biologist – Fatma Bhidy</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --green-dark:#0d3b2e; --green-mid:#1a5c44; --green-light:#2d8c63;
      --green-pale:#e8f5ef; --gold:#c9a84c; --white:#ffffff;
      --ink:#0d1f17; --muted:#5a7a6b; --border:#c8ddd5; --bg:#f4faf7;
    }
    body { font-family:'Inter',sans-serif; background:var(--bg); color:var(--ink); }
    .page { display:none; min-height:100vh; }
    .page.active { display:block; }

    .auth-wrap { background:var(--green-dark); min-height:100vh; display:flex; align-items:flex-start; justify-content:center; padding:1.5rem 1rem 2rem; }
    .auth-card { background:var(--white); border-radius:20px; width:100%; max-width:440px; box-shadow:0 32px 80px rgba(0,0,0,0.4); overflow:hidden; }
    .auth-header { background:linear-gradient(135deg,var(--green-dark),var(--green-mid)); padding:1.6rem 2rem 1.8rem; text-align:center; position:relative; }
    .auth-header::after { content:''; position:absolute; bottom:-1px; left:0; right:0; height:20px; background:var(--white); border-radius:20px 20px 0 0; }
    .brand-name { font-family:'Playfair Display',serif; font-size:1.5rem; color:var(--white); }
    .brand-sub { font-size:.72rem; color:var(--gold); letter-spacing:.1em; text-transform:uppercase; font-weight:600; margin-top:.2rem; }
    .auth-body { padding:1.4rem 1.6rem 1.8rem; }
    .tabs { display:flex; border-bottom:1px solid var(--border); }
    .tab { flex:1; padding:.8rem; font-size:.85rem; font-weight:600; color:var(--muted); background:none; border:none; border-bottom:2px solid transparent; cursor:pointer; margin-bottom:-1px; transition:all .2s; }
    .tab.active { color:var(--green-mid); border-bottom-color:var(--green-mid); }
    .form-panel { display:none; }
    .form-panel.active { display:block; }
    .fg { margin-bottom:.75rem; }
    .fg label { display:block; font-size:.78rem; font-weight:600; color:var(--ink); margin-bottom:.35rem; }
    .fg input { width:100%; padding:.65rem .9rem; border:1.5px solid var(--border); border-radius:8px; font-size:.88rem; font-family:'Inter',sans-serif; color:var(--ink); background:#fafafa; outline:none; transition:border-color .2s; }
    .fg input:focus { border-color:var(--green-light); background:var(--white); }
    .row2 { display:grid; grid-template-columns:1fr 1fr; gap:.6rem; }
    .course-grid { display:grid; grid-template-columns:1fr 1fr; gap:.4rem; margin-bottom:.75rem; }
    .co { position:relative; }
    .co input[type=radio] { position:absolute; opacity:0; }
    .co label { display:flex; flex-direction:column; align-items:center; padding:.55rem; border:1.5px solid var(--border); border-radius:8px; cursor:pointer; font-size:.76rem; font-weight:600; color:var(--muted); background:#fafafa; transition:all .2s; gap:.2rem; text-align:center; }
    .co input:checked + label { border-color:var(--green-light); background:var(--green-pale); color:var(--green-dark); }
    .hint { font-size:.72rem; color:var(--muted); margin-top:.25rem; }
    .outside-note { background:#fffbf0; border:1px solid #f0d580; border-radius:8px; padding:.5rem .8rem; font-size:.74rem; color:#7a5c00; margin-bottom:.75rem; display:none; }
    .outside-note.show { display:block; }
    .error-msg { background:#fdf0f0; border:1px solid #e05252; border-radius:8px; padding:.5rem .8rem; font-size:.78rem; color:#c0392b; margin-bottom:.75rem; display:none; }
    .error-msg.show { display:block; }
    .btn-primary { width:100%; padding:.8rem; background:linear-gradient(135deg,var(--green-mid),var(--green-light)); color:var(--white); border:none; border-radius:8px; font-size:.9rem; font-weight:600; font-family:'Inter',sans-serif; cursor:pointer; transition:opacity .2s; margin-top:.2rem; }
    .btn-primary:hover { opacity:.9; }
    .success-screen { display:none; text-align:center; padding:1.5rem; }
    .success-screen.show { display:block; }
    .success-screen h3 { font-family:'Playfair Display',serif; font-size:1.3rem; color:var(--green-dark); margin:.6rem 0 .4rem; }
    .success-screen p { color:var(--muted); font-size:.84rem; line-height:1.6; }
    .badge { display:inline-block; background:#fff8e1; border:1px solid var(--gold); color:#7a5c00; font-size:.72rem; font-weight:600; padding:.25rem .7rem; border-radius:20px; margin-top:.8rem; }

    .topnav { background:var(--green-dark); color:var(--white); display:flex; align-items:center; justify-content:space-between; padding:.9rem 1.2rem; position:sticky; top:0; z-index:100; }
    .topnav-brand { font-family:'Playfair Display',serif; font-size:1rem; }
    .topnav-right { display:flex; align-items:center; gap:.8rem; }
    .topnav-user { font-size:.78rem; color:rgba(255,255,255,.7); }
    .btn-sm { padding:.35rem .8rem; border-radius:6px; font-size:.78rem; font-weight:600; cursor:pointer; border:none; font-family:'Inter',sans-serif; }
    .btn-outline { background:transparent; border:1px solid rgba(255,255,255,.4); color:var(--white); }

    .dash-hero { background:linear-gradient(135deg,var(--green-dark),var(--green-mid)); padding:1.8rem 1.2rem 3rem; color:var(--white); }
    .dash-hero h2 { font-family:'Playfair Display',serif; font-size:1.5rem; margin-bottom:.3rem; }
    .dash-hero p { font-size:.85rem; color:rgba(255,255,255,.75); }
    .stats-row { display:grid; grid-template-columns:repeat(3,1fr); gap:.7rem; padding:0 1rem; margin-top:-1.4rem; }
    .stat-card { background:var(--white); border-radius:12px; padding:1rem .8rem; text-align:center; box-shadow:0 4px 16px rgba(0,0,0,.08); }
    .stat-num { font-size:1.6rem; font-weight:700; color:var(--green-mid); }
    .stat-label { font-size:.7rem; color:var(--muted); margin-top:.2rem; }
    .section-title { font-size:.82rem; font-weight:700; color:var(--muted); letter-spacing:.08em; text-transform:uppercase; margin:1.4rem 1rem .7rem; }
    .courses-scroll { display:flex; gap:.8rem; padding:0 1rem 1rem; overflow-x:auto; }
    .courses-scroll::-webkit-scrollbar { display:none; }
    .course-card { min-width:200px; background:var(--white); border-radius:14px; overflow:hidden; box-shadow:0 4px 16px rgba(0,0,0,.08); cursor:pointer; transition:transform .2s; flex-shrink:0; }
    .course-card:hover { transform:translateY(-2px); }
    .course-thumb { height:90px; display:flex; align-items:center; justify-content:center; font-size:2.2rem; }
    .course-thumb.act2 { background:linear-gradient(135deg,#1a5c44,#2d8c63); }
    .course-thumb.east2 { background:linear-gradient(135deg,#2d4e8c,#4a7abf); }
    .course-thumb.ap { background:linear-gradient(135deg,#7a2d8c,#b44abf); }
    .course-info { padding:.8rem; }
    .course-info h4 { font-size:.9rem; font-weight:600; margin-bottom:.2rem; }
    .course-info p { font-size:.74rem; color:var(--muted); }
    .progress-bar { height:4px; background:#e8f5ef; border-radius:2px; margin-top:.6rem; overflow:hidden; }
    .progress-fill { height:100%; background:var(--green-light); border-radius:2px; }
    .activity-list { padding:0 1rem 1rem; display:flex; flex-direction:column; gap:.5rem; }
    .activity-item { background:var(--white); border-radius:10px; padding:.8rem 1rem; display:flex; align-items:center; gap:.8rem; box-shadow:0 2px 8px rgba(0,0,0,.05); cursor:pointer; }
    .activity-icon { font-size:1.3rem; }
    .activity-info h5 { font-size:.84rem; font-weight:600; }
    .activity-info p { font-size:.74rem; color:var(--muted); }
    .activity-score { margin-left:auto; font-size:.84rem; font-weight:700; color:var(--green-mid); }

    .lessons-header { background:var(--green-dark); padding:1rem 1.2rem; color:var(--white); }
    .lessons-header h3 { font-family:'Playfair Display',serif; font-size:1.2rem; }
    .lessons-header p { font-size:.78rem; color:rgba(255,255,255,.7); margin-top:.2rem; }
    .lesson-list { padding:.8rem; display:flex; flex-direction:column; gap:.6rem; }
    .lesson-item { background:var(--white); border-radius:12px; padding:1rem; display:flex; align-items:center; gap:.9rem; box-shadow:0 2px 8px rgba(0,0,0,.06); cursor:pointer; transition:transform .15s; }
    .lesson-item:hover { transform:translateX(3px); }
    .lesson-num { width:38px; height:38px; border-radius:50%; background:var(--green-pale); display:flex; align-items:center; justify-content:center; font-size:.8rem; font-weight:700; color:var(--green-mid); flex-shrink:0; }
    .lesson-num.done { background:var(--green-mid); color:var(--white); }
    .lesson-info h5 { font-size:.88rem; font-weight:600; }
    .lesson-info p { font-size:.74rem; color:var(--muted); margin-top:.15rem; }
    .lesson-arrow { margin-left:auto; color:var(--muted); font-size:1.1rem; }
    .lesson-lock { margin-left:auto; color:#ccc; }

    .exam-header { background:var(--green-dark); padding:1rem 1.2rem; color:var(--white); display:flex; align-items:center; justify-content:space-between; }
    .exam-header h3 { font-family:'Playfair Display',serif; font-size:1.1rem; }
    .exam-timer { background:rgba(255,255,255,.15); padding:.3rem .7rem; border-radius:20px; font-size:.82rem; font-weight:600; }
    .exam-progress { background:rgba(255,255,255,.2); height:4px; }
    .exam-progress-fill { height:100%; background:var(--gold); transition:width .3s; }
    .exam-body { padding:1rem; }
    .q-counter { font-size:.75rem; color:var(--muted); font-weight:600; margin-bottom:.5rem; }
    .q-text { font-size:.95rem; font-weight:600; color:var(--ink); margin-bottom:1rem; line-height:1.5; }
    .options { display:flex; flex-direction:column; gap:.5rem; }
    .option { padding:.8rem 1rem; border:1.5px solid var(--border); border-radius:10px; font-size:.88rem; cursor:pointer; transition:all .2s; background:var(--white); display:flex; align-items:center; gap:.7rem; }
    .option:hover { border-color:var(--green-light); background:var(--green-pale); }
    .option.selected { border-color:var(--green-mid); background:var(--green-pale); color:var(--green-dark); font-weight:600; }
    .opt-letter { width:24px; height:24px; border-radius:50%; background:var(--border); display:flex; align-items:center; justify-content:center; font-size:.72rem; font-weight:700; flex-shrink:0; }
    .exam-nav { display:flex; gap:.6rem; margin-top:1.2rem; }
    .btn-exam { flex:1; padding:.75rem; border-radius:8px; font-size:.88rem; font-weight:600; cursor:pointer; border:none; font-family:'Inter',sans-serif; }
    .btn-next { background:var(--green-mid); color:var(--white); }
    .btn-skip { background:var(--border); color:var(--muted); }
    .exam-result { display:none; text-align:center; padding:2rem 1rem; }
    .exam-result.show { display:block; }
    .result-circle { width:100px; height:100px; border-radius:50%; background:linear-gradient(135deg,var(--green-mid),var(--green-light)); display:flex; flex-direction:column; align-items:center; justify-content:center; margin:0 auto 1rem; }
    .result-score { font-size:1.8rem; font-weight:700; color:var(--white); }
    .result-label { font-size:.65rem; color:rgba(255,255,255,.8); }
    .result-title { font-family:'Playfair Display',serif; font-size:1.3rem; color:var(--green-dark); margin-bottom:.4rem; }
    .result-msg { font-size:.84rem; color:var(--muted); line-height:1.6; margin-bottom:1.2rem; }
    .ai-banner { background:linear-gradient(135deg,#1a1a2e,#2d2d5e); border-radius:12px; padding:1rem; color:var(--white); margin:0 1rem 1rem; }
    .ai-banner h4 { font-size:.88rem; font-weight:600; margin-bottom:.3rem; }
    .ai-banner p { font-size:.76rem; color:rgba(255,255,255,.7); }
    .btn-ai { margin-top:.7rem; padding:.5rem 1rem; background:var(--gold); color:var(--green-dark); border:none; border-radius:6px; font-size:.8rem; font-weight:700; cursor:pointer; }

    #page-admin { background:var(--bg); }
    .admin-topnav { background:#0d1117; padding:.9rem 1.2rem; display:flex; align-items:center; justify-content:space-between; }
    .admin-topnav-brand { font-family:'Playfair Display',serif; font-size:1rem; color:var(--gold); }
    .admin-nav { background:#161b22; padding:.8rem 1rem; display:flex; gap:.5rem; overflow-x:auto; border-bottom:1px solid #30363d; }
    .admin-nav::-webkit-scrollbar { display:none; }
    .anav-btn { padding:.4rem .9rem; border-radius:20px; font-size:.78rem; font-weight:600; border:none; cursor:pointer; white-space:nowrap; font-family:'Inter',sans-serif; }
    .anav-btn.active { background:var(--gold); color:#0d1117; }
    .anav-btn:not(.active) { background:rgba(255,255,255,.08); color:#8b949e; }
    .admin-panel { display:none; padding:1rem; }
    .admin-panel.active { display:block; }
    .admin-stats { display:grid; grid-template-columns:1fr 1fr; gap:.6rem; margin-bottom:1rem; }
    .astat { background:var(--white); border-radius:10px; padding:.9rem; box-shadow:0 2px 8px rgba(0,0,0,.06); }
    .astat-num { font-size:1.5rem; font-weight:700; color:var(--green-mid); }
    .astat-label { font-size:.72rem; color:var(--muted); margin-top:.15rem; }
    .pending-list { display:flex; flex-direction:column; gap:.5rem; }
    .pending-item { background:var(--white); border-radius:10px; padding:.9rem 1rem; box-shadow:0 2px 8px rgba(0,0,0,.06); }
    .pending-name { font-size:.88rem; font-weight:600; margin-bottom:.2rem; }
    .pending-meta { font-size:.74rem; color:var(--muted); margin-bottom:.6rem; }
    .pending-actions { display:flex; gap:.5rem; }
    .btn-approve { padding:.35rem .9rem; background:var(--green-mid); color:var(--white); border:none; border-radius:6px; font-size:.78rem; font-weight:600; cursor:pointer; }
    .btn-reject { padding:.35rem .9rem; background:#fdf0f0; color:#e05252; border:1px solid #e05252; border-radius:6px; font-size:.78rem; font-weight:600; cursor:pointer; }
    .student-table { width:100%; border-collapse:collapse; background:var(--white); border-radius:10px; overflow:hidden; box-shadow:0 2px 8px rgba(0,0,0,.06); }
    .student-table th { background:var(--green-pale); font-size:.72rem; font-weight:700; color:var(--green-dark); padding:.6rem .8rem; text-align:left; }
    .student-table td { font-size:.78rem; padding:.6rem .8rem; border-top:1px solid var(--border); color:var(--ink); }
    .status-active { color:var(--green-mid); font-weight:600; }
    .status-pending { color:var(--gold); font-weight:600; }

    .bottom-nav { position:fixed; bottom:0; left:0; right:0; background:var(--white); border-top:1px solid var(--border); display:flex; padding:.5rem 0 .8rem; z-index:100; }
    .bnav-item { flex:1; display:flex; flex-direction:column; align-items:center; gap:.2rem; cursor:pointer; padding:.3rem; }
    .bnav-icon { font-size:1.3rem; }
    .bnav-label { font-size:.62rem; color:var(--muted); font-weight:500; }
    .bnav-item.active .bnav-label { color:var(--green-mid); font-weight:700; }
    .page-with-nav { padding-bottom:70px; }
  </style>
</head>
<body>

<!-- ══════ AUTH ══════ -->
<div class="page active" id="page-auth">
  <div class="auth-wrap">
    <div class="auth-card">
      <div class="auth-header">
        <div style="font-size:2rem;margin-bottom:.4rem">🧬</div>
        <div class="brand-name">The Biologist</div>
        <div class="brand-sub">Fatma Bhidy</div>
      </div>
      <div class="tabs">
        <button class="tab active" onclick="authTab('login')">Sign In</button>
        <button class="tab" onclick="authTab('register')">New Student</button>
      </div>
      <div class="auth-body">
        <!-- LOGIN -->
        <div class="form-panel active" id="auth-login">
          <div class="error-msg" id="login-error">Incorrect email or password.</div>
          <div class="fg"><label>Email</label><input type="email" id="login-email" placeholder="your@email.com"/></div>
          <div class="fg"><label>Password</label><input type="password" id="login-pass" placeholder="••••••••"/></div>
          <button class="btn-primary" onclick="handleLogin()">Sign In</button>
          <p style="text-align:center;font-size:.75rem;color:var(--muted);margin-top:.8rem;">
            <a href="#" style="color:var(--green-mid);font-weight:600">Forgot password?</a>
          </p>
        </div>
        <!-- REGISTER -->
        <div class="form-panel" id="auth-register">
          <div class="row2">
            <div class="fg"><label>First Name</label><input type="text" placeholder="Ahmed"/></div>
            <div class="fg"><label>Last Name</label><input type="text" placeholder="Mohamed"/></div>
          </div>
          <div class="fg"><label>Email</label><input type="email" placeholder="your@email.com"/></div>
          <div class="fg">
            <label>Parent Phone <span style="font-weight:400;color:var(--muted)">(grades sent here)</span></label>
            <input type="tel" placeholder="+20 1XX XXX XXXX"/>
            <p class="hint">📲 Results sent via WhatsApp</p>
          </div>
          <span style="font-size:.78rem;font-weight:600;color:var(--ink);display:block;margin-bottom:.5rem">Select Course</span>
          <div class="course-grid">
            <div class="co"><input type="radio" name="course" id="c1" value="act2" onchange="showOutside(this)"/><label for="c1"><span>🎓</span>ACT2</label></div>
            <div class="co"><input type="radio" name="course" id="c2" value="east2" onchange="showOutside(this)"/><label for="c2"><span>📚</span>EAST2</label></div>
            <div class="co"><input type="radio" name="course" id="c3" value="ap" onchange="showOutside(this)"/><label for="c3"><span>⚗️</span>AP Bio</label></div>
            <div class="co"><input type="radio" name="course" id="c4" value="outside" onchange="showOutside(this)"/><label for="c4"><span>🌍</span>Outside</label></div>
          </div>
          <div class="outside-note" id="outside-note">⚠️ Outside Course requires manual approval. You'll be contacted within 24h.</div>
          <div class="fg"><label>Password</label><input type="password" placeholder="At least 8 characters"/></div>
          <button class="btn-primary" onclick="showSuccess()">Request Access</button>
          <p class="hint" style="text-align:center;margin-top:.5rem">Account activated by admin before sign in.</p>
        </div>
        <!-- SUCCESS -->
        <div class="success-screen" id="auth-success">
          <div style="font-size:2.5rem">✅</div>
          <h3>Request Submitted!</h3>
          <p>Your registration is under review. Once approved, you'll receive a WhatsApp message with your login details.</p>
          <div class="badge">⏳ Pending Admin Approval</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ══════ DASHBOARD ══════ -->
<div class="page" id="page-dashboard">
  <div class="topnav">
    <div class="topnav-brand">🧬 The Biologist</div>
    <div class="topnav-right">
      <span class="topnav-user">Ahmed M.</span>
      <button class="btn-sm btn-outline" onclick="goTo('auth')">Logout</button>
    </div>
  </div>
  <div class="page-with-nav">
    <div class="dash-hero"><h2>Welcome back, Ahmed 👋</h2><p>ACT2 Biology · Keep it up!</p></div>
    <div class="stats-row">
      <div class="stat-card"><div class="stat-num">12</div><div class="stat-label">Lessons Done</div></div>
      <div class="stat-card"><div class="stat-num">78%</div><div class="stat-label">Avg. Score</div></div>
      <div class="stat-card"><div class="stat-num">3</div><div class="stat-label">Exams Left</div></div>
    </div>
    <div class="section-title">My Courses</div>
    <div class="courses-scroll">
      <div class="course-card" onclick="goTo('lessons')"><div class="course-thumb act2">🧬</div><div class="course-info"><h4>ACT2 Biology</h4><p>12 / 20 lessons</p><div class="progress-bar"><div class="progress-fill" style="width:60%"></div></div></div></div>
      <div class="course-card" onclick="goTo('les