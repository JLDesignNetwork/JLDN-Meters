# JLDN Meters — Architecture & Design Tokens

> **Document:** `docs/architecture.md`  
> **Author:** Jeff Langdon (JL Design Network)  
> **Generation:** `2007`  

---

## 1. Multi-Layered DOM Architecture

Each meter element is structured with distinct visual separation of concerns:

```html
<div class="meter" data-value="75" data-max="100">
  <div class="meter-bar">
    <div class="meter-fill"></div>
    <div class="meter-candystripe"></div>
  </div>
  <span class="meter-text">75%</span>
</div>
```

1. **Outer Track (`.meter` / `.meter-bar`):** Defines the fixed or fluid boundary and base background tone.
2. **Gradient Fill (`.meter-fill`):** Represents the percentage width with hardware-accelerated linear gradients.
3. **Candy-Stripe Overlay (`.meter-candystripe`):** Semi-transparent diagonal repeating striping with linear keyframe animation.
4. **Label Layer (`.meter-text`):** High-contrast typography indicating numerical values or percentage progress.

---

## 2. CSS Custom Properties Token API

All meter styling is governed by runtime custom properties:

```css
:root {
  --meter-background: #1a1a2e;
  --meter-fill-color: linear-gradient(90deg, #ff416c, #ff4b2b);
  --meter-candystripe-color: rgba(255, 255, 255, 0.15);
  --meter-font-color: #ffffff;
  --meter-height: 24px;
  --meter-border-radius: 12px;
}
```
