# JLDN Meters Knowledge Base & Documentation Wiki

> **Project:** JLDN Meters  
> **Generation Epoch:** `2007.4.0-s`  
> **Author:** Jeff Langdon (JL Design Network)  
> **Status:** Active UI Component Standard  

Welcome to the official documentation and component wiki for **JLDN Meters**, a lightweight, animated, multi-layered CSS/JS progress meter system featuring gradient reveals, candy-stripe animation effects, and CSS Custom Properties theming.

---

## 📚 Documentation Index

| Document | Description | Target |
| :--- | :--- | :--- |
| **Component Architecture** | DOM layer structure, CSS Custom Properties token design, and JS data-binding. | [Architecture](architecture.md) |
| **Usage & Implementation Guide** | Quick start, HTML markup patterns, CSS variables API, and JavaScript initialization. | [Usage Guide](usage.md) |
| **Strategic Roadmap** | Generational roadmap and future ES6 module / Web Component horizons. | [Roadmap](../.dev/ROADMAP.md) |
| **Release History** | Chronological component release changelog. | [Changelog](../CHANGELOG.md) |

---

## 🎨 Core Highlights

```
                           JLDN METERS DOM TOPOLOGY
  ┌─────────────────────────────────────────────────────────────┐
  │ .meter-container (Wrapper)                                  │
  │   ├── .meter-fill (Background Gradient Reveal)             │
  │   ├── .meter-candystripe (Keyframe Animation Layer)        │
  │   └── .meter-label (Front Text & Percentage Positioning)    │
  └─────────────────────────────────────────────────────────────┘
```

- **Layer Reveal Design:** Dynamic inner layers produce smooth gradient filling transitions.
- **CSS Variable Theming:** Fully customizable via `--meter-bg`, `--meter-fill`, `--meter-candystripe`, and `--meter-font-color`.
- **Zero Heavy Frameworks:** Pure CSS/SASS with lightweight JavaScript data-binding.
