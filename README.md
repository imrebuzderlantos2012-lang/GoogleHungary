# GoogleHungary
Google Magyarország Info v2.2
<!DOCTYPE html>
<html lang="hu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Google Magyarország Info — Karbantartás alatt</title>
  <style>
    :root {
      --snow-top: #eef6ff;
      --snow-mid: #dcebfb;
      --ice-card: rgba(255, 255, 255, 0.78);
      --ice-border: rgba(255, 255, 255, 0.92);
      --ink: #111827;
      --muted: #4b5563;
      --blue: #1a73e8;
      --red: #ea4335;
      --yellow: #fbbc05;
      --green: #34a853;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      color: var(--ink);
      background:
        /* Távoli havas hegygerincek */
        radial-gradient(120% 55% at 15% 100%, rgba(255, 255, 255, 0.95) 0%, rgba(255, 255, 255, 0.82) 48%, transparent 72%),
        radial-gradient(110% 50% at 85% 98%, rgba(244, 249, 255, 0.96) 0%, rgba(220, 235, 251, 0.7) 55%, transparent 78%),
        linear-gradient(180deg, #b8d4f2 0%, #dcebfb 44%, #f4f9ff 78%, #ffffff 100%);
      position: relative;
      overflow-x: hidden;
      padding: 24px 16px 56px;
    }

    /* Finom havas dombok az alján */
    body::before {
      content: "";
      position: fixed;
      inset: auto -10% -6% -10%;
      height: 32vh;
      background:
        radial-gradient(65% 100% at 22% 70%, #ffffff 65%, transparent 70%),
        radial-gradient(75% 100% at 78% 60%, #f5faff 68%, transparent 74%);
      filter: blur(2px);
      pointer-events: none;
      z-index: 0;
    }

    /* Enyhe hóesés (CSS-ből, külső fájl nélkül) */
    .snow {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 1;
      background-image:
        radial-gradient(2.5px 2.5px at 12% 18%, rgba(255,255,255,0.9) 50%, transparent 55%),
        radial-gradient(2px 2px at 34% 42%, rgba(255,255,255,0.8) 50%, transparent 55%),
        radial-gradient(3px 3px at 67% 24%, rgba(255,255,255,0.95) 50%, transparent 55%),
        radial-gradient(2px 2px at 86% 63%, rgba(255,255,255,0.75) 50%, transparent 55%),
        radial-gradient(2.5px 2.5px at 52% 78%, rgba(255,255,255,0.85) 50%, transparent 55%);
      background-size: 260px 260px;
      animation: snowfall 16s linear infinite;
    }

    @keyframes snowfall {
      from { background-position: 0 0; }
      to   { background-position: -90px 260px; }
    }

    .page {
      position: relative;
      z-index: 2;
      max-width: 520px;
      margin: 0 auto;
    }

    .status-pill {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: fit-content;
      margin: 0 auto 22px;
      padding: 8px 16px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.82);
      border: 1px solid var(--ice-border);
      backdrop-filter: blur(10px);
      font-size: 0.88rem;
      color: var(--muted);
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--blue);
    }

    header.brand {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 28px;
    }

    .g-mark {
      width: 48px;
      height: 48px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.88);
      border: 1px solid var(--ice-border);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1.65rem;
      background-image: linear-gradient(135deg, var(--red), var(--yellow), var(--green), var(--blue));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      box-shadow: 0 10px 26px rgba(15, 23, 42, 0.08);
    }

    .brand-title {
      margin: 0;
      font-size: 1.85rem;
      font-weight: 700;
      letter-spacing: -0.02em;
    }

    .brand-sub {
      margin: 2px 0 0;
      font-size: 0.95rem;
      color: var(--muted);
    }

    .maintenance-card {
      background: var(--ice-card);
      border: 1px solid var(--ice-border);
      border-top: 4px solid var(--blue);
      border-radius: 24px;
      padding: 32px 24px;
      text-align: center;
      backdrop-filter: blur(14px);
      box-shadow: 0 18px 42px rgba(15, 23, 42, 0.08);
    }

    .tag {
      display: inline-block;
      padding: 5px 12px;
      border-radius: 999px;
      background: rgba(26, 115, 232, 0.12);
      color: var(--blue);
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    h2 {
      margin: 14px 0 10px;
      font-size: 1.65rem;
      letter-spacing: -0.02em;
    }

    p {
      margin: 0 auto 14px;
      max-width: 40ch;
      color: var(--muted);
      font-size: 0.98rem;
    }

    .eta {
      margin-top: 18px;
      padding-top: 16px;
      border-top: 1px solid rgba(17, 24, 39, 0.08);
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--ink);
    }
  </style>
</head>
<body>
  <div class="snow" aria-hidden="true"></div>

  <main class="page">
    <div class="status-pill">
      <span class="dot" aria-hidden="true"></span>
      <span>googlehungaryinfo · téli átállás</span>
    </div>

    <header class="brand">
      <div class="g-mark" aria-hidden="true">G</div>
      <div>
        <h1 class="brand-title">Google</h1>
        <p class="brand-sub">Google Magyarország Info</p>
      </div>
    </header>

    <section class="maintenance-card" aria-live="polite">
      <span class="tag">Állapot</span>
      <h2>Karbantartás alatt</h2>
      <p>
        Az oldal jelenleg megújul, ezért a korábbi hírek és kártyák átmenetileg nem érhetők el.
      </p>
      <div class="eta">Várható visszatérés: 2027.01.01 · Ingyenes, reklámmentes</div>
    </section>
  </main>
</body>
</html>
