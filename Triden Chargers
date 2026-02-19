<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Trident Chargers — Institutional Energy Infrastructure Operator</title>
<meta name="description" content="Trident Chargers manages EV charging performance for institutional real estate — across ChargePoint, Blink, and Trident-managed infrastructure. Network-agnostic. Performance-governed. You own the assets. We run the performance.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&family=Source+Serif+4:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
<style>
/* ============================================
   TOKENS
   ============================================ */
:root {
  --navy-deep: #060E18;
  --navy: #0B1929;
  --navy-mid: #0F2035;
  --navy-light: #152A42;
  --navy-lighter: #1C3654;
  --red: #C41E1E;
  --red-hover: #E02424;
  --white: #FFFFFF;
  --gray-100: #E8ECF0;
  --gray-200: #C8D0DA;
  --gray-300: #A0AEBB;
  --gray-400: #6B7B8D;
  --gray-500: #4A5568;
  --font-display: 'Outfit', sans-serif;
  --font-body: 'Outfit', sans-serif;
  --font-serif: 'Source Serif 4', Georgia, serif;
  --max-w: 1100px;
  --pad-x: clamp(24px, 8vw, 160px);
  --section-pad: clamp(80px, 10vh, 140px);
}

/* ============================================
   RESET
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; -webkit-font-smoothing: antialiased; -webkit-text-size-adjust: 100%; }
body { font-family: var(--font-body); background: var(--navy-deep); color: var(--gray-200); line-height: 1.7; overflow-x: hidden; -webkit-overflow-scrolling: touch; }
::selection { background: var(--red); color: var(--white); }
a { color: inherit; text-decoration: none; }
img { max-width: 100%; display: block; }

/* ============================================
   NAV
   ============================================ */
.nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
  padding: 0 var(--pad-x); height: 72px;
  display: flex; align-items: center; justify-content: space-between;
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
.nav.scrolled {
  background: rgba(6, 14, 24, 0.92);
  backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255,255,255,0.04);
}
.nav-logo {
  display: flex; align-items: center;
}
.nav-logo-img {
  height: 36px; width: auto;
  transition: opacity 0.3s;
}
.nav-logo:hover .nav-logo-img { opacity: 0.85; }
.nav-links { display: flex; align-items: center; gap: 36px; list-style: none; }
.nav-links a {
  font-size: 13px; font-weight: 500; letter-spacing: 1.5px;
  text-transform: uppercase; color: var(--gray-300); transition: color 0.3s;
  position: relative;
}
.nav-links a::after {
  content: ''; position: absolute; bottom: -4px; left: 0;
  width: 0; height: 1px; background: var(--red); transition: width 0.3s;
}
.nav-links a:hover { color: var(--white); }
.nav-links a:hover::after { width: 100%; }
.nav-cta {
  padding: 10px 24px !important; border: 1px solid rgba(196,30,30,0.5);
  color: var(--white) !important; font-weight: 600 !important; transition: all 0.3s !important;
}
.nav-cta:hover { background: var(--red); border-color: var(--red); }
.nav-cta::after { display: none !important; }
.nav-toggle { display: none; background: none; border: none; cursor: pointer; padding: 8px; }
.nav-toggle span { display: block; width: 24px; height: 2px; background: var(--white); margin: 5px 0; transition: all 0.3s; }

/* ============================================
   HERO
   ============================================ */
.hero {
  min-height: 100vh; display: flex; flex-direction: column; justify-content: center;
  padding: clamp(120px, 15vh, 200px) var(--pad-x) clamp(80px, 10vh, 160px);
  position: relative; overflow: hidden;
}
.hero::before {
  content: ''; position: absolute; inset: 0;
  background:
    radial-gradient(ellipse 80% 50% at 70% 40%, rgba(196,30,30,0.04) 0%, transparent 60%),
    radial-gradient(ellipse 60% 60% at 10% 80%, rgba(21,42,66,0.5) 0%, transparent 50%);
  pointer-events: none;
}
.hero::after {
  content: ''; position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,0.012) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.012) 1px, transparent 1px);
  background-size: 80px 80px; pointer-events: none;
  mask-image: radial-gradient(ellipse at center, black 30%, transparent 70%);
  -webkit-mask-image: radial-gradient(ellipse at center, black 30%, transparent 70%);
}
.hero-content { position: relative; z-index: 1; max-width: 880px; }
.hero-belief {
  font-family: var(--font-serif); font-size: clamp(15px, 1.4vw, 17px);
  font-style: italic; color: var(--gray-300); margin-bottom: 28px;
  opacity: 0; transform: translateY(20px); animation: fadeUp 0.8s 0.15s forwards;
}
.hero-belief::before {
  content: ''; display: inline-block; width: 32px; height: 1px;
  background: var(--red); margin-right: 16px; vertical-align: middle;
}
.hero h1 {
  font-weight: 700; font-size: clamp(40px, 5.5vw, 72px); line-height: 1.06;
  color: var(--white); margin-bottom: 28px;
  opacity: 0; transform: translateY(30px); animation: fadeUp 0.8s 0.35s forwards;
}
.hero h1 em { font-style: normal; color: var(--red); }
.hero-sub {
  font-size: clamp(17px, 1.7vw, 20px); font-weight: 300; line-height: 1.7;
  color: var(--gray-300); max-width: 640px; margin-bottom: 20px;
  opacity: 0; transform: translateY(30px); animation: fadeUp 0.8s 0.55s forwards;
}
.hero-sub-sm {
  font-size: 15px; color: var(--gray-400); max-width: 600px; margin-bottom: 44px;
  opacity: 0; transform: translateY(30px); animation: fadeUp 0.8s 0.65s forwards;
}
.hero-ctas {
  display: flex; align-items: center; gap: 24px; flex-wrap: wrap;
  opacity: 0; transform: translateY(30px); animation: fadeUp 0.8s 0.75s forwards;
}

/* Buttons */
.btn-primary {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 16px 36px; background: var(--red); color: var(--white);
  font-family: var(--font-display); font-size: 14px; font-weight: 600;
  letter-spacing: 1.5px; text-transform: uppercase;
  border: none; cursor: pointer; transition: all 0.3s;
  -webkit-appearance: none; border-radius: 0;
  -webkit-tap-highlight-color: transparent;
}
.btn-primary:hover { background: var(--red-hover); transform: translateY(-2px); box-shadow: 0 8px 32px rgba(196,30,30,0.3); }
.btn-primary svg { width: 16px; height: 16px; transition: transform 0.3s; }
.btn-primary:hover svg { transform: translateX(4px); }
.btn-outline {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 15px 32px; background: transparent; color: var(--gray-200);
  font-family: var(--font-display); font-size: 14px; font-weight: 500;
  letter-spacing: 1px; text-transform: uppercase;
  border: 1px solid rgba(255,255,255,0.12); cursor: pointer; transition: all 0.3s;
  -webkit-appearance: none; border-radius: 0;
  -webkit-tap-highlight-color: transparent;
}
.btn-outline:hover { border-color: rgba(255,255,255,0.3); color: var(--white); }

