---
description: Add an animated red flame effect to an HTML page, compatible with the Crimson Dream / Rebel Soul dark design system
---

# Skill: Animated Red Flame Effect

## Overview
This skill injects a multi-layered, CSS + Canvas animated red flame effect into an existing HTML page.
It is designed to complement the **Gear Force Redux** design system (dark mode, `#ff1a1a` primary, void-black `#0e0e0e` surface).

The flame renders at the **bottom of the viewport** as a fixed, full-width decorative element using an HTML5 `<canvas>` — performant, GPU-accelerated, and non-blocking.

---

## Step 1 — Identify the Target HTML File

Open the HTML file you want to add the flame to.
Common targets:
- `rebel_soul_landing_page.html`
- Any single-file HTML page with `<body>` and `</body>` tags.

---

## Step 2 — Inject the Flame `<canvas>` Element

Just before the closing `</body>` tag (but after any existing content), add:

```html
<!-- ═══════════════════════════════════════════════════════ -->
<!-- RED FLAME ANIMATION — Gear Force Redux                  -->
<!-- ═══════════════════════════════════════════════════════ -->
<canvas id="flame-canvas"></canvas>
```

---

## Step 3 — Add the Flame CSS

Inside the `<style>` block (or in a new `<style>` tag in `<head>`), add:

```css
/* ── Flame Canvas ───────────────────────────────────────── */
#flame-canvas {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 220px;
  z-index: 99;          /* Below grain overlay (z-100) but above page content */
  pointer-events: none;
}
```

---

## Step 4 — Add the Flame JavaScript

Just before `</body>`, after the `<canvas>` element:

```html
<script>
(function () {
  const canvas = document.getElementById('flame-canvas');
  const ctx = canvas.getContext('2d');

  function resize() { canvas.width = window.innerWidth; canvas.height = 200; }
  resize();
  window.addEventListener('resize', resize);

  /* 5 wave layers — each a sine-wave filled band of fire */
  const layers = [
    { amp: 18, speed: 0.018, freq: 3.2, yBase: 0,   phase: 0,
      colors: ['rgba(255,100,0,0.95)', 'rgba(255,30,0,0.55)',  'rgba(180,0,0,0)'] },
    { amp: 28, speed: 0.024, freq: 2.5, yBase: 30,  phase: 1.2,
      colors: ['rgba(220,10,0,0.85)',  'rgba(180,0,0,0.4)',    'rgba(100,0,0,0)'] },
    { amp: 40, speed: 0.030, freq: 1.9, yBase: 65,  phase: 2.5,
      colors: ['rgba(160,0,0,0.70)',   'rgba(100,0,0,0.25)',   'rgba(50,0,0,0)']  },
    { amp: 55, speed: 0.014, freq: 1.3, yBase: 105, phase: 0.8,
      colors: ['rgba(100,0,0,0.45)',   'rgba(60,0,0,0.12)',    'rgba(0,0,0,0)']   },
    { amp: 10, speed: 0.040, freq: 4.5, yBase: -8,  phase: 3.1,
      colors: ['rgba(255,180,40,1.0)', 'rgba(255,60,0,0.7)',   'rgba(200,0,0,0)'] },
  ];

  function drawLayer(l, W, H) {
    const baseY = H - l.yBase;
    const grad = ctx.createLinearGradient(0, baseY - l.amp * 2.4, 0, baseY);
    grad.addColorStop(0,    l.colors[2]);
    grad.addColorStop(0.45, l.colors[1]);
    grad.addColorStop(1,    l.colors[0]);
    ctx.beginPath();
    const steps = Math.ceil(W / 3);
    for (let i = 0; i <= steps; i++) {
      const x = (i / steps) * W;
      const y = baseY
              - l.amp * Math.sin(x * l.freq * Math.PI / W + l.phase)
              - l.amp * 0.35 * Math.sin(x * l.freq * 1.7 * Math.PI / W - l.phase * 0.6);
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.lineTo(W, H); ctx.lineTo(0, H); ctx.closePath();
    ctx.fillStyle = grad; ctx.fill();
  }

  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    layers.forEach(l => { l.phase += l.speed; });
    [3, 2, 1, 0, 4].forEach(i => drawLayer(layers[i], canvas.width, canvas.height));
    requestAnimationFrame(draw);
  }
  draw();
})();
</script>
```

---

## Step 5 — Verify the z-index Stack

| Layer         | z-index |
|---------------|---------|
| Nav bar       | 50      |
| Flame canvas  | 99      |
| Grain overlay | 100     |

---

## Notes for AI Agents

