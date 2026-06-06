<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Piyush Sah — Cloud · ML · DevOps Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;700&family=Clash+Display:wght@400;500;600;700&family=Cabinet+Grotesk:wght@300;400;500;700;800&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#050810;
  --bg2:#080d1a;
  --bg3:#0c1225;
  --panel:#0f1830;
  --blue:#2563eb;
  --cyan:#06b6d4;
  --cyan2:#67e8f9;
  --green:#10b981;
  --green2:#6ee7b7;
  --amber:#f59e0b;
  --white:#f0f6ff;
  --muted:#4a6080;
  --muted2:#7a96b8;
  --border:rgba(6,182,212,0.12);
  --border2:rgba(6,182,212,0.25);
  --ff-mono:'JetBrains Mono',monospace;
  --ff-head:'Cabinet Grotesk',sans-serif;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--white);font-family:var(--ff-mono);overflow-x:hidden;cursor:none}

/* custom cursor */
.cursor{position:fixed;width:8px;height:8px;background:var(--cyan);border-radius:50%;pointer-events:none;z-index:9999;transition:transform 0.1s;mix-blend-mode:screen}
.cursor-ring{position:fixed;width:32px;height:32px;border:1px solid rgba(6,182,212,0.5);border-radius:50%;pointer-events:none;z-index:9998;transition:all 0.15s ease;mix-blend-mode:screen}

/* scanlines overlay */
body::before{
  content:'';position:fixed;inset:0;
  background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.03) 2px,rgba(0,0,0,0.03) 4px);
  pointer-events:none;z-index:1000
}

/* noise */
body::after{
  content:'';position:fixed;inset:0;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events:none;z-index:999;opacity:0.4
}

/* NAV */
nav{
  position:fixed;top:0;left:0;right:0;z-index:500;
  background:rgba(5,8,16,0.85);backdrop-filter:blur(20px);
  border-bottom:1px solid var(--border);
  padding:0 5%;display:flex;align-items:center;justify-content:space-between;height:60px
}
.nav-logo{
  font-family:var(--ff-mono);font-size:14px;font-weight:500;color:var(--cyan);
  text-decoration:none;letter-spacing:1px;
  display:flex;align-items:center;gap:8px
}
.nav-logo::before{content:'>';color:var(--green);margin-right:2px}
nav ul{list-style:none;display:flex;gap:32px;align-items:center}
nav a{color:var(--muted2);text-decoration:none;font-size:12px;letter-spacing:1px;transition:color 0.2s}
nav a:hover{color:var(--cyan)}
.nav-hire{
  border:1px solid var(--cyan);color:var(--cyan)!important;
  padding:6px 18px;border-radius:2px;font-size:11px!important;letter-spacing:2px;
  transition:background 0.2s,color 0.2s!important
}
.nav-hire:hover{background:var(--cyan)!important;color:var(--bg)!important}

/* HERO */
.hero{min-height:100vh;display:flex;align-items:center;padding:80px 5% 60px;position:relative;overflow:hidden}

/* bg grid */
.hero::before{
  content:'';position:absolute;inset:0;
  background-image:linear-gradient(rgba(6,182,212,0.04) 1px,transparent 1px),linear-gradient(90deg,rgba(6,182,212,0.04) 1px,transparent 1px);
  background-size:80px 80px;
}
/* radial glow */
.hero-glow{
  position:absolute;top:10%;right:-10%;width:700px;height:700px;
  background:radial-gradient(circle,rgba(37,99,235,0.12) 0%,transparent 65%);
  pointer-events:none
}
.hero-glow2{
  position:absolute;bottom:-10%;left:-10%;width:500px;height:500px;
  background:radial-gradient(circle,rgba(6,182,212,0.08) 0%,transparent 65%);
  pointer-events:none
}

.hero-inner{max-width:1200px;margin:0 auto;width:100%;display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;position:relative;z-index:2}

.hero-pre{font-size:12px;color:var(--green);letter-spacing:2px;margin-bottom:20px;display:flex;align-items:center;gap:8px}
.hero-pre::before{content:'';width:32px;height:1px;background:var(--green)}

