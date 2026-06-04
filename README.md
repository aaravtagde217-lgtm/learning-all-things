<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>First Income Roadmap</title>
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
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, 'Segoe UI', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }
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
    max-width: 900px;
    margin: 0 auto;
    padding: 36px 16px 80px;
  }
  header {
    text-align: center;
    margin-bottom: 48px;
  }
  .eyebrow {
    font-size: 11px;
    letter-spacing: 4px;
    color: var(--accent1);
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  h1 {
    font-size: clamp(44px, 13vw, 88px);
    font-weight: 900;
    line-height: 0.95;
    letter-spacing: -1px;
    color: #fff;
    text-transform: uppercase;
  }
  h1 span { color: var(--accent1); }
  .subtitle {
    margin-top: 16px;
    color: var(--muted);
    font-size: 14px;
    max-width: 420px;
    margin-inline: auto;
    line-height: 1.6;
  }
  /* MASTER PROGRESS */
  .master-progress {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
    margin-bottom: 24px;
    display: flex;
    align-items: center;
    gap: 16px;
  }
  .master-num {
    font-size: 48px;
    font-weight: 900;
    color: var(--accent1);
    line-height: 1;
    min-width: 72px;
  }
  .master-right { flex: 1; }
  .master-label {
    font-size: 10px;
    color: var(--muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 8px;
  }
  .master-bar {
    height: 6px;
    background: rgba(255,255,255,0.07);
    border-radius: 20px;
    overflow: hidden;
  }
  .master-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent1), var(--accent2));
    border-radius: 20px;
    transition: width 0.4s ease;
    width: 0%;
  }
  .master-text {
    font-size: 12px;
    color: var(--muted);
    margin-top: 6px;
  }
  /* PHASE PILLS */
  .phases-bar {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 28px;
  }
  .phase-pill {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 14px;
    border-radius: 6px;
    background: var(--surface);
    border: 1px solid var(--border);
    cursor: pointer;
    font-size: 12px;
    font-weight: 600;
    color: var(--muted);
    transition: all 0.2s;
    justify-content: center;
  }
  .phase-pill.all-pill { grid-column: 1 / -1; }
  .phase-pill:hover { border-color: var(--pc); color: var(--pc); }
  .phase-pill.active {
    background: color-mix(in srgb, var(--pc) 15%, transparent);
    border-color: var(--pc);
    color: var(--pc);
  }
  .phase-dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--pc);
    flex-shrink: 0;
  }
  /* SECTIONS */
  .section {
    margin-bottom: 10px;
    border-radius: 10px;
    border: 1px solid var(--border);
    background: var(--surface);
    overflow: hidden;
    transition: border-color 0.2s;
  }
  .section:hover { border-color: #2a2a40; }
  .section.hidden { display: none; }
  .section-header {
    display: flex;
    align-items: center;
    padding: 16px 18px;
    cursor: pointer;
    gap: 12px;
    -webkit-tap-highlight-color: transparent;
  }
  .section-num {
    font-size: 10px;
    color: var(--muted);
    min-width: 22px;
    font-weight: 700;
    letter-spacing: 1px;
  }
  .section-icon { font-size: 20px; min-width: 28px; text-align: center; }
  .section-meta { flex: 1; min-width: 0; }
  .section-title {
    font-size: 16px;
    font-weight: 800;
    color: #fff;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .section-desc {
    font-size: 11px;
    color: var(--muted);
    margin-top: 2px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .section-badge {
    font-size: 9px;
    padding: 3px 8px;
    border-radius: 3px;
    border: 1px solid;
    white-space: nowrap;
    font-weight: 700;
    letter-spacing: 0.5px;
    flex-shrink: 0;
    display: none;
  }
  @media (min-width: 480px) { .section-badge { display: block; } }
  .chevron {
    color: var(--muted);
    font-size: 18px;
    transition: transform 0.3s;
    flex-shrink: 0;
    margin-left: 4px;
  }
  .section.open .chevron { transform: rotate(180deg); }
  .section-body {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.45s ease;
  }
  .section.open .section-body { max-height: 3000px; }
  .section-inner {
    padding: 0 18px 20px;
    border-top: 1px solid var(--border);
  }
  /* PROGRESS BAR IN SECTION */
  .prog-wrap {
    height: 3px;
    background: rgba(255,255,255,0.06);
    border-radius: 10px;
    overflow: hidden;
    margin-top: 16px;
  }
  .prog-fill {
    height: 100%;
    border-radius: 10px;
    transition: width 0.4s;
  }
  .prog-note {
    font-size: 10px;
    color: var(--muted);
    margin-top: 5px;
    letter-spacing: 0.5px;
  }
  /* STEPS */
  .steps { margin-top: 14px; display: grid; gap: 8px; }
  .step {
    display: flex;
    gap: 12px;
    align-items: flex-start;
    padding: 12px 14px;
    border-radius: 8px;
    background: rgba(255,255,255,0.02);
    border: 1px solid transparent;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
    transition: background 0.15s, border-color 0.15s;
  }
  .step:active { background: rgba(255,255,255,0.06); }
  .step.done { opacity: 0.45; }
  .step-check {
    width: 22px; height: 22px;
    border-radius: 50%;
    border: 1.5px solid var(--sc);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
    font-size: 12px;
    font-weight: 700;
    color: var(--sc);
    transition: all 0.2s;
  }
  .step.done .step-check {
    background: var(--sc);
    border-color: var(--sc);
    color: #000;
  }
  .step-content { flex: 1; min-width: 0; }
  .step-title {
    font-weight: 600;
    font-size: 13px;
    color: var(--text);
    line-height: 1.4;
  }
  .step.done .step-title { text-decoration: line-through; }
  .step-detail {
    font-size: 11px;
    color: var(--muted);
    margin-top: 3px;
    line-height: 1.5;
  }
  /* RESOURCES */
  .resources {
    margin-top: 16px;
    padding-top: 14px;
    border-top: 1px solid var(--border);
  }
  .res-label {
    font-size: 9px;
    color: var(--muted);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .res-list { display: flex; flex-wrap: wrap; gap: 6px; }
  .resource {
    font-size: 11px;
    padding: 4px 10px;
    border-radius: 4px;
    background: rgba(255,255,255,0.04);
    border: 1px solid var(--border);
    color: var(--muted);
  }
</style>
</head>
<body>
<div class="container">

  <header>
    <div class="eyebrow">Aarav's Master Plan</div>
    <h1>FIRST<br><span>INCOME</span><br>ROADMAP</h1>
    <p class="subtitle">10 skill areas. 60 steps. Tap any topic to expand. Tap steps to check them off.</p>
  </header>

  <div class="master-progress">
    <div class="master-num" id="masterPct">0%</div>
    <div class="master-right">
      <div class="master-label">Overall Progress</div>
      <div class="master-bar"><div class="master-fill" id="masterFill"></div></div>
      <div class="master-text" id="masterText">0 of 60 steps completed</div>
    </div>
  </div>

  <div class="phases-bar" id="phaseBar">
    <div class="phase-pill all-pill active" style="--pc:#e8e8f0" data-filter="all">
      <div class="phase-dot" style="background:#e8e8f0"></div> All Phases
    </div>
    <div class="phase-pill" style="--pc:#f5c842" data-filter="1">
      <div class="phase-dot" style="background:#f5c842"></div> Phase 1 · Foundation
    </div>
    <div class="phase-pill" style="--pc:#ff6b35" data-filter="2">
      <div class="phase-dot" style="background:#ff6b35"></div> Phase 2 · Skills
    </div>
    <div class="phase-pill" style="--pc:#4fc3f7" data-filter="3">
      <div class="phase-dot" style="background:#4fc3f7"></div> Phase 3 · Income
    </div>
    <div class="phase-pill" style="--pc:#a78bfa" data-filter="4">
      <div class="phase-dot" style="background:#a78bfa"></div> Phase 4 · Scale
    </div>
  </div>

  <div id="sectionsContainer"></div>
</div>

<script>
var SECTIONS = [
  {
    id:'s1', phase:1, icon:'🧠', title:'Psychology of Money',
    desc:'Build the right mindset before anything else',
    badge:'WEEK 1–2', color:'#f5c842',
    steps:[
      {t:'Understand scarcity vs abundance mindset', d:'Your beliefs about money directly shape your financial outcomes. Start here.'},
      {t:'Read "The Psychology of Money" by Morgan Housel', d:'Key lessons: wealth is what you don\'t spend, time is your biggest asset, luck matters.'},
      {t:'Audit your money beliefs from childhood', d:'Write 5 beliefs you grew up with about money. Challenge each one honestly.'},
      {t:'Study the concept of delayed gratification', d:'Understand why long-term thinking always beats short-term pleasure.'},
      {t:'Set a "First Income" goal with a specific date', d:'Example: Earn ₹10,000 by August 15th. Specificity creates momentum.'},
      {t:'Track every rupee you spend for 14 days', d:'Awareness of spending habits is the foundation of all financial control.'},
    ],
    resources:['The Psychology of Money – Housel','Rich Dad Poor Dad – Kiyosaki','YouTube: Andrei Jikh']
  },
  {
    id:'s2', phase:1, icon:'💰', title:'Money Management',
    desc:'Control your money or it will control you',
    badge:'WEEK 2–3', color:'#f5c842',
    steps:[
      {t:'Learn the 50/30/20 budgeting rule', d:'50% needs, 30% wants, 20% savings/investments. Adapt it to your situation.'},
      {t:'Open a separate savings account', d:'Separate your spending money from your growth money immediately.'},
      {t:'Understand income vs assets vs liabilities', d:'Assets put money in your pocket. Liabilities take money out. Know which is which.'},
      {t:'Start an emergency fund (even ₹500/month)', d:'Financial stability is what lets you take risks and build income streams.'},
      {t:'Learn how compound interest works', d:'Small amounts invested early become life-changing sums later. Visualize it.'},
      {t:'Build a simple weekly income tracker', d:'Track income sources, expenses, and savings in a spreadsheet every week.'},
    ],
    resources:['Zerodha Varsity (free)','YNAB method on YouTube','Wallet App for tracking']
  },
  {
    id:'s3', phase:2, icon:'🗣️', title:'Communication Skills',
    desc:'The #1 skill that multiplies every other skill',
    badge:'WEEK 2–4', color:'#ff6b35',
    steps:[
      {t:'Learn the difference between talking and communicating', d:'Communication is about the listener understanding — not just your words being said.'},
      {t:'Master the PREP framework for speaking', d:'Point → Reason → Example → Point. Use it in every explanation you give.'},
      {t:'Record yourself speaking for 2 minutes daily', d:'Watch it back. Spot filler words, pace, and energy. Improve one thing each day.'},
      {t:'Study active listening techniques', d:'Most people listen to reply, not to understand. Train yourself to do the opposite.'},
      {t:'Write one intentional email or DM per day', d:'Practice being clear, concise, and warm in written communication every day.'},
      {t:'Study tonality — same words, different meaning', d:'Tone changes persuasion. High energy + warm tone = trust. Practice this daily.'},
    ],
    resources:['How to Win Friends – Dale Carnegie','Vinh Giang on YouTube','Speak to Win – Brian Tracy']
  },
  {
    id:'s4', phase:2, icon:'🎭', title:'Persuasion & Influence',
    desc:'Ethical influence that gets people to say yes',
    badge:'WEEK 3–5', color:'#ff6b35',
    steps:[
      {t:"Study Cialdini's 6 Principles of Influence", d:'Reciprocity, Commitment, Social Proof, Authority, Liking, Scarcity. Master all 6.'},
      {t:'Learn to tell stories that move people emotionally', d:'Logic opens minds. Emotion opens wallets. Stories do both at the same time.'},
      {t:'Understand "future pacing" in persuasion', d:'Help people visualize their better future — then position yourself as the bridge.'},
      {t:'Practice objection handling: "It\'s too expensive"', d:'Price objections are really value objections. Learn to reframe value clearly.'},
      {t:'Study anchoring in pricing and negotiation', d:'The first number said sets the reference point. Always anchor first in a negotiation.'},
      {t:'Practice mirror and match techniques', d:'Match tone, pace, and language of the person you\'re talking to. Builds deep rapport.'},
    ],
    resources:['Influence – Robert Cialdini','Never Split the Difference – Voss','Alex Hormozi on YouTube']
  },
  {
    id:'s5', phase:2, icon:'📈', title:'Sales',
    desc:'Selling is serving — the skill behind every income',
    badge:'WEEK 4–6', color:'#ff6b35',
    steps:[
      {t:'Understand the sales cycle end to end', d:'Attract → Connect → Pitch → Close → Follow Up. Know where you are at all times.'},
      {t:'Master the discovery call — ask, don\'t tell', d:'Great salespeople ask questions that make prospects convince themselves to buy.'},
      {t:'Learn the SPIN Selling framework', d:'Situation → Problem → Implication → Need-payoff. Used by top sellers globally.'},
      {t:'Practice cold outreach: write 10 DMs or emails a day', d:'Rejection is data. Track what works. Iterate fast. Volume beats perfection.'},
      {t:'Write a simple sales pitch for your service', d:'Pain → Solution → Proof → Offer → Call to action. Keep it under 100 words.'},
      {t:'Role-play closing a client — friend or mirror', d:'The close is the most practiced part of any top salesperson\'s skill set. Drill it.'},
    ],
    resources:['SPIN Selling – Neil Rackham','$100M Offers – Alex Hormozi','YouTube: Patrick Dang']
  },
  {
    id:'s6', phase:2, icon:'🤖', title:'AI Tools & Automation',
    desc:'Use AI to work 10x faster and smarter',
    badge:'WEEK 4–7', color:'#ff6b35',
    steps:[
      {t:'Get fluent with ChatGPT and Claude for writing', d:'Learn prompt engineering: be specific, give context, assign a role, specify format.'},
      {t:'Use AI for content: captions, emails, scripts', d:'AI writes the draft. You add your voice. Massive speed multiplier for freelancers.'},
      {t:'Learn Midjourney or Leonardo AI for images', d:'Use for thumbnails, social posts, client mockups, and personal branding assets.'},
      {t:'Explore AI video tools: Runway, Kling, ElevenLabs', d:'These directly overlap with your video editing skill — huge competitive advantage.'},
      {t:'Automate tasks with Zapier or Make.com', d:'Connect apps so you stop doing manual work that software can do for you.'},
      {t:'Build your personal AI Toolkit of 5–8 core tools', d:'Curate tools specific to your freelance offering. Master them deeply, not broadly.'},
    ],
    resources:['Claude.ai','Runway ML','Zapier.com','ElevenLabs.io','Midjourney.com']
  },
  {
    id:'s7', phase:3, icon:'🌟', title:'Personal Branding',
    desc:'Become someone clients seek out — not someone who chases',
    badge:'WEEK 5–8', color:'#4fc3f7',
    steps:[
      {t:'Define your niche: who you help, with what, why', d:'Example: "I help e-commerce brands create video ads that convert." Be specific.'},
      {t:'Choose ONE platform to build your brand first', d:'Instagram, LinkedIn, or Twitter/X. Go deep on one before spreading to others.'},
      {t:'Create a consistent visual identity', d:'Pick 2 colors, 1 font style. Use Canva to make templates. Consistency = recognition.'},
      {t:'Post your work publicly: process videos, before/afters', d:'Document your journey. People trust real over perfect. Start before you\'re ready.'},
      {t:'Craft a strong bio that says what you do and for whom', d:'"Video editor for online brands | DM for work" beats "Aspiring creative" every time.'},
      {t:'Get your first 3 testimonials (even from free work)', d:'Social proof is the fastest trust builder. Do free or discounted work to earn them.'},
    ],
    resources:['Dan Koe on YouTube','Notion for content planning','Canva for visual identity']
  },
  {
    id:'s8', phase:3, icon:'🛒', title:'E-Commerce',
    desc:'Sell products online — physical, digital, or both',
    badge:'WEEK 7–10', color:'#4fc3f7',
    steps:[
      {t:'Choose your model: dropshipping, POD, or digital products', d:'Digital products (templates, presets, guides) have zero inventory and high margin.'},
      {t:'Research a winning product using Google Trends + TikTok', d:'Look for demand + low competition + emotional purchase trigger. All three matter.'},
      {t:'Set up a Gumroad store (free and fast)', d:'Ideal for first digital product sales with zero setup cost or technical skill needed.'},
      {t:'Write a product description using AIDA', d:'Attention → Interest → Desire → Action. Every product page needs this structure.'},
      {t:'Create a simple funnel: post → page → checkout', d:'Content drives traffic. Landing page converts. Checkout collects the money.'},
      {t:'Launch in communities: Facebook groups, Reddit, Discord', d:'Your first sales come from communities, not ads. Find where your buyers already are.'},
    ],
    resources:['Gumroad.com','Shopify free trial','TikTok Shop research','Canva for mockups']
  },
  {
    id:'s9', phase:4, icon:'💻', title:'Website Development with AI',
    desc:'Build your own site and client sites — no coding needed',
    badge:'WEEK 8–12', color:'#a78bfa',
    steps:[
      {t:'Learn what makes a high-converting website', d:'Clear headline, social proof, one CTA, fast speed. Most sites fail at these basics.'},
      {t:'Build your portfolio site using Framer AI', d:'Type a prompt, get a site. Customize and launch in a single day. No code needed.'},
      {t:'Learn Relume for client site planning', d:'Relume generates full sitemaps and wireframes from a description. Use it for pitches.'},
      {t:'Add booking link and payment link to your site', d:'Make it stupidly easy for clients to hire and pay you. Remove all friction.'},
      {t:'Learn basic SEO: title tags, meta, keywords', d:'Free traffic from Google is the best long-term marketing channel. Learn it early.'},
      {t:'Offer website building to local businesses', d:'Local shops, gyms, and restaurants need good sites. Charge ₹15,000–₹50,000 each.'},
    ],
    resources:['Framer.com','Relume.io','Webflow University (free)','Google Search Console']
  },
  {
    id:'s10', phase:4, icon:'🚀', title:'Freelance Launch',
    desc:'Put everything together and earn your first payment',
    badge:'WEEK 8–12', color:'#a78bfa',
    steps:[
      {t:'Pick ONE primary service to offer', d:'Video editing or copywriting. Specialists earn more than generalists. Niche down hard.'},
      {t:'Price your service: research rates + 20% premium', d:'Starting too low trains clients to undervalue you. Set price with confidence from day 1.'},
      {t:'Create a one-page service offer or pitch deck', d:'What you do → Who for → What they get → Price → Testimonials → Next step.'},
      {t:'Reach out to 20 potential clients this week', d:'DMs, cold emails, local outreach. Most will ignore you — that is fine. Some won\'t.'},
      {t:'Close your first client and overdeliver', d:'Your first 
