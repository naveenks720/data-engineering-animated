# Data Engineering Deep Dives: Interactive Sample
A sample showing two ways to make the notes more engaging:

1. **Animated diagrams** that play right inside GitHub.
2. **Drag-and-drop exercises** hosted on GitHub Pages, linked from each chapter.

---

## Chapter 1: Medallion Architecture (sample)

<div style="margin-left:2rem">
  <img src="./images/medallion-animated.svg" alt="Animated medallion architecture: rows flow from sources through Bronze, Silver and Gold; a bad row is diverted to quarantine" width="680">
</div>

- 🥉 **Bronze** keeps raw data exactly as received.
- 🥈 **Silver** cleans, types and deduplicates it. Bad rows go to a **quarantine** table instead of being dropped.
- 🥇 **Gold** builds business-ready tables, such as daily sales for the dashboard.

### ▶ Try it
**[Drag each card into the right layer →](https://naveenks720.github.io/data-engineering-deep-dives-sample/)**

Eight short statements, three layers. Check your answers and get an explanation for each card. Works on desktop (drag and drop) and phone (tap a card, then tap a layer).

---

## How it works
| Piece | Where it lives | Why |
|---|---|---|
| Animated diagram | `images/medallion-animated.svg` | SVG animations play inside GitHub READMEs. No scripts needed. |
| Drag-and-drop exercise | `docs/index.html` | GitHub strips JavaScript from READMEs, so interactive parts run on GitHub Pages (served from `/docs`). |

Plain HTML, CSS and JavaScript. No build tools, no dependencies.
