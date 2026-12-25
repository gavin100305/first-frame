---
name: first-frame
description: Design and implement a bespoke website entry screen that assembles a real logo, image, illustration, or product scene and moves it into its existing place in the header or hero. Use for splash-to-page transitions, cinematic website openings, or reworking a disconnected intro. Preserve the settled page unless the user requests a redesign.
---

# First Frame

Start with the last frame. Choose something the visitor will still see or use once the opening ends. Build that object in isolation, then let its arrival reveal the page.

## Read the site

- Find the actual route, header, hero, and first useful action. Check existing transitions, loading states, theme variants, and mobile alternatives. Inspect the running page when available. Record the final composition and target bounds before editing.
- Identify the strongest recognizable object with a visible resting place. Prefer a distinctive product detail over a generic icon. Check the target actually exists at each breakpoint. Use the header mark or skip on a viewport where the intended destination is hidden or offscreen.
- Decide what the visitor will see in one sentence. “Three clock hands trace the dial, then the dial settles into the live time widget.” If you could swap in an unrelated website without changing the idea, find a more specific gesture.
- For an existing entrance, revise or replace the relevant sequence within scope. Avoid two competing openings. Keep authentic loading and error states usable.

## Direct one continuous movement

1. **Build.** Give the object the stage. Assemble its own parts in a legible order using the site's palette, type, textures, and geometry. A quiet background and one recognizable action usually suffice.
2. **Show the name.** When the destination pairs a symbol with a written name, default to a distinct middle beat. Build the symbol alone at center. Slide it aside as the real name unfolds beside it. Hold the fully readable pair at center briefly, then move both together. Revealing the name only after the symbol reaches the header misses this beat. Respect a symbol-only request or destination.
3. **Land.** Move the same rendered object to its measured home. Match scale, crop, baseline, and color through the last frame. If a duplicate is necessary, conceal the join at matching geometry and keep only one accessible target.
4. **Reveal.** Let something at the destination respond, such as the site's existing grid lighting up from the mark. Release the hero and primary action as the object arrives. Keep the original spacing, copy, controls, and resting effects intact.

For a wordmark, try 0–500 ms for the symbol, 500–1050 ms for the name, 1050–1350 ms to read the complete wordmark, then 650 ms of travel. Let the hero appear during the last part of travel. For other subjects, adapt the beats to how the object works. Tune by watching at normal speed. Prefer a shorter path for repeat visits. Avoid generic progress counters, an unrelated splash that fades away, or merely slowing the page's existing entrance.

- For a Rowgrain-style wordmark, image, or interactive scene, see [direction examples](references/direction.md).
- For geometry, early paint, cancellation, and integration, see [implementation notes](references/implementation.md).

## Implement and test

Use the project's current framework and motion tools. Scope the effect to the requested route. The ordinary page is the fallback. Keep the primary action reachable without waiting for animation completion. Respect reduced motion, deep links, restored scroll, and the site's replay policy. Offer an obvious skip action for a full-screen takeover. Clean up on every exit, including interruption and navigation.

Verify the result with [the browser checks](references/checks.md). Inspect construction, travel, and the settled layout. Compare with the original at desktop and mobile sizes, then actually use the primary control or a safe local equivalent. Report the chosen object, what was tested, and any unverified behavior. Keep testing local unless the user asks for publication.
