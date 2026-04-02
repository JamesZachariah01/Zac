<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PORTFOLIO — Graphic Designer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;1,9..40,300&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #050507; --surface: #0d0d12; --card: #111118;
    --accent: #a855f7; --accent2: #06b6d4; --accent3: #f59e0b;
    --text: #f0eeff; --muted: #6b6b80; --border: rgba(168,85,247,0.15);
    --glow: rgba(168,85,247,0.4);
  }
  html { scroll-behavior: smooth; }
  body { background: var(--bg); color: var(--text); font-family: 'DM Sans', sans-serif; font-weight: 300; overflow-x: hidden; cursor: none; }
  #cursor { width: 10px; height: 10px; background: var(--accent); border-radius: 50%; position: fixed; top: 0; left: 0; pointer-events: none; z-index: 9999; mix-blend-mode: screen; will-change: transform; }
  #cursor-ring { width: 38px; height: 38px; border: 1px solid rgba(168,85,247,0.6); border-radius: 50%; position: fixed; top: 0; left: 0; pointer-events: none; z-index: 9998; transition: width 0.3s, height 0.3s, border-color 0.3s; will-change: transform; }
  nav { position: fixed; top: 0; width: 100%; z-index: 1000; padding: 22px 48px; display: flex; align-items: center; justify-content: space-between; }
  .nav-logo { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 1.1rem; letter-spacing: 0.15em; color: var(--text); text-decoration: none; }
  .nav-logo span { color: var(--accent); }
  .nav-links { display: flex; gap: 36px; list-style: none; }
  .nav-links a { color: var(--muted); text-decoration: none; font-size: 0.8rem; letter-spacing: 0.12em; text-transform: uppercase; transition: color 0.3s; position: relative; }
  .nav-links a::after { content: ''; position: absolute; bottom: -4px; left: 0; width: 0; height: 1px; background: var(--accent); transition: width 0.3s; }
  .nav-links a:hover { color: var(--text); }
  .nav-links a:hover::after { width: 100%; }
  #hero { min-height: 100vh; display: flex; flex-direction: column; justify-content: center; align-items: flex-start; padding: 0 8vw; position: relative; overflow: hidden; }
  #hero-canvas { position: absolute; inset: 0; width: 100%; height: 100%; z-index: 0; }
  .hero-tag { font-size: 0.72rem; letter-spacing: 0.3em; text-transform: uppercase; color: var(--accent); margin-bottom: 24px; opacity: 0; animation: fadeUp 0.8s 0.3s forwards; position: relative; z-index: 2; display: flex; align-items: center; gap: 12px; }
  .hero-tag::before { content: ''; display: inline-block; width: 32px; height: 1px; background: var(--accent); }
  .hero-name { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(4rem, 10vw, 9rem); line-height: 0.88; letter-spacing: -0.03em; position: relative; z-index: 2; opacity: 0; animation: fadeUp 0.8s 0.5s forwards; }
  .hero-name .outline { -webkit-text-stroke: 1px rgba(168,85,247,0.4); color: transparent; }
  .hero-name .grad { background: linear-gradient(135deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
  .hero-desc { margin-top: 32px; max-width: 440px; color: var(--muted); font-size: 0.95rem; line-height: 1.85; position: relative; z-index: 2; opacity: 0; animation: fadeUp 0.8s 0.7s forwards; }
  .hero-cta { margin-top: 48px; display: flex; gap: 16px; position: relative; z-index: 2; opacity: 0; animation: fadeUp 0.8s 0.9s forwards; }
  .btn-primary { display: inline-flex; align-items: center; gap: 10px; padding: 14px 32px; background: var(--accent); color: #fff; text-decoration: none; font-family: 'Syne', sans-serif; font-weight: 700; font-size: 0.82rem; letter-spacing: 0.1em; text-transform: uppercase; border-radius: 2px; transition: transform 0.3s, box-shadow 0.3s; box-shadow: 0 0 30px rgba(168,85,247,0.4); }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 40px rgba(168,85,247,0.6); }
  .btn-outline { display: inline-flex; align-items: center; gap: 10px; padding: 14px 32px; border: 1px solid var(--border); color: var(--text); text-decoration: none; font-family: 'Syne', sans-serif; font-weight: 600; font-size: 0.82rem; letter-spacing: 0.1em; text-transform: uppercase; border-radius: 2px; transition: border-color 0.3s, background 0.3s; }
  .btn-outline:hover { border-color: var(--accent); background: rgba(168,85,247,0.08); }
  .hero-scroll { position: absolute; bottom: 40px; left: 8vw; z-index: 2; display: flex; align-items: center; gap: 12px; font-size: 0.68rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--muted); opacity: 0; animation: fadeUp 0.8s 1.2s forwards; }
  .scroll-line { width: 1px; height: 60px; background: linear-gradient(to bottom, transparent, var(--accent)); animation: pulse 2s ease-in-out infinite; }
  .hero-stats { position: absolute; right: 8vw; bottom: 40px; z-index: 2; display: flex; gap: 48px; opacity: 0; animation: fadeUp 0.8s 1.1s forwards; }
  .stat-num { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 2rem; background: linear-gradient(135deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
  .stat-label { font-size: 0.68rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--muted); margin-top: 4px; }
  .marquee-section { padding: 18px 0; background: rgba(168,85,247,0.05); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); overflow: hidden; }
  .marquee-track { display: flex; animation: marquee 22s linear infinite; white-space: nowrap; }
  .marquee-item { display: flex; align-items: center; gap: 20px; padding: 0 28px; font-family: 'Syne', sans-serif; font-weight: 700; font-size: 0.72rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--muted); flex-shrink: 0; }
  .dot { width: 4px; height: 4px; border-radius: 50%; background: var(--accent); display: inline-block; }
  #about { padding: 120px 8vw; display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
  .section-label { font-size: 0.68rem; letter-spacing: 0.3em; text-transform: uppercase; color: var(--accent); margin-bottom: 20px; display: flex; align-items: center; gap: 12px; }
  .section-label::before { content: ''; display: inline-block; width: 24px; height: 1px; background: var(--accent); }
  .about-heading { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(2.2rem, 3.5vw, 3.8rem); line-height: 1.05; letter-spacing: -0.02em; margin-bottom: 28px; }
  .about-text { color: var(--muted); line-height: 1.9; margin-bottom: 18px; font-size: 0.92rem; }
  .skills-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 36px; }
  .skill-pill { display: flex; align-items: center; gap: 10px; padding: 11px 16px; background: var(--card); border: 1px solid var(--border); border-radius: 4px; font-size: 0.78rem; letter-spacing: 0.04em; transition: border-color 0.3s, background 0.3s; }
  .skill-pill:hover { border-color: var(--accent); background: rgba(168,85,247,0.06); }
  .about-visual { position: relative; height: 480px; border-radius: 8px; overflow: hidden; border: 1px solid var(--border); }
  #about-canvas { width: 100%; height: 100%; }
  #work { padding: 120px 8vw; }
  .work-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 56px; }
  .section-heading { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(2.5rem, 5vw, 5rem); line-height: 0.92; letter-spacing: -0.03em; }
  .section-heading .num { font-size: 0.85rem; color: var(--accent); vertical-align: super; letter-spacing: 0.1em; font-weight: 600; }
  .projects-grid { display: grid; grid-template-columns: repeat(12, 1fr); gap: 18px; }
  .project-card { background: var(--card); border: 1px solid var(--border); border-radius: 6px; overflow: hidden; position: relative; cursor: none; transition: border-color 0.4s, transform 0.4s; }
  .project-card:hover { border-color: rgba(168,85,247,0.5); transform: translateY(-4px); }
  .project-card.large { grid-column: span 7; }
  .project-card.small { grid-column: span 5; }
  .project-card.medium { grid-column: span 6; }
  .card-visual { height: 300px; position: relative; overflow: hidden; }
  .card-visual canvas { width: 100%; height: 100%; display: block; }
  .card-overlay { position: absolute; inset: 0; background: linear-gradient(to top, rgba(5,5,7,0.9) 0%, transparent 60%); opacity: 0; transition: opacity 0.4s; display: flex; align-items: flex-end; justify-content: flex-end; padding: 20px; }
  .project-card:hover .card-overlay { opacity: 1; }
  .view-btn { display: flex; align-items: center; gap: 8px; padding: 10px 20px; background: var(--accent); color: #fff; font-family: 'Syne', sans-serif; font-weight: 700; font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; border-radius: 2px; text-decoration: none; transform: translateY(10px); transition: transform 0.4s; }
  .project-card:hover .view-btn { transform: translateY(0); }
  .card-info { padding: 22px; }
  .card-category { font-size: 0.62rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--accent); margin-bottom: 8px; }
  .card-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.15rem; margin-bottom: 8px; }
  .card-desc { font-size: 0.8rem; color: var(--muted); line-height: 1.65; }
  #services { padding: 120px 8vw; background: var(--surface); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border); }
  .services-grid { margin-top: 60px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; background: var(--border); border: 1px solid var(--border); border-radius: 8px; overflow: hidden; }
  .service-item { background: var(--surface); padding: 44px 36px; transition: background 0.4s; position: relative; overflow: hidden; }
  .service-item::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 2px; background: linear-gradient(90deg, var(--accent), var(--accent2)); transform: scaleX(0); transform-origin: left; transition: transform 0.4s; }
  .service-item:hover::before { transform: scaleX(1); }
  .service-item:hover { background: rgba(168,85,247,0.04); }
  .service-num { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 2.8rem; color: rgba(168,85,247,0.1); line-height: 1; margin-bottom: 22px; }
  .service-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.1rem; margin-bottom: 14px; }
  .service-desc { color: var(--muted); font-size: 0.82rem; line-height: 1.8; }
  #process { padding: 120px 8vw; }
  .process-step { display: grid; grid-template-columns: 70px 1fr 1fr; gap: 36px; align-items: start; padding: 36px 0; border-bottom: 1px solid var(--border); transition: padding-left 0.4s; }
  .process-step:hover { padding-left: 10px; }
  .step-num { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 2.2rem; color: rgba(168,85,247,0.18); line-height: 1; padding-top: 4px; }
  .step-title { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.2rem; margin-bottom: 12px; transition: color 0.3s; }
  .process-step:hover .step-title { color: var(--accent); }
  .step-desc { color: var(--muted); font-size: 0.82rem; line-height: 1.85; }
  .step-tags { display: flex; flex-wrap: wrap; gap: 8px; align-self: center; }
  .step-tag { padding: 6px 13px; border: 1px solid var(--border); border-radius: 100px; font-size: 0.68rem; letter-spacing: 0.08em; color: var(--muted); }
  #contact { padding: 120px 8vw; background: var(--surface); border-top: 1px solid var(--border); text-align: center; position: relative; overflow: hidden; }
  .contact-bg { position: absolute; inset: 0; background: radial-gradient(ellipse 60% 60% at 50% 100%, rgba(168,85,247,0.1) 0%, transparent 70%); pointer-events: none; }
  .contact-heading { font-family: 'Syne', sans-serif; font-weight: 800; font-size: clamp(3rem, 8vw, 8rem); line-height: 0.88; letter-spacing: -0.04em; position: relative; z-index: 1; }
  .contact-heading .grad { background: linear-gradient(135deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
  .contact-sub { color: var(--muted); margin: 24px auto; max-width: 440px; line-height: 1.85; font-size: 0.92rem; position: relative; z-index: 1; }
  .contact-email { display: inline-flex; align-items: center; gap: 12px; margin-top: 40px; padding: 18px 48px; border: 1px solid var(--accent); color: var(--text); font-family: 'Syne', sans-serif; font-weight: 700; font-size: 0.88rem; letter-spacing: 0.15em; text-transform: uppercase; text-decoration: none; border-radius: 2px; position: relative; z-index: 1; transition: background 0.3s, box-shadow 0.3s; }
  .contact-email:hover { background: rgba(168,85,247,0.12); box-shadow: 0 0 40px rgba(168,85,247,0.3); }
  .socials { display: flex; justify-content: center; gap: 20px; margin-top: 60px; position: relative; z-index: 1; }
  .social-link { display: flex; align-items: center; justify-content: center; width: 42px; height: 42px; border: 1px solid var(--border); border-radius: 50%; color: var(--muted); text-decoration: none; font-size: 0.82rem; transition: border-color 0.3s, color 0.3s, transform 0.3s; }
  .social-link:hover { border-color: var(--accent); color: var(--accent); transform: translateY(-3px); }
  footer { padding: 28px 8vw; display: flex; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); }
  .footer-logo { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 0.88rem; letter-spacing: 0.15em; }
  .footer-copy { font-size: 0.72rem; color: var(--muted); letter-spacing: 0.08em; }
  @keyframes fadeUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }
  @keyframes pulse { 0%,100% { opacity: 0.4; } 50% { opacity: 1; } }
  .reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.8s ease, transform 0.8s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }
  .d1 { transition-delay: 0.1s; } .d2 { transition-delay: 0.2s; } .d3 { transition-delay: 0.3s; } .d4 { transition-delay: 0.4s; }
  @media (max-width: 900px) {
    nav { padding: 18px 24px; }
    .nav-links { display: none; }
    #about { grid-template-columns: 1fr; padding: 80px 6vw; }
    .about-visual { height: 280px; }
    .project-card.large, .project-card.small, .project-card.medium { grid-column: span 12; }
    .services-grid { grid-template-columns: 1fr; }
    .process-step { grid-template-columns: 60px 1fr; }
    .step-tags { display: none; }
    .hero-stats { display: none; }
    footer { flex-direction: column; gap: 10px; text-align: center; }
  }