/* Button states */
.btn-primary:active { transform: scale(0.97) !important; }
.btn-primary:disabled { opacity: 0.6; cursor: not-allowed; transform: none !important; }
.btn-primary:disabled:hover { background: var(--red); box-shadow: none; transform: none !important; }
.btn-outline:active { transform: scale(0.97); }

/* Form validation */
.form-group input:invalid:not(:placeholder-shown):not(:focus),
.form-group input:user-invalid {
  border-color: rgba(196,30,30,0.5);
}
.form-group input:valid:not(:placeholder-shown) {
  border-color: rgba(52,211,153,0.3);
}

/* Scroll indicator */
.scroll-ind {
  position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%);
  display: flex; flex-direction: column; align-items: center; gap: 8px;
  opacity: 0; animation: fadeUp 0.8s 1.2s forwards;
}
.scroll-ind span { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--gray-500); }
.scroll-ind .line { width: 1px; height: 40px; background: linear-gradient(to bottom, var(--red), transparent); animation: pulse 2s ease-in-out infinite; }

/* ============================================
   PROOF BAR
   ============================================ */
.proof {
  padding: 56px var(--pad-x);
  border-top: 1px solid rgba(255,255,255,0.04);
  border-bottom: 1px solid rgba(255,255,255,0.04);
  background: var(--navy);
}
.proof-inner { max-width: var(--max-w); margin: 0 auto; }
.proof-grid {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; text-align: center;
}
.proof-item { padding: 20px 12px; position: relative; }
.proof-item:not(:last-child)::after {
  content: ''; position: absolute; right: 0; top: 20%; height: 60%;
  width: 1px; background: rgba(255,255,255,0.06);
}
.proof-num {
  font-weight: 700; font-size: clamp(32px, 3.5vw, 46px);
  color: var(--white); line-height: 1; margin-bottom: 6px;
}
.proof-num .a { color: var(--red); }
.proof-label { font-size: 12px; color: var(--gray-400); letter-spacing: 0.5px; line-height: 1.4; }

/* ============================================
   SECTIONS
   ============================================ */
.section { padding: var(--section-pad) var(--pad-x); position: relative; }
.s-dark { background: var(--navy-deep); }
.s-mid { background: var(--navy); }
.s-inner { max-width: var(--max-w); margin: 0 auto; }
.s-label {
  display: inline-block; font-size: 11px; font-weight: 600;
  letter-spacing: 3px; text-transform: uppercase; color: var(--red); margin-bottom: 20px;
}
.s-label::before {
  content: ''; display: inline-block; width: 24px; height: 1px;
  background: var(--red); margin-right: 12px; vertical-align: middle;
}
.s-title {
  font-weight: 700; font-size: clamp(30px, 3.8vw, 46px);
  color: var(--white); line-height: 1.15; margin-bottom: 20px;
}
.s-sub {
  font-size: clamp(16px, 1.5vw, 19px); font-weight: 300;
  color: var(--gray-300); max-width: 660px; line-height: 1.7; margin-bottom: 56px;
}

/* ============================================
   PROBLEM (WHY)
   ============================================ */
.problem-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 72px; align-items: start;
}
.problem-text p { font-size: 16px; color: var(--gray-300); line-height: 1.8; margin-bottom: 18px; }
.problem-text strong { color: var(--white); font-weight: 600; }
.problem-callout {
  padding: 44px; border-left: 3px solid var(--red);
  background: rgba(196,30,30,0.03);
}
.problem-callout .big { font-weight: 700; font-size: 46px; color: var(--red); line-height: 1; margin-bottom: 10px; }
.problem-callout .med { font-size: 17px; font-weight: 500; color: var(--white); line-height: 1.5; margin-bottom: 10px; }
.problem-callout .sm { font-size: 14px; color: var(--gray-400); line-height: 1.6; }

/* ============================================
   TAGLINE BREAK
   ============================================ */
.break {
  padding: clamp(72px, 10vh, 140px) var(--pad-x);
  text-align: center; background: var(--navy);
  border-top: 1px solid rgba(255,255,255,0.04);
  border-bottom: 1px solid rgba(255,255,255,0.04);
  position: relative; overflow: hidden;
}
.break::before {
  content: ''; position: absolute; top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(196,30,30,0.05) 0%, transparent 70%);
  pointer-events: none;
}
.break h2 {
  font-weight: 700; font-size: clamp(32px, 4.5vw, 58px);
  color: var(--white); line-height: 1.1; position: relative; z-index: 1;
}
.break h2 em { font-style: normal; color: var(--red); }
.break .sub {
  font-size: 15px; font-weight: 300; color: var(--gray-400);
  margin-top: 20px; letter-spacing: 0.5px; position: relative; z-index: 1;
}

/* ============================================
   NETWORK-AGNOSTIC (HOW)
   ============================================ */
.net-split {
  display: grid; grid-template-columns: 1fr 1fr; gap: 2px;
}
.net-card {
  padding: 44px 36px; background: var(--navy-mid); transition: background 0.4s;
  position: relative;
}
.net-card:hover { background: var(--navy-light); }
.net-card::before {
  content: ''; position: absolute; top: 44px; left: 0;
  width: 3px; height: 24px; background: var(--red);
}
.net-card h3 { font-weight: 600; font-size: 17px; color: var(--white); margin-bottom: 10px; }
.net-card p { font-size: 15px; color: var(--gray-300); line-height: 1.7; }

/* Network badge row */
.net-badges {
  display: flex; gap: 12px; margin-top: 48px; flex-wrap: wrap;
}
.net-badge {
  padding: 10px 24px; border: 1px solid rgba(255,255,255,0.08);
  font-size: 13px; font-weight: 600; letter-spacing: 1px;
  text-transform: uppercase; color: var(--gray-300);
}
.net-badge.own { border-color: var(--red); color: var(--white); }

/* ============================================
   OPERATING MODEL (HOW — 4 PHASES)
   ============================================ */
.phases {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 2px; margin-bottom: 72px;
}
.phase {
  padding: 40px 28px; background: var(--navy-mid);
  position: relative; transition: background 0.4s;
}
.phase:hover { background: var(--navy-light); }
.phase-n { font-weight: 700; font-size: 44px; color: rgba(196,30,30,0.2); line-height: 1; margin-bottom: 14px; }
.phase h3 { font-weight: 600; font-size: 17px; color: var(--white); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 1px; }
.phase p { font-size: 14px; color: var(--gray-300); line-height: 1.7; }

/* ============================================
   ACCOUNTABILITY TABLE
   ============================================ */
