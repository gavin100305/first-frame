# Pick a movement that belongs to the object

## Wordmark • Rowgrain

In Rowgrain the permanent elements are the small stepped logo in the header, the wordmark, a moving field of pixels, and the centered upload hero. The opening needs no new data visualization.

- Keep the navigation link in its normal slot. Place its six squares on three rows of 3, 2, and 1. Begin with the symbol visually centered by offsetting it by half the difference between the full lockup width and the symbol width.
- Build the squares in a short diagonal wave. As they join, slide the symbol to the start of the enlarged lockup and reveal the real text from its leading edge. Use the measured text width, including the gap, and account for writing direction.
- Keep the entire lockup stationary at center for about 250–400 ms once the last letter appears. Give the viewer time to read it at the enlarged size.
- Move the whole lockup into its original header slot. Begin a ripple near the logo as it arrives. For a canvas grid, delay each cell by its distance from the destination plus small deterministic jitter. Multiply the existing cell opacity by the reveal amount. Afterward use the normal draw loop.
- The uploader keeps its original dimensions and behavior. A file drag should skip directly to it. Avoid changing the page to make room for an intro prop.

A monogram made of strokes might draw its outline then fill, while a typographic mark might reveal through the counters of its letters. The six tiles belong to Rowgrain.

## Photography or illustration

Use the same responsive image node and crop at both ends. Begin with its defining detail exposed through a small mask. Expand along a meaningful edge, such as the horizon, then shrink the frame into the hero. Preserve object positioning. If the hero switches sources on mobile, use the selected source. If decoding fails, fall through to the site's existing fallback.

## Product scene

Choose a readable detail from the actual interface. For a timeline, draw the main track, place a handful of events, and pull back to the dashboard as the live cursor takes over. For a game, reveal the field and place the pieces in their actual starting positions. Preserve simulation state and input ownership. Avoid rendering a second interactive scene.

If there is no artwork, the existing title, distinctive punctuation, or a useful control may work. Keep attention on one object. A temporary frame, line, or mask should explain the object and disappear as it lands.
