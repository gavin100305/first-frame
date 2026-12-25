# Motion implementation

## Measure the resting page first

Keep the target in flow. Use an untransformed wrapper if the content already owns a transform. A centered transform origin makes the translation equal to the difference between the viewport center and the resting center. For an inset subject use its own bounds and set the origin to that center in wrapper coordinates.

This browser example handles only the travel beat. Call it after layout from the client. Pass a dedicated motion layer whose resting transform is none. Provide an abort signal shared with the rest of the sequence.

```js
function travel(layer, signal, delay = 900) {
  if (signal.aborted || !layer.animate) return;
  const box = layer.getBoundingClientRect();
  const w = document.documentElement.clientWidth;
  const h = window.innerHeight;
  if (!box.width || !box.height || box.bottom <= 0 || box.top >= h) return;

  const x = (w - box.width) / 2 - box.left;
  const y = (h - box.height) / 2 - box.top;
  const scale = Math.min(4, w * 0.74 / box.width, h * 0.48 / box.height);
  const move = layer.animate([
    { transform: `translate(${x}px, ${y}px) scale(${scale})` },
    { transform: "none" }
  ], {
    delay, duration: 660, easing: "cubic-bezier(.72,0,.16,1)",
    fill: "backwards"
  });
  signal.addEventListener("abort", () => move.cancel(), { once: true });
  return move;
}
```

For a symbol beside a name, pass their shared wrapper to `travel` and set the delay to the total symbol, name, and reading time. Measure after fonts settle. Compute the child offset before animating the wrapper.

```js
const pair = wordmark.getBoundingClientRect();
const icon = symbol.getBoundingClientRect();
const offset = pair.left + pair.width / 2 - (icon.left + icon.width / 2);
```

Translate the symbol by this offset inside the enlarged pair. Let it return to zero while the name reveals from its leading edge. Giving the name the same initial offset and easing keeps the gap constant. Reserve the full text width during measurement. Scale the parent once, without multiplying the child offset by the scale again. For stacked marks, use the corresponding vertical centers.

The backward fill holds the centered pose while child elements assemble. Use a separate layer for each independent transform. A CSS animation can instead consume the same coordinates as custom properties. A transformed or clipped ancestor may change coordinates or cut off the start. Check overflow, masks, filters, stacking contexts, and sticky headers. If needed, use an inert, aria-hidden overlay with no duplicate IDs, and remove it on exit.

## Start and finish

- Use the normal page as the default. If server rendering causes a flash, use a small, route-scoped pre-paint gate compatible with the site's CSP. Give the gate an independent CSS expiry. Never leave content hidden because hydration, a font, or an image failed. If the normal page already appeared during a slow start, let it stay visible.
- Bound the wait for essential font metrics or image decoding. Check the cancellation signal again after each await. Measure before writing transforms and avoid layout reads inside a frame loop.
- Coordinate construction, travel, and reveal on one timeline. For an existing canvas, use its existing clock and draw loop. Prefer transforms and opacity. Keep static reduced-motion content at full visibility.
- Use a single idempotent finish function for completion, skip, timeout, route teardown, resize, and motion preference changes. Cancel owned animations, timers, and listeners. Restore any prior focus, inert, and scroll state you changed. Handle aborted animation promises. A cancelled animation may never fire its end event.
- For component frameworks, pair setup with cleanup. A dev-mode mount followed by immediate cleanup must leave a fresh mount able to run. Scope selectors to the active route and distinguish repeated logos in the header and footer.
- Prefer skipping on intentional interaction. Protect people from activating an invisible button when skipping. If controls are temporarily inert, keep skip outside that subtree. Do not hijack normal keyboard, file drop, or anchor behavior. Avoid intro replay on routine client navigation or back/forward restoration.