h1{
  font-family:var(--ff-head);font-size:clamp(48px,5vw,80px);
  font-weight:800;line-height:1.0;letter-spacing:-2px;
  color:var(--white);margin-bottom:8px
}
h1 .cyan{color:var(--cyan)}
.hero-role{
  font-size:14px;color:var(--muted2);letter-spacing:3px;
  text-transform:uppercase;margin-bottom:28px;font-weight:300
}
.hero-desc{font-size:14px;color:var(--muted2);line-height:1.85;margin-bottom:40px;max-width:440px;font-weight:300}

.hero-links{display:flex;gap:16px;flex-wrap:wrap;margin-bottom:48px}
.btn{
  font-family:var(--ff-mono);font-size:12px;letter-spacing:1.5px;
  padding:12px 28px;text-decoration:none;display:inline-block;
  transition:all 0.2s;border-radius:2px
}
.btn-main{background:var(--cyan);color:var(--bg);font-weight:700;border:none}
.btn-main:hover{background:var(--cyan2);transform:translateY(-2px)}
.btn-ghost{background:transparent;color:var(--cyan);border:1px solid var(--border2)}
.btn-ghost:hover{background:rgba(6,182,212,0.08);border-color:var(--cyan)}

.contact-row{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--muted2)}
.contact-row a{color:var(--cyan);text-decoration:none}
.contact-row a:hover{text-decoration:underline}

/* TERMINAL CARD */
.term-card{
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:8px;overflow:hidden;
  box-shadow:0 0 80px rgba(6,182,212,0.06),inset 0 1px 0 rgba(255,255,255,0.04)
}
.term-bar{
  background:rgba(255,255,255,0.04);padding:12px 16px;
  display:flex;align-items:center;gap:8px;border-bottom:1px solid var(--border)
}
.tdot{width:10px;height:10px;border-radius:50%}
.tdot.r{background:#ff5f57}.tdot.y{background:#febc2e}.tdot.g{background:#28c840}
.term-title{font-size:11px;color:var(--muted);margin-left:auto;letter-spacing:1px}
.term-body{padding:24px;font-size:12.5px;line-height:2}
.tl{display:block;margin-bottom:2px}
.tprompt{color:var(--green)}
.tcmd{color:var(--cyan2)}
.tkey{color:var(--amber)}
.tval{color:var(--muted2)}
.tok{color:var(--green2)}
.tstr{color:var(--white)}
.tcmt{color:var(--muted);font-style:normal}
.blink{animation:blink 1s step-end infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

/* SECTION COMMON */
section{position:relative;z-index:2}
.section-inner{max-width:1200px;margin:0 auto;padding:100px 5%}
.sec-label{
  font-size:11px;color:var(--cyan);letter-spacing:3px;text-transform:uppercase;
  margin-bottom:12px;display:flex;align-items:center;gap:10px
}
.sec-label::before{content:'//';color:var(--muted);margin-right:4px}
h2{
  font-family:var(--ff-head);font-size:clamp(28px,3.5vw,48px);
  font-weight:800;letter-spacing:-1.5px;color:var(--white);
  margin-bottom:12px;line-height:1.1
}
.sec-sub{font-size:13px;color:var(--muted2);margin-bottom:64px;line-height:1.8;max-width:500px}

/* SKILLS */
.skills-bg{background:var(--bg2);border-top:1px solid var(--border);border-bottom:1px solid var(--border)}
.skills-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.skill-card{
  background:var(--panel);border:1px solid var(--border);
  border-radius:6px;padding:28px 24px;
  transition:border-color 0.3s,transform 0.3s;cursor:default;
  position:relative;overflow:hidden
}
.skill-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:2px;
  background:linear-gradient(90deg,transparent,var(--cyan),transparent);
  opacity:0;transition:opacity 0.3s
}
.skill-card:hover{border-color:var(--border2);transform:translateY(-3px)}
.skill-card:hover::before{opacity:1}
.skill-cat{font-size:10px;color:var(--cyan);letter-spacing:2px;text-transform:uppercase;margin-bottom:16px}
.skill-card h3{font-family:var(--ff-head);font-size:17px;font-weight:700;color:var(--white);margin-bottom:16px}
.skill-tags{display:flex;flex-wrap:wrap;gap:6px}
.stag{
  font-size:11px;background:rgba(6,182,212,0.06);
  border:1px solid var(--border);color:var(--muted2);
  padding:3px 10px;border-radius:2px;letter-spacing:0.5px;
  transition:color 0.2s,border-color 0.2s
}
.skill-card:hover .stag{color:var(--cyan2);border-color:rgba(6,182,212,0.2)}

/* PROJECTS */
.projects-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.proj-card{
  background:var(--panel);border:1px solid var(--border);
  border-radius:6px;padding:36px 32px;
  transition:border-color 0.3s;position:relative;overflow:hidden
}
.proj-card:hover{border-color:var(--border2)}
.proj-num{
  position:absolute;top:28px;right:32px;
  font-size:48px;font-weight:800;color:rgba(6,182,212,0.05);
  font-family:var(--ff-head);line-height:1;letter-spacing:-3px
}
.proj-stack{
  display:flex;gap:6px;flex-wrap:wrap;margin-bottom:20px
}
.pstack{
  font-size:10px;background:rgba(37,99,235,0.12);
  border:1px solid rgba(37,99,235,0.25);color:#93c5fd;
  padding:3px 10px;border-radius:2px;letter-spacing:0.5px
}
.proj-card h3{font-family:var(--ff-head);font-size:20px;font-weight:700;color:var(--white);margin-bottom:12px;letter-spacing:-0.5px}
.proj-card p{font-size:13px;color:var(--muted2);line-height:1.8;margin-bottom:20px}
.proj-bullets{list-style:none;margin-bottom:24px}
.proj-bullets li{
  font-size:12px;color:var(--muted2);line-height:1.75;
  padding-left:16px;position:relative;margin-bottom:4px
}
.proj-bullets li::before{content:'→';position:absolute;left:0;color:var(--cyan)}

/* EXPERIENCE */
.exp-item{
  display:grid;grid-template-columns:160px 1fr;gap:0;
  border-left:1px solid var(--border);margin-bottom:40px;padding-left:32px;position:relative
}
.exp-item::before{
  content:'';position:absolute;left:-5px;top:8px;
  width:9px;height:9px;background:var(--cyan);border-radius:50%;
  box-shadow:0 0 12px var(--cyan)
}
.exp-date{font-size:11px;color:var(--muted);letter-spacing:1px;padding-top:4px;line-height:1.6}
.exp-body h3{font-family:var(--ff-head);font-size:18px;font-weight:700;color:var(--white);margin-bottom:4px}
.exp-company{font-size:12px;color:var(--cyan);margin-bottom:12px;letter-spacing:0.5px}
.exp-body p{font-size:13px;color:var(--muted2);line-height:1.8}

/* EDUCATION */
.edu-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px}
.edu-card{
  background:var(--panel);border:1px solid var(--border);
  border-radius:6px;padding:28px 24px;
  border-left:3px solid var(--cyan)
}
.edu-card h3{font-family:var(--ff-head);font-size:16px;font-weight:700;color:var(--white);margin-bottom:6px}
.edu-deg{font-size:12px;color:var(--cyan);margin-bottom:4px}
.edu-date{font-size:11px;color:var(--muted);letter-spacing:1px}

