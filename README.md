<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>قوات دلتا فورس | DLTA FORS</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&family=Orbitron:wght@600;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-dark: #07080a;
      --bg-panel: #0e1116;
      --bg-card: #13171f;
      --border-subtle: rgba(255, 255, 255, 0.12);
      --accent-silver: #e2e8f0;
      --accent-muted: #94a3b8;
      --accent-red: #dc2626;
      --accent-red-glow: rgba(220, 38, 38, 0.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Cairo', sans-serif;
      background-color: var(--bg-dark);
      color: var(--accent-silver);
      line-height: 1.8;
      overflow-x: hidden;
    }

    header {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(7, 8, 10, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 14px 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand-mini {
      font-weight: 800;
      font-size: 1.05rem;
      color: #ffffff;
    }

    .classified-badge {
      background: var(--accent-red-glow);
      color: #fca5a5;
      border: 1px solid var(--accent-red);
      padding: 4px 12px;
      border-radius: 4px;
      font-size: 0.78rem;
      font-weight: 700;
    }

    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 110px 20px 70px;
      background: radial-gradient(circle at center, rgba(255, 255, 255, 0.06) 0%, rgba(7, 8, 10, 0.98) 72%);
      border-bottom: 1px solid var(--border-subtle);
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      background-image: linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                        linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
      background-size: 45px 45px;
      pointer-events: none;
    }

    .hero-tag,
    .hero-title,
    .hero-subtitle,
    .scroll-btn {
      position: relative;
      z-index: 2;
    }

    .hero-tag {
      font-size: 0.85rem;
      color: var(--accent-muted);
      letter-spacing: 3px;
      margin-bottom: 10px;
    }

    .hero-title {
      font-size: clamp(2.4rem, 5.5vw, 4.2rem);
      font-weight: 900;
      color: #ffffff;
      margin-bottom: 6px;
    }

    .hero-subtitle {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(1.3rem, 3.2vw, 2rem);
      font-weight: 800;
      letter-spacing: 7px;
      color: #cbd5e1;
      margin-bottom: 32px;
    }

    .scroll-btn {
      display: inline-block;
      padding: 12px 32px;
      border: 1px solid rgba(255, 255, 255, 0.35);
      background: rgba(255, 255, 255, 0.06);
      color: #fff;
      text-decoration: none;
      font-weight: 700;
      border-radius: 6px;
      transition: all 0.3s ease;
    }

    .scroll-btn:hover {
      background: #ffffff;
      color: #07080a;
    }

    .briefing-section {
      padding: 90px 6%;
      background: var(--bg-dark);
    }

    .container {
      max-width: 1050px;
      margin: 0 auto;
    }

    .dossier-card {
      background: var(--bg-panel);
      border: 1px solid var(--border-subtle);
      border-right: 4px solid #ffffff;
      border-radius: 10px;
      padding: 40px 34px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.75);
    }

    .dossier-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 18px;
      margin-bottom: 26px;
    }

    .dossier-header h2 {
      font-size: 1.65rem;
      color: #ffffff;
      font-weight: 900;
    }

    .clearance-code {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.85rem;
      color: var(--accent-muted);
      background: rgba(255, 255, 255, 0.05);
      padding: 5px 12px;
      border-radius: 4px;
      border: 1px solid var(--border-subtle);
    }

    .welcome-text {
      font-size: 1.15rem;
      color: #e2e8f0;
      margin-bottom: 24px;
    }

    .welcome-text strong {
      color: #ffffff;
    }

    .rules-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
      gap: 20px;
      margin-top: 24px;
    }

    .rule-box {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      padding: 22px;
      border-radius: 8px;
    }

    .rule-box h3 {
      font-size: 1.1rem;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .rule-box p {
      font-size: 0.98rem;
      color: var(--accent-muted);
    }

    .warning-box {
      margin-top: 28px;
      background: rgba(220, 38, 38, 0.1);
      border: 1px solid rgba(220, 38, 38, 0.5);
      border-right: 4px solid var(--accent-red);
      padding: 22px 24px;
      border-radius: 8px;
    }

    .warning-box h3 {
      color: #f87171;
      font-size: 1.15rem;
      margin-bottom: 8px;
    }

    .warning-box p {
      color: #fecaca;
      font-size: 1.02rem;
      font-weight: 600;
    }

    footer {
      text-align: center;
      padding: 28px 20px;
      border-top: 1px solid var(--border-subtle);
      color: var(--accent-muted);
      font-size: 0.9rem;
      background: #050608;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand-mini">قوات دلتا فورس | DLTA FORS</div>
    <span class="classified-badge">سري للغاية // CLASSIFIED</span>
  </header>

  <section class="hero">
    <div class="hero-tag">COVERT INTELLIGENCE &amp; SPECIAL OPERATIONS</div>
    <h1 class="hero-title">قـوات دلـتـا فـورس</h1>
    <div class="hero-subtitle">DLTA FORS</div>
    <a href="#briefing" class="scroll-btn">الاطلاع على ميثاق الانضمام والتكليف</a>
  </section>

  <section id="briefing" class="briefing-section">
    <div class="container">
      <div class="dossier-card">
        <div class="dossier-header">
          <h2>برقية قبول وتكليف رسمي</h2>
          <span class="clearance-code">LEVEL-5 // EYES ONLY</span>
        </div>

        <p class="welcome-text">
          أهلاً بك في <strong>قوات دلتا فورس (DLTA FORS)</strong>، ومباركٌ لك اجتياز الفرز الأمني وقبولك رسمياً ضمن نخبة القوات الخاصة والاستخبارات السرية.
        </p>

        <div class="rules-grid">
          <div class="rule-box">
            <h3>المهمة والمرجعية القيادية</h3>
            <p>
              تتمثل مهام هذه القوة في تنفيذ أوامر القيادة العليا ممثلةً بـ <strong>وزير الداخلية</strong> فقط لا غير، بدقةٍ وسريةٍ وحسمٍ تام.
            </p>
          </div>

          <div class="rule-box">
            <h3>السرية والهوية المخفية</h3>
            <p>
              بمجرد انضمامك إلى هذه القوة، تُعدّ جميع بياناتك وهويتك الرسمية مخفيةً بالكامل، ويُمنع منعاً باتاً إخراج أو تداول أي معلومة تخص قوات دلتا فورس.
            </p>
          </div>
        </div>

        <div class="warning-box">
          <h3>تحذير أمني صارم</h3>
          <p>
            في حال قيامك بكشف هويتك أو الإفصاح عن انتمائك إلى هذه القوة لأي جهةٍ كانت، فسيتم طردك فوراً وتنفيذ إجراءات إخفائك عن العالم دون أي تهاون.
          </p>
        </div>
      </div>
    </div>
  </section>

  <footer>
    جميع الحقوق محفوظة &copy; قيادة قوات دلتا فورس — تحت إشراف وزير الداخلية
  </footer>

</body>
</html>