</style>
</head>
<body>

<div id="cursor"></div>
<div id="cursor-ring"></div>

<nav>
  <a href="#" class="nav-logo">YR<span>.</span></a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#work">Work</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#process">Process</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<section id="hero">
  <canvas id="hero-canvas"></canvas>
  <div class="hero-tag">Available for projects &mdash; 2026</div>
  <h1 class="hero-name">
    <div>YOUR</div>
    <div class="outline">NAME</div>
    <div class="grad">HERE.</div>
  </h1>
  <p class="hero-desc">Graphic designer specializing in 3D art, motion design &amp; brand identity. Crafting visual experiences that feel alive.</p>
  <div class="hero-cta">
    <a href="#work" class="btn-primary">View Work &#8599;</a>
    <a href="#contact" class="btn-outline">Get In Touch</a>
  </div>
  <div class="hero-scroll"><div class="scroll-line"></div>Scroll</div>
  <div class="hero-stats">
    <div class="stat"><div class="stat-num">80+</div><div class="stat-label">Projects</div></div>
    <div class="stat"><div class="stat-num">5yr</div><div class="stat-label">Experience</div></div>
    <div class="stat"><div class="stat-num">40+</div><div class="stat-label">Clients</div></div>
  </div>
</section>

<div class="marquee-section">
  <div class="marquee-track" id="marquee">
    <div class="marquee-item">3D Design <span class="dot"></span></div>
    <div class="marquee-item">Motion Graphics <span class="dot"></span></div>
    <div class="marquee-item">Brand Identity <span class="dot"></span></div>
    <div class="marquee-item">Visual Art <span class="dot"></span></div>
    <div class="marquee-item">UI/UX Design <span class="dot"></span></div>
    <div class="marquee-item">Typography <span class="dot"></span></div>
    <div class="marquee-item">3D Animation <span class="dot"></span></div>
    <div class="marquee-item">Art Direction <span class="dot"></span></div>
    <div class="marquee-item">3D Design <span class="dot"></span></div>
    <div class="marquee-item">Motion Graphics <span class="dot"></span></div>
    <div class="marquee-item">Brand Identity <span class="dot"></span></div>
    <div class="marquee-item">Visual Art <span class="dot"></span></div>
    <div class="marquee-item">UI/UX Design <span class="dot"></span></div>
    <div class="marquee-item">Typography <span class="dot"></span></div>
    <div class="marquee-item">3D Animation <span class="dot"></span></div>
    <div class="marquee-item">Art Direction <span class="dot"></span></div>
  </div>