.acc-table-wrap { margin-top: 56px; overflow-x: auto; }
.acc-table {
  width: 100%; border-collapse: collapse;
  font-size: 14px;
}
.acc-table thead th {
  text-align: left; padding: 14px 20px;
  font-size: 11px; font-weight: 600; letter-spacing: 2px; text-transform: uppercase;
  color: var(--gray-400); border-bottom: 1px solid rgba(255,255,255,0.08);
}
.acc-table tbody td {
  padding: 14px 20px; border-bottom: 1px solid rgba(255,255,255,0.04);
  color: var(--gray-300);
}
.acc-table tbody td:first-child { color: var(--white); font-weight: 500; }
.acc-table .target { color: var(--gray-400); }
.acc-table .green { color: #34D399; font-weight: 600; }
.acc-table .red-text { color: var(--red); font-weight: 600; }

/* ============================================
   TAKEOVER PHASES
   ============================================ */
.tk-phases {
  display: grid; grid-template-columns: repeat(4, 1fr); gap: 2px; margin: 48px 0;
}
.tk-phase {
  padding: 36px 28px; background: var(--navy-mid); transition: background 0.4s;
  border-top: 3px solid transparent;
}
.tk-phase:hover { background: var(--navy-light); }
.tk-phase:nth-child(1) { border-top-color: var(--red); }
.tk-phase .tk-label {
  font-size: 11px; font-weight: 600; letter-spacing: 2px;
  text-transform: uppercase; color: var(--red); margin-bottom: 4px;
}
.tk-phase .tk-time {
  font-size: 11px; color: var(--gray-500); letter-spacing: 1px;
  text-transform: uppercase; margin-bottom: 14px;
}
.tk-phase h3 { font-weight: 600; font-size: 17px; color: var(--white); margin-bottom: 10px; }
.tk-phase p { font-size: 14px; color: var(--gray-300); line-height: 1.7; }

/* ============================================
   ABOUT / COMPANY
   ============================================ */
.about-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 72px; align-items: start;
}
.about-text p { font-size: 16px; color: var(--gray-300); line-height: 1.8; margin-bottom: 20px; }
.about-text strong { color: var(--white); font-weight: 600; }
.belief-panel {
  padding: 44px; background: var(--navy-mid); border-top: 3px solid var(--red);
}
.belief-panel h3 { font-weight: 600; font-size: 19px; color: var(--white); margin-bottom: 24px; }
.belief-item { padding: 16px 0; border-bottom: 1px solid rgba(255,255,255,0.04); }
.belief-item:last-child { border-bottom: none; }
.belief-item h4 {
  font-size: 13px; font-weight: 600; letter-spacing: 1px;
  text-transform: uppercase; color: var(--red); margin-bottom: 6px;
}
.belief-item p { font-size: 15px; color: var(--gray-300); line-height: 1.6; }
.vision-seed {
  margin-top: 36px; padding-top: 36px;
  border-top: 1px solid rgba(255,255,255,0.06);
}
.vision-seed p { font-family: var(--font-serif); font-size: 19px; font-style: italic; color: var(--gray-300); line-height: 1.6; }

/* ============================================
   CONTACT
   ============================================ */
.contact-center { max-width: 800px; margin: 0 auto; text-align: center; }
.contact-center .s-sub { margin-left: auto; margin-right: auto; }
.contact-form { max-width: 560px; margin: 0 auto; text-align: left; }
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-bottom: 20px; }
.form-group { margin-bottom: 20px; }
.form-group label {
  display: block; font-size: 11px; font-weight: 600;
  letter-spacing: 1.5px; text-transform: uppercase;
  color: var(--gray-400); margin-bottom: 8px;
}
.form-group input, .form-group textarea, .form-group select {
  width: 100%; padding: 14px 16px; background: var(--navy-mid);
  border: 1px solid rgba(255,255,255,0.06); color: var(--white);
  font-family: var(--font-body); font-size: 16px; outline: none; transition: border-color 0.3s;
  border-radius: 0; -webkit-appearance: none; -moz-appearance: none; appearance: none;
}
.form-group input:focus, .form-group textarea:focus, .form-group select:focus { border-color: var(--red); }
.form-group textarea { height: 120px; resize: vertical; }
.form-group select {
  appearance: none; cursor: pointer;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='8' viewBox='0 0 12 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M1 1.5L6 6.5L11 1.5' stroke='%236B7B8D' stroke-width='1.5'/%3E%3C/svg%3E");
  background-repeat: no-repeat; background-position: right 16px center;
}
.form-group select option { background: var(--navy); color: var(--white); }
.form-submit { text-align: center; margin-top: 28px; }
.phone-line { margin-top: 28px; font-size: 14px; color: var(--gray-400); text-align: center; }
.phone-line a { color: var(--white); font-weight: 600; transition: color 0.3s; }
.phone-line a:hover { color: var(--red); }

/* ============================================
   FOOTER
   ============================================ */
.footer {
  padding: 44px var(--pad-x);
  border-top: 1px solid rgba(255,255,255,0.04);
  background: var(--navy-deep);
}
.footer-inner {
  max-width: var(--max-w); margin: 0 auto;
  display: flex; justify-content: space-between; align-items: center;
}
.footer-left { display: flex; align-items: center; gap: 28px; }
.footer-logo-img { height: 24px; width: auto; opacity: 0.5; }
.footer-copy { font-size: 13px; color: var(--gray-500); }
.footer-descriptor { font-size: 12px; color: var(--gray-500); font-style: italic; margin-top: 4px; }
.footer-links { display: flex; gap: 28px; }
.footer-links a { font-size: 13px; color: var(--gray-400); transition: color 0.3s; }
.footer-links a:hover { color: var(--white); }

/* ============================================
   ANIMATIONS
   ============================================ */
@keyframes fadeUp { to { opacity: 1; transform: translateY(0); } }
@keyframes pulse { 0%, 100% { opacity: 0.3; } 50% { opacity: 1; } }
.reveal {
  opacity: 0; transform: translateY(36px);
  transition: opacity 0.8s cubic-bezier(0.16,1,0.3,1), transform 0.8s cubic-bezier(0.16,1,0.3,1);
}
.reveal.vis { opacity: 1; transform: translateY(0); }
.rd1 { transition-delay: 0.1s; } .rd2 { transition-delay: 0.2s; }
.rd3 { transition-delay: 0.3s; } .rd4 { transition-delay: 0.35s; }

/* ============================================
   RESPONSIVE
   ============================================ */
@media (max-width: 900px) {
  .nav-links { display: none; }
  .nav-toggle { display: block; }
  .nav-links.open {
    display: flex; flex-direction: column; position: absolute;
    top: 72px; left: 0; right: 0;
    background: rgba(6,14,24,0.98); backdrop-filter: blur(20px);
    padding: 32px var(--pad-x); gap: 24px;
    border-bottom: 1px solid rgba(255,255,255,0.04);
  }
  .nav-links.open .nav-cta {
    text-align: center; padding: 14px 24px !important;
    border: 1px solid var(--red) !important;
  }
  .proof-grid { grid-template-columns: repeat(2, 1fr); }
  .proof-item:nth-child(2)::after { display: none; }
  .problem-grid, .about-grid { grid-template-columns: 1fr; gap: 44px; }
  .phases, .tk-phases { grid-template-columns: 1fr 1fr; }
  .net-split { grid-template-columns: 1fr; }
  .form-row { grid-template-columns: 1fr; gap: 0; }
  .footer-inner { flex-direction: column; gap: 20px; text-align: center; }
  .footer-left { flex-direction: column; gap: 8px; }
  .footer-links { flex-wrap: wrap; justify-content: center; }
  .scroll-ind { display: none; }
}

