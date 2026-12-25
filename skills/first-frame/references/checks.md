# Browser checks

Use a disposable local copy for trials. Choose the site's normal test tools. Compare the final state against the same page before editing, using the same viewport, theme, fonts, and scroll position.

| Exercise | Observe |
| --- | --- |
| Fresh load, normal speed | One recognizable build, a readable completed object, and a continuous move to its home. No flash of the finished page first. |
| Logo plus name | Capture the symbol alone, the name unfolding, and the final moment **before** travel. The whole name must be unmasked, readable and centered with the symbol before either leaves. Confirm they then travel together. |
| Pause or capture early, mid-travel, and after landing | Trace the same object across frames. Check clipping and double images. A completed screenshot alone cannot establish continuity. |
| Phone, desktop, and supported themes | The start fits. The final logo, headline, and primary action match their original bounds within rounding error. No horizontal overflow. |
| Skip during build and travel | Tap, Escape, keyboard focus, and the visible skip control release immediately. No click reaches an unseen control. |
| Reduced motion, deep link, restored scroll | The normal page is immediately usable at the requested position. |
| Slow assets, route change, resize, or interrupted animation | No stale overlay, hidden content, frozen scroll, or second intro. Trigger one case relevant to the implementation. |
| After landing | Exercise the main interaction, theme switch if present, and navigation. Check for console errors and remaining animation overrides. |

When recording bounding boxes, use the actual moving element for travel and the untransformed slot for the destination. Allow for browser rounding and subpixel type. For a continuously animated background, compare stable elements rather than raw full-page pixel equality.

Run the applicable project checks. Distinguish observed results from untested cases. If a browser is unavailable, describe the exact checks still needed.