</div>

<section id="about">
  <div>
    <div class="section-label reveal">About Me</div>
    <h2 class="about-heading reveal d1">Designing at the <span style="color:var(--accent)">intersection</span> of art &amp; tech</h2>
    <p class="about-text reveal d2">I'm a graphic designer with a passion for pushing boundaries through 3D visualization, motion design, and immersive brand experiences. Every pixel is intentional, every animation purposeful.</p>
    <p class="about-text reveal d3">Based in Chennai, working globally &mdash; collaborating with studios, agencies, and startups to create visuals that don't just look good, but feel alive.</p>
    <div class="skills-grid reveal d4">
      <div class="skill-pill">&#10022; 3D Modeling</div>
      <div class="skill-pill">&#9672; Motion Design</div>
      <div class="skill-pill">&#9673; Brand Identity</div>
      <div class="skill-pill">&#9680; Typography</div>
      <div class="skill-pill">&#9643; Blender / C4D</div>
      <div class="skill-pill">&#9900; After Effects</div>
    </div>
  </div>
  <div class="about-visual reveal">
    <canvas id="about-canvas"></canvas>
  </div>
</section>

<section id="work">
  <div class="work-header">
    <div>
      <div class="section-label reveal">Selected Work</div>
      <h2 class="section-heading reveal d1"><span class="num">01 </span>Projects</h2>
    </div>
    <a href="#contact" class="btn-outline reveal">All Work &#8599;</a>
  </div>
  <div class="projects-grid">
    <div class="project-card large reveal">
      <div class="card-visual"><canvas class="proj-canvas" data-theme="purple"></canvas><div class="card-overlay"><a href="#" class="view-btn">View &#8599;</a></div></div>
      <div class="card-info"><div class="card-category">Brand Identity &middot; 2025</div><div class="card-title">Nebula Brand System</div><div class="card-desc">Full brand identity with 3D logo animation and motion system for a tech startup.</div></div>
    </div>
    <div class="project-card small reveal d1">
      <div class="card-visual"><canvas class="proj-canvas" data-theme="cyan"></canvas><div class="card-overlay"><a href="#" class="view-btn">View &#8599;</a></div></div>
      <div class="card-info"><div class="card-category">3D Art &middot; 2025</div><div class="card-title">Morphic Sculptures</div><div class="card-desc">Abstract 3D sculptural series exploring organic form and generative patterns.</div></div>
    </div>
    <div class="project-card medium reveal d1">
      <div class="card-visual"><canvas class="proj-canvas" data-theme="amber"></canvas><div class="card-overlay"><a href="#" class="view-btn">View &#8599;</a></div></div>
      <div class="card-info"><div class="card-category">Motion Design &middot; 2025</div><div class="card-title">Flux Motion System</div><div class="card-desc">Dynamic motion design system with particle-based UI animations.</div></div>
    </div>
    <div class="project-card medium reveal d2">
      <div class="card-visual"><canvas class="proj-canvas" data-theme="green"></canvas><div class="card-overlay"><a href="#" class="view-btn">View &#8599;</a></div></div>
      <div class="card-info"><div class="card-category">UI Design &middot; 2024</div><div class="card-title">Epoch Dashboard</div><div class="card-desc">Data-driven dashboard with 3D data visualization and dark-mode aesthetic.</div></div>
    </div>
  </div>