@media (max-width: 600px) {
  /* Prevent iOS zoom on input focus — inputs must be 16px+ */
  .form-group input, .form-group textarea, .form-group select {
    font-size: 16px;
  }

  /* Tighten overall padding for phone screens */
  :root {
    --pad-x: 20px;
    --section-pad: 64px;
  }

  /* Nav */
  .nav { padding: 0 20px; height: 64px; }
  .nav-logo-img { height: 28px; }
  .nav-links.open { top: 64px; padding: 28px 20px; }

  /* Hero */
  .hero {
    min-height: auto;
    padding: 120px 20px 64px;
  }
  .hero h1 {
    font-size: 36px;
    line-height: 1.1;
    margin-bottom: 20px;
  }
  .hero-belief {
    font-size: 14px;
    margin-bottom: 20px;
  }
  .hero-belief::before { width: 20px; margin-right: 10px; }
  .hero-sub { font-size: 16px; margin-bottom: 14px; }
  .hero-sub-sm { font-size: 14px; margin-bottom: 32px; }
  .hero-ctas {
    flex-direction: column;
    gap: 12px;
    width: 100%;
  }
  .hero-ctas .btn-primary,
  .hero-ctas .btn-outline {
    width: 100%;
    justify-content: center;
    text-align: center;
  }

  /* Proof bar */
  .proof { padding: 40px 20px; }
  .proof-grid { grid-template-columns: 1fr 1fr; gap: 8px; }
  .proof-item { padding: 16px 8px; }
  .proof-item:not(:last-child)::after { display: none; }
  .proof-num { font-size: 28px; }
  .proof-label { font-size: 11px; }

  /* Section titles */
  .s-title { font-size: 28px; }
  .s-sub { font-size: 15px; margin-bottom: 40px; }
  .s-label { font-size: 10px; letter-spacing: 2.5px; }

  /* Problem callout */
  .problem-callout { padding: 28px; }
  .problem-callout .big { font-size: 36px; }
  .problem-callout .med { font-size: 15px; }
  .problem-text p { font-size: 15px; }

  /* Break / tagline */
  .break { padding: 56px 20px; }
  .break h2 { font-size: 28px; }

  /* Phases — single column on phones */
  .phases, .tk-phases { grid-template-columns: 1fr; }
  .phase, .tk-phase { padding: 32px 24px; }
  .phase-n { font-size: 36px; }

  /* Network cards */
  .net-card { padding: 32px 24px; }
  .net-badges { gap: 8px; }
  .net-badge { padding: 8px 16px; font-size: 11px; }

  /* Accountability table */
  .acc-table-wrap { margin-left: -20px; margin-right: -20px; padding: 0 20px; }
  .acc-table thead th { font-size: 10px; padding: 10px 12px; white-space: nowrap; }
  .acc-table tbody td { font-size: 13px; padding: 10px 12px; }

  /* About */
  .about-text p { font-size: 15px; }
  .belief-panel { padding: 32px 24px; }
  .belief-panel h3 { font-size: 17px; }
  .belief-item h4 { font-size: 12px; }
  .belief-item p { font-size: 14px; }
  .vision-seed p { font-size: 17px; }

  /* Contact form */
  .contact-center .s-title { font-size: 26px; }
  .form-group label { font-size: 10px; }
  .form-group input, .form-group textarea, .form-group select {
    padding: 14px 14px;
  }
  .btn-primary { width: 100%; justify-content: center; padding: 16px 24px; }
  .btn-outline { width: 100%; justify-content: center; }

  /* Footer */
  .footer { padding: 32px 20px; }
  .footer-links { gap: 16px; }
  .footer-links a { font-size: 12px; }
  .footer-copy { font-size: 12px; }

  /* Central accountability card */
  .net-card p, .diff-item p { font-size: 14px; }

  /* Takeover bottom text */
  .s-inner > p { font-size: 15px !important; }
}

/* iPhone SE / very small screens */
@media (max-width: 380px) {
  .hero h1 { font-size: 30px; }
  .proof-num { font-size: 24px; }
  .s-title { font-size: 24px; }
  .break h2 { font-size: 24px; }
  .phase-n { font-size: 30px; }
  .problem-callout .big { font-size: 30px; }
}

/* Safe area for notched iPhones */
@supports (padding: env(safe-area-inset-bottom)) {
  .footer {
    padding-bottom: calc(32px + env(safe-area-inset-bottom));
  }
  .nav {
    padding-top: env(safe-area-inset-top);
  }
}

/* ============================================
   LARGE DESKTOP (1440px+)
   ============================================ */
@media (min-width: 1440px) {
  :root {
    --max-w: 1280px;
    --pad-x: clamp(80px, 10vw, 200px);
    --section-pad: clamp(120px, 12vh, 180px);
  }

  /* Hero scales up */
  .hero {
    padding-top: 20vh;
    padding-bottom: 14vh;
  }
  .hero h1 { font-size: 80px; }
  .hero-sub { font-size: 21px; max-width: 700px; }
  .hero-sub-sm { font-size: 16px; max-width: 660px; }
  .hero-belief { font-size: 17px; }

  /* Proof bar — more room */
  .proof { padding: 72px var(--pad-x); }
  .proof-num { font-size: 54px; }
  .proof-label { font-size: 13px; }

  /* Section typography */
  .s-title { font-size: 52px; }
  .s-sub { font-size: 20px; max-width: 720px; }

  /* Problem */
  .problem-grid { gap: 100px; }
  .problem-callout { padding: 56px; }
  .problem-callout .big { font-size: 56px; }
  .problem-text p { font-size: 18px; }

  /* Break */
  .break { padding: 140px var(--pad-x); }
  .break h2 { font-size: 68px; }

  /* Phases */
  .phase { padding: 48px 36px; }
  .phase-n { font-size: 52px; }
  .phase h3 { font-size: 18px; }
  .phase p { font-size: 15px; }

  /* Network cards */
  .net-card { padding: 52px 44px; }
  .net-card h3 { font-size: 19px; }
  .net-card p { font-size: 16px; }

  /* About */
  .about-grid { gap: 100px; }
  .about-text p { font-size: 18px; }
  .belief-panel { padding: 52px; }
  .vision-seed p { font-size: 21px; }

  /* Takeover */
  .tk-phase { padding: 44px 36px; }

  /* Table */
  .acc-table thead th { font-size: 12px; padding: 16px 24px; }
  .acc-table tbody td { font-size: 15px; padding: 16px 24px; }

  /* Contact */
  .contact-form { max-width: 620px; }
}

