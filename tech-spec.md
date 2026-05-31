# Tech Spec — Founder-Led QA Audit Service Landing Page

## Dependencies

| Package | Version | Source | Purpose |
|---------|---------|--------|---------|
| three | r128+ | jsDelivr CDN (`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js`) | WebGL particle fluid simulation in hero |
| three/examples/jsm/postprocessing/EffectComposer | r128+ | jsDelivr CDN (modules) | Bloom post-processing for particle glow |
| three/examples/jsm/postprocessing/RenderPass | r128+ | jsDelivr CDN | Scene render pass |
| three/examples/jsm/postprocessing/UnrealBloomPass | r128+ | jsDelivr CDN | Bloom/glow effect on particles |
| three/examples/jsm/controls/OrbitControls | r128+ | jsDelivr CDN | Camera controls (damping, min/max distance) |
| gsap | 3.12+ | jsDelivr CDN (`https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js`) | Core animation engine — timelines, tweens |
| gsap/ScrollTrigger | 3.12+ | jsDelivr CDN (`https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js`) | Scroll-triggered section entrance animations |
| Google Fonts (Inter, JetBrains Mono) | — | CSS `@import` | Typography as specified in design tokens |

**Important:** Since this is a single HTML file, all dependencies are loaded via CDN script tags or CSS `@import`. No npm, no bundler, no build step. This is required for GitHub Pages hosting.

**three.js module strategy:** Use Three.js via `importmap` + `type="module"` script to access post-processing modules (EffectComposer, UnrealBloomPass, OrbitControls). Alternatively, use the global build (`three.min.js`) and access post-processing via `THREE` namespace if importing examples via separate script tags. The importmap approach is cleaner for ES module access to `three/examples/jsm/`.

**GSAP plugin registration:** `ScrollTrigger` must be registered with `gsap.registerPlugin(ScrollTrigger)` before use.

---

## Component Inventory

### Layout

| Component | Source | Notes |
|-----------|--------|-------|
| Navigation | Custom | Fixed top bar with backdrop blur, brand mark, CTA button |
| Footer | Custom | Minimal brand + copyright |

### Sections

| Component | Source | Notes |
|-----------|--------|-------|
| HeroSection | Custom | Full-viewport with Three.js canvas + text overlay |
| ProblemSection | Custom | 4 problem cards in 2×2 grid |
| HiddenCostsSection | Custom | 4 metric cards with colored left borders |
| SolutionSection | Custom | 4-step workflow with connecting lines |
| ComparisonSection | Custom | 3-column comparison table |
| DeliverablesSection | Custom | Two-column: deliverables list + how-to-start card |
| CTASection | Custom | Centered conversion block with accent glow |

### Reusable Components

| Component | Source | Used By |
|-----------|--------|---------|
| SectionLabel | Custom | All content sections (accent "//" prefix label) |
| CTAButton (Primary) | Custom | Nav, CTASection |
| CTAButton (Secondary) | Custom | — (available if needed) |
| Card (Default) | Custom | Problem cards, workflow steps |
| MetricCard | Custom | Hidden costs cards |
| Inline SVG icons | Custom (inline `<svg>`) | DeliverablesSection, ComparisonSection |

### WebGL / Animation Systems

| Component | Source | Notes |
|-----------|--------|-------|
| ParticleFluidSimulation | Custom (Three.js) | Hero background — 6000 particles with ping-pong FBO fluid simulation, custom shaders |
| ScrollEntranceSystem | Custom (GSAP + ScrollTrigger) | Reusable scroll-triggered entrance pattern applied to all sections |

---

## Animation Implementation

