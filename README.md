# Xgo 3D Space Modeler — v1.0

Original Xgo app. A 3D room / space modeler: draw a room plan, place furniture, rotate / zoom a 3D view, change wall and floor colours, save / load designs, export an estimate quote, and generate a simple client website preview.

## What it does
- Room: name, width / depth / height, wall + floor colour, style (Coastal, Modern, Hamptons, Scandi, Industrial)
- 3D view: isometric canvas view (no external 3D library), rotate view, zoom in / out
- Furniture: sofa, dining table, bed, desk, chair, wardrobe, TV unit, plant — tap to add, move with arrow buttons, rotate, delete, select
- Save / load: browser localStorage only, export JSON
- Quote: demo prices — flooring $45/m², painting $30/m² wall, labour $65/hr × 20 hrs, furniture at listed prices. **Estimate only, not a real quote.**
- Client website preview: one-page text preview from the design

## Honest limits
- **Demo only.** Not architectural plans, not building-accurate, not a real quote.
- No real measurements are guaranteed. Get a real quote / plans from a licensed builder / designer before spending.
- No data leaves the device. Save uses the browser only.
- Suggested price if sold: US$19, as a design / visualisation starter.

## Test
`node test.js` — jsdom, checks load, room apply, furniture add / move / rotate / delete, quote, website preview, save / load, export JSON. See test.js for counts.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