/* CERTIFICATIONS */
.cert-list{display:flex;flex-direction:column;gap:16px}
.cert-item{
  background:var(--panel);border:1px solid var(--border);
  border-radius:6px;padding:20px 24px;
  display:flex;align-items:center;gap:20px;
  transition:border-color 0.2s
}
.cert-item:hover{border-color:var(--border2)}
.cert-icon{
  width:44px;height:44px;background:rgba(16,185,129,0.1);
  border:1px solid rgba(16,185,129,0.2);border-radius:4px;
  display:flex;align-items:center;justify-content:center;
  font-size:20px;flex-shrink:0
}
.cert-item h4{font-family:var(--ff-head);font-size:15px;font-weight:600;color:var(--white);margin-bottom:4px}
.cert-item p{font-size:12px;color:var(--muted2)}

/* CONTACT */
.contact-bg{background:var(--bg2);border-top:1px solid var(--border)}
.contact-box{
  max-width:700px;margin:0 auto;text-align:center;padding:100px 5%
}
.contact-box h2{margin-bottom:16px}
.contact-box p{font-size:14px;color:var(--muted2);margin-bottom:40px;line-height:1.8}
.contact-items{display:flex;justify-content:center;gap:24px;flex-wrap:wrap;margin-bottom:40px}
.contact-chip{
  display:flex;align-items:center;gap:8px;
  background:var(--panel);border:1px solid var(--border);
  border-radius:4px;padding:12px 20px;font-size:12px;color:var(--cyan);
  text-decoration:none;letter-spacing:0.5px;transition:border-color 0.2s
}
.contact-chip:hover{border-color:var(--border2)}