/* ============================================
   ULTRAWIDE / 4K (1920px+)
   ============================================ */
@media (min-width: 1920px) {
  :root {
    --max-w: 1400px;
    --pad-x: clamp(120px, 14vw, 320px);
    --section-pad: clamp(140px, 14vh, 220px);
  }

  /* Hero — cinematic */
  .hero {
    padding-top: 22vh;
    padding-bottom: 16vh;
  }
  .hero h1 { font-size: 92px; }
  .hero-sub { font-size: 23px; max-width: 760px; }
  .hero-sub-sm { font-size: 17px; max-width: 700px; }
  .hero-belief { font-size: 18px; margin-bottom: 36px; }

  /* Proof */
  .proof { padding: 80px var(--pad-x); }
  .proof-num { font-size: 60px; }
  .proof-label { font-size: 14px; }
  .proof-grid { gap: 40px; }

  /* Sections */
  .s-title { font-size: 58px; }
  .s-sub { font-size: 22px; max-width: 780px; }

  /* Problem */
  .problem-callout .big { font-size: 64px; }
  .problem-text p { font-size: 19px; }

  /* Break */
  .break { padding: 180px var(--pad-x); }
  .break h2 { font-size: 76px; }

  /* Cards / phases scale */
  .phase { padding: 56px 44px; }
  .phase p { font-size: 16px; }
  .net-card { padding: 60px 52px; }
  .net-card p { font-size: 17px; }
  .about-text p { font-size: 19px; }
  .belief-panel { padding: 60px; }
  .vision-seed p { font-size: 23px; }

  /* Wider container for proof bar only — uses full bleed well */
  .proof-inner { max-width: 1400px; }
}

/* ============================================
   SUPER ULTRAWIDE (2560px+) — cap it
   ============================================ */
@media (min-width: 2560px) {
  :root {
    --max-w: 1500px;
    --pad-x: max(200px, 18vw);
  }

  .hero h1 { font-size: 100px; }
  .break h2 { font-size: 84px; }
  .s-title { font-size: 64px; }
  .proof-num { font-size: 64px; }

  /* Cap padding so it doesn't get absurd */
  .hero { padding-left: max(200px, 18vw); padding-right: max(200px, 18vw); }
}
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav" id="nav">
  <a href="#home" class="nav-logo">
    <img src="data:image/png;base64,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" alt="Trident Chargers" class="nav-logo-img">
  </a>
  <ul class="nav-links" id="navLinks">
    <li><a href="#model">The Model</a></li>
    <li><a href="#takeovers">Takeovers</a></li>
    <li><a href="#company">Company</a></li>
    <li><a href="#contact" class="nav-cta">Schedule Consultation</a></li>
  </ul>
  <button class="nav-toggle" id="navToggle" aria-label="Menu"><span></span><span></span><span></span></button>
</nav>

<!-- ============================================
     HERO — WHY
     ============================================ -->
<section class="hero" id="home">
  <div class="hero-content">
    <p class="hero-belief">Infrastructure without accountability destroys asset value.</p>
    <h1>Infrastructure<br>Requires <em>Operators.</em></h1>
    <p class="hero-sub">EV charging was deployed across institutional portfolios without a management discipline. Assets were installed. Accountability was not.</p>
    <p class="hero-sub-sm">Trusted by institutional real estate owners to manage EV charging performance across existing networks — including ChargePoint and Blink. You own the assets. We run the performance.</p>
    <div class="hero-ctas">
      <a href="#contact" class="btn-primary">Schedule Consultation <svg viewBox="0 0 16 16" fill="none"><path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></a>
      <a href="#model" class="btn-outline">See How It Works</a>
    </div>
  </div>
  <div class="scroll-ind"><span>Scroll</span><div class="line"></div></div>
</section>

<!-- PROOF -->
<section class="proof">
  <div class="proof-inner">
    <div class="proof-grid">
      <div class="proof-item reveal">
        <div class="proof-num"><span class="ctr" data-t="30">0</span><span class="a">+</span></div>
        <div class="proof-label">Active Locations — Pricing & Service</div>
      </div>
      <div class="proof-item reveal rd1">
        <div class="proof-num">Network<span class="a">-Agnostic</span></div>
        <div class="proof-label">Any Charger. Any Network. Any Condition.</div>
      </div>
      <div class="proof-item reveal rd2">
        <div class="proof-num">50<span class="a">-State</span></div>
        <div class="proof-label">Coverage</div>
      </div>
      <div class="proof-item reveal rd3">
        <div class="proof-num">24<span class="a">/7</span></div>
        <div class="proof-label">Monitoring & Escalation</div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================
     THE PROBLEM — WHY (expanded)
     ============================================ -->
<section class="section s-dark" id="problem">
  <div class="s-inner">
    <div class="reveal">
      <span class="s-label">The Problem</span>
      <h2 class="s-title">EV Charging Fails in the Gaps Between<br>Installation and Ownership</h2>
    </div>
    <div class="problem-grid">
      <div class="problem-text reveal">
        <p>Most property owners deployed chargers because they had to — tenant demand, ESG mandates, competitive pressure. <strong>Nobody planned for what happens after installation.</strong></p>
        <p>Chargers go offline. Pricing stays static. Maintenance becomes reactive. Property teams inherit infrastructure they were never equipped to manage. Reporting stops at "usage" — not asset economics.</p>
        <p>The result: <strong>unmanaged exposure on an asset class that should generate revenue.</strong></p>
      </div>
      <div class="problem-callout reveal rd2">
        <div class="big">$500K+</div>
        <div class="med">Annual losses in a single institutional portfolio — before Trident stepped in.</div>
        <div class="sm">We assessed the portfolio, identified the failures, and are executing a full turnaround — converting it from a cost center into a revenue-generating asset class.</div>
      </div>
    </div>
  </div>
</section>

<!-- BREAK — Belief statement -->
<div class="break">
  <h2 class="reveal">From Cost Center to<br><em>Performing Asset.</em></h2>
  <p class="sub reveal rd1">That's what an operator does.</p>
</div>

<!-- ============================================
     NETWORK-AGNOSTIC — HOW (part 1)
     ============================================ -->
