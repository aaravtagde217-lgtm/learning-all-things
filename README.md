<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>First Income Roadmap</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,700;1,300&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #111118;
    --border: #1e1e2e;
    --accent1: #f5c842;
    --accent2: #ff6b35;
    --accent3: #4fc3f7;
    --accent4: #a78bfa;
    --text: #e8e8f0;
    --muted: #6b6b80;
    --phase1: #f5c842;
    --phase2: #ff6b35;
    --phase3: #4fc3f7;
    --phase4: #a78bfa;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Background grid */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(245,200,66,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(245,200,66,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
    pointer-events: none;
    z-index: 0;
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1100px;
    margin: 0 auto;
    padding: 40px 20px 80px;
  }

  /* HEADER */
  header {
    text-align: center;
    margin-bottom: 64px;
    animation: fadeDown 0.8s ease both;
  }

  .eyebrow {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 4px;
    color: var(--accent1);
    text-transform: uppercase;
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
  }

  .eyebrow::before, .eyebrow::after {
    content: '';
    width: 40px;
    height: 1px;
    background: var(--accent1);
    opacity: 0.5;
  }

  h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(52px, 10vw, 96px);
    line-height: 0.9;
    letter-spacing: 2px;
    color: #fff;
  }

  h1 span {
    color: var(--accent1);
  }

  .subtitle {
    margin-top: 20px;
    color: var(--muted);
    font-size: 15px;
    font-weight: 300;
    max-width: 500px;
    margin-inline: auto;
    line-height: 1.6;
  }

  /* PHASES */
  .phases-bar {
    display: flex;
    gap: 8px;
    margin-bottom: 48px;
    animation: fadeUp 0.8s 0.2s ease both;
    flex-wrap: wrap;
  }

  .phase-pill {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    border-radius: 4px;
    background: var(--surface);
    border: 1px solid var(--border);
    cursor: pointer;
    transition: all 0.2s;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 0.5px;
    flex: 1;
    min-width: 140px;
    justify-content: center;
  }

  .phase-pill:hover { border-color: var(--pill-color); }
  .phase-pill.active {
    background: color-mix(in srgb, var(--pill-color) 12%, transparent);
    border-color: var(--pill-color);
    color: var(--pill-color);
  }

  .phase-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--pill-color);
  }

  /* SECTION */
  .section {
    margin-bottom: 20px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: var(--surface);
    overflow: hidden;
    animation: fadeUp 0.5s ease both;
    transition: border-color 0.2s;
  }

  .section:hover { border-color: #2e2e42; }

  .section-header {
    display: flex;
    align-items: center;
    padding: 20px 24px;
    cursor: pointer;
    gap: 16px;
    user-select: none;
  }

  .section-number {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--muted);
    min-width: 28px;
  }

  .section-icon {
    font-size: 22px;
    min-width: 32px;
    text-align: center;
  }

  .section-meta { flex: 1; }

  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 22px;
    letter-spacing: 1px;
    color: #fff;
  }

  .section-desc {
    font-size: 12px;
    color: var(--muted);
    font-weight: 300;
    margin-top: 2px;
  }

  .section-badge {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    padding: 4px 10px;
    border-radius: 3px;
    border: 1px solid;
    white-space: nowrap;
  }

  .chevron {
    color: var(--muted);
    font-size: 14px;
    transition: transform 0.3s;
    margin-left: 8px;
  }

  .section.open .chevron { transform: rotate(180deg); }

  .section-body {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s ease;
  }

  .section.open .section-body {
    max-height: 2000px;
  }

  .section-inner {
    padding: 0 24px 24px;
    border-top: 1px solid var(--border);
  }

  /* STEPS */
  .steps {
    display: grid;
    gap: 12px;
    margin-top: 20px;
  }

  .step {
    display: flex;
    gap: 14px;
    align-items: flex-start;
    padding: 14px 16px;
    border-radius: 6px;
    background: rgba(255,255,255,0.02);
    border: 1px solid transparent;
    transition: all 0.2s;
    cursor: pointer;
  }

  .step:hover {
    background: rgba(255,255,255,0.04);
    border-color: var(--step-color, var(--border));
  }

  .step.done {
    opacity: 0.5;
    text-decoration: line-through;
    text-decoration-color: var(--muted);
  }

  .step-check {
    width: 20px; height: 20px;
    border-radius: 50%;
    border: 1.5px solid var(--step-color, var(--muted));
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
    font-size: 10px;
    color: var(--step-color);
    transition: all 0.2s;
  }

  .step.done .step-check {
    background: var(--step-color);
    border-color: var(--step-color);
    color: #000;
  }

  .step-content { flex: 1; }

  .step-title {
    font-weight: 500;
    font-size: 14px;
    color: var(--text);
    line-height: 1.4;
  }

  .step-detail {
    font-size: 12px;
    color: var(--muted);
    margin-top: 4px;
    line-height: 1.5;
    font-weight: 300;
  }

  .step-tag {
    display: inline-block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    padding: 2px 7px;
    border-radius: 2px;
    margin-top: 6px;
    background: rgba(255,255,255,0.05);
    color: var(--muted);
    letter-spacing: 0.5px;
  }

  /* RESOURCES */
  .resources {
    margin-top: 16px;
    padding-top: 16px;
    border-top: 1px solid var(--border);
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .res-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    letter-spacing: 1px;
    width: 100%;
    margin-bottom: 4px;
  }

  .resource {
    font-size: 11px;
    padding: 5px 12px;
    border-radius: 3px;
    background: rgba(255,255,255,0.03);
    border: 1px solid var(--border);
    color: var(--muted);
  }

  /* PROGRESS BAR */
  .progress-wrap {
    margin-top: 20px;
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    height: 4px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    border-radius: 20px;
    background: var(--section-color);
    transition: width 0.4s ease;
  }

  /* TIMELINE LEGEND */
  .timeline-note {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--muted);
    margin-top: 8px;
    letter-spacing: 0.5px;
  }

  /* MASTER PROGRESS */
  .master-progress {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 20px 24px;
    margin-bottom: 32px;
    animation: fadeUp 0.8s 0.3s ease both;
    display: flex;
    align-items: center;
    gap: 20px;
  }

  .master-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    color: var(--accent1);
    line-height: 1;
    min-width: 80px;
  }

  .master-right { flex: 1; }

  .master-label {
    font-size: 11px;
    color: var(--muted);
    letter-spacing: 2px;
    font-family: 'JetBrains Mono', monospace;
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  .master-bar {
    height: 6px;
    background: rgba(255,255,255,0.05);
    border-radius: 20px;
    overflow: hidden;
  }

  .master-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent1), var(--accent2));
    border-radius: 20px;
    transition: width 0.5s ease;
  }

  .master-text {
    font-size: 12px;
    color: var(--muted);
    margin-top: 6px;
    font-weight: 300;
  }

  /* PHASE FILTER ACTIVE */
  .section[data-phase="1"] { animation-delay: 0.1s; }
  .section[data-phase="2"] { animation-delay: 0.15s; }
  .section[data-phase="3"] { animation-delay: 0.2s; }
  .section[data-phase="4"] { animation-delay: 0.25s; }

  .section.hidden { display: none; }

  /* ANIMATIONS */
  @keyframes fadeDown {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* MOBILE */
  @media (max-width: 600px) {
    .master-progress { flex-direction: column; align-items: flex-start; gap: 10px; }
    .phase-pill { font-size: 11px; padding: 7px 10px; }
    .section-header { padding: 16px; }
    .section-inner { padding: 0 16px 20px; }
  }
</style>
</head>
<body>
<div class="container">

  <header>
    <div class="eyebrow">Aarav's Master Plan</div>
    <h1>FIRST<br><span>INCOME</span><br>ROADMAP</h1>
    <p class="subtitle">A complete step-by-step guide across 10 skill domains. Click any topic to expand. Check off steps as you complete them.</p>
  </header>

  <!-- MASTER PROGRESS -->
  <div class="master-progress">
    <div class="master-num" id="masterPct">0%</div>
    <div class="master-right">
      <div class="master-label">Overall Progress</div>
      <div class="master-bar"><div class="master-fill" id="masterFill" style="width:0%"></div></div>
      <div class="master-text" id="masterText">0 of 60 steps completed</div>
    </div>
  </div>

  <!-- PHASE FILTER -->
  <div class="phases-bar">
    <div class="phase-pill active" style="--pill-color: #e8e8f0" data-filter="all">
      <div class="phase-dot" style="background:#e8e8f0"></div> All Phases
    </div>
    <div class="phase-pill" style="--pill-color: var(--phase1)" data-filter="1">
      <div class="phase-dot" style="background:var(--phase1)"></div> Phase 1 · Foundation
    </div>
    <div class="phase-pill" style="--pill-color: var(--phase2)" data-filter="2">
      <div class="phase-dot" style="background:var(--phase2)"></div> Phase 2 · Skills
    </div>
    <div class="phase-pill" style="--pill-color: var(--phase3)" data-filter="3">
      <div class="phase-dot" style="background:var(--phase3)"></div> Phase 3 · Income
    </div>
    <div class="phase-pill" style="--pill-color: var(--phase4)" data-filter="4">
      <div class="phase-dot" style="background:var(--phase4)"></div> Phase 4 · Scale
    </div>
  </div>

  <!-- SECTIONS -->
  <div id="sections-container"></div>

</div>

<script>
const SECTIONS = [
  {
    id: 's1',
    phase: 1,
    icon: '🧠',
    title: 'Psychology of Money',
    desc: 'Build the right mindset before anything else',
    badge: 'WEEK 1–2',
    color: '#f5c842',
    steps: [
      { title: 'Understand the difference between scarcity & abundance mindset', detail: 'Your beliefs about money directly shape your financial outcomes. Start here.' },
      { title: 'Read "The Psychology of Money" by Morgan Housel', detail: 'Core lessons: wealth is what you don\'t spend, time is your biggest asset, luck matters.' },
      { title: 'Audit your money beliefs from childhood', detail: 'Write down 5 beliefs you grew up with about money. Challenge each one.' },
      { title: 'Study the concept of delayed gratification', detail: 'Understand why long-term thinking always beats short-term pleasure.' },
      { title: 'Set a "First Income" goal with a specific date', detail: 'Example: "I will earn ₹10,000 by August 15th." Specificity creates momentum.' },
      { title: 'Track every rupee you spend for 14 days', detail: 'Awareness of spending habits is the foundation of financial control.' },
    ],
    resources: ['The Psychology of Money – Morgan Housel', 'Rich Dad Poor Dad – Kiyosaki', 'YouTube: Andrei Jikh']
  },
  {
    id: 's2',
    phase: 1,
    icon: '💰',
    title: 'Money Management',
    desc: 'Control your money or it will control you',
    badge: 'WEEK 2–3',
    color: '#f5c842',
    steps: [
      { title: 'Learn the 50/30/20 budgeting rule', detail: '50% needs, 30% wants, 20% savings/investments. Adapt it to your income.' },
      { title: 'Open a separate savings account', detail: 'Separate your spending money from your growth money immediately.' },
      { title: 'Understand income vs. assets vs. liabilities', detail: 'Assets put money in your pocket. Liabilities take money out. Know which is which.' },
      { title: 'Start an emergency fund (even ₹500/month)', detail: 'Financial stability is what lets you take risks and build income.' },
      { title: 'Learn the basics of compound interest', detail: 'Even small amounts, invested early, become life-changing later.' },
      { title: 'Build a simple income tracker spreadsheet', detail: 'Track income sources, expenses, and savings weekly.' },
    ],
    resources: ['Zerodha Varsity (free finance education)', 'YNAB method (YouTube)', 'Wallet App for tracking']
  },
  {
    id: 's3',
    phase: 2,
    icon: '🗣️',
    title: 'Communication Skills',
    desc: 'The #1 skill that multiplies every other skill',
    badge: 'WEEK 2–4',
    color: '#ff6b35',
    steps: [
      { title: 'Learn the difference between talking and communicating', detail: 'Communication is about the listener understanding your intent — not just your words.' },
      { title: 'Practice the PREP framework for speaking', detail: 'Point → Reason → Example → Point. Use it in every explanation.' },
      { title: 'Record yourself speaking for 2 minutes daily', detail: 'Watch it back. Spot filler words, pace, and energy. Improve daily.' },
      { title: 'Study active listening techniques', detail: 'Most people listen to reply, not to understand. Train yourself to do the opposite.' },
      { title: 'Write one email/message per day with intention', detail: 'Practice being clear, concise, and warm in written communication.' },
      { title: 'Study tonality — the same words said differently mean different things', detail: 'Tone changes persuasion. High energy, warm tone = trust.' },
    ],
    resources: ['"How to Win Friends" – Dale Carnegie', 'Vinh Giang on YouTube', 'Toastmasters concepts online']
  },
  {
    id: 's4',
    phase: 2,
    icon: '🎭',
    title: 'Persuasion & Influence',
    desc: 'Ethical influence that gets people to say yes',
    badge: 'WEEK 3–5',
    color: '#ff6b35',
    steps: [
      { title: 'Study Cialdini\'s 6 Principles of Influence', detail: 'Reciprocity, Commitment, Social Proof, Authority, Liking, Scarcity. Master all 6.' },
      { title: 'Learn to tell stories that move people emotionally', detail: 'Logic opens minds. Emotion opens wallets. Stories do both.' },
      { title: 'Understand the concept of "future pacing"', detail: 'Help people visualize their better future — then position yourself as the bridge.' },
      { title: 'Practice objection handling: "It\'s too expensive"', detail: 'Price objections are really value objections. Learn to reframe value.' },
      { title: 'Study anchoring in pricing and negotiation', detail: 'The first number said in a negotiation sets the reference point. Use this.' },
      { title: 'Practice mirror and match techniques', detail: 'Match tone, pace, and language of the person you\'re talking to. Builds deep rapport.' },
    ],
    resources: ['Influence – Robert Cialdini', 'Never Split the Difference – Chris Voss', 'Alex Hormozi on YouTube']
  },
  {
    id: 's5',
    phase: 2,
    icon: '📈',
    title: 'Sales',
    desc: 'Selling is serving — the skill behind every income',
    badge: 'WEEK 4–6',
    color: '#ff6b35',
    steps: [
      { title: 'Understand the sales cycle: Attract → Connect → Pitch → Close → Follow Up', detail: 'Every sale goes through this. Know where you are in every conversation.' },
      { title: 'Master the discovery call — ask, don\'t tell', detail: 'Great salespeople ask questions that make prospects convince themselves.' },
      { title: 'Learn the SPIN Selling framework', detail: 'Situation → Problem → Implication → Need-payoff. Used by top B2B sellers globally.' },
      { title: 'Practice cold outreach: write 10 DMs/emails a day', detail: 'Rejection is data. Track what works. Iterate fast.' },
      { title: 'Learn how to write a simple sales pitch for a service', detail: 'For your freelance skill: identify the pain, present the solution, show proof, ask.' },
      { title: 'Role play closing a client — friend or mirror', detail: 'The close is the most practiced part of any top salesperson\'s skill set.' },
    ],
    resources: ['SPIN Selling – Neil Rackham', 'Alex Hormozi\'s $100M Offers', 'YouTube: Patrick Dang']
  },
  {
    id: 's6',
    phase: 2,
    icon: '🤖',
    title: 'AI Tools & Automation',
    desc: 'Use AI to work 10x faster and smarter',
    badge: 'WEEK 4–7',
    color: '#4fc3f7',
    steps: [
      { title: 'Get fluent with ChatGPT & Claude for writing and research', detail: 'Learn prompt engineering: be specific, give context, assign a role, ask for format.' },
      { title: 'Use AI for content creation: captions, emails, scripts', detail: 'AI writes the draft. You add your voice. This is a massive speed multiplier.' },
      { title: 'Learn Midjourney or Leonardo AI for image generation', detail: 'Use for thumbnails, social posts, client mockups, and branding.' },
      { title: 'Explore AI video tools: Runway, Kling, ElevenLabs', detail: 'These directly overlap with your video editing skill — huge competitive advantage.' },
      { title: 'Automate repetitive tasks with Zapier or Make.com', detail: 'Connect apps so you don\'t do manual work that a computer can do for you.' },
      { title: 'Build an "AI Toolkit" — a personal stack of tools for your work', detail: 'Curate 5–8 tools specific to your freelance offering. Master them deeply.' },
    ],
    resources: ['Claude.ai', 'Runway ML', 'Zapier.com', 'ElevenLabs.io', 'Midjourney.com']
  },
  {
    id: 's7',
    phase: 3,
    icon: '🌟',
    title: 'Personal Branding',
    desc: 'Become someone clients seek out, not someone who hunts them',
    badge: 'WEEK 5–8',
    color: '#4fc3f7',
    steps: [
      { title: 'Define your niche: who you help, with what, and why', detail: 'Example: "I help e-commerce brands create cinematic video ads that convert."' },
      { title: 'Choose ONE platform to build your brand first', detail: 'Instagram, LinkedIn, or Twitter/X. Go deep on one before spreading.' },
      { title: 'Create a consistent visual identity (colors, fonts, style)', detail: 'Consistency makes you recognizable. Use Canva to create templates.' },
      { title: 'Post your work publicly: before/afters, process videos, insights', detail: 'Document your journey. People trust real over perfect.' },
      { title: 'Craft a strong bio that says what you do and who you help', detail: '"Video editor for online brands | DM for inquiries" beats "Aspiring creative."' },
      { title: 'Get your first 3 testimonials — even from practice clients', detail: 'Social proof is the fastest trust builder. Do free or discounted work to earn them.' },
    ],
    resources: ['Dan Koe on YouTube', 'Notion for content planning', 'Canva for visual identity']
  },
  {
    id: 's8',
    phase: 3,
    icon: '🛒',
    title: 'E-Commerce',
    desc: 'Sell products online — physical, digital, or both',
    badge: 'WEEK 7–10',
    color: '#4fc3f7',
    steps: [
      { title: 'Choose your e-commerce model: dropshipping, print-on-demand, or digital products', detail: 'Digital products (templates, presets, guides) have zero inventory and high margin.' },
      { title: 'Re