| Animation | Library | Implementation Approach | Complexity |
|-----------|---------|------------------------|------------|
| **Particle fluid simulation** (6000 particles, ping-pong FBO, mouse-reactive) | Three.js raw (ShaderMaterial, WebGLRenderTarget) | Custom vertex/fragment shaders for particles. Separate fragment shader for fluid advection/diffusion on ping-pong render targets (256×256 FloatType). Raycaster for mouse world-position. UnrealBloomPass for glow. | **High 🔒** |
| **Text reveal sequence** (hero 3 lines) | GSAP timeline | `gsap.timeline()` with sequential `from()` tweens: opacity 0→1, y 20→0, 0.7s each, 0.4s stagger. Starts after 1.5s delay. | Low |
| **Nav fade-in** | GSAP | Single `gsap.from()` tween: opacity 0→1, 0.5s, delay 2.2s | Low |
| **Canvas fade-in** | GSAP | `gsap.from()` on canvas container: opacity 0→1, 1.5s | Low |
| **Scroll-triggered section entrances** (all 6 content sections) | GSAP + ScrollTrigger | Reusable function applying default pattern: label → headline → body → cards stagger. Each section gets its own ScrollTrigger with `start: "top 75%"`. | Medium |
| **Problem cards stagger** | GSAP + ScrollTrigger | 4 cards with 0.12s stagger, translateY(50→0) + opacity | Low |
| **Hidden costs cards slide-in** | GSAP + ScrollTrigger | 4 cards with 0.15s stagger, translateX(-30→0) + opacity | Low |
| **Workflow steps scale-in** | GSAP + ScrollTrigger | 4 steps with 0.2s stagger, scale(0.9→1) + opacity, `ease: "back.out(1.7)"` | Low |
| **Workflow connecting lines draw-on** | GSAP + ScrollTrigger | Animate SVG line `stroke-dashoffset` from full length to 0, 0.8s, triggered after steps | Medium |
| **Comparison table row stagger** | GSAP + ScrollTrigger | Rows stagger 0.1s, translateY(20→0) + opacity. "This Service" column cells get background color tween. | Medium |
| **Deliverables items slide-in** | GSAP + ScrollTrigger | Left column items: translateX(-30→0) + opacity, stagger 0.15s | Low |
| **CTA button pop-in** | GSAP + ScrollTrigger | scale(0.95→1) + opacity, `ease: "back.out(1.7)"`, 0.3s delay after text | Low |
| **Accent glow fade-in** | GSAP + ScrollTrigger | Radial gradient div: opacity 0→1, 1.2s | Low |
| **Footer fade-in** | GSAP + ScrollTrigger | opacity 0→1, 0.5s | Low |
| **Card hover effects** | CSS transitions | `transition: all 0.25s cubic-bezier(0.4,0,0.2,1)` — border-color, box-shadow, transform. Pure CSS, no JS. | Low |
| **Button hover effects** | CSS transitions | background-color, transform scale, box-shadow. Pure CSS. | Low |
| **Nav scroll shadow** | CSS + tiny JS | Add/remove class based on scroll position > 100vh. Class adds `box-shadow`. | Low |

---

## State & Logic Plan

### 1. Particle Fluid Simulation State

The Three.js simulation maintains its own render loop, independent of React/component state. Key considerations:

- **Render loop**: Runs via `requestAnimationFrame`, continuously updating fluid texture and particle positions.
- **Mouse tracking**: Global mousemove listener → raycaster → `iMouse` uniform. Uses lerp (factor 0.08) for smooth cursor following.
- **Resize handling**: Window resize listener updates renderer size, camera aspect, and `uResolution` uniform.
- **Cleanup**: On page unload (or if component unmounted), dispose of: renderer, geometries, materials, render targets, and cancel animation frame.

### 2. Scroll Animation Orchestration

All GSAP ScrollTrigger instances are created once on DOM ready. They are self-managing (fire once when section enters viewport, no ongoing state). No need for an animation store or complex state management.

### 3. Navigation Scroll State

Simple boolean: `isPastHero = window.scrollY > window.innerHeight`. Toggles a CSS class on the nav element for the scroll shadow. Updated on scroll event (can be throttled with `requestAnimationFrame` for performance).

---

## Other Key Decisions

### Single HTML File Architecture

Everything lives in one `index.html`:
- `<style>` tag in `<head>`: All CSS (design tokens, layout, component styles, responsive)
- `<script type="module">` at end of `<body>`: All JS (Three.js setup, GSAP animations, nav logic)
- CDN script/link tags in `<head>`: Three.js, GSAP, Google Fonts
- Inline SVGs: Directly in HTML where icons are needed

No external files. No build step. This is a deliberate constraint for GitHub Pages compatibility.

### Three.js Import Strategy

Use an `importmap` in the HTML head to resolve Three.js and its examples modules:

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>
```

Then in the module script:
```javascript
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
```

### Responsive Breakpoints

| Breakpoint | Description |
|------------|-------------|
| `> 1024px` | Desktop: 2×2 problem grids, horizontal workflow, side-by-side deliverables |
| `768–1024px` | Tablet: 2×2 grids maintained, workflow horizontal, deliverables stacked |
| `< 768px` | Mobile: single column everything, workflow steps stacked vertically, comparison table scrollable horizontally |

### Performance Considerations

- Three.js canvas: `devicePixelRatio` capped at 2 to avoid GPU strain on high-DPI screens
- Particle count: 6000 (fixed, not performance-adaptive — this is manageable on modern devices)
- Fluid simulation resolution: 256×256 (low enough for performance, high enough for visual detail)
- GSAP ScrollTrigger: `toggleActions: "play none none none"` — animations play once, no reverse overhead
- Nav scroll class toggle: Use `requestAnimationFrame` throttle, not per-scroll-event DOM manipulation