</section>

<section id="services">
  <div class="section-label reveal">What I Do</div>
  <h2 class="section-heading reveal d1"><span class="num">02 </span>Services</h2>
  <div class="services-grid">
    <div class="service-item reveal"><div class="service-num">01</div><div class="service-title">3D Design &amp; Animation</div><p class="service-desc">Photorealistic 3D renders, product visualization, character design, and animated sequences using Blender and Cinema 4D.</p></div>
    <div class="service-item reveal d1"><div class="service-num">02</div><div class="service-title">Brand Identity</div><p class="service-desc">Complete visual identity systems &mdash; from logo design to motion guidelines, built for modern multi-channel brands.</p></div>
    <div class="service-item reveal d2"><div class="service-num">03</div><div class="service-title">Motion Graphics</div><p class="service-desc">Eye-catching motion pieces for social media, advertising, and digital experiences built to stop the scroll.</p></div>
    <div class="service-item reveal d3"><div class="service-num">04</div><div class="service-title">Art Direction</div><p class="service-desc">Creative vision and art direction for campaigns, editorials, and digital products that need a cohesive aesthetic.</p></div>
    <div class="service-item reveal d4"><div class="service-num">05</div><div class="service-title">UI / UX Design</div><p class="service-desc">Interface design with strong visual craft sensibility. Functional beauty &mdash; products as usable as they are stunning.</p></div>
    <div class="service-item reveal d3"><div class="service-num">06</div><div class="service-title">Print &amp; Editorial</div><p class="service-desc">Magazine layouts, packaging design, posters, and tactile print experiences that bring digital sensibility to the physical world.</p></div>
  </div>
