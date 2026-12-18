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

    /* الشريط العلوي */
    header {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(7, 8, 10, 0.88);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border-subtle);
      padding: 14px 6%;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand-mini {
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 800;
      letter-spacing: 1px;
      font-size: 1.05rem;
    }

    .brand-mini img {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      object-fit: cover;
      border: 1px solid rgba(255, 255, 255, 0.3);
    }

    .classified-badge {
      background: var(--accent-red-glow);
      color: #fca5a5;
      border: 1px solid var(--accent-red);
      padding: 4px 12px;
      border-radius: 4px;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 1px;
    }

    /* الواجهة الرئيسية (Hero) */
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 110px 20px 70px;
      background:
        radial-gradient(circle at center, rgba(255, 255, 255, 0.06) 0%, rgba(7, 8, 10, 0.96) 72%),
        url('hero-bg.jpg') center/cover no-repeat;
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

    .emblem-wrapper {
      position: relative;
      z-index: 2;
      margin-bottom: 24px;
    }

    .emblem-wrapper img {
      width: 240px;
      max-width: 72vw;
      height: auto;
      border-radius: 16px;
      filter: drop-shadow(0 0 28px rgba(255, 255, 255, 0.22));
      animation: pulseGlow 4s infinite ease-in-out;
    }

    @keyframes pulseGlow {
      0%, 100% { filter: drop-shadow(0 0 22px rgba(255, 255, 255, 0.18)); }
      50% { filter: drop-shadow(0 0 36px rgba(255, 255, 255, 0.35)); }
    }

    .hero-tag {
      position: relative;
      z-index: 2;
      font-size: 0.85rem;
      color: var(--accent-muted);
      letter-spacing: 3px;
      margin-bottom: 8px;
      text-transform: uppercase;
    }

    .hero-title {
      position: relative;
      z-index: 2;
      font-size: clamp(2.2rem, 5vw, 3.8rem);
      font-weight: 900;
      color: #ffffff;
      text-shadow: 0 4px 25px rgba(0, 0, 0, 0.9);
      margin-bottom: 6px;
    }

    .hero-subtitle {
      position: relative;
      z-index: 2;
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(1.2rem, 3vw, 1.85rem);
      font-weight: 800;
      letter-spacing: 6px;
      color: #cbd5e1;
      margin-bottom: 28px;
    }

    .scroll-btn {
      position: relative;
      z-index: 2;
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
      box-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
    }

    /* قسم الميثاق والترحيب */
    .briefing-section {
      position: relative;
      padding: 90px 6%;
      background:
        linear-gradient(to bottom, rgba(7, 8, 10, 0.92), rgba(7, 8, 10, 0.95)),
        url('ops-bg.jpg') center/cover fixed no-repeat;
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
      display: flex;
      align-items: center;
      gap: 8px;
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

    /* قسم الصور الميدانية */
    .gallery-section {
      padding: 80px 6%;
      background: var(--bg-dark);
      border-top: 1px solid var(--border-subtle);
    }

    .section-title {
      text-align: center;
      margin-bottom: 42px;
    }

    .section-title h2 {
      font-size: 1.9rem;
      color: #ffffff;
      font-weight: 900;
    }

    .section-title p {
      color: var(--accent-muted);
      font-size: 0.98rem;
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
    }

    .gallery-item {
      position: relative;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      overflow: hidden;
      height: 310px;
      transition: transform 0.3s ease, border-color 0.3s ease;
    }

    .gallery-item:hover {
      transform: translateY(-5px);
      border-color: rgba(255, 255, 255, 0.4);
    }

    .gallery-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      filter: contrast(1.05);
    }

    .gallery-caption {
      position: absolute;
      bottom: 0;
      width: 100%;
      padding: 14px 16px;
      background: linear-gradient(to top, rgba(0, 0, 0, 0.92), transparent);
      font-size: 0.92rem;
      font-weight: 700;
      color: #ffffff;
    }

    /* التذييل */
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

  <!-- الشريط العلوي -->
  <header>
    <div class="brand-mini">
      <img src="logo.jpg" alt="شعار قوات دلتا فورس" />
      <span>قوات دلتا فورس | DLTA FORS</span>
    </div>
    <span class="classified-badge">سري للغاية // CLASSIFIED</span>
  </header>

  <!-- الواجهة الرئيسية -->
  <section class="hero">
    <div class="emblem-wrapper">
      <img src="logo.jpg" alt="شعار قوات دلتا فورس" />
    </div>
    <div class="hero-tag">COVERT INTELLIGENCE &amp; SPECIAL OPERATIONS</div>
    <h1 class="hero-title">قـوات دلـتـا فـورس</h1>
    <div class="hero-subtitle">DLTA FORS</div>
    <a href="#briefing" class="scroll-btn">الاطلاع على ميثاق الانضمام والتكليف</a>
  </section>

  <!-- قسم الترحيب والتعليمات السرية -->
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
            <h3>🎯 المهمة والمرجعية القيادية</h3>
            <p>
              تتمثل مهام هذه القوة في تنفيذ أوامر القيادة العليا ممثلةً بـ <strong>معالي وزير الداخلية</strong> فقط لا غير، بدقةٍ وسريةٍ وحسمٍ تام.
            </p>
          </div>

          <div class="rule-box">
            <h3>🕵️‍♂️ السرية والهوية المخفية</h3>
            <p>
              بمجرد انضمامك إلى هذه القوة، تُعدّ جميع بياناتك وهويتك الرسمية مخفيةً ومشفّرة بالكامل، ويُمنع منعاً باتاً إخراج أو تداول أي معلومة تخص قوات دلتا فورس.
            </p>
          </div>
        </div>

        <div class="warning-box">
          <h3>⚠️ تحذير أمني صارم</h3>
          <p>
            في حال قيامك بكشف هويتك أو الإفصاح عن انتمائك إلى هذه القوة لأي جهةٍ كانت، فسيتم فصلك فوراً وتنفيذ إجراءات الإخفاء التام بحقك دون أي تهاون.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- قسم الصور الميدانية -->
  <section class="gallery-section">
    <div class="container">
      <div class="section-title">
        <h2>العمليات الميدانية والتدخل الخاص</h2>
        <p>وحدات النخبة — جاهزية على مدار الساعة</p>
      </div>

      <div class="gallery-grid">
        <div class="gallery-item">
          <img src="op1.jpg" alt="مداهمة ليلية للقوات الخاصة" />
          <div class="gallery-caption">الاقتحام الليلي الصامت</div>
        </div>

        <div class="gallery-item">
          <img src="op2.jpg" alt="تجهيز تكتيكي لقوات التدخل" />
          <div class="gallery-caption">وحدة التدخل الخاص والمراقبة</div>
        </div>

        <div class="gallery-item">
          <img src="op3.jpg" alt="فريق العمليات الخاصة المسلح" />
          <div class="gallery-caption">تأمين المواقع وتنفيذ المهام النوعية</div>
        </div>

        <div class="gallery-item">
          <img src="op4.jpg" alt="تشكيل القوات الخاصة في الميدان" />
          <div class="gallery-caption">الانتشار الميداني والردع السريع</div>
        </div>
      </div>
    </div>
  </section>

  <!-- التذييل -->
  <footer>
    جميع الحقوق محفوظة &copy; قيادة قوات دلتا فورس — تحت إشراف وزير الداخلية
  </footer>

</body>
</html>
