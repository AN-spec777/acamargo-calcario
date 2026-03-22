# acamargo-calcario
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Peças para Distribuidor de Calcário | A.Camargo - Resistência e Pronta Entrega</title>
<meta name="description" content="Peças para distribuidor de calcário com alta resistência e pronta entrega. Discos, palhetas, correntes e engrenagens. Não pare sua operação na calagem!">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800;900&family=Lora:ital,wght@0,400;0,600;1,400&family=Barlow:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    /* A.Camargo — Azul Marinho + Laranja */
    --soil: #0C1D3A;
    --earth: #102244;
    --rust: #E8520A;
    --amber: #F06A1A;
    --harvest: #F28C3A;
    --lime: #1461A8;
    --field: #0F4B8C;
    --sky: #081528;
    --cream: #FFFFFF;
    --off-white: #EFF3F8;
    --text: #0C1D3A;
    --mid: #3A5272;
    --light: #6B8BAD;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Barlow', sans-serif;
    background: var(--cream);
    color: var(--text);
    overflow-x: hidden;
  }

  /* ─── HEADER / NAV ─── */
  .topbar {
    background: var(--soil);
    color: #ffffff;
    text-align: center;
    padding: 8px 20px;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.05em;
  }
  .topbar span { color: var(--harvest); }

  nav {
    background: var(--earth);
    padding: 14px 40px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 12px rgba(0,0,0,0.3);
  }
  .logo {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 28px;
    font-weight: 900;
    color: #ffffff;
    letter-spacing: 0.02em;
    text-decoration: none;
  }
  .logo span { color: var(--harvest); }
  .nav-cta {
    background: #E8520A;
    color: white;
    padding: 10px 22px;
    border-radius: 4px;
    font-weight: 700;
    font-size: 14px;
    text-decoration: none;
    letter-spacing: 0.04em;
    transition: background 0.2s, transform 0.15s;
    white-space: nowrap;
  }
  .nav-cta:hover { background: #c44008; transform: translateY(-1px); }

  /* ─── HERO ─── */
  .hero {
    position: relative;
    min-height: 92vh;
    background: var(--soil);
    overflow: hidden;
    display: flex;
    align-items: center;
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(ellipse at 80% 50%, rgba(232,82,10,0.18) 0%, transparent 60%),
      radial-gradient(ellipse at 10% 80%, rgba(20,97,168,0.25) 0%, transparent 50%),
      linear-gradient(135deg, #050e1c 0%, #0C1D3A 50%, #081528 100%);
  }

  .hero-texture {
    position: absolute;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.02'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
    opacity: 0.4;
  }

  .hero-line {
    position: absolute;
    right: 0;
    top: 0;
    bottom: 0;
    width: 45%;
    background: linear-gradient(to right, transparent, rgba(232,82,10,0.07));
    border-left: 1px solid rgba(242,140,58,0.12);
  }

  .hero-content {
    position: relative;
    z-index: 2;
    padding: 80px 40px 80px 60px;
    max-width: 760px;
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(242,140,58,0.12);
    border: 1px solid rgba(230,126,34,0.35);
    color: var(--harvest);
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 6px 14px;
    border-radius: 2px;
    margin-bottom: 28px;
    animation: fadeUp 0.6s ease both;
  }
  .hero-badge::before {
    content: '';
    width: 6px; height: 6px;
    background: var(--harvest);
    border-radius: 50%;
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(1.4); }
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  h1 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(44px, 7vw, 80px);
    font-weight: 900;
    line-height: 0.95;
    color: #ffffff;
    text-transform: uppercase;
    letter-spacing: -0.01em;
    margin-bottom: 12px;
    animation: fadeUp 0.7s 0.1s ease both;
  }
  h1 em {
    color: var(--harvest);
    font-style: normal;
    display: block;
  }

  .hero-sub {
    font-family: 'Lora', serif;
    font-size: clamp(16px, 2.2vw, 20px);
    color: rgba(255,255,255,0.75);
    line-height: 1.6;
    margin-bottom: 40px;
    max-width: 560px;
    animation: fadeUp 0.7s 0.2s ease both;
  }
  .hero-sub strong { color: var(--amber); font-weight: 600; }

  .hero-btns {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    animation: fadeUp 0.7s 0.3s ease both;
  }

  .btn-primary {
    background: #E8520A;
    color: white;
    padding: 16px 32px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    border-radius: 4px;
    transition: all 0.2s;
    box-shadow: 0 4px 20px rgba(232,82,10,0.35);
  }
  .btn-primary:hover { background: #c44008; transform: translateY(-2px); box-shadow: 0 8px 28px rgba(232,82,10,0.45); }

  .btn-secondary {
    background: transparent;
    color: #ffffff;
    padding: 16px 32px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    border-radius: 4px;
    border: 2px solid rgba(255,255,255,0.35);
    transition: all 0.2s;
  }
  .btn-secondary:hover { border-color: var(--harvest); color: var(--harvest); }

  .hero-stats {
    display: flex;
    gap: 40px;
    margin-top: 56px;
    padding-top: 40px;
    border-top: 1px solid rgba(255,255,255,0.08);
    animation: fadeUp 0.7s 0.4s ease both;
  }
  .stat-item { text-align: left; }
  .stat-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 36px;
    font-weight: 900;
    color: var(--harvest);
    line-height: 1;
  }
  .stat-label {
    font-size: 13px;
    color: rgba(255,255,255,0.55);
    letter-spacing: 0.05em;
    margin-top: 4px;
  }

  /* ─── URGENCY BANNER ─── */
  .urgency {
    background: linear-gradient(90deg, #E8520A, #c44008);
    color: white;
    padding: 18px 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 16px;
    text-align: center;
  }
  .urgency-icon { font-size: 24px; flex-shrink: 0; }
  .urgency-text {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(16px, 2.5vw, 20px);
    font-weight: 700;
    letter-spacing: 0.04em;
  }
  .urgency-text span { color: var(--harvest); }

  /* ─── PROBLEM SECTION ─── */
  .section { padding: 90px 40px; }
  .section-inner { max-width: 1100px; margin: 0 auto; }

  .section-label {
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 12px;
  }

  h2 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: clamp(32px, 5vw, 54px);
    font-weight: 800;
    line-height: 1.05;
    text-transform: uppercase;
    letter-spacing: -0.01em;
    color: var(--soil);
    margin-bottom: 20px;
  }
  h2 em { font-style: normal; color: var(--rust); }

  .lead-text {
    font-family: 'Lora', serif;
    font-size: 18px;
    line-height: 1.7;
    color: var(--mid);
    max-width: 680px;
    margin-bottom: 50px;
  }

  .problem-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 24px;
    margin-top: 48px;
  }
  .problem-card {
    background: white;
    border: 1px solid rgba(12,29,58,0.1);
    border-top: 4px solid #E8520A;
    padding: 28px;
    border-radius: 4px;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .problem-card:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,0,0,0.1); }
  .problem-icon { font-size: 32px; margin-bottom: 14px; }
  .problem-card h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 20px;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--soil);
    margin-bottom: 10px;
  }
  .problem-card p { font-size: 15px; color: var(--mid); line-height: 1.6; }

  /* ─── WHY SECTION ─── */
  .why-section { background: #081528; }
  .why-section h2 { color: var(--cream); }
  .why-section .section-label { color: var(--harvest); }
  .why-section .lead-text { color: rgba(250,246,238,0.7); }

  .why-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2px;
    margin-top: 48px;
    border: 2px solid rgba(255,255,255,0.06);
  }
  .why-item {
    background: rgba(255,255,255,0.04);
    padding: 36px 30px;
    border: 1px solid rgba(255,255,255,0.06);
    transition: background 0.2s;
    position: relative;
    overflow: hidden;
  }
  .why-item::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: #E8520A;
    transform: scaleX(0);
    transition: transform 0.3s;
  }
  .why-item:hover { background: rgba(255,255,255,0.07); }
  .why-item:hover::before { transform: scaleX(1); }
  .why-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 64px;
    font-weight: 900;
    color: rgba(242,140,58,0.12);
    line-height: 1;
    margin-bottom: 8px;
  }
  .why-item h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 22px;
    font-weight: 700;
    text-transform: uppercase;
    color: #ffffff;
    margin-bottom: 12px;
    letter-spacing: 0.02em;
  }
  .why-item p { font-size: 15px; color: rgba(255,255,255,0.6); line-height: 1.65; }

  /* ─── PARTS CATALOG ─── */
  .parts-section { background: var(--off-white); }

  .parts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }
  .part-card {
    background: white;
    border-radius: 6px;
    overflow: hidden;
    box-shadow: 0 2px 12px rgba(0,0,0,0.07);
    transition: transform 0.2s, box-shadow 0.2s;
    text-decoration: none;
    color: inherit;
    display: block;
  }
  .part-card:hover { transform: translateY(-6px); box-shadow: 0 16px 40px rgba(0,0,0,0.13); }
  .part-thumb {
    height: 140px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 64px;
    position: relative;
  }
  .part-thumb.disc { background: linear-gradient(135deg, #0C1D3A, #0F4B8C); }
  .part-thumb.chain { background: linear-gradient(135deg, #081528, #102244); }
  .part-thumb.paddle { background: linear-gradient(135deg, #1461A8, #0C1D3A); }
  .part-thumb.gear { background: linear-gradient(135deg, #E8520A, #b53d07); }
  .part-thumb.spring { background: linear-gradient(135deg, #081528, #0C1D3A); }
  .part-thumb.bearing { background: linear-gradient(135deg, #F06A1A, #c44008); }

  .part-badge {
    position: absolute;
    top: 10px; right: 10px;
    background: var(--rust);
    color: white;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 3px 8px;
    border-radius: 2px;
  }
  .part-info { padding: 20px; }
  .part-info h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--soil);
    margin-bottom: 6px;
  }
  .part-info p { font-size: 13px; color: var(--light); line-height: 1.5; }
  .part-kw {
    font-size: 11px;
    color: var(--rust);
    font-weight: 600;
    margin-top: 8px;
    letter-spacing: 0.04em;
  }

  /* ─── CTA BAND ─── */
  .cta-band {
    background: linear-gradient(135deg, #E8520A 0%, #b53d07 100%);
    padding: 70px 40px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .cta-band::before {
    content: '';
    position: absolute;
    inset: 0;
    background: url("data:image/svg+xml,%3Csvg width='80' height='80' viewBox='0 0 80 80' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='%23fff' fill-opacity='0.03'%3E%3Cpath d='M0 0h40v40H0V0zm40 40h40v40H40V40z'/%3E%3C/g%3E%3C/svg%3E");
  }
  .cta-band-inner { position: relative; max-width: 700px; margin: 0 auto; }
  .cta-band h2 {
    color: white;
    font-size: clamp(28px, 5vw, 52px);
    margin-bottom: 16px;
  }
  .cta-band p {
    color: rgba(255,255,255,0.8);
    font-size: 18px;
    margin-bottom: 36px;
    font-family: 'Lora', serif;
  }
  .cta-band-btns { display: flex; flex-wrap: wrap; gap: 14px; justify-content: center; }
  .btn-white {
    background: white;
    color: #E8520A;
    padding: 16px 32px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    border-radius: 4px;
    transition: all 0.2s;
    box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  }
  .btn-white:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,0.3); }
  .btn-outline-white {
    background: transparent;
    color: white;
    padding: 16px 32px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 18px;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-decoration: none;
    border-radius: 4px;
    border: 2px solid rgba(255,255,255,0.5);
    transition: all 0.2s;
  }
  .btn-outline-white:hover { border-color: white; background: rgba(255,255,255,0.1); }

  /* ─── AUTHORITY ─── */
  .authority-section { background: white; }
  .authority-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
    margin-top: 50px;
  }
  .authority-text h3 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 28px;
    font-weight: 800;
    text-transform: uppercase;
    color: var(--soil);
    margin-bottom: 16px;
  }
  .authority-text p {
    font-family: 'Lora', serif;
    font-size: 16px;
    line-height: 1.75;
    color: var(--mid);
    margin-bottom: 16px;
  }
  .testimonials { display: flex; flex-direction: column; gap: 20px; }
  .testimonial {
    background: var(--off-white);
    border-left: 4px solid #1461A8;
    padding: 24px;
    border-radius: 0 6px 6px 0;
    transition: transform 0.2s;
  }
  .testimonial:hover { transform: translateX(4px); }
  .testimonial-text {
    font-family: 'Lora', serif;
    font-style: italic;
    font-size: 15px;
    color: var(--mid);
    line-height: 1.6;
    margin-bottom: 12px;
  }
  .testimonial-author {
    font-size: 13px;
    font-weight: 700;
    color: var(--soil);
    letter-spacing: 0.04em;
  }
  .testimonial-region { font-size: 12px; color: var(--light); }

  .trust-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 32px;
  }
  .trust-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: var(--off-white);
    border: 1px solid rgba(61,43,31,0.1);
    padding: 10px 16px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: 600;
    color: var(--soil);
  }
  .trust-badge span { font-size: 18px; }

  /* ─── FAQ ─── */
  .faq-section { background: var(--cream); }
  .faq-list { margin-top: 48px; max-width: 780px; }
  .faq-item {
    border-bottom: 1px solid rgba(61,43,31,0.12);
    margin-bottom: 0;
  }
  .faq-question {
    width: 100%;
    background: none;
    border: none;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 24px 0;
    text-align: left;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 20px;
    font-weight: 700;
    text-transform: uppercase;
    color: var(--soil);
    letter-spacing: 0.02em;
    gap: 20px;
    transition: color 0.2s;
  }
  .faq-question:hover { color: var(--rust); }
  .faq-icon {
    font-size: 24px;
    flex-shrink: 0;
    color: var(--harvest);
    transition: transform 0.3s;
  }
  .faq-answer {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s ease, padding 0.3s;
  }
  .faq-answer.open { max-height: 400px; padding-bottom: 20px; }
  .faq-answer p {
    font-family: 'Lora', serif;
    font-size: 16px;
    line-height: 1.75;
    color: var(--mid);
  }
  .faq-answer a { color: var(--rust); font-weight: 600; }

  /* ─── FOOTER ─── */
  footer {
    background: #081528;
    color: rgba(255,255,255,0.55);
    padding: 50px 40px 30px;
  }
  .footer-inner {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    gap: 40px;
    justify-content: space-between;
    padding-bottom: 30px;
    border-bottom: 1px solid rgba(255,255,255,0.08);
    margin-bottom: 24px;
  }
  .footer-brand .logo { font-size: 32px; display: block; margin-bottom: 12px; }
  .footer-brand p { font-size: 14px; max-width: 260px; line-height: 1.6; }
  .footer-links h4 {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 14px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: #ffffff;
    margin-bottom: 12px;
  }
  .footer-links a {
    display: block;
    color: rgba(255,255,255,0.55);
    font-size: 14px;
    text-decoration: none;
    margin-bottom: 8px;
    transition: color 0.2s;
  }
  .footer-links a:hover { color: var(--harvest); }
  .footer-bottom {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    font-size: 12px;
  }

  /* ─── FLOATING WA ─── */
  .whatsapp-float {
    position: fixed;
    bottom: 28px;
    right: 28px;
    background: #25D366;
    color: white;
    width: 58px;
    height: 58px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28px;
    text-decoration: none;
    z-index: 999;
    box-shadow: 0 4px 20px rgba(37,211,102,0.45);
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .whatsapp-float:hover { transform: scale(1.1); box-shadow: 0 8px 28px rgba(37,211,102,0.55); }
  .whatsapp-float::before {
    content: 'Falar com especialista';
    position: absolute;
    right: 68px;
    background: var(--soil);
    color: white;
    font-size: 13px;
    font-weight: 600;
    white-space: nowrap;
    padding: 8px 14px;
    border-radius: 4px;
    opacity: 0;
    transition: opacity 0.2s;
    pointer-events: none;
  }
  .whatsapp-float:hover::before { opacity: 1; }

  /* ─── RESPONSIVE ─── */
  @media (max-width: 768px) {
    nav { padding: 12px 20px; }
    .hero-content { padding: 60px 20px; }
    .hero-stats { flex-wrap: wrap; gap: 24px; }
    .section { padding: 60px 20px; }
    .authority-grid { grid-template-columns: 1fr; gap: 40px; }
    footer { padding: 40px 20px 24px; }
    .footer-bottom { flex-direction: column; text-align: center; }
    .topbar { font-size: 11px; }
  }

  /* ─── SCROLL REVEAL ─── */
  .reveal {
    opacity: 0;
    transform: translateY(28px);
    transition: opacity 0.65s ease, transform 0.65s ease;
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
</style>
</head>
<body>

<!-- Topbar -->
<div class="topbar">
  📞 <span>(62) 3272-6666</span> · 🚚 <span>Frete grátis</span> · Estoque a pronta entrega · Peças com garantia
</div>

<!-- Nav -->
<nav>
  <a href="https://www.acamargo.com" class="logo">A.<span>CAMARGO</span></a>
  <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="nav-cta" target="_blank">Ver catálogo ›</a>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="hero-texture"></div>
  <div class="hero-line"></div>
  <div class="hero-content">
    <div class="hero-badge">Peças para Implementos · Calcário</div>
    <h1>Sua máquina<em>não para</em>na calagem.</h1>
    <p class="hero-sub">
      Peças para distribuidor de calcário com <strong>alta resistência ao desgaste abrasivo</strong> e pronta entrega para todo o Brasil. Reposição rápida para você não perder a janela de plantio.
    </p>
    <div class="hero-btns">
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="btn-primary" target="_blank">🔩 Ver catálogo completo</a>
      <a href="https://wa.me/556232726666?text=Olá! Preciso de peças para distribuidor de calcário." class="btn-secondary" target="_blank">💬 Falar com especialista</a>
    </div>
    <div class="hero-stats">
      <div class="stat-item">
        <div class="stat-num">+30</div>
        <div class="stat-label">Anos de tradição</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">24h</div>
        <div class="stat-label">Prazo de envio</div>
      </div>
      <div class="stat-item">
        <div class="stat-num">100%</div>
        <div class="stat-label">Estoque garantido</div>
      </div>
    </div>
  </div>
</section>

<!-- URGENCY -->
<div class="urgency">
  <div class="urgency-icon">⚠️</div>
  <div class="urgency-text">
    O calcário é extremamente <span>abrasivo</span> — peças desgastadas reduzem a eficiência de distribuição e atrasam sua calagem. Não arrisque a próxima safra.
  </div>
</div>

<!-- PROBLEMA -->
<section class="section">
  <div class="section-inner">
    <div class="section-label">O problema que você conhece bem</div>
    <h2>Manutenção de <em>implementos agrícolas</em><br>não pode esperar</h2>
    <p class="lead-text">
      A calagem é uma das etapas mais críticas do manejo do solo. Uma peça desgastada no seu espalhador de calcário pode comprometer toda a operação — e o pior momento para descobrir isso é com a lavoura esperando.
    </p>
    <div class="problem-grid reveal">
      <div class="problem-card">
        <div class="problem-icon">⚙️</div>
        <h3>Desgaste acelerado</h3>
        <p>O calcário é altamente abrasivo. Discos, palhetas e correntes de arrasto sofrem desgaste constante e exigem reposição periódica para manter a eficiência de distribuição.</p>
      </div>
      <div class="problem-card">
        <div class="problem-icon">📅</div>
        <h3>Janela de plantio curta</h3>
        <p>Cada dia parado na calagem é um dia perdido no preparo do solo. A manutenção de implementos agrícolas precisa ser rápida para não atrasar toda a sequência de plantio.</p>
      </div>
      <div class="problem-card">
        <div class="problem-icon">🔍</div>
        <h3>Peça errada = retrabalho</h3>
        <p>Comprar a peça incorreta ou de baixa qualidade gera custo duplo. Você precisa de fornecedor confiável com amplo catálogo e suporte técnico especializado.</p>
      </div>
      <div class="problem-card">
        <div class="problem-icon">🚚</div>
        <h3>Entrega lenta no campo</h3>
        <p>Muitos fornecedores não têm estoque e demoram semanas para entregar. No agronegócio, pronta entrega é diferencial que impacta diretamente seu resultado.</p>
      </div>
    </div>
  </div>
</section>

<!-- POR QUE ACAMARGO -->
<section class="section why-section">
  <div class="section-inner">
    <div class="section-label">Por que escolher as peças da A.Camargo?</div>
    <h2 style="color:var(--cream)">Tradição, estoque e<em style="color:var(--harvest)">resistência</em></h2>
    <p class="lead-text">Há mais de três décadas abastecendo produtores rurais em todo o Brasil com peças de alta performance para implementos agrícolas.</p>
    <div class="why-grid reveal">
      <div class="why-item">
        <div class="why-num">01</div>
        <h3>Alta Resistência ao Calcário</h3>
        <p>Nossas peças são fabricadas com materiais selecionados para suportar o alto poder abrasivo do calcário. Mais durabilidade, menos trocas, maior economia no longo prazo.</p>
      </div>
      <div class="why-item">
        <div class="why-num">02</div>
        <h3>Estoque a Pronta Entrega</h3>
        <p>Trabalhamos com estoque permanente das principais peças para distribuidores de calcário. Pediu, enviamos. Sem espera, sem imprevisto na sua operação.</p>
      </div>
      <div class="why-item">
        <div class="why-num">03</div>
        <h3>Melhor Preço em Peças Agrícolas</h3>
        <p>Compra direta com os melhores fabricantes permite repassar economia real para você. Compare e comprove: qualidade A.Camargo com o melhor custo-benefício do mercado.</p>
      </div>
      <div class="why-item">
        <div class="why-num">04</div>
        <h3>Suporte Técnico Especializado</h3>
        <p>Equipe treinada para indicar a peça certa para o seu modelo de distribuidor. Fale com nossos especialistas antes de comprar e evite erros de compatibilidade.</p>
      </div>
      <div class="why-item">
        <div class="why-num">05</div>
        <h3>Catálogo Completo e Atualizado</h3>
        <p>Peças para espalhador de calcário das principais marcas do mercado. Discos, palhetas, correntes, engrenagens e muito mais em um único fornecedor.</p>
      </div>
      <div class="why-item">
        <div class="why-num">06</div>
        <h3>Entrega para Todo o Brasil</h3>
        <p>Enviamos para qualquer estado. Parcerias com as principais transportadoras garantem rastreamento e agilidade, mesmo para propriedades em regiões remotas.</p>
      </div>
    </div>
  </div>
</section>

<!-- CATÁLOGO DE PEÇAS -->
<section class="section parts-section">
  <div class="section-inner">
    <div class="section-label">Catálogo de peças</div>
    <h2>Principais peças para<em>distribuidor de calcário</em></h2>
    <p class="lead-text">Encontre todas as peças de reposição para manutenção do seu espalhador. Compatibilidade com os principais modelos do mercado nacional.</p>

    <div class="parts-grid reveal">
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb disc">
          <span>⚙️</span>
          <span class="part-badge">Alta demanda</span>
        </div>
        <div class="part-info">
          <h3>Discos de Distribuição</h3>
          <p>Discos em aço de alta liga para distribuição uniforme. Alta resistência ao desgaste abrasivo do calcário.</p>
          <div class="part-kw">DISCOS DE DISTRIBUIÇÃO · ESPALHADOR</div>
        </div>
      </a>

      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb chain">
          <span>⛓️</span>
          <span class="part-badge">Pronta entrega</span>
        </div>
        <div class="part-info">
          <h3>Corrente de Arrasto</h3>
          <p>Correntes reforçadas para transporte do calcário na esteira. Elos tratados contra corrosão e abrasão.</p>
          <div class="part-kw">CORRENTE DE ARRASTO · ESTEIRA</div>
        </div>
      </a>

      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb paddle">
          <span>🔧</span>
          <span class="part-badge">Lançamento</span>
        </div>
        <div class="part-info">
          <h3>Palhetas e Aletas</h3>
          <p>Palhetas de poliuretano e borracha de alta resistência para distribuição precisa e sem entupimentos.</p>
          <div class="part-kw">PALHETAS · ALETAS · BORRACHA</div>
        </div>
      </a>

      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb gear">
          <span>🦷</span>
        </div>
        <div class="part-info">
          <h3>Engrenagens e Redutores</h3>
          <p>Engrenagens de transmissão para acionamento do disco. Compatíveis com as principais marcas de distribuidores.</p>
          <div class="part-kw">ENGRENAGENS · REDUTORES · TRANSMISSÃO</div>
        </div>
      </a>

      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb spring">
          <span>🔩</span>
        </div>
        <div class="part-info">
          <h3>Molas e Tensores</h3>
          <p>Molas de precisão para regulagem da corrente e tensores para manutenção da tensão correta na esteira de arrasto.</p>
          <div class="part-kw">MOLAS · TENSORES · REGULAGEM</div>
        </div>
      </a>

      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="part-card" target="_blank">
        <div class="part-thumb bearing">
          <span>🎯</span>
          <span class="part-badge">Mais vendido</span>
        </div>
        <div class="part-info">
          <h3>Rolamentos e Eixos</h3>
          <p>Rolamentos selados para eixos dos discos. Proteção contra poeira e calcário. Alta vida útil mesmo em condições severas.</p>
          <div class="part-kw">ROLAMENTOS · EIXOS · MANUTENÇÃO</div>
        </div>
      </a>
    </div>

    <div style="text-align:center; margin-top:44px;">
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="btn-primary" target="_blank" style="display:inline-block;">🔩 Ver catálogo completo com preços</a>
    </div>
  </div>
</section>

<!-- CTA BAND -->
<div class="cta-band">
  <div class="cta-band-inner">
    <h2>GARANTA AS PEÇAS<br>ANTES DA SAFRA</h2>
    <p>Estoque é limitado nos períodos de maior demanda. Compre com antecedência e garanta entrega rápida para sua propriedade.</p>
    <div class="cta-band-btns">
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" class="btn-white" target="_blank">Garantir peças com desconto</a>
      <a href="https://wa.me/556232726666" class="btn-outline-white" target="_blank">💬 Falar com especialista</a>
    </div>
  </div>
</div>

<!-- AUTORIDADE -->
<section class="section authority-section">
  <div class="section-inner">
    <div class="section-label">Prova social e autoridade</div>
    <h2>Confiança de quem<em>trabalha no campo</em></h2>
    <div class="authority-grid reveal">
      <div class="authority-text">
        <h3>Mais de 30 anos abastecendo o agronegócio brasileiro</h3>
        <p>A A.Camargo nasceu para atender as reais necessidades do produtor rural. Sabemos que manutenção de implementos agrícolas é urgência — por isso investimos em estoque permanente e logística ágil.</p>
        <p>Nossa equipe técnica conhece profundamente cada peça do catálogo e está pronta para indicar a solução certa para o seu distribuidor de calcário, seja qual for a marca ou modelo.</p>
        <div class="trust-badges">
          <div class="trust-badge"><span>✅</span> Empresa verificada</div>
          <div class="trust-badge"><span>🏆</span> +30 anos de mercado</div>
          <div class="trust-badge"><span>📦</span> Estoque permanente</div>
          <div class="trust-badge"><span>🔒</span> Compra segura</div>
          <div class="trust-badge"><span>🇧🇷</span> Entrega nacional</div>
        </div>
      </div>
      <div class="testimonials">
        <div class="testimonial">
          <div class="testimonial-text">"Comprei os discos de distribuição e a corrente de arrasto. Chegou em 2 dias e encaixou perfeito no meu Vicon. Não perdi nenhum dia de calagem."</div>
          <div class="testimonial-author">João R. · Produtor de Soja</div>
          <div class="testimonial-region">Mato Grosso do Sul</div>
        </div>
        <div class="testimonial">
          <div class="testimonial-text">"Melhor custo-benefício em peças para espalhador de calcário que encontrei. A equipe me ajudou a identificar o rolamento correto pelo WhatsApp antes de comprar."</div>
          <div class="testimonial-author">Marcos A. · Arrendatário</div>
          <div class="testimonial-region">Goiás</div>
        </div>
        <div class="testimonial">
          <div class="testimonial-text">"Já é a terceira vez que compro na A.Camargo. Peças de qualidade, preço justo e entrega rápida. Recomendo para qualquer produtor que precisa de manutenção ágil."</div>
          <div class="testimonial-author">Adriana C. · Produtora Rural</div>
          <div class="testimonial-region">Paraná</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section class="section faq-section">
  <div class="section-inner">
    <div class="section-label">Perguntas frequentes</div>
    <h2>FAQ — Dúvidas sobre<em>manutenção de distribuidores</em></h2>
    <div class="faq-list reveal">

      <div class="faq-item">
        <button class="faq-question" onclick="toggleFaq(this)">
          Com que frequência devo trocar as peças do distribuidor de calcário?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-answer">
          <p>A frequência de troca depende do volume de calcário distribuído e das condições de operação. Como regra geral, discos e palhetas devem ser inspecionados a cada temporada de calagem. Correntes de arrasto e rolamentos costumam durar de 2 a 3 safras em operação normal. O calcário é altamente abrasivo, então sempre inspecione as peças antes de iniciar a operação. Nossa equipe pode ajudar a identificar o desgaste adequado — <a href="https://wa.me/556232726666" target="_blank">fale com um especialista</a>.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question" onclick="toggleFaq(this)">
          Como trocar o disco do distribuidor de calcário?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-answer">
          <p>A troca do disco de distribuição envolve: (1) remover a proteção da transmissão e desconectar o acionamento do disco; (2) soltar os parafusos de fixação do disco ao eixo; (3) remover o disco desgastado e limpar o eixo e os furos de fixação; (4) encaixar o novo disco garantindo alinhamento correto; (5) reapertar os parafusos com o torque indicado no manual. Para garantir a peça correta para o seu modelo de distribuidor, <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" target="_blank">confira o catálogo A.Camargo</a> ou fale com nossos técnicos.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question" onclick="toggleFaq(this)">
          As peças A.Camargo são compatíveis com meu distribuidor?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-answer">
          <p>Trabalhamos com peças compatíveis com as principais marcas de distribuidores de calcário disponíveis no Brasil, incluindo Vicon, Amazonas, Incomagri, Kuhn e outros. Para garantir a compatibilidade correta, informe a marca e o modelo do seu distribuidor ao nosso time pelo WhatsApp antes de finalizar a compra. Assim evitamos qualquer incompatibilidade e você recebe exatamente o que precisa para a manutenção do seu implemento agrícola.</p>
        </div>
      </div>

      <div class="faq-item">
        <button class="faq-question" onclick="toggleFaq(this)">
          Qual o prazo de entrega para propriedades rurais?
          <span class="faq-icon">+</span>
        </button>
        <div class="faq-answer">
          <p>Trabalhamos com envio em até 24 horas úteis após a confirmação do pagamento para peças em estoque. O prazo de entrega varia conforme a região: para capitais e regiões metropolitanas, geralmente de 2 a 4 dias úteis; para o interior e zona rural, de 4 a 7 dias úteis. Todas as entregas possuem código de rastreamento. Em situações de urgência para não parar a operação, entre em contato pelo WhatsApp para verificarmos a melhor solução logística disponível.</p>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-brand">
      <a href="https://www.acamargo.com" class="logo">A.<span style="color:var(--harvest)">CAMARGO</span></a>
      <p>Peças para implementos agrícolas com tradição, qualidade e pronto estoque para o produtor rural brasileiro.</p>
    </div>
    <div class="footer-links">
      <h4>Peças para Calcário</h4>
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" target="_blank">Discos de Distribuição</a>
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" target="_blank">Corrente de Arrasto</a>
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" target="_blank">Palhetas e Aletas</a>
      <a href="https://www.acamargo.com/pecas-para-implementos/pecas-para-distribuidor-de-calcario.html" target="_blank">Engrenagens e Rolamentos</a>
    </div>
    <div class="footer-links">
      <h4>Atendimento</h4>
      <a href="tel:+556232726666">📞 (62) 3272-6666</a>
      <a href="https://wa.me/556232726666" target="_blank">💬 WhatsApp</a>
      <a href="https://www.acamargo.com" target="_blank">🛒 E-commerce</a>
      <a href="https://www.acamargo.com" target="_blank">📧 Contato</a>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2025 A.Camargo — Peças para Implementos Agrícolas. Todos os direitos reservados.</span>
    <span>Peças para espalhador de calcário · Manutenção de implementos agrícolas · Melhor preço em peças agrícolas</span>
  </div>
</footer>

<!-- WHATSAPP FLOAT -->
<a href="https://wa.me/556232726666?text=Preciso de peças para distribuidor de calcário" class="whatsapp-float" target="_blank" aria-label="Falar pelo WhatsApp">
  <svg width="28" height="28" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/><path d="M12 0C5.373 0 0 5.373 0 12c0 2.117.551 4.105 1.516 5.833L.044 23.956l6.303-1.451A11.953 11.953 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.793 9.793 0 01-5.001-1.369l-.359-.213-3.724.857.885-3.619-.234-.372A9.794 9.794 0 012.182 12c0-5.418 4.4-9.818 9.818-9.818 5.418 0 9.818 4.4 9.818 9.818 0 5.418-4.4 9.818-9.818 9.818z"/></svg>
</a>

<script>
  // FAQ toggle
  function toggleFaq(btn) {
    const answer = btn.nextElementSibling;
    const icon = btn.querySelector('.faq-icon');
    const isOpen = answer.classList.contains('open');
    document.querySelectorAll('.faq-answer').forEach(a => a.classList.remove('open'));
    document.querySelectorAll('.faq-icon').forEach(i => { i.textContent = '+'; i.style.transform = 'rotate(0)'; });
    if (!isOpen) {
      answer.classList.add('open');
      icon.textContent = '×';
      icon.style.transform = 'rotate(0)';
    }
  }

  // Scroll reveal
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) { e.target.classList.add('visible'); }
    });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>

</body>
</html>
