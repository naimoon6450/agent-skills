# Visualize — Reusable Patterns

## Scrollytelling shell

```html
<style>
.story { display: grid; grid-template-columns: 1fr 1fr; gap: 0; }
.story-steps { padding: 0 2rem; }
.step { min-height: 80vh; display: flex; flex-direction: column; justify-content: center;
        opacity: 0.3; transition: opacity 0.4s; }
.step.active { opacity: 1; }
.story-visual { position: sticky; top: 0; height: 100vh;
                display: flex; align-items: center; justify-content: center; }
@media (max-width: 700px) { .story { grid-template-columns: 1fr; }
  .story-visual { position: static; height: auto; } }
</style>

<section class="story">
  <div class="story-steps">
    <div class="step" data-scene="1"><h3>Step 1</h3><p>Explanation...</p></div>
    <div class="step" data-scene="2"><h3>Step 2</h3><p>Explanation...</p></div>
  </div>
  <div class="story-visual">
    <div id="scene-display"><!-- changes per scene --></div>
  </div>
</section>

<script>
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      document.querySelectorAll('.step').forEach(s => s.classList.remove('active'));
      e.target.classList.add('active');
      showScene(e.target.dataset.scene);
    }
  });
}, { threshold: 0.5 });
document.querySelectorAll('.step').forEach(s => observer.observe(s));
</script>
```

## Hex dump inspector

```html
<style>
.hex-dump { font-family: monospace; font-size: 0.8rem; line-height: 1.8; }
.hex-row { display: flex; gap: 1rem; }
.hex-offset { color: #555; width: 5rem; flex-shrink: 0; }
.hex-bytes { flex: 1; }
.hex-ascii { color: #666; }
.hb { cursor: pointer; padding: 1px 3px; border-radius: 2px; transition: all 0.15s; }
.hb:hover, .hb.hi { filter: brightness(1.4); outline: 1px solid currentColor; }
.annotation { background: #161b22; border: 1px solid #30363d; border-radius: 6px;
              padding: 1rem; min-height: 80px; font-size: 0.85rem; transition: all 0.2s; }
</style>

<script>
function renderHexDump(container, bytes, fields) {
  const rows = [];
  for (let i = 0; i < bytes.length; i += 16) {
    const chunk = bytes.slice(i, i + 16);
    rows.push({ offset: i, bytes: chunk });
  }
  // For each byte, find which field it belongs to
  const byteFields = bytes.map((_, idx) =>
    fields.find(f => idx >= f.offset && idx < f.offset + f.length));
  
  container.innerHTML = rows.map(({ offset, bytes: chunk }) => `
    <div class="hex-row">
      <span class="hex-offset">${offset.toString(16).padStart(4,'0')}</span>
      <span class="hex-bytes">${chunk.map((b, i) => {
        const field = byteFields[offset + i];
        return field
          ? `<span class="hb" style="color:${field.color}" data-field="${field.label}"
              onmouseenter="showAnnotation(${JSON.stringify(field)})">${b.toString(16).padStart(2,'0').toUpperCase()}</span>`
          : `<span class="hb" style="color:#555">${b.toString(16).padStart(2,'0').toUpperCase()}</span>`;
      }).join(' ')}</span>
      <span class="hex-ascii">${chunk.map(b =>
        b >= 0x20 && b < 0x7f ? String.fromCharCode(b) : '.').join('')}</span>
    </div>`).join('');
}

function showAnnotation(field) {
  document.querySelectorAll('.annotation').forEach(el => {
    el.innerHTML = `<strong style="color:${field.color}">${field.label}</strong><br><br>${field.desc.replace(/\n/g,'<br>')}`;
  });
}
</script>
```

## SVG arc score meter

```html
<svg viewBox="0 0 200 130" width="200">
  <path d="M20,110 A80,80 0 0,1 180,110" fill="none" stroke="#1a1a2e" stroke-width="14" stroke-linecap="round"/>
  <path id="meter-arc" d="M20,110 A80,80 0 0,1 180,110" fill="none" stroke="#e53e3e" stroke-width="14"
        stroke-linecap="round" stroke-dasharray="251" stroke-dashoffset="251" style="transition:stroke-dashoffset 0.6s ease"/>
  <text id="meter-pct" x="100" y="105" text-anchor="middle" font-size="30" fill="#e6edf3" font-weight="700">0%</text>
  <text x="100" y="125" text-anchor="middle" font-size="10" fill="#8b949e">BOT LIKELIHOOD</text>
</svg>

<script>
function setScore(pct) {
  const arc = document.getElementById('meter-arc');
  const txt = document.getElementById('meter-pct');
  const offset = 251 * (1 - pct / 100);
  arc.style.strokeDashoffset = offset;
  arc.style.stroke = pct > 60 ? '#e53e3e' : pct > 30 ? '#d69e2e' : '#38a169';
  txt.textContent = pct + '%';
  txt.style.fill = arc.style.stroke;
}
</script>
```

## Animated packet flow (client ↔ server)

```html
<style>
.flow { position: relative; height: 200px; }
.flow-client, .flow-server { position: absolute; top: 0; bottom: 0; width: 80px;
  display: flex; flex-direction: column; align-items: center; justify-content: center; }
.flow-client { left: 0; }
.flow-server { right: 0; }
.flow-line { position: absolute; top: 50%; left: 80px; right: 80px; height: 2px;
  background: #30363d; }
.packet { position: absolute; top: 50%; width: 12px; height: 12px; border-radius: 50%;
  margin-top: -6px; animation: fly 1.5s ease-in-out forwards; }
@keyframes fly { from { left: 80px; } to { left: calc(100% - 92px); } }
</style>
```

## Layered architecture diagram

```html
<style>
.layers { display: flex; flex-direction: column; gap: 4px; }
.layer { padding: 12px 16px; border-radius: 6px; cursor: pointer;
  transition: all 0.2s; border: 1px solid; }
.layer:hover { transform: translateX(8px); filter: brightness(1.2); }
.layer-detail { max-height: 0; overflow: hidden; transition: max-height 0.3s ease;
  font-size: 0.8rem; color: #8b949e; padding: 0 16px; }
.layer.open .layer-detail { max-height: 200px; }
</style>
<script>
document.querySelectorAll('.layer').forEach(l => {
  l.addEventListener('click', () => l.classList.toggle('open'));
});
</script>
```

## Dark theme base CSS

```css
:root {
  --bg: #070b14; --surface: #0d1117; --surface2: #161b22; --border: #21262d;
  --text: #e6edf3; --muted: #8b949e;
  --red: #ff3355; --green: #00ff88; --blue: #00d4ff; --orange: #f6ad55;
  --purple: #a855f7; --yellow: #fbbf24;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
body { background: var(--bg); color: var(--text);
  font-family: 'Segoe UI', system-ui, sans-serif; }
code, .mono { font-family: 'Fira Code', 'Cascadia Code', monospace; }
```
