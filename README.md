# Emma's Green Quest

A little pixel-art platformer made with love for Emma.

**Play it here: https://pareshacharya100.github.io/emma-green-quest/**

Emma runs through four levels collecting veggies, turning polluters and killer robots into flowers, catching an electric train instead of driving, and keeping global warming under +2.0°C. At the end she switches off OMNI, a runaway AI, and rescues a stray pup called Boo Boo.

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
2. **The Green Line**: catch the 9:15 electric train before it leaves, then ride the carriage roofs past a traffic jam. Arriving shows what the trip saved: about 16 kg of CO₂ and 8 litres of petrol versus driving 120 km.
3. **Smog City**: oil spills, killer robots, and the Carbon Baron at the end.
4. **The Data Center**: drones, robots, and OMNI, the runaway AI. Boo Boo the pup is locked in a cage beside it.

### Bonus trip: A Day in France

If Emma loses the same level 5 times, the game offers her a break: a day trip to France. It's a calm level with no enemies and no warming meter, walking from the Paris rooftops and the Eiffel Tower into the Provence lavender fields, collecting croissants, baguettes, macarons and cheese to gentle accordion-style music. Afterwards she goes back to the level she was stuck on with full hearts and seed bombs ready.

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
  dogName: "Boo Boo",
  letter: [ /* paragraphs shown on the final screen */ ],
  signOff: "With all my love",
};
```

Edit those lines, commit, and push. GitHub Pages updates the live site within a minute or two.
