---
name: art-line-style
description: Build cinematic scroll-driven websites in AK’s architectural line-art style. Use for black-background 3D illustrated worlds, travelling heartbeat lights, guided camera journeys and independent ambient motion.
---

# Art Line Style

Choose the subject from the current brief. If the user names a setting, use it. If the brief only names a product, build the journey around its objects, users or process. A physical location is optional. Use an airport setting only when the user requests one.

For example, a ceramics portfolio could move from a vessel’s silhouette to the wheel and glaze, while an analytics product could follow a signal from individual events to a finished chart. Derive fresh camera positions, props and motion for each project. Give each chapter a landmark, an eye position, a look target and a clear space for reading. Alternate sides. Between chapters, pass close to a detail, turn a corner or cross a threshold to reveal the next subject. Adapt the setting and chapter count to the brief.

## Drawing and type

Build original contours and sectional ribs around dark occluding surfaces. Ground objects with appropriate scale cues, supports and contact shadows. Use near-black #080b0d, ivory outlines, muted blue-grey construction strokes and copper accents. Give outer contours more weight than internal seams. Add jade translucency selectively where the viewer should see a process inside an object.

Set the desktop introduction low on the left in Literata, with a short greeting, balanced headline and role. Let the main illustration occupy the space above and to the right. Use readable sans serif for navigation and dense portfolio content. On phones, frame the artwork above the copy.

## Two clocks

Map native scroll position to chapter-relative progress with GSAP ScrollTrigger. Drive camera position and look target along separate smooth paths. Compose the shots between chapter anchors, including reverse travel. Keep the camera still while the visitor reads.

Use independent elapsed time for the world. Send a bright crest and softer echo along selected contours using cumulative stroke distance and staggered phase. Animate a process that belongs to the subject. For a ceramics studio, let the wheel turn while the camera rests. For analytics, let individual events arrive and accumulate in the chart.

## Delivery

Keep chapter text and links in the DOM. Provide a pause control for ambient motion, suspend idle rendering in hidden tabs and serve composed stills with reduced motion or unavailable WebGL. Check actual drawing-buffer resolution on high-density screens, idle movement at rest, scroll reversal, direct links and mobile framing.

See [camera composition](references/camera.md) when blocking a new sequence.
