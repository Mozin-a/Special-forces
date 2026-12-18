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
      display: flex;
      align-items: center;
      gap: 12px;
      font-weight: 800;
      font-size: 1.05rem;
    }

    .brand-mini img {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      object-fit: cover;
      border: 1px solid rgba(255, 255, 255, 0.3);
      background: #111;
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
