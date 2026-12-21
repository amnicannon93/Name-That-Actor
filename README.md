<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Movie Chat</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0e0b14;
      --bg-soft: #17121f;
      --card: rgba(255, 255, 255, 0.05);
      --border: rgba(255, 255, 255, 0.10);
      --text: #f4f1f8;
      --muted: #b4adc2;
      --gold: #f5c451;
      --rose: #e8567a;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }

    #poly-ai-chat,
    [aria-label="PolyAI Chat Widget"] {
      position: fixed !important;
      right: 20px !important;
      bottom: 20px !important;
      left: auto !important;
      top: auto !important;
      z-index: 9999 !important;
    }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
      color: var(--text);
      background:
        radial-gradient(900px 500px at 15% -10%, rgba(232, 86, 122, 0.22), transparent 60%),
        radial-gradient(800px 500px at 90% 0%, rgba(245, 196, 81, 0.14), transparent 60%),
        var(--bg);
      min-height: 100vh;
      line-height: 1.6;
    }
    .wrap { max-width: 980px; margin: 0 auto; padding: 0 24px; }

    header.hero { text-align: center; padding: 88px 0 56px; }
    .badge {
      display: inline-block;
      padding: 6px 16px;
      border: 1px solid rgba(245, 196, 81, 0.4);
      border-radius: 999px;
      color: var(--gold);
      font-size: 0.78rem;
      font-weight: 600;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      background: rgba(245, 196, 81, 0.08);
    }
    h1 {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: clamp(2.8rem, 8vw, 5.2rem);
      line-height: 1.05;
      margin: 22px 0 18px;
      background: linear-gradient(120deg, #fff 20%, var(--gold) 60%, var(--rose));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .lead {
      max-width: 620px;
      margin: 0 auto;
      font-size: 1.15rem;
      color: var(--muted);
    }
    .cta {
      display: inline-block;
      margin-top: 32px;
      padding: 14px 30px;
      border-radius: 999px;
      background: linear-gradient(120deg, var(--gold), #f0a63a);
      color: #1a1205;
      font-weight: 600;
      text-decoration: none;
      box-shadow: 0 10px 30px rgba(245, 196, 81, 0.25);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .cta:hover { transform: translateY(-2px); box-shadow: 0 14px 36px rgba(245, 196, 81, 0.35); }

    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 24px 0 56px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 30px 26px;
      backdrop-filter: blur(6px);
      transition: transform 0.25s ease, border-color 0.25s ease;
    }
    .card:hover { transform: translateY(-5px); border-color: rgba(245, 196, 81, 0.45); }
    .icon {
      width: 54px; height: 54px;
      display: grid; place-items: center;
      font-size: 1.6rem;
      border-radius: 14px;
      background: linear-gradient(135deg, rgba(232, 86, 122, 0.25), rgba(245, 196, 81, 0.2));
      margin-bottom: 18px;
    }
    .card h3 { font-size: 1.2rem; margin-bottom: 8px; }
    .card p { color: var(--muted); font-size: 0.97rem; }

    .try {
      background: var(--bg-soft);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 40px 32px;
      text-align: center;
    }
    .try h2 {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: 1.9rem;
      margin-bottom: 6px;
    }
    .try > p { color: var(--muted); margin-bottom: 24px; }
    .chips { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; }
    .chip {
      padding: 10px 18px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.04);
      font-size: 0.95rem;
      font-style: italic;
    }

    .steps {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
      padding: 56px 0;
      counter-reset: step;
    }
    .step { position: relative; padding-top: 52px; }
    .step::before {
      counter-increment: step;
      content: counter(step);
      position: absolute; top: 0; left: 0;
      width: 38px; height: 38px;
      display: grid; place-items: center;
      border-radius: 50%;
      background: var(--rose);
      font-weight: 700;
    }
    .step h4 { margin-bottom: 4px; }
    .step p { color: var(--muted); font-size: 0.95rem; }

    footer { text-align: center; padding: 32px 0 56px; color: var(--muted); font-size: 0.85rem; }

    @media (prefers-reduced-motion: reduce) {
      * { transition: none !important; scroll-behavior: auto !important; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header class="hero">
      <span class="badge">Now Showing</span>
      <h1>Movie Chat</h1>
      <p class="lead">Watching something right now? Ask away. Find out who that actor is, what the character's name is, or dig up a fun fact about the show or movie on your screen.</p>
      <a class="cta" href="#chat-help">See how it works</a>
    </header>

    <section class="features" aria-label="What you can ask">
      <article class="card">
        <div class="icon" aria-hidden="true">🎭</div>
        <h3>Actor Names</h3>
        <p>Can't place that face? Ask who plays a role and what else they've been in.</p>
      </article>
      <article class="card">
        <div class="icon" aria-hidden="true">🎬</div>
        <h3>Character Names</h3>
        <p>Lost track of who's who? Get quick reminders of characters and how they connect.</p>
      </article>
      <article class="card">
        <div class="icon" aria-hidden="true">✨</div>
        <h3>Fun Facts</h3>
        <p>Behind-the-scenes trivia, filming locations, and little details you might have missed.</p>
      </article>
    </section>

    <section class="try" id="chat-help">
      <h2>Try asking…</h2>
      <p>Just type your question in the chat. Here are a few ideas.</p>
      <div class="chips">
        <span class="chip">“Who plays the detective in this show?”</span>
        <span class="chip">“What's the name of the character in the red coat?”</span>
        <span class="chip">“Any fun facts about this movie?”</span>
        <span class="chip">“Where was this filmed?”</span>
      </div>
    </section>

    <section class="steps" aria-label="How it works">
      <div class="step"><h4>Start your show</h4><p>Press play on your favorite movie or series.</p></div>
      <div class="step"><h4>Open the chat</h4><p>Use the chat window on this page whenever a question pops up.</p></div>
      <div class="step"><h4>Ask and enjoy</h4><p>Get your answer and get right back to the story.</p></div>
    </section>

    <footer>Tip: mention the title of what you're watching for the best answers.</footer>
  </div>

  <script src="https://messaging.us-1.poly.ai/widget/Z29UxC0HfFnz3oGi5PvX7Pc0b5uf50f_8PKnf90NmWE.js"></script>
</body>
</html>