</section>

<section id="process">
  <div class="section-label reveal">How I Work</div>
  <h2 class="section-heading reveal d1"><span class="num">03 </span>Process</h2>
  <div style="margin-top:60px">
    <div class="process-step reveal"><div class="step-num">01</div><div><div class="step-title">Discovery &amp; Brief</div><p class="step-desc">Deep-diving into your brand, goals, and audience. Understanding not just what you want, but what you need.</p></div><div class="step-tags"><span class="step-tag">Research</span><span class="step-tag">Workshops</span><span class="step-tag">Strategy</span></div></div>
    <div class="process-step reveal"><div class="step-num">02</div><div><div class="step-title">Concept &amp; Direction</div><p class="step-desc">Crafting moodboards and conceptual directions. Finding the visual language that is uniquely yours.</p></div><div class="step-tags"><span class="step-tag">Moodboards</span><span class="step-tag">Sketching</span><span class="step-tag">Direction</span></div></div>
    <div class="process-step reveal"><div class="step-num">03</div><div><div class="step-title">Design &amp; Build</div><p class="step-desc">Bringing concepts to life with meticulous attention to craft. 3D, motion, and visual design executed with precision.</p></div><div class="step-tags"><span class="step-tag">Blender</span><span class="step-tag">After Effects</span><span class="step-tag">Figma</span></div></div>
    <div class="process-step reveal"><div class="step-num">04</div><div><div class="step-title">Refine &amp; Deliver</div><p class="step-desc">Iterating based on feedback until everything is perfect. Delivering all assets in formats ready for production.</p></div><div class="step-tags"><span class="step-tag">Revisions</span><span class="step-tag">Handoff</span><span class="step-tag">Guidelines</span></div></div>
  </div>
