---
name: visualize
description: Add a correct, minimal visual to a lesson (a dependency graph, flow, tree, comparison, or a geometric picture like a number line, vectors, a plot or a free-body diagram). Use only when an idea is genuinely clearer as a picture. Always check the picture is right before showing it.
---

# Visualize

A picture earns its place only when it shows something words can't: shape, structure, direction, relationship, geometry. This skill produces ONE such picture and makes sure it is **correct** before the learner sees it.

## When to visualize (and when not to)

Reach for a visual when the idea is:
- **A structure or relationship**: dependencies, parts and arrows, a flow, a sequence, a state machine, a tree, a comparison.
- **Spatial or geometric**: coordinate geometry, a number line, vectors, a function's shape, a physical setup.

Do NOT visualize when prose or a single equation already carries it. A decorative diagram adds noise and a chance to be wrong. When in doubt, don't: a missing visual is cheaper than a false one.

## One idea, fewest elements

The most common failure is **cramming**. Before drawing, prune to the fewest elements that carry the idea. For each element ask: *"if I delete this, is the idea still clear?"* If yes, delete it. More than ~5–7 elements means cut first.

## Pick the format

- **Nodes and arrows** (dependency graphs, flows, trees, sequences): a Mermaid diagram, written straight into the lesson note in a ` ```mermaid ` block. Obsidian renders it natively.
- **Positions and shapes** (geometry, vectors, plots, number lines, physical layouts): a clean, minimal SVG saved to `assets/<short-name>.svg`, embedded in the note with `![[<short-name>.svg]]`. For plots of real functions, compute the points with code rather than eyeballing coordinates.

## Check it before you show it

Never embed a picture you haven't looked at. For an SVG, render it to PNG (for example `rsvg-convert -w 800 assets/x.svg -o /tmp/check.png`, ImageMagick, or a quick Python script), open the PNG, and check: labels readable, nothing overlapping, arrows pointing the right way, geometry actually correct. Fix and re-check until it's right. If you can't view images in this environment, keep the SVG extra simple and say it's unchecked.

If you can't make a correct picture, skip it and say so. Never fake one.

## Embed it

Introduce the visual in one sentence, then let it carry the idea. Don't narrate every element back in prose.