- **One canvas element only** — `<canvas id="flame-canvas">`.
- The script is an IIFE — no global scope pollution.
- Uses `requestAnimationFrame` — no timers needed.
- `pointer-events: none` — never blocks interaction.
- Each wave layer has independent `speed`, `amp`, `freq`, and `phase` for organic, non-repeating motion.


  const canvas = document.getElementById('flame-canvas');
  const ctx    = canvas.getContext('2d');

  function resize() { canvas.width = window.innerWidth; canvas.height = 260; }
  resize();
  window.addEventListener('resize', resize);

  function rand(a, b) { return a + Math.random() * (b - a); }

  /* Draw a teardrop flame tongue via cubic Bezier */
  function drawFlame(cx, cy, w, h, angle, grad) {
    ctx.save();
    ctx.translate(cx, cy);
    ctx.rotate(angle);
    ctx.beginPath();
    ctx.moveTo(-w, 0);
    ctx.bezierCurveTo(-w, -h*0.4, -w*0.15, -h*0.85, 0, -h);
    ctx.bezierCurveTo( w*0.15, -h*0.85,  w, -h*0.4, w, 0);
    ctx.closePath();
    ctx.fillStyle = grad;
    ctx.fill();
    ctx.restore();
  }

  function createParticle() {
    return {
      x: rand(0, canvas.width), y: canvas.height,
      vx: rand(-0.8, 0.8),     vy: rand(-3.8, -2.0),
      life: 0, maxLife: rand(55, 120),
      w: rand(6, 22), h: rand(24, 70),
      wobble: rand(0, Math.PI * 2), wobbleSpeed: rand(0.04, 0.10),
      swayAmp: rand(0.08, 0.20),
    };
  }

  const particles = Array.from({ length: PARTICLE_COUNT }, createParticle);
  particles.forEach(p => { p.life = Math.random() * p.maxLife; });

  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    /* Ember glow base */
    const baseGlow = ctx.createLinearGradient(0, canvas.height - 50, 0, canvas.height);
    baseGlow.addColorStop(0,   'rgba(255,26,26,0.0)');
    baseGlow.addColorStop(0.6, 'rgba(255,60,0,0.35)');
    baseGlow.addColorStop(1,   'rgba(255,120,0,0.55)');
    ctx.fillStyle = baseGlow;
    ctx.fillRect(0, canvas.height - 50, canvas.width, 50);

    for (let i = 0; i < particles.length; i++) {
      let p = particles[i];
      if (p.life >= p.maxLife) { particles[i] = createParticle(); continue; }

      p.wobble += p.wobbleSpeed;
      p.vx = Math.sin(p.wobble) * 0.8;
      p.x += p.vx; p.y += p.vy; p.life++;

      const t = p.life / p.maxLife, inv = 1 - t;
      let alpha = t < 0.12 ? t / 0.12 : inv * inv;
      if (alpha < 0.01) continue;

      const cw = p.w * (0.3 + 0.7 * inv);
      const ch = p.h * inv + 4;
      const tiltAngle = Math.sin(p.wobble) * p.swayAmp;

      const grad = ctx.createLinearGradient(p.x, p.y - ch, p.x, p.y);
      grad.addColorStop(0,    `rgba(255,255,220,${alpha*0.95})`);
      grad.addColorStop(0.18, `rgba(255,180,20,${alpha*0.9})`);
      grad.addColorStop(0.45, `rgba(255,60,0,${alpha*0.85})`);
      grad.addColorStop(0.72, `rgba(220,10,0,${alpha*0.7})`);
      grad.addColorStop(1,    `rgba(100,0,0,0)`);

      ctx.globalCompositeOperation = 'lighter';
      drawFlame(p.x, p.y, cw, ch, tiltAngle, grad);
      ctx.globalCompositeOperation = 'source-over';
    }
    requestAnimationFrame(draw);
  }
  draw();
})();
</script>
```

  const COLORS = [
    [255, 26,  26],   // #ff1a1a  primary / Luffy Red
    [255, 80,  0],    // deep orange-red
    [234, 0,   14],   // #ea000e  primary-dim
    [192, 1,   0],    // #c00100  secondary-container
    [255, 142, 128],  // #ff8e80  primary (soft glow)
    [255, 255, 200],  // hot white core
  ];

  /* ── Canvas setup ───────────────────── */
  const canvas = document.getElementById('flame-canvas');
  const ctx    = canvas.getContext('2d');

  function resize() {
    canvas.width  = window.innerWidth;
    canvas.height = 220;
  }
  resize();
  window.addEventListener('resize', resize);

  /* ── Particle factory ───────────────── */
  function randomBetween(a, b) { return a + Math.random() * (b - a); }

  function createParticle() {
    return {
      x:     randomBetween(0, canvas.width),
      y:     canvas.height,
      vx:    randomBetween(-0.6, 0.6),
      vy:    randomBetween(-2.5, -1.2),
      life:  0,
      maxLife: randomBetween(60, 130),
      size:  randomBetween(8, 28),
      color: COLORS[Math.floor(Math.random() * COLORS.length)],
      wobble: randomBetween(0, Math.PI * 2),
      wobbleSpeed: randomBetween(0.03, 0.08),
    };
  }

  /* ── Particle pool ──────────────────── */
  const particles = Array.from({ length: PARTICLE_COUNT }, createParticle);
  /* Stagger initial positions so the flame doesn't pop in all at once */
  particles.forEach(p => { p.life = Math.random() * p.maxLife; });

  /* ── Draw loop ──────────────────────── */
  function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    /* Bottom glow gradient — anchors the flame to the page edge */
    const baseGlow = ctx.createLinearGradient(0, canvas.height - 40, 0, canvas.height);
    baseGlow.addColorStop(0, 'rgba(255,26,26,0.0)');
    baseGlow.addColorStop(1, 'rgba(255,26,26,0.25)');
    ctx.fillStyle = baseGlow;
    ctx.fillRect(0, canvas.height - 40, canvas.width, 40);

    for (let i = 0; i < particles.length; i++) {
      const p   = particles[i];
      const t   = p.life / p.maxLife;        // 0 → 1 life progress
      const inv = 1 - t;

      /* Kill & reset */
      if (p.life >= p.maxLife) {
        particles[i] = createParticle();
        continue;
      }

      /* Physics */
      p.wobble += p.wobbleSpeed;
      p.vx      = Math.sin(p.wobble) * 0.5;
      p.x      += p.vx;
      p.y      += p.vy;
      p.life++;

      /* Fade in (0→0.15 life) then fade out */
      let alpha = t < 0.15
        ? t / 0.15
        : inv * inv;   // quadratic fade-out for natural dissipation

      /* Size shrinks as it rises */
      const radius = p.size * inv + 2;

      /* Radial gradient per-particle — hot core fades to transparent edge */
      const [r, g, b] = p.color;
      const grad = ctx.createRadialGradient(p.x, p.y, 0, p.x, p.y, radius);
      grad.addColorStop(0,   `rgba(${r},${g},${b},${alpha})`);
      grad.addColorStop(0.5, `rgba(${r},${Math.max(0,g-40)},0,${alpha * 0.6})`);
      grad.addColorStop(1,   `rgba(0,0,0,0)`);

      ctx.beginPath();
      ctx.arc(p.x, p.y, radius, 0, Math.PI * 2);
      ctx.fillStyle = grad;
      ctx.fill();
    }

    requestAnimationFrame(draw);
  }

  draw();
})();
</script>
```