</section>

<section id="contact">
  <div class="contact-bg"></div>
  <div class="section-label reveal" style="justify-content:center">Let's Create Together</div>
  <h2 class="contact-heading reveal d1"><div>GOT A</div><div class="grad">PROJECT?</div></h2>
  <p class="contact-sub reveal d2">Whether you have a brief ready or just an idea in your head &mdash; let's talk about bringing it to life.</p>
  <div class="reveal d3"><a href="mailto:hello@yourname.com" class="contact-email">&#9993; hello@yourname.com</a></div>
  <div class="socials reveal d4">
    <a href="#" class="social-link" title="Instagram">ig</a>
    <a href="#" class="social-link" title="Behance">be</a>
    <a href="#" class="social-link" title="Dribbble">dr</a>
    <a href="#" class="social-link" title="LinkedIn">in</a>
    <a href="#" class="social-link" title="Twitter/X">&#120143;</a>
  </div>
</section>

<footer>
  <div class="footer-logo">YR<span style="color:var(--accent)">.</span></div>
  <div class="footer-copy">&copy; 2026 Your Name. All rights reserved.</div>
  <div class="footer-copy">Chennai, India</div>
</footer>

<script>
// CURSOR
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursor-ring');
let mx = 0, my = 0, rx = 0, ry = 0;
document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
(function animCursor() {
  cursor.style.transform = `translate(${mx - 5}px,${my - 5}px)`;
  rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;
  ring.style.transform = `translate(${rx - 19}px,${ry - 19}px)`;
  requestAnimationFrame(animCursor);
})();
document.querySelectorAll('a,button,.project-card,.service-item').forEach(el => {
  el.addEventListener('mouseenter', () => { ring.style.width = '58px'; ring.style.height = '58px'; ring.style.borderColor = 'rgba(168,85,247,0.9)'; });
  el.addEventListener('mouseleave', () => { ring.style.width = '38px'; ring.style.height = '38px'; ring.style.borderColor = 'rgba(168,85,247,0.6)'; });
});