<section class="section s-dark">
  <div class="s-inner">
    <div class="reveal">
      <span class="s-label">How We're Different</span>
      <h2 class="s-title">The Operating Layer<br>Above Charging Networks</h2>
      <p class="s-sub">Most companies run within their own network. Trident governs performance across an entire portfolio, regardless of who installed the chargers.</p>
    </div>
    <div class="net-split">
      <div class="net-card reveal">
        <h3>Vendor Independence</h3>
        <p>Institutional owners shouldn't be locked into a single ecosystem to achieve performance. We manage infrastructure across Blink, ChargePoint, non-networked hardware, and Trident-managed stacks — standardizing performance, reporting, and accountability regardless of what's in the ground.</p>
      </div>
      <div class="net-card reveal rd1">
        <h3>Central Accountability</h3>
        <p>One operator. One reporting cadence. One set of performance standards. Regardless of what hardware is in the ground or what network name is on the station, Trident governs performance at the portfolio level.</p>
      </div>
      <div class="net-card reveal rd2">
        <h3>Performance Governance</h3>
        <p>We don't passively monitor. We set KPIs, enforce SLAs, run quarterly pricing reviews, execute preventative maintenance, and report underwriting versus actual variance — the way an asset manager would, not a vendor.</p>
      </div>
      <div class="net-card reveal rd3">
        <h3>Your Infrastructure. Your Choice.</h3>
        <p>Hardware-agnostic. Networked or non-networked. If a better option emerges, you switch without replacing your management layer. We select and deploy the best-fit equipment for each site — and we're never the reason you can't move.</p>
      </div>
    </div>
    <div class="net-badges reveal">
      <span class="net-badge own">Trident Managed</span>
      <span class="net-badge">Blink</span>
      <span class="net-badge">ChargePoint</span>
      <span class="net-badge">OCPP Networks</span>
      <span class="net-badge">Non-Networked</span>
    </div>
  </div>
</section>

<!-- ============================================
     OPERATING MODEL — HOW (part 2)
     ============================================ -->
<section class="section s-mid" id="model">
  <div class="s-inner">
    <div class="reveal">
      <span class="s-label">The Model</span>
      <h2 class="s-title">Underwrite. Govern. Optimize. Report.</h2>
      <p class="s-sub">We don't sell chargers and disappear. We embed inside your portfolio and take full ownership of the lifecycle — then prove it with numbers every quarter.</p>
    </div>
    <div class="phases">
      <div class="phase reveal">
        <div class="phase-n">01</div>
        <h3>Underwrite</h3>
        <p>We model site and portfolio economics: utilization assumptions, pricing strategy, energy costs, margin targets, and payback thresholds. Every deployment starts with defensible numbers.</p>
      </div>
      <div class="phase reveal rd1">
        <div class="phase-n">02</div>
        <h3>Govern</h3>
        <p>Defined KPIs, service level agreements, escalation paths, and performance thresholds. Semi-annual preventive maintenance — on-site inspections covering hardware verification, payment testing, electrical safety, and warranty eligibility. Accountability is structural — not a promise.</p>
      </div>
      <div class="phase reveal rd2">
        <div class="phase-n">03</div>
        <h3>Optimize</h3>
        <p>Quarterly pricing reviews. Idle fee strategy. Preventative maintenance cadence. Root-cause reliability work. Upgrade and replacement recommendations when economics demand it.</p>
      </div>
      <div class="phase reveal rd3">
        <div class="phase-n">04</div>
        <h3>Report</h3>
        <p>Monthly portfolio dashboards. Quarterly performance memos with underwriting versus actual variance. Underperformance watchlist with corrective action plans. Full P&L transparency.</p>
      </div>
    </div>

    <!-- Accountability Table -->
    <div class="reveal">
      <span class="s-label">Accountability Standards</span>
      <h2 class="s-title" style="margin-bottom: 12px; font-size: clamp(24px, 3vw, 32px);">Performance Is a Contract. Not a Claim.</h2>
      <p style="font-size: 15px; color: var(--gray-400); margin-bottom: 12px;">Illustrative KPI framework — actual targets set during portfolio onboarding.</p>
    </div>
    <div class="acc-table-wrap reveal rd1">
      <table class="acc-table">
        <thead><tr><th>KPI</th><th>Target</th><th>Reporting</th></tr></thead>
        <tbody>
          <tr><td>Network Uptime</td><td class="target">≥ 98.0%</td><td>Monthly</td></tr>
          <tr><td>Mean Time to Repair</td><td class="target">≤ 72 hours</td><td>Monthly</td></tr>
          <tr><td>Failed Transaction Rate</td><td class="target">&lt; 2%</td><td>Monthly</td></tr>
          <tr><td>Revenue per Port</td><td class="target">Per underwriting</td><td>Monthly</td></tr>
          <tr><td>Pricing Review Cadence</td><td class="target">Quarterly</td><td>Quarterly</td></tr>
          <tr><td>Underwriting vs. Actual Variance</td><td class="target">±10% threshold</td><td>Quarterly</td></tr>
          <tr><td>Preventative Maintenance</td><td class="target">100% completion</td><td>Quarterly</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- ============================================
     TAKEOVERS — WHAT
     ============================================ -->
<section class="section s-dark" id="takeovers">
  <div class="s-inner">
    <div class="reveal">
      <span class="s-label">Takeovers</span>
      <h2 class="s-title">Replace Underperformance.<br>Restore Asset Value.</h2>
      <p class="s-sub">The largest opportunity in EV charging isn't new installs. It's the installed base that nobody's managing. Networks report activity. Trident reports performance.</p>
    </div>

    <div class="tk-phases">
      <div class="tk-phase reveal">
        <div class="tk-label">Phase 1</div>
        <div class="tk-time">0–30 Days</div>
        <h3>Stabilize</h3>
        <p>Uptime triage and critical repairs. Connectivity and commissioning audit. Ticketing and escalation standardization. Immediate leakage reduction.</p>
      </div>
      <div class="tk-phase reveal rd1">
        <div class="tk-label">Phase 2</div>
        <div class="tk-time">30–60 Days</div>
        <h3>Govern</h3>
        <p>KPI baselining and SLA standards. Site-level underwriting models. Portfolio dashboard setup. Underperformance triggers and escalation rules.</p>
      </div>
      <div class="tk-phase reveal rd2">
        <div class="tk-label">Phase 3</div>
        <div class="tk-time">60–120 Days</div>
        <h3>Optimize</h3>
        <p>Pricing strategy rollout. Idle fee design and enforcement. Preventative maintenance rhythm. Margin controls and cost discipline.</p>
      </div>
      <div class="tk-phase reveal rd3">
        <div class="tk-label">Phase 4</div>
        <div class="tk-time">Ongoing</div>
        <h3>Decide</h3>
        <p>Keep-as-is with Trident governance. Selective upgrades where warranted. Rip-and-replace only when economics require it. Your call, our recommendation.</p>
      </div>
    </div>

    <div class="reveal" style="margin-top: 48px;">
      <p style="font-size: 16px; color: var(--gray-300); max-width: 640px; line-height: 1.8;">We take over underperforming portfolios across Blink, ChargePoint, and legacy vendor installs — stabilize performance, institute governance, and restore asset value without forcing an immediate rip-and-replace. <strong style="color: var(--white);">Owners don't need another dashboard. They need an operator accountable to outcomes.</strong></p>
    </div>
  </div>
</section>

<!-- BREAK 2 -->
<div class="break">
  <h2 class="reveal">You Own the Assets.<br><em>We Run the Performance.</em></h2>
</div>

