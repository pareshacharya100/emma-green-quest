# Emma's Green Quest

A little pixel-art platformer made with love for Emma.

**Play it here: https://pareshacharya100.github.io/emma-green-quest/**

Emma runs through three levels collecting veggies, turning polluters and killer robots into flowers, and keeping global warming under +2.0°C. At the end she switches off OMNI, a runaway AI, and rescues a stray pup.

## How to play

| Action | Keyboard | Phone |
| --- | --- | --- |
| Move | ← → or A D | ◀ ▶ buttons |
| Jump (hold for higher) | Space, ↑, W or Z | Jump |
| Throw seed bombs (after a sunflower) | X, J or K | Seed |
| Pause | P or Esc | |
| Mute | M | Sound button |

### Veggies

| Veggie | Points |
| --- | --- |
| Carrot | 50 |
| Tomato | 75 |
| Corn | 100 |
| Broccoli | 150 |
| Eggplant | 200 |
| Pumpkin (rare) | 500 |

### Levels

1. **The Morning Garden**: smog clouds, oil executives and plastic bags.
2. **Smog City**: oil spills, killer robots, and the Carbon Baron at the end.
3. **The Data Center**: drones, robots, and OMNI, the runaway AI. There's a pup in a cage.

The warming meter rises while you play. Veggies and defeated polluters cool it down. If it reaches +2.0°C the level is lost.

## How it's built

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript with no libraries or build step.

- All art is drawn in code as pixel sprites on a canvas.
- All music and sound effects are synthesised live with the Web Audio API. There are no audio files.
- The only outside resource is two Google Fonts (Pixelify Sans and Nunito).

To run it locally, just open `index.html` in a browser.

## Personalising

Near the top of the `<script>` in `index.html` there is a `CONFIG` block:

```js
const CONFIG = {
  herName: "Emma",
  letter: [ /* paragraphs shown on the final screen */ ],
  signOff: "With all my love",
};
```

Edit those lines, commit, and push. GitHub Pages updates the live site within a minute or two.