// HERO CANVAS
(function() {
  const c = document.getElementById('hero-canvas');
  const ctx = c.getContext('2d');
  let W, H, t = 0;
  const pts = [];
  for (let i = 0; i < 200; i++) pts.push({ x: Math.random()*2000, y: Math.random()*1200, z: Math.random()*1500+100, vx:(Math.random()-.5)*.3, vy:(Math.random()-.5)*.3, vz:-.4-Math.random()*.4, hue: Math.random()<.5?270:190 });
  const orbs = [{x:.75,y:.3,r:220,c:'rgba(168,85,247,0.07)',p:0},{x:.2,y:.6,r:300,c:'rgba(6,182,212,0.05)',p:2},{x:.85,y:.75,r:180,c:'rgba(245,158,11,0.04)',p:4}];
  function resize() { W = c.width = c.offsetWidth; H = c.height = c.offsetHeight; }
  resize(); window.addEventListener('resize', resize);
  (function draw() {
    ctx.clearRect(0,0,W,H); t += .006;
    orbs.forEach(o => {
      const ox = o.x*W + Math.sin(t+o.p)*50, oy = o.y*H + Math.cos(t*.7+o.p)*35;
      const g = ctx.createRadialGradient(ox,oy,0,ox,oy,o.r);
      g.addColorStop(0,o.c); g.addColorStop(1,'transparent');
      ctx.fillStyle = g; ctx.beginPath(); ctx.arc(ox,oy,o.r,0,Math.PI*2); ctx.fill();
    });
    pts.forEach(p => {
      p.x+=p.vx; p.y+=p.vy; p.z+=p.vz;
      if (p.z<1) { p.z=1500; p.x=Math.random()*2000; p.y=Math.random()*1200; }
      const px=(p.x-1000)*(W/p.z)+W/2, py=(p.y-600)*(H/p.z)+H/2;
      const sz=1.5*(1500/p.z), al=Math.min(1,(1500-p.z)/800);
      if (px<-10||px>W+10||py<-10||py>H+10) return;
      ctx.beginPath(); ctx.arc(px,py,Math.max(.2,sz),0,Math.PI*2);
      ctx.fillStyle=`hsla(${p.hue},80%,75%,${al*.7})`; ctx.fill();
    });
    ctx.strokeStyle='rgba(168,85,247,0.035)'; ctx.lineWidth=1;
    for(let x=0;x<W;x+=80){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,H);ctx.stroke();}
    for(let y=0;y<H;y+=80){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(W,y);ctx.stroke();}
    requestAnimationFrame(draw);
  })();
})();

// ABOUT CANVAS (3D rotating dot sphere)
(function() {
  const c = document.getElementById('about-canvas');
  const ctx = c.getContext('2d');
  let W, H, t = 0;
  function resize() { W = c.width = c.offsetWidth; H = c.height = c.offsetHeight; }
  resize();
  const pts = [];
  const N = 1000;
  for (let i=0;i<N;i++) {
    const th = Math.acos(1-2*i/N), ph = Math.PI*(1+Math.sqrt(5))*i;
    pts.push({ x:Math.sin(th)*Math.cos(ph), y:Math.sin(th)*Math.sin(ph), z:Math.cos(th) });
  }
  (function draw() {
    ctx.clearRect(0,0,W,H); t+=.004;
    const cx=W/2, cy=H/2, R=Math.min(W,H)*.38;
    const cosT=Math.cos(t), sinT=Math.sin(t), cosT2=Math.cos(t*.65), sinT2=Math.sin(t*.65);
    const g=ctx.createRadialGradient(cx,cy,0,cx,cy,R*1.4);
    g.addColorStop(0,'rgba(168,85,247,0.07)'); g.addColorStop(.5,'rgba(6,182,212,0.04)'); g.addColorStop(1,'transparent');
    ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
    pts.forEach(p => {
      const x1=p.x*cosT-p.z*sinT, z1=p.x*sinT+p.z*cosT;
      const y2=p.y*cosT2-z1*sinT2, z2=p.y*sinT2+z1*cosT2;
      const persp=2.5/(2.5+z2*.5);
      const px=cx+x1*R*persp, py=cy+y2*R*persp;
      const al=(z2+1)/2, sz=persp*1.6;
      const hue=z2>0?270:190;
      ctx.beginPath(); ctx.arc(px,py,sz,0,Math.PI*2);
      ctx.fillStyle=`hsla(${hue},75%,68%,${al*.85})`; ctx.fill();
    });
    [0,Math.PI/4,Math.PI/2,3*Math.PI/4].forEach((angle,i) => {
      ctx.beginPath(); ctx.strokeStyle=`rgba(168,85,247,${.05+i*.015})`; ctx.lineWidth=.5;
      for(let a=0;a<Math.PI*2;a+=.05) {
        const rx=Math.cos(a)*Math.cos(angle), ry=Math.sin(a), rz=Math.cos(a)*Math.sin(angle);
        const x1=rx*cosT-rz*sinT, z1=rx*sinT+rz*cosT;
        const y2=ry*cosT2-z1*sinT2, z2=ry*sinT2+z1*cosT2;
        const persp=2.5/(2.5+z2*.5);
        const px=cx+x1*R*persp, py2=cy+y2*R*persp;
        a===0?ctx.moveTo(px,py2):ctx.lineTo(px,py2);
      }
      ctx.closePath(); ctx.stroke();
    });
    requestAnimationFrame(draw);
  })();
})();