<!-- ============================================
     COMPANY — WHY (deeper)
     ============================================ -->
<section class="section s-dark" id="company">
  <div class="s-inner">
    <div class="reveal">
      <span class="s-label">Company</span>
      <h2 class="s-title">Why Trident Exists</h2>
    </div>
    <div class="about-grid">
      <div class="about-text reveal">
        <p>EV charging became infrastructure before anyone built a management discipline around it. Institutional portfolios didn't need more products. <strong>They needed an operator.</strong></p>
        <p>Trident was built by a former Navy SEAL with a simple conviction: infrastructure doesn't fail because of bad hardware — it fails because nobody's actually running it. Most companies in this space sell equipment or license software and move on. Trident stays.</p>
        <p>We embed inside institutional real estate portfolios and take full ownership of the lifecycle — because that's the only way to guarantee performance at scale. The discipline comes from environments where systems have to work under stress, processes have to be documented, and accountability isn't optional.</p>
        <p>We're not building a startup. We're building an infrastructure company. Steady, disciplined, and designed to compound over time.</p>
        <div class="vision-seed">
          <p>Charging infrastructure is the foundation. What we build on top of it is the future.</p>
        </div>
      </div>
      <div class="belief-panel reveal rd2">
        <h3>What We Believe</h3>
        <div class="belief-item">
          <h4>Infrastructure requires accountability</h4>
          <p>Every charger is a liability until someone's accountable for it. We treat every unit in your portfolio as our responsibility — monitored, maintained, and performing to standard.</p>
        </div>
        <div class="belief-item">
          <h4>Vendor lock-in is institutional risk</h4>
          <p>Owners should never be dependent on a single ecosystem. We manage across networks because your infrastructure decisions should be yours.</p>
        </div>
        <div class="belief-item">
          <h4>Performance must be governed like an asset class</h4>
          <p>Reporting must speak the language of ownership: NOI, yield, variance. Not usage summaries — asset economics.</p>
        </div>
        <div class="belief-item">
          <h4>Earn the relationship, then scale it</h4>
          <p>Crawl, walk, run. We prove the model at every stage before expanding. No shortcuts. Every number on paper must be defensible.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============================================
     CONTACT
     ============================================ -->
<section class="section s-mid" id="contact">
  <div class="s-inner">
    <div class="contact-center">
      <div class="reveal">
        <span class="s-label">Get Started</span>
        <h2 class="s-title">Schedule an Enterprise<br>Consultation</h2>
        <p class="s-sub">Whether you're managing an existing portfolio, evaluating a new deployment, or replacing an underperforming vendor — we'll walk you through what Trident does and what it means for your properties.</p>
      </div>
      <div id="formWrap" class="reveal rd1">
        <form class="contact-form" id="contactForm">
          <div class="form-row">
            <div class="form-group">
              <label for="fname">Name</label>
              <input type="text" id="fname" required>
            </div>
            <div class="form-group">
              <label for="fcompany">Company</label>
              <input type="text" id="fcompany" required>
            </div>
          </div>
          <div class="form-row">
            <div class="form-group">
              <label for="frole">Title / Role</label>
              <input type="text" id="frole">
            </div>
            <div class="form-group">
              <label for="femail">Email</label>
              <input type="email" id="femail" required>
            </div>
          </div>
          <div class="form-group">
            <label for="fneed">What best describes your need?</label>
            <select id="fneed">
              <option value="" disabled selected>Select one</option>
              <option value="new">New portfolio deployment</option>
              <option value="mgmt">Existing portfolio needs management</option>
              <option value="replace">Replacing an underperforming operator</option>
              <option value="eval">Evaluating Trident for portfolio companies</option>
              <option value="other">Other</option>
            </select>
          </div>
          <div class="form-group">
            <label for="fportfolio">Portfolio Size</label>
            <select id="fportfolio">
              <option value="" disabled selected>Approximate portfolio size</option>
              <option value="u1k">Under 1,000 units</option>
              <option value="1k5k">1,000 – 5,000 units</option>
              <option value="5k20k">5,000 – 20,000 units</option>
              <option value="20kp">20,000+ units</option>
            </select>
          </div>
          <div class="form-group">
            <label for="fmsg">Message</label>
            <textarea id="fmsg" placeholder="Tell us about your portfolio, current challenges, or what you're looking for."></textarea>
          </div>
          <div class="form-submit">
            <button type="submit" class="btn-primary" id="submitBtn">Submit Request <svg viewBox="0 0 16 16" fill="none"><path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
          </div>
          <p class="phone-line">Or call directly: <a href="tel:+18336115965">(833) 611-5965</a></p>
        </form>
        <!-- Success state (hidden by default) -->
        <div id="formSuccess" style="display:none; text-align:center; padding: 80px 20px;">
          <div style="width:64px;height:64px;border-radius:50%;background:rgba(196,30,30,0.1);border:2px solid var(--red);display:inline-flex;align-items:center;justify-content:center;margin-bottom:24px;">
            <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="#C41E1E" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
          </div>
          <h3 style="font-size:24px;color:var(--white);font-weight:600;margin-bottom:12px;">Request Received</h3>
          <p style="font-size:16px;color:var(--gray-300);max-width:400px;margin:0 auto 24px;">Thank you. A member of our team will be in touch within 24 hours.</p>
          <button class="btn-outline" id="resetBtn" type="button">Submit Another Request</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="footer">
  <div class="footer-inner">
    <div class="footer-left">
      <img src="data:image/png;base64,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" alt="Trident Chargers" class="footer-logo-img">
      <div>
        <div class="footer-copy">&copy; 2025 Trident Chargers, LLC. All rights reserved.</div>
        <div class="footer-descriptor">Institutional, network-agnostic EV infrastructure management.</div>
      </div>
    </div>
    <div class="footer-links">
      <a href="#home">Home</a>
      <a href="#model">The Model</a>
      <a href="#takeovers">Takeovers</a>
      <a href="#company">Company</a>
      <a href="#contact">Contact</a>
    </div>
  </div>
</footer>

