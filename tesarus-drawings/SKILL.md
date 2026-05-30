---
name: tesarus-drawings

description: "Create Tesaurus-style metalwork drawings, frames, title blocks, specs, and profile weight notes."
---

# Tesarus drawings

Use when Максим asks for drawings/чертежи of posts, profile pipes, fences, gates, welded frames, traverses, or similar metalwork in the Tesарус house style.

## Default output

- Make PDF for sending/printing.
- Make PNG preview for Telegram.
- Make DXF only as working source when useful.
- Default sheet: A3 landscape.

## Visual style

- Not a pretty render: a readable technical sheet.
- Geometry: black.
- Dimensions and callouts: red.
- Outer format/frame: cyan/turquoise.
- Frame: proportional to A3, with left binding margin.
- Title block: bottom right, scaled proportionally to sheet.
- Specification: compact, top right.
- Notes: above title block.

## Specification

- Header format: `№1117Т - 92шт, RAL 6005`.
- Columns: `Поз. | Наименование | L= | Кол. | кг`.
- Example row: `1 | Труба проф. 60*60*2оц | 3000 | 1 | 11,10`.
- `Кол.` is normally `1` for one item/post in the drawing.
- Batch quantity goes only in the header, not multiplied into the row weight.
- Add a separate total mass cell below the `кг` column.
- Calculate mass per item from profile type, sides, wall thickness, length, and quantity.

## Posts / profile pipes

- Draw a profile pipe post as a 2D view of one visible side.
- Do not add an extra right/3D face unless explicitly requested.
- For `60*60*2`, the last number is wall thickness in mm.
- Hole callout example: `⌀8 (4 отв. сквозные)`.

## Hole marking lines

- Reproduce the source-style red marking lines clearly.
- Several thin red vertical dimension/marking lines descend from one common top baseline to levels such as `3000`, `1850`, `1200`, `830`, `150`.
- From the lower point of each vertical line, draw a clear red horizontal shelf to the post/hole axis.
- Holes must sit exactly at the end of the red horizontal shelf line.
- Hole circles should be visually small and proportional to the source sample.
- The `⌀8 (4 отв. сквозные)` leader starts from the hole/shelf level, then short diagonal segment, then horizontal text.

## Title block details

- Bottom-right block follows Максим's sample style, scaled proportionally.
- The `Лист / Листов / 1` cells must be separate small cells above the lower dividing line.
- Below that line, `ООО “Завод Тесарус”` is one large merged cell with no internal vertical divisions.
- Do not add extra organization text under the `Лист / Листов / 1` cells.

## Known local templates

- Best current post template: `dwg_work/out/1117T_stoyka_po_obrazcu_v5_otverstiya_menshe_x2.*`.
- Frame/title block training source: `dwg_work/make_a3_sample_frame.py`.
- Specification sample: `dwg_work/out/specifikaciya_po_obrazcu_1117T_v2.*`.