// PROJECT CANVASES
document.querySelectorAll('.proj-canvas').forEach(c => {
  const ctx = c.getContext('2d');
  const th = c.dataset.theme;
  let t = Math.random()*100, W, H;
  const themes = { purple:{h1:270,h2:300,bg:'20,8,40'}, cyan:{h1:190,h2:220,bg:'8,20,35'}, amber:{h1:35,h2:15,bg:'30,15,5'}, green:{h1:150,h2:170,bg:'5,20,15'} };
  const T = themes[th]||themes.purple;
  function resize() { W=c.width=c.offsetWidth; H=c.height=c.offsetHeight; }
  resize();
  (function draw() {
    ctx.clearRect(0,0,W,H); t+=.01;
    ctx.fillStyle=`rgb(${T.bg})`; ctx.fillRect(0,0,W,H);
    for(let i=0;i<3;i++){
      const ox=W*(.3+.4*Math.sin(t*(.7+i*.3)+i*2)), oy=H*(.3+.4*Math.cos(t*(.5+i*.2)+i));
      const r=Math.min(W,H)*(.3+.1*Math.sin(t+i));
      const g=ctx.createRadialGradient(ox,oy,0,ox,oy,r);
      const hue=i%2===0?T.h1:T.h2;
      g.addColorStop(0,`hsla(${hue},80%,55%,0.4)`); g.addColorStop(1,'transparent');
      ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
    }
    ctx.strokeStyle=`hsla(${T.h1},70%,65%,0.12)`; ctx.lineWidth=1;
    for(let i=0;i<5;i++){
      ctx.beginPath();
      for(let x=0;x<=W;x+=4){
        const y=H/2+Math.sin(x*.01+t+i*.8)*(25+i*12)+Math.cos(x*.007+t*.7)*18;
        x===0?ctx.moveTo(x,y):ctx.lineTo(x,y);
      }
      ctx.stroke();
    }
    for(let i=0;i<18;i++){
      const px=(Math.sin(t*.3+i*2.1)*.5+.5)*W;
      const py=(Math.cos(t*.4+i*1.7)*.5+.5)*H;
      ctx.beginPath(); ctx.arc(px,py,1+Math.sin(t+i)*.5,0,Math.PI*2);
      ctx.fillStyle=`hsla(${T.h1},80%,70%,0.6)`; ctx.fill();
    }
    requestAnimationFrame(draw);
  })();
});

// SCROLL REVEAL
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if(e.isIntersecting){e.target.classList.add('visible');io.unobserve(e.target);} });
}, {threshold:.1});
document.querySelectorAll('.reveal').forEach(el => io.observe(el));

// PARALLAX
window.addEventListener('scroll', () => {
  const sy = window.scrollY;
  document.getElementById('hero-canvas').style.transform = `translateY(${sy*.3}px)`;
});
</script>
</body>
</html>