<!-- SCRIPTS -->
<script>
(function() {
  'use strict';

  // ====== NAV SCROLL EFFECT ======
  var nav = document.getElementById('nav');
  function checkScroll() {
    if (window.scrollY > 50) {
      nav.classList.add('scrolled');
    } else {
      nav.classList.remove('scrolled');
    }
  }
  window.addEventListener('scroll', checkScroll);
  checkScroll();

  // ====== MOBILE MENU ======
  var toggle = document.getElementById('navToggle');
  var navLinks = document.getElementById('navLinks');
  
  toggle.addEventListener('click', function() {
    navLinks.classList.toggle('open');
    // Animate hamburger to X
    var spans = toggle.querySelectorAll('span');
    if (navLinks.classList.contains('open')) {
      spans[0].style.transform = 'rotate(45deg) translate(5px, 5px)';
      spans[1].style.opacity = '0';
      spans[2].style.transform = 'rotate(-45deg) translate(5px, -5px)';
    } else {
      spans[0].style.transform = 'none';
      spans[1].style.opacity = '1';
      spans[2].style.transform = 'none';
    }
  });

  // Close menu when clicking a link
  var menuLinks = navLinks.querySelectorAll('a');
  for (var i = 0; i < menuLinks.length; i++) {
    menuLinks[i].addEventListener('click', function() {
      navLinks.classList.remove('open');
      var spans = toggle.querySelectorAll('span');
      spans[0].style.transform = 'none';
      spans[1].style.opacity = '1';
      spans[2].style.transform = 'none';
    });
  }

  // ====== SMOOTH SCROLL FOR ALL ANCHOR LINKS ======
  function smoothScroll(targetId) {
    var target = document.querySelector(targetId);
    if (!target) return;
    var offset = 72; // nav height
    var targetPos = target.getBoundingClientRect().top + window.scrollY - offset;
    window.scrollTo({ top: targetPos, behavior: 'smooth' });
  }

  // Attach to ALL links with hash hrefs
  var allLinks = document.querySelectorAll('a[href^="#"]');
  for (var j = 0; j < allLinks.length; j++) {
    allLinks[j].addEventListener('click', function(e) {
      var href = this.getAttribute('href');
      if (href && href.length > 1) {
        e.preventDefault();
        smoothScroll(href);
      }
    });
  }

  // ====== BUTTON CLICK FEEDBACK (visual press) ======
  var allBtns = document.querySelectorAll('.btn-primary, .btn-outline, .nav-cta');
  for (var b = 0; b < allBtns.length; b++) {
    allBtns[b].addEventListener('mousedown', function() {
      this.style.transform = 'scale(0.97)';
    });
    allBtns[b].addEventListener('mouseup', function() {
      this.style.transform = '';
    });
    allBtns[b].addEventListener('mouseleave', function() {
      this.style.transform = '';
    });
  }

  // ====== SCROLL REVEAL ANIMATIONS ======
  var reveals = document.querySelectorAll('.reveal');
  
  function checkReveals() {
    for (var r = 0; r < reveals.length; r++) {
      var el = reveals[r];
      var rect = el.getBoundingClientRect();
      var windowHeight = window.innerHeight;
      if (rect.top < windowHeight - 40) {
        el.classList.add('vis');
      }
    }
  }

  // Use IntersectionObserver if available, fallback to scroll listener
  if ('IntersectionObserver' in window) {
    var revealObs = new IntersectionObserver(function(entries) {
      entries.forEach(function(entry) {
        if (entry.isIntersecting) {
          entry.target.classList.add('vis');
        }
      });
    }, { threshold: 0.08, rootMargin: '0px 0px -30px 0px' });

    for (var ro = 0; ro < reveals.length; ro++) {
      revealObs.observe(reveals[ro]);
    }
  } else {
    window.addEventListener('scroll', checkReveals);
    checkReveals();
  }

  // ====== COUNTER ANIMATIONS ======
  var counters = document.querySelectorAll('.ctr');
  
  function animateCounter(el) {
    if (el.dataset.done) return;
    el.dataset.done = '1';
    var target = parseInt(el.getAttribute('data-t'));
    if (!target) return;
    var duration = 1800;
    var startTime = null;

    function step(timestamp) {
      if (!startTime) startTime = timestamp;
      var progress = Math.min((timestamp - startTime) / duration, 1);
      var eased = 1 - Math.pow(1 - progress, 3);
      el.textContent = Math.floor(eased * target).toLocaleString();
      if (progress < 1) {
        requestAnimationFrame(step);
      }
    }
    requestAnimationFrame(step);
  }

  if ('IntersectionObserver' in window) {
    var counterObs = new IntersectionObserver(function(entries) {
      entries.forEach(function(entry) {
        if (entry.isIntersecting) {
          animateCounter(entry.target);
        }
      });
    }, { threshold: 0.5 });

    for (var c = 0; c < counters.length; c++) {
      counterObs.observe(counters[c]);
    }
  } else {
    // Fallback: animate immediately
    for (var cf = 0; cf < counters.length; cf++) {
      animateCounter(counters[cf]);
    }
  }

  // ====== FORM HANDLING ======
  var form = document.getElementById('contactForm');
  var formSuccess = document.getElementById('formSuccess');
  var resetBtn = document.getElementById('resetBtn');
  var submitBtn = document.getElementById('submitBtn');

  if (form) {
    form.addEventListener('submit', function(e) {
      e.preventDefault();
      
      // Validate required fields
      var name = document.getElementById('fname').value.trim();
      var company = document.getElementById('fcompany').value.trim();
      var email = document.getElementById('femail').value.trim();

      if (!name || !company || !email) {
        // Browser native validation should catch this, but just in case
        return;
      }

      // Show loading state
      submitBtn.innerHTML = 'Submitting...';
      submitBtn.style.opacity = '0.7';
      submitBtn.disabled = true;

      // Simulate submission delay (replace with actual endpoint later)
      setTimeout(function() {
        form.style.display = 'none';
        formSuccess.style.display = 'block';
        formSuccess.style.animation = 'fadeUp 0.6s forwards';
        formSuccess.style.opacity = '0';
        formSuccess.style.transform = 'translateY(20px)';
        // Trigger animation
        requestAnimationFrame(function() {
          formSuccess.style.transition = 'opacity 0.6s, transform 0.6s';
          formSuccess.style.opacity = '1';
          formSuccess.style.transform = 'translateY(0)';
        });
      }, 800);
    });
  }

  // Reset form button
  if (resetBtn) {
    resetBtn.addEventListener('click', function() {
      form.reset();
      submitBtn.innerHTML = 'Submit Request <svg viewBox="0 0 16 16" fill="none"><path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>';
      submitBtn.style.opacity = '1';
      submitBtn.disabled = false;
      formSuccess.style.display = 'none';
      form.style.display = 'block';
    });
  }

  // ====== ACTIVE NAV HIGHLIGHTING ======
  var sections = document.querySelectorAll('section[id], div.break');
  var navAnchors = navLinks.querySelectorAll('a:not(.nav-cta)');

  function updateActiveNav() {
    var scrollPos = window.scrollY + 120;
    
    // Check which section is in view
    var sectionIds = ['model', 'takeovers', 'company', 'contact'];
    var currentSection = '';
    
    for (var s = 0; s < sectionIds.length; s++) {
      var sec = document.getElementById(sectionIds[s]);
      if (sec && sec.getBoundingClientRect().top + window.scrollY - 120 <= scrollPos) {
        currentSection = sectionIds[s];
      }
    }

    for (var n = 0; n < navAnchors.length; n++) {
      var href = navAnchors[n].getAttribute('href');
      if (href === '#' + currentSection) {
        navAnchors[n].style.color = 'var(--white)';
      } else {
        navAnchors[n].style.color = '';
      }
    }
  }

  window.addEventListener('scroll', updateActiveNav);

})();
</script>
</body>
</html>
