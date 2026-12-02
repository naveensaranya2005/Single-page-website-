<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0b1220">
  <meta name="description" content="Rudratic Technologies — practical technology and digital solutions for growing businesses.">
  <title>Rudratic Technologies | Technology for what’s next</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #0b1220;
      --surface: #111b2d;
      --text: #f4f7fb;
      --muted: #a7b3c6;
      --accent: #70e1c1;
      --accent-dark: #133e3c;
      --line: rgba(255,255,255,.12);
      --max: 1120px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; }
    .wrap { width: min(var(--max), calc(100% - 40px)); margin-inline: auto; }
    .header { border-bottom: 1px solid var(--line); }
    .nav { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
    .brand { display: inline-flex; align-items: center; gap: 11px; text-decoration: none; font-weight: 750; letter-spacing: -.03em; }
    .brand-mark { width: 35px; height: 35px; display: grid; place-items: center; border-radius: 11px; color: var(--bg); background: var(--accent); font-size: 19px; font-weight: 900; }
    .nav-links { display: flex; align-items: center; gap: 29px; }
    .nav-links a { color: var(--muted); text-decoration: none; font-size: .94rem; }
    .nav-links a:hover, .nav-links a:focus-visible { color: var(--accent); }
    .button { min-height: 46px; display: inline-flex; justify-content: center; align-items: center; gap: 9px; padding: 0 19px; border: 1px solid var(--accent); border-radius: 8px; background: var(--accent); color: #071510; font-weight: 750; text-decoration: none; transition: transform .18s ease, background .18s ease; }
    .button:hover { transform: translateY(-2px); background: #8aefd4; }
    .button-outline { background: transparent; color: var(--text); border-color: var(--line); }
    .button-outline:hover { background: rgba(255,255,255,.06); }
    .hero { position: relative; overflow: hidden; padding: 108px 0 100px; }
    .hero::after { content: ""; position: absolute; z-index: -1; width: 520px; height: 520px; right: -120px; top: -170px; border-radius: 50%; background: radial-gradient(circle, rgba(112,225,193,.16), transparent 68%); }
    .eyebrow { display: inline-flex; align-items: center; gap: 9px; color: var(--accent); font-size: .8rem; font-weight: 800; letter-spacing: .15em; text-transform: uppercase; }
    .eyebrow::before { content: ""; width: 22px; height: 1px; background: currentColor; }
    h1 { max-width: 800px; margin: 21px 0 20px; font-size: clamp(2.8rem, 7vw, 5.55rem); line-height: 1.03; letter-spacing: -.065em; }
    h1 span { color: var(--accent); }
    .hero-copy { max-width: 610px; margin: 0; color: var(--muted); font-size: clamp(1.05rem, 2vw, 1.2rem); }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 13px; margin-top: 32px; }
    .trust-line { margin-top: 65px; padding-top: 22px; border-top: 1px solid var(--line); color: #8290a6; font-size: .85rem; }
    section { padding: 88px 0; }
    .section-heading { max-width: 690px; margin-bottom: 37px; }
    h2 { margin: 12px 0; font-size: clamp(2rem, 4vw, 3.2rem); line-height: 1.12; letter-spacing: -.045em; }
    .section-heading p, .about-copy { color: var(--muted); }
    .cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
    .card { min-height: 240px; padding: 27px; border: 1px solid var(--line); border-radius: 13px; background: var(--surface); }
    .card-icon { width: 44px; height: 44px; display: grid; place-items: center; margin-bottom: 24px; border-radius: 12px; background: var(--accent-dark); color: var(--accent); font-size: 1.2rem; }
    .card h3 { margin: 0 0 9px; font-size: 1.15rem; }
    .card p { margin: 0; color: var(--muted); font-size: .95rem; }
    .about { background: #0e1727; }
    .about-grid { display: grid; grid-template-columns: .8fr 1.2fr; gap: 70px; align-items: start; }
    .about-copy { margin: 0; font-size: 1.08rem; }
    .values { display: grid; gap: 15px; margin-top: 23px; }
    .value { display: flex; gap: 12px; align-items: flex-start; }
    .check { color: var(--accent); font-weight: 900; }
    .contact-box { display: flex; align-items: center; justify-content: space-between; gap: 30px; padding: 38px; border: 1px solid rgba(112,225,193,.28); border-radius: 16px; background: linear-gradient(120deg, rgba(112,225,193,.1), rgba(17,27,45,.8) 55%); }
    .contact-box h2 { margin: 0 0 10px; }
    .contact-box p { max-width: 550px; margin: 0; color: var(--muted); }
    footer { padding: 25px 0; border-top: 1px solid var(--line); color: #8290a6; font-size: .88rem; }
    .footer-inner { display: flex; justify-content: space-between; align-items: center; gap: 20px; }
    :focus-visible { outline: 3px solid var(--accent); outline-offset: 4px; }
    @media (max-width: 760px) {
      .nav { min-height: 68px; }
      .nav-links { gap: 15px; }
      .nav-links a:not(.button) { display: none; }
      .hero { padding: 78px 0 68px; }
      .trust-line { margin-top: 48px; }
      section { padding: 65px 0; }
      .cards { grid-template-columns: 1fr; }
      .card { min-height: auto; }
      .about-grid { grid-template-columns: 1fr; gap: 16px; }
      .contact-box { align-items: flex-start; flex-direction: column; padding: 27px; }
    }
    @media (prefers-reduced-motion: reduce) { html { scroll-behavior: auto; } *, *::before, *::after { transition-duration: .01ms !important; } }
  </style>
</head>
<body>
  <header class="header">
    <nav class="nav wrap" aria-label="Main navigation">
      <a class="brand" href="#home" aria-label="Rudratic Technologies home">
        <span class="brand-mark" aria-hidden="true">R</span>
        <span>Rudratic Technologies</span>
      </a>
      <div class="nav-links">
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a class="button" href="#contact">Let’s talk <span aria-hidden="true">→</span></a>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero wrap" id="home">
      <div class="eyebrow">A technology partner for your next step</div>
      <h1>Technology for<br><span>what’s next.</span></h1>
      <p class="hero-copy">Rudratic Technologies helps businesses explore practical digital solutions, make confident technology decisions, and move forward with clarity.</p>
      <div class="hero-actions">
        <a class="button" href="#contact">Start a conversation <span aria-hidden="true">→</span></a>
        <a class="button button-outline" href="#services">Explore what we do</a>
      </div>
      <div class="trust-line">Thoughtful solutions. Clear communication. A focus on your goals.</div>
    </section>

    <section id="services">
      <div class="wrap">
        <div class="section-heading">
          <div class="eyebrow">How we can help</div>
          <h2>Technology should make progress easier.</h2>
          <p>Every business is different. We work with you to understand the challenge and find a solution that fits.</p>
        </div>
        <div class="cards">
          <article class="card">
            <div class="card-icon" aria-hidden="true">✳</div>
            <h3>Digital solutions</h3>
            <p>Plan and build useful digital experiences that support the way your business works.</p>
          </article>
          <article class="card">
            <div class="card-icon" aria-hidden="true">⌘</div>
            <h3>Technology consulting</h3>
            <p>Get a clearer view of your options, priorities, and next steps for a technology project.</p>
          </article>
          <article class="card">
            <div class="card-icon" aria-hidden="true">◇</div>
            <h3>Security-minded thinking</h3>
            <p>Bring security considerations into technology conversations from the beginning.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <div class="about-grid wrap">
        <div>
          <div class="eyebrow">About Rudratic</div>
          <h2>Built around your business.</h2>
        </div>
        <div>
          <p class="about-copy">We believe good technology starts with listening. Rudratic Technologies is here to help turn business needs into clear, considered technology choices—without making the process more complicated than it needs to be.</p>
          <div class="values">
            <div class="value"><span class="check" aria-hidden="true">✓</span><span>Start with your goals and the people behind them.</span></div>
            <div class="value"><span class="check" aria-hidden="true">✓</span><span>Explain options in plain, straightforward language.</span></div>
            <div class="value"><span class="check" aria-hidden="true">✓</span><span>Focus on practical steps that move work forward.</span></div>
          </div>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="contact-box wrap">
        <div>
          <div class="eyebrow">Your next step</div>
          <h2>Let’s talk about what you need.</h2>
          <p>Have a project or a question? Get in touch and tell us a little about what you’re looking to achieve.</p>
        </div>
        <a class="button" href="mailto:hello@example.com">Email us <span aria-hidden="true">→</span></a>
      </div>
    </section>
  </main>

  <footer>
    <div class="footer-inner wrap">
      <span>© <span id="year">2026</span> Rudratic Technologies</span>
      <span>Technology for what’s next.</span>
    </div>
  </footer>
</body>
</html>