/* FOOTER */
footer{
  background:var(--bg);border-top:1px solid var(--border);
  padding:24px 5%;display:flex;align-items:center;justify-content:space-between;
  font-size:11px;color:var(--muted);position:relative;z-index:2
}

/* SCROLL REVEAL */
.reveal{opacity:0;transform:translateY(30px);transition:opacity 0.7s ease,transform 0.7s ease}
.reveal.visible{opacity:1;transform:translateY(0)}

/* RESPONSIVE */
@media(max-width:900px){
  .hero-inner{grid-template-columns:1fr;gap:48px}
  .skills-grid{grid-template-columns:1fr 1fr}
  .projects-grid{grid-template-columns:1fr}
  .edu-grid{grid-template-columns:1fr}
  .exp-item{grid-template-columns:1fr}
  nav ul{display:none}
}
@media(max-width:600px){
  .skills-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="ring"></div>

<!-- NAV -->
<nav>
  <a href="#" class="nav-logo">piyush.sah</a>
  <ul>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="mailto:kumarpiyush09124@gmail.com" class="nav-hire">Hire Me</a></li>
  </ul>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-glow"></div>
  <div class="hero-glow2"></div>
  <div class="hero-inner">
    <div class="hero-text">
      <div class="hero-pre">Available for opportunities</div>
      <h1>Piyush<br><span class="cyan">Sah.</span></h1>
      <p class="hero-role">Cloud · ML · DevOps · Security</p>
      <p class="hero-desc">CS Engineering student at PIET Vadodara, building intelligent systems at the intersection of cloud infrastructure, machine learning, and cybersecurity.</p>
      <div class="hero-links">
        <a href="#projects" class="btn btn-main">View Projects</a>
        <a href="mailto:kumarpiyush09124@gmail.com" class="btn btn-ghost">Get in Touch</a>
      </div>
      <div class="contact-row">
        <span>📍 Vadodara, Gujarat</span>&nbsp;·&nbsp;
        <a href="mailto:kumarpiyush09124@gmail.com">kumarpiyush09124@gmail.com</a>&nbsp;·&nbsp;
        <a href="https://linkedin.com/in/piyush-sah" target="_blank">LinkedIn</a>
      </div>
    </div>

    <!-- Terminal -->
    <div class="term-card reveal">
      <div class="term-bar">
        <div class="tdot r"></div><div class="tdot y"></div><div class="tdot g"></div>
        <span class="term-title">piyush@cloud:~$</span>
      </div>
      <div class="term-body">
        <span class="tl"><span class="tprompt">$</span> <span class="tcmd">cat profile.json</span></span>
        <span class="tl"><span class="tcmt">{</span></span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"name"</span>: <span class="tstr">"Piyush Sah"</span>,</span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"role"</span>: <span class="tstr">"Cloud &amp; ML Engineer"</span>,</span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"stack"</span>: [<span class="tstr">"AWS"</span>, <span class="tstr">"Python"</span>, <span class="tstr">"Docker"</span>],</span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"ml"</span>: [<span class="tstr">"Ollama"</span>, <span class="tstr">"ASR"</span>, <span class="tstr">"NLP"</span>],</span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"devops"</span>: [<span class="tstr">"CI/CD"</span>, <span class="tstr">"Kubernetes"</span>],</span>
        <span class="tl">&nbsp;&nbsp;<span class="tkey">"status"</span>: <span class="tok">"open_to_work"</span></span>
        <span class="tl"><span class="tcmt">}</span></span>
        <span class="tl">&nbsp;</span>
        <span class="tl"><span class="tprompt">$</span> <span class="tcmd">./deploy.sh --env production</span></span>
        <span class="tl"><span class="tok">✔</span> <span class="tval">AWS stack provisioned</span></span>
        <span class="tl"><span class="tok">✔</span> <span class="tval">ML pipeline deployed</span></span>
        <span class="tl"><span class="tok">✔</span> <span class="tval">Security groups configured</span></span>
        <span class="tl"><span class="tprompt">$</span> <span class="blink">_</span></span>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="skills-bg">
  <div class="section-inner">
    <div class="sec-label">Technical Skills</div>
    <h2>What I Work With</h2>
    <p class="sec-sub">A full-spectrum skill set across cloud, AI, security, and software development.</p>

    <div class="skills-grid">
      <div class="skill-card reveal">
        <div class="skill-cat">Infrastructure</div>
        <h3>Cloud & DevOps</h3>
        <div class="skill-tags">
          <span class="stag">AWS EC2</span><span class="stag">Amazon S3</span>
          <span class="stag">Lambda</span><span class="stag">VPC</span>
          <span class="stag">IAM</span><span class="stag">Docker</span>
          <span class="stag">Kubernetes</span><span class="stag">GitHub Actions</span>
          <span class="stag">CI/CD</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-cat">Artificial Intelligence</div>
        <h3>ML & Data Science</h3>
        <div class="skill-tags">
          <span class="stag">Machine Learning</span><span class="stag">Data Science</span>
          <span class="stag">ASR</span><span class="stag">NLP</span>
          <span class="stag">Ollama</span><span class="stag">Local LLMs</span>
          <span class="stag">Jupyter</span><span class="stag">Anaconda</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-cat">Security</div>
        <h3>Cybersecurity</h3>
        <div class="skill-tags">
          <span class="stag">Network Scanning</span><span class="stag">Footprinting</span>
          <span class="stag">Network Security</span><span class="stag">IAM Policies</span>
          <span class="stag">Security Groups</span><span class="stag">Network ACLs</span>
          <span class="stag">Zero Trust</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-cat">Development</div>
        <h3>Programming</h3>
        <div class="skill-tags">
          <span class="stag">Python</span><span class="stag">Full Stack Python</span>
          <span class="stag">Flask</span><span class="stag">REST APIs</span>
          <span class="stag">Git</span><span class="stag">Linux</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-cat">Networks</div>
        <h3>Networking</h3>
        <div class="skill-tags">
          <span class="stag">Computer Networking</span>
          <span class="stag">Network Protocols</span>
          <span class="stag">VPC Configuration</span>
          <span class="stag">Subnetting</span>
          <span class="stag">DNS</span>
        </div>
      </div>
      <div class="skill-card reveal">
        <div class="skill-cat">Voice & Language</div>
        <h3>Speech & AI Systems</h3>
        <div class="skill-tags">
          <span class="stag">Voice-to-Text</span><span class="stag">Text-to-Speech</span>
          <span class="stag">Multilingual NLP</span>
          <span class="stag">Semantic Search</span>
          <span class="stag">Real-time Inference</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-inner">
    <div class="sec-label">Projects</div>
    <h2>Things I've Built</h2>
    <p class="sec-sub">Hands-on projects combining cloud, AI, and security into real working systems.</p>

    <div class="projects-grid">
      <div class="proj-card reveal">
        <div class="proj-num">01</div>
        <div class="proj-stack">
          <span class="pstack">Python</span>
          <span class="pstack">Ollama</span>
          <span class="pstack">ASR</span>
          <span class="pstack">NLP</span>
          <span class="pstack">Flask</span>
        </div>
        <h3>TransDVARG — AI Voice Assistant</h3>
        <p>An AI-powered multilingual voice assistant with privacy-first local LLM inference and cross-language semantic search.</p>
        <ul class="proj-bullets">
          <li>Voice-to-text, text-to-speech, and multilingual translation pipeline for cross-language accessibility</li>
          <li>Integrated local LLMs via Ollama for privacy-focused, low-latency query processing — zero cloud dependency for inference</li>
          <li>ASR engine for real-time voice input conversion and semantic search</li>
          <li>End-to-end pipeline: speech → translation → semantic search, targeting non-English users</li>
        </ul>
      </div>

      <div class="proj-card reveal">
        <div class="proj-num">02</div>
        <div class="proj-stack">
          <span class="pstack">AWS</span>
          <span class="pstack">EC2</span>
          <span class="pstack">S3</span>
          <span class="pstack">Lambda</span>
          <span class="pstack">GitHub Actions</span>
        </div>
        <h3>AWS Cloud Web App Deployment</h3>
        <p>A fully automated, secure web application hosted on AWS with serverless backend, CI/CD pipeline, and hardened network security.</p>
        <ul class="proj-bullets">
          <li>Deployed on AWS EC2 inside a custom VPC with public/private subnet architecture</li>
          <li>Amazon S3 for static assets; AWS Lambda for serverless backend processing</li>
          <li>IAM roles and policies configured following principle of least privilege</li>
          <li>Automated CI/CD via GitHub Actions; security groups and network ACLs for layered defence</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="skills-bg">
  <div class="section-inner">
    <div class="sec-label">Experience</div>
    <h2>Where I've Worked</h2>
    <p class="sec-sub">Professional experience building real DevOps infrastructure.</p>

    <div class="exp-item reveal">
      <div class="exp-date">Nov 2025<br>– May 2026</div>
      <div class="exp-body">
        <h3>DevOps Intern</h3>
        <div class="exp-company">Mithila Coders Pvt. Ltd. · Bhaktapur, Nepal</div>
        <p>Hands-on internship focused on DevOps practices including CI/CD pipelines, container orchestration, infrastructure automation, and cloud deployment workflows in a real production environment.</p>
      </div>
    </div>

    <div class="sec-label" style="margin-top:60px">Education</div>
    <h2>Academic Background</h2>
    <p class="sec-sub" style="margin-bottom:32px">Building a strong foundation in CS and cloud-security specialisation.</p>

    <div class="edu-grid">
      <div class="edu-card reveal">
        <h3>Parul Institute of Engineering & Technology</h3>
        <div class="edu-deg">B.E. in Computer Science and Engineering</div>
        <div class="edu-date">June 2023 – June 2027 · Vadodara, Gujarat</div>
      </div>
      <div class="edu-card reveal">
        <h3>Baroda Institute of Technology</h3>
        <div class="edu-deg">AWS, Networking & Cybersecurity</div>
        <div class="edu-date">July 2024 – July 2025 · Vadodara, Gujarat</div>
      </div>
    </div>

    <div class="sec-label" style="margin-top:60px">Certifications & Achievements</div>
    <h2 style="margin-bottom:32px">Recognition</h2>
    <div class="cert-list">
      <div class="cert-item reveal">
        <div class="cert-icon">🐳</div>
        <div>
          <h4>Docker Training Course for the Absolute Beginner</h4>
          <p>Containerization & Docker Fundamentals · Online Certification</p>
        </div>
      </div>
      <div class="cert-item reveal">
        <div class="cert-icon">💻</div>
        <div>
          <h4>Weekly Coding Challenges</h4>
          <p>Consistent participant in competitive programming challenges</p>
        </div>
      </div>
      <div class="cert-item reveal">
        <div class="cert-icon">🏆</div>
        <div>
          <h4>IIIT Hyderabad Hackathon</h4>
          <p>Collaborated on innovative tech solutions in a national-level hackathon</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="contact-bg">
  <div class="contact-box">
    <div class="sec-label" style="justify-content:center">Contact</div>
    <h2>Let's Connect</h2>
    <p>Open to internships, collaborations, and full-time opportunities in Cloud, ML, and DevOps. Drop a message and I'll get back to you.</p>
    <div class="contact-items">
      <a href="mailto:kumarpiyush09124@gmail.com" class="contact-chip">📧 kumarpiyush09124@gmail.com</a>
      <a href="tel:+919204932055" class="contact-chip">📞 +91 9204932055</a>
      <a href="https://linkedin.com/in/piyush-sah" target="_blank" class="contact-chip">🔗 LinkedIn</a>
    </div>
    <a href="mailto:kumarpiyush09124@gmail.com" class="btn btn-main">Send a Message →</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>Piyush Sah · CS Engineer · Vadodara, India</span>
  <span style="color:var(--cyan)">Built with code & caffeine ☕</span>
  <span>© 2026</span>
</footer>

<script>
// Custom cursor
const cursor=document.getElementById('cursor');
const ring=document.getElementById('ring');
document.addEventListener('mousemove',(e)=>{
  cursor.style.left=e.clientX-4+'px';
  cursor.style.top=e.clientY-4+'px';
  ring.style.left=e.clientX-16+'px';
  ring.style.top=e.clientY-16+'px';
});
document.querySelectorAll('a,button').forEach(el=>{
  el.addEventListener('mouseenter',()=>{ring.style.transform='scale(1.8)';ring.style.borderColor='var(--cyan)'});
  el.addEventListener('mouseleave',()=>{ring.style.transform='scale(1)';ring.style.borderColor='rgba(6,182,212,0.5)'});
});

// Scroll reveal
const obs=new IntersectionObserver((entries)=>{
  entries.forEach((e,i)=>{
    if(e.isIntersecting)setTimeout(()=>e.target.classList.add('visible'),i*90);
  });
},{threshold:0.1});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));
</script>
</body>
</html>
