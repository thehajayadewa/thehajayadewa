<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thedara Jayadewa — Systems Engineer</title>
  <meta name="description" content="Thedara Jayadewa — Programmer, AI Builder, Full Stack Developer.">
  
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

  <style>
    :root {
      --bg: #050506;
      --panel: #0c0e12;
      --panel-2: #101319;
      --line: rgba(255, 255, 255, 0.08);
      --line-2: rgba(255, 255, 255, 0.14);
      --text: #eef0f4;
      --text-dim: #8b8f9c;
      --text-dim-2: #5b5f6b;
      --blue: #4c7fff;
      --purple: #8b5cf6;
      --cyan: #45e0d0;
      --blue-rgb: 76, 127, 255;
      --purple-rgb: 139, 92, 246;
      --cyan-rgb: 69, 224, 208;
      --font-display: 'Space Grotesk', sans-serif;
      --font-body: 'Inter', sans-serif;
      --font-mono: 'JetBrains Mono', monospace;
      --ease: cubic-bezier(.16, 1, .3, 1);
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    
    body {
      background: var(--bg);
      color: var(--text);
      font-family: var(--font-body);
      overflow-x: hidden;
      cursor: none;
      min-height: 100vh;
    }

    @media (max-width: 900px) { body { cursor: auto; } }
    ::selection { background: rgba(var(--blue-rgb), .35); color: #fff; }
    a { color: inherit; text-decoration: none; }
    button { font-family: inherit; cursor: none; }
    @media (max-width: 900px) { button { cursor: pointer; } }

    .mono { font-family: var(--font-mono); }
    .eyebrow {
      font-family: var(--font-mono);
      font-size: .72rem;
      letter-spacing: .18em;
      text-transform: uppercase;
      color: var(--cyan);
      display: flex;
      align-items: center;
      gap: .6em;
    }
    .eyebrow::before {
      content: '';
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background: var(--cyan);
      box-shadow: 0 0 8px var(--cyan);
      animation: pulse-dot 2s ease-in-out infinite;
    }

    @keyframes pulse-dot { 0%, 100% { opacity: 1; } 50% { opacity: .3; } }

    .section {
      position: relative;
      max-width: 1200px;
      margin: 0 auto;
      padding: 160px 40px;
    }
    @media (max-width: 700px) { .section { padding: 100px 24px; } }

    .section-head { margin-bottom: 70px; }
    .section-title {
      font-family: var(--font-display);
      font-weight: 600;
      font-size: clamp(2.2rem, 5vw, 3.6rem);
      letter-spacing: -.02em;
      line-height: 1.05;
      margin-top: 14px;
    }

    .noise-overlay {
      position: fixed; inset: 0; z-index: 2; pointer-events: none;
      opacity: .035; mix-blend-mode: overlay;
    }
    #bg-canvas { position: fixed; inset: 0; z-index: 0; width: 100%; height: 100%; }
    .aurora { position: fixed; inset: 0; z-index: 1; pointer-events: none; overflow: hidden; }
    .aurora::before, .aurora::after {
      content: ''; position: absolute; width: 60vw; height: 60vw; border-radius: 50%;
      filter: blur(120px); opacity: .18;
    }
    .aurora::before {
      background: radial-gradient(circle, var(--blue), transparent 70%);
      top: -20%; left: -10%;
      animation: drift1 22s ease-in-out infinite;
    }
    .aurora::after {
      background: radial-gradient(circle, var(--purple), transparent 70%);
      bottom: -25%; right: -10%;
      animation: drift2 26s ease-in-out infinite;
    }

    @keyframes drift1 { 0%, 100% { transform: translate(0, 0) scale(1); } 50% { transform: translate(6%, 8%) scale(1.15); } }
    @keyframes drift2 { 0%, 100% { transform: translate(0, 0) scale(1); } 50% { transform: translate(-8%, -6%) scale(1.1); } }

    .grid-overlay {
      position: fixed; inset: 0; z-index: 1; pointer-events: none;
      background-image: 
        linear-gradient(rgba(255, 255, 255, .035) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 255, 255, .035) 1px, transparent 1px);
      background-size: 64px 64px;
      mask-image: radial-gradient(ellipse 80% 60% at 50% 20%, black 20%, transparent 90%);
    }

    #cursor-dot, #cursor-ring {
      position: fixed; top: 0; left: 0; pointer-events: none; z-index: 9999;
      border-radius: 50%; transform: translate(-50%, -50%);
    }
    #cursor-dot { width: 6px; height: 6px; background: var(--cyan); box-shadow: 0 0 10px var(--cyan); }
    #cursor-ring {
      width: 34px; height: 34px; border: 1px solid rgba(var(--cyan-rgb), .5);
      transition: width .25s var(--ease), height .25s var(--ease), border-color .25s;
      backdrop-filter: blur(1px);
    }
    #cursor-ring.hover {
      width: 64px; height: 64px;
      border-color: rgba(var(--blue-rgb), .7);
      background: rgba(var(--blue-rgb), .08);
    }
    @media (max-width: 900px) { #cursor-dot, #cursor-ring { display: none; } }

    #statusbar {
      position: fixed; top: 0; left: 0; right: 0; z-index: 500;
      height: 44px; display: flex; align-items: center; justify-content: space-between;
      padding: 0 22px; font-family: var(--font-mono); font-size: .7rem; letter-spacing: .06em;
      color: var(--text-dim); background: rgba(5, 5, 6, .55);
      backdrop-filter: blur(16px) saturate(140%);
      border-bottom: 1px solid var(--line);
    }
    #statusbar .sb-group { display: flex; align-items: center; gap: 22px; }
    #statusbar .sb-item { display: flex; align-items: center; gap: 8px; white-space: nowrap; }
    #statusbar .sb-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--cyan); box-shadow: 0 0 6px var(--cyan); animation: pulse-dot 2s infinite; }
    #statusbar .sb-brand { color: var(--text); font-weight: 600; letter-spacing: .14em; }
    #statusbar .sb-hide-mobile { display: flex; }
    @media (max-width: 800px) { #statusbar .sb-hide-mobile { display: none; } #statusbar { padding: 0 16px; } }

    #scroll-progress {
      position: fixed; top: 44px; left: 0; height: 2px; z-index: 500;
      background: linear-gradient(90deg, var(--blue), var(--cyan), var(--purple));
      width: 0%; box-shadow: 0 0 12px rgba(var(--cyan-rgb), .6);
    }

    #dock {
      position: fixed; bottom: 26px; left: 50%; transform: translateX(-50%);
      z-index: 500; display: flex; gap: 4px; padding: 8px; border-radius: 18px;
      background: rgba(12, 14, 18, .65); backdrop-filter: blur(20px) saturate(160%);
      border: 1px solid var(--line);
    }
    #dock a {
      font-family: var(--font-mono); font-size: .68rem; letter-spacing: .08em;
      color: var(--text-dim); padding: 9px 14px; border-radius: 12px;
      transition: color .2s, background .2s; text-transform: uppercase;
    }
    #dock a:hover, #dock a.active { color: var(--text); background: rgba(255, 255, 255, .06); }
    @media (max-width: 700px) {
      #dock { max-width: 92vw; overflow-x: auto; justify-content: flex-start; }
      #dock a { padding: 8px 10px; }
    }

    #loader {
      position: fixed; inset: 0; z-index: 10000; background: #050506;
      display: flex; align-items: center; justify-content: center; flex-direction: column;
      transition: opacity .8s var(--ease), visibility .8s;
    }
    #loader.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
    .loader-ring {
      width: 74px; height: 74px; border-radius: 50%;
      border: 1px solid var(--line-2); border-top-color: var(--cyan); border-right-color: var(--blue);
      animation: spin 1.4s linear infinite; margin-bottom: 34px; position: relative;
    }
    .loader-ring::after {
      content: ''; position: absolute; inset: 14px; border-radius: 50%;
      border: 1px solid transparent; border-bottom-color: var(--purple);
      animation: spin 2s linear infinite reverse;
    }
    @keyframes spin { to { transform: rotate(360deg); } }
    #loader-text { font-family: var(--font-mono); font-size: .82rem; letter-spacing: .1em; color: var(--text-dim); height: 20px; }
    #loader-text .accent { color: var(--cyan); }
    #loader-bar-track { width: 220px; height: 2px; background: var(--line); margin-top: 22px; border-radius: 2px; overflow: hidden; }
    #loader-bar { height: 100%; width: 0%; background: linear-gradient(90deg, var(--blue), var(--cyan)); }
    #loader-pct { font-family: var(--font-mono); font-size: .65rem; color: var(--text-dim-2); margin-top: 10px; letter-spacing: .1em; }

    #hero {
      position: relative; min-height: 100vh; display: flex; flex-direction: column;
      justify-content: center; padding: 140px 40px 80px; max-width: 1300px; margin: 0 auto;
    }
    @media (max-width: 700px) { #hero { padding: 120px 22px 60px; } }
    .hero-name {
      font-family: var(--font-display); font-weight: 700;
      font-size: clamp(3.2rem, 11vw, 8.4rem); line-height: .94; letter-spacing: -.03em; text-transform: uppercase;
    }
    .hero-name span { display: block; }
    .hero-name .grad {
      background: linear-gradient(100deg, #fff 20%, var(--blue) 55%, var(--cyan) 75%, var(--purple) 100%);
      -webkit-background-clip: text; background-clip: text; color: transparent;
    }
    #role-cycle { font-family: var(--font-mono); font-size: clamp(.95rem, 2vw, 1.2rem); color: var(--text-dim); margin-top: 28px; height: 1.6em; letter-spacing: .02em; }
    #role-cycle .caret { color: var(--cyan); }
    .hero-sub { max-width: 520px; margin-top: 26px; color: var(--text-dim); font-size: 1.02rem; line-height: 1.6; }
    .hero-actions { display: flex; gap: 14px; margin-top: 44px; flex-wrap: wrap; }
    .btn {
      font-family: var(--font-mono); font-size: .78rem; letter-spacing: .06em;
      padding: 15px 26px; border-radius: 12px; text-transform: uppercase;
      display: inline-flex; align-items: center; gap: 10px;
      transition: transform .3s var(--ease), box-shadow .3s var(--ease), border-color .3s;
      border: 1px solid var(--line-2);
    }
    .btn-primary { background: linear-gradient(135deg, var(--blue), var(--purple)); color: #fff; border: none; }
    .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(var(--blue-rgb), .35); }
    .btn-ghost { color: var(--text); background: rgba(255, 255, 255, .03); }
    .btn-ghost:hover { border-color: var(--cyan); color: var(--cyan); transform: translateY(-2px); }

    .about-lines { max-width: 840px; }
    .about-line { font-family: var(--font-display); font-weight: 500; font-size: clamp(1.5rem, 3.6vw, 2.6rem); line-height: 1.25; color: var(--text-dim-2); letter-spacing: -.01em; padding: .15em 0; }
    .about-line b { color: var(--text); font-weight: 600; }
    .about-line .glow { background: linear-gradient(100deg, var(--blue), var(--cyan)); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .about-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; margin-top: 80px; background: var(--line); border: 1px solid var(--line); border-radius: 16px; overflow: hidden; }
    @media (max-width: 700px) { .about-grid { grid-template-columns: 1fr; } }
    .about-cell { background: var(--panel); padding: 34px 28px; }
    .about-cell .num { font-family: var(--font-mono); color: var(--cyan); font-size: .75rem; letter-spacing: .1em; }
    .about-cell h4 { font-family: var(--font-display); margin-top: 14px; font-size: 1.15rem; }
    .about-cell p { margin-top: 10px; color: var(--text-dim); font-size: .9rem; line-height: 1.6; }

    .skills-wrap { display: flex; flex-direction: column; gap: 60px; }
    .skill-group-head { display: flex; align-items: baseline; gap: 16px; margin-bottom: 24px; }
    .skill-group-head h3 { font-family: var(--font-display); font-size: 1.3rem; font-weight: 600; }
    .skill-group-head span { font-family: var(--font-mono); font-size: .7rem; color: var(--text-dim-2); }
    .skill-cards { display: flex; flex-wrap: wrap; gap: 12px; }
    .skill-card {
      position: relative; padding: 14px 20px; border-radius: 12px;
      background: rgba(255, 255, 255, .03); border: 1px solid var(--line);
      font-family: var(--font-mono); font-size: .82rem; color: var(--text-dim);
      transition: transform .25s var(--ease), border-color .25s, color .25s, background .25s;
    }
    .skill-card:hover { color: var(--text); border-color: rgba(var(--cyan-rgb), .5); background: rgba(var(--cyan-rgb), .06); }

    .project-list { display: flex; flex-direction: column; gap: 24px; }
    .project-card {
      position: relative; border-radius: 20px; border: 1px solid var(--line);
      background: linear-gradient(160deg, var(--panel), var(--panel-2)); padding: 44px; overflow: hidden;
      transition: border-color .35s, transform .35s var(--ease);
    }
    .project-card:hover { border-color: rgba(var(--blue-rgb), .4); transform: translateY(-4px); }
    .project-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 20px; flex-wrap: wrap; }
    .project-tag { font-family: var(--font-mono); font-size: .68rem; letter-spacing: .14em; color: var(--purple); text-transform: uppercase; }
    .project-status {
      font-family: var(--font-mono); font-size: .65rem; color: var(--cyan);
      border: 1px solid rgba(var(--cyan-rgb), .35); padding: 4px 10px; border-radius: 20px;
      display: flex; align-items: center; gap: 6px;
    }
    .project-status::before { content: ''; width: 5px; height: 5px; border-radius: 50%; background: var(--cyan); }
    .project-title { font-family: var(--font-display); font-weight: 600; font-size: clamp(1.5rem, 3vw, 2.1rem); margin-top: 16px; }
    .project-desc { color: var(--text-dim); margin-top: 14px; max-width: 640px; line-height: 1.65; font-size: .95rem; }
    .project-features { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 22px; }
    .project-features span { font-family: var(--font-mono); font-size: .7rem; color: var(--text-dim); border: 1px solid var(--line); padding: 6px 12px; border-radius: 20px; }
    .project-stack { display: flex; gap: 10px; margin-top: 26px; flex-wrap: wrap; }
    .project-stack span { font-family: var(--font-mono); font-size: .68rem; color: var(--blue); }
    .project-links { display: flex; gap: 16px; margin-top: 26px; }
    .project-links a { font-family: var(--font-mono); font-size: .72rem; color: var(--text-dim); border-bottom: 1px solid var(--line-2); padding-bottom: 2px; transition: color .2s, border-color .2s; }
    .project-links a:hover { color: var(--cyan); border-color: var(--cyan); }

    .lab-canvas-wrap {
      position: relative; height: 520px; border-radius: 20px; overflow: hidden;
      border: 1px solid var(--line); background: radial-gradient(ellipse at 50% 50%, rgba(var(--purple-rgb), .08), transparent 70%), var(--panel);
      margin-top: 50px;
    }
    @media (max-width: 700px) { .lab-canvas-wrap { height: 380px; } }
    #neural-canvas { width: 100%; height: 100%; display: block; }
    .lab-readout {
      position: absolute; top: 20px; left: 20px; font-family: var(--font-mono); font-size: .68rem; color: var(--text-dim);
      line-height: 1.8; background: rgba(5, 5, 6, .4); padding: 12px 16px; border-radius: 10px; border: 1px solid var(--line);
    }
    .lab-readout .k { color: var(--cyan); }

    .cyber-panel { margin-top: 50px; border-radius: 20px; border: 1px solid var(--line); background: var(--panel); overflow: hidden; }
    .cyber-top { display: flex; justify-content: space-between; align-items: center; padding: 16px 22px; border-bottom: 1px solid var(--line); font-family: var(--font-mono); font-size: .68rem; color: var(--text-dim); }
    .cyber-dots { display: flex; gap: 6px; }
    .cyber-dots span { width: 9px; height: 9px; border-radius: 50%; background: var(--line-2); }
    .cyber-body { display: grid; grid-template-columns: 1.3fr 1fr; min-height: 340px; }
    @media (max-width: 800px) { .cyber-body { grid-template-columns: 1fr; } }
    #radar-canvas { width: 100%; height: 100%; display: block; border-right: 1px solid var(--line); }
    @media (max-width: 800px) { #radar-canvas { border-right: none; border-bottom: 1px solid var(--line); height: 280px; } }
    .cyber-terminal { padding: 22px; font-family: var(--font-mono); font-size: .78rem; color: var(--cyan); line-height: 1.9; overflow: hidden; }
    .cyber-terminal .dim { color: var(--text-dim-2); }

    .timeline { position: relative; margin-top: 50px; padding-left: 34px; }
    .timeline::before { content: ''; position: absolute; left: 5px; top: 6px; bottom: 6px; width: 1px; background: linear-gradient(var(--blue), var(--purple), var(--cyan)); }
    .tl-item { position: relative; padding-bottom: 56px; }
    .tl-item:last-child { padding-bottom: 0; }
    .tl-item::before {
      content: ''; position: absolute; left: -34px; top: 4px; width: 11px; height: 11px; border-radius: 50%;
      background: var(--bg); border: 2px solid var(--cyan); box-shadow: 0 0 10px rgba(var(--cyan-rgb), .6);
    }
    .