---

## Step 5 — Verify the z-index Stack

Make sure your z-index layers don't conflict:

| Layer                  | z-index |
|------------------------|---------|
| Nav bar                | 50      |
| Flame canvas           | 99      |
| Grain overlay          | 100     |

If the grain overlay is at `z-[100]`, the flame will correctly appear beneath it, letting the noise texture sit on top for the cinematic grit effect.

---

## Step 6 — Optional Enhancements

### Hero-only flame (top of page)
Change the canvas CSS to:
```css
#flame-canvas { position: absolute; bottom: 0; }
```
And place the canvas inside the hero `<section>` instead of at the end of `<body>`.

### Interactive flame (follows cursor)
Add this before the `draw()` call:
```javascript
let mouseX = canvas.width / 2;
window.addEventListener('mousemove', e => { mouseX = e.clientX; });
// Then in createParticle(), replace:
//   x: randomBetween(0, canvas.width)
// with:
//   x: mouseX + randomBetween(-80, 80)
```

### Ember particles
Add a second pass that draws 1-3px sparks that drift upward faster — great for header elements.

---

## Notes for AI Agents

- **Do NOT use `document.write`** — inject via DOM manipulation or place static HTML.
- **One canvas is enough** — do not create multiple `<canvas id="flame-canvas">` elements.
- The script is wrapped in an IIFE `(function(){})()` to avoid polluting global scope.
- The animation uses `requestAnimationFrame` — no `setInterval` or `setTimeout` needed.
- The entire effect is `pointer-events: none` so it never blocks clicks or scrolls.
