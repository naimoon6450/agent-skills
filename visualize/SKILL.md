---
name: visualize
description: Create rich, interactive single-file HTML visualizations that make technical topics stick — using scrollytelling, hex inspectors, animated packet flows, score meters, and clickable layer diagrams. Never produces bullet-point slides. Use when user wants to visualize, learn through animation, or says "make a visual", "show me how X works", "create a diagram", "make it visual", "visualize X".
---

# Visualize

A visualization answers ONE question: **"what does this look like when it's running?"**

## Non-negotiable principles

1. **No bullet-point lists as primary content.** Text explains; the visual teaches. If you removed all HTML and read the text alone, users would learn almost nothing — that's the goal.
2. **Use real data.** Actual hex bytes, real fingerprint hashes, measured numbers. Invented data erodes trust.
3. **Scrollytelling as the default narrative structure.** Research shows 400% longer engagement and 67% better recall. Use IntersectionObserver to reveal story beats as the user scrolls.
4. **Every interaction reveals a concept.** Hover/click/scrub must expose something impossible to show statically.
5. **One file, zero dependencies.** Inline all JS/CSS. Loads offline. Shares easily.

## Visual vocabulary — pick what fits

| Topic type | Reach for |
|---|---|
| Protocol / network traffic | **Packet inspector**: clickable hex dump where hovering bytes highlights the field and shows annotation |
| Comparison (A vs B) | **Diff comparator**: side-by-side with color-highlighted differences, scored meter |
| State machine / flow | **Animated FSM**: live state callout that advances on click or scroll |
| Security / auth | **Layer peeling**: click to remove abstraction layers and see what's underneath |
| Algorithm | **Step-through**: variable watchers + highlighted pseudocode |
| Timing / performance | **Waterfall**: horizontal swimlane timeline |
| Cryptography | **Key exchange animation**: bytes flying between client/server |
| Bot detection / scoring | **Score meter**: SVG arc meter that animates as signals are toggled |

## Output spec

- **File**: `<topic-slug>.html` in working directory (or user-specified path)
- **Minimum**: 5 distinct interactive sections / views
- **Target length**: 900–1400 lines — complexity signals richness, not bloat
- **Aesthetic**: Dark terminal by default (deep bg, monospace for data, saturated color for signal)
- **Always auto-open** after writing: `open file.html`

## Process

1. **Identify the core insight** — what's the single thing that, once seen, makes this topic click? Build the **hero** around that.
2. **Choose 4–5 supporting views** — context, comparison, deep dive, code example, simulator.
3. **Pick visual primitives** — SVG/Canvas for diagrams, CSS animations + IntersectionObserver for scroll. No chart libraries.
4. **Structure as scrollytelling first** — write the narrative flow before the supporting sections.
5. **Write everything inline** — one .html file, no external requests.
6. **Open in browser** — always run `open file.html` so user sees it immediately.

## Scrollytelling pattern (always use this for the hero)

```javascript
// Pin a visualization panel; scroll steps trigger scene changes
const steps = document.querySelectorAll('.step');
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) activateScene(e.target.dataset.scene);
  });
}, { threshold: 0.5 });
steps.forEach(s => observer.observe(s));
```

Layout: left column = scrollable story beats | right column = sticky visualization panel (stacks on mobile).

## Hex dump inspector pattern (for protocol topics)

```javascript
// Define fields as annotated byte ranges
const fields = [
  { offset: 0, length: 5, label: "TLS Record Header", color: "#e53e3e",
    desc: "Content-Type + Version + Length" },
  { offset: 5, length: 1, label: "GREASE", color: "#f6ad55",
    desc: "Random reserved value — only real browsers send this" },
  // ...
];

// Render hex + ASCII with colored spans per field
// On hover: highlight span, show desc in annotation panel
// Side-by-side: Python left, Chrome right — same field highlighted in both
```

## Score meter pattern (for bot detection, risk, quality topics)

```javascript
// SVG arc meter animated via stroke-dashoffset
// Each toggle card controls one signal's contribution
// updateScore() recalculates and animates the arc
const signals = [
  { label: "GREASE present", weight: 20, active: false },
  { label: "TLS 1.3 ciphers first", weight: 15, active: false },
  // ...
];
```

## Quality bar

Before writing the file, ask: *if I showed this to someone who has never heard of this topic, would they understand the core mechanic within 30 seconds of clicking around?*

If no → redesign the hero visualization.

## Reference

See [PATTERNS.md](PATTERNS.md) for copy-paste CSS/JS snippets.
