# Sunslice Cove tropical beach diorama

A GPT-6.3 Astra motion design video by [@TraffAlex](https://x.com/TraffAlex). [Original post](https://x.com/TraffAlex/status/2131831711222710641) · [Watch on MotionVideo](https://motionvideo.xyz/videos/traffalex-52de85?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

[![Sunslice Cove tropical beach diorama](https://assets.motionvideo.xyz/motion/traffalex-52de85/poster-49e3db7752.jpg)](https://motionvideo.xyz/videos/traffalex-52de85?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)

- **Creator:** [@TraffAlex](https://x.com/TraffAlex)
- **Model:** GPT-6.3 Astra
- **Stack:** Three.js
- **Rounds:** One-shot
- **Categories:** Characters and illustration, Particles and generative motion
- **Posted:** 2026-12-12

## Prompt

```text
Create a single self-contained HTML file (three.js via CDN, ES modules, no build step, no external assets — everything procedural) that renders a slowly rotating low-poly 3D diorama of SUNSLICE COVE, a lively tropical beach in the last golden hour before sunset. A glassy turquoise wave curls across the foreground. Beyond it, two little boats rock at a timber jetty, friends gather at a beachside grill and the first lanterns glow beneath the palms. Present it as a hand-crafted collector's miniature viewed from an isometric-like 3/4 angle against a seamless sunlit ivory background.

SCENE / ART DIRECTION
- Compose the opening view in three layers: a luminous sea in the front-left, a crescent of apricot sand sweeping to the right, and a loose canopy of palms framing the gathering at the back. Place a vermilion lifeguard tower on the upper third, silhouetted against empty space. Leave a sightline between the palms and the tower so the little fire is visible from the very first frame.
- Base and cutaway: Cut the beach into a 22 x 19 block. Expose bands of pale dry sand, darker wet sand and honey sandstone. Continue the lagoon down both open edges with matching translucent blue faces. Let the sloping seabed, a submerged rock shelf, rippled sand and tiny shells show through the section. The water surface must meet the cut faces cleanly from every angle.
- Make the sea the star. Grade it from rich petrol blue at the deep corner through luminous turquoise to clear pale mint over the shallows. Let sunlight break into short, irregular slivers across the facets. Cast a delicate moving net of caustics onto the sand below. Keep a broad stretch of open water between the viewer and the crest so the colour and depth are easy to appreciate.
- Hero wave: Build a long diagonal swell as a continuous tapered ribbon with 12–16 vertices around its cross-section. Lift the middle into a hollow, translucent jade curl with a deep peacock throat and a thin sunlit lip. Let one shoulder crumble into whitewater while the other melts smoothly into the sea. Trace the crest with broken ivory lace, a few windblown flecks of spray and little windows of blue between streaks of foam. No rows of white spheres, solid white tubes or uniform sine ripples.
- Sheltered landing: At the calm far end of the crescent, tuck a short weathered jetty behind a low outcrop of warm rock, well away from the breaking wave. Moor a lemon-yellow skiff with a cream interior and a smaller coral-red fishing boat. Give them curved hulls, painted gunwales, wooden benches, coiled rope, rubber fenders and a pair of oars. A turquoise rental hut with a striped canvas awning, two colourful jet skis at a low floating pontoon and a rack of life jackets completes the little harbour. Keep the boats small enough that the sea still dominates.
- Beach buffet: Build an open-sided timber food shack on the rear dune with a woven palm roof, faded coral shutters and a long serving counter. Under the awning, show a cook turning skewers on a grill, a tray of pineapple wedges, chilled bottles in an ice tub and a stack of colourful enamel plates. Set two mismatched picnic tables barefoot-close to the sand. Hang a slack string of warm globe lights from the roof to a nearby palm.
- Fire circle: Farther back, in a clear patch of sand away from the roof and foliage, arrange a low ring of stones, charred logs and glowing coals. Three adult friends sit on driftwood benches, leaning in to roast food on long sticks. One turns a skewer while another lifts a toasted bite to inspect it. Keep the flames small and amber, with a soft pool of light on their faces and the sand. A thin wisp of smoke drifts out over the dunes.
- Beach life: Populate the cove with about 14–18 distinctly posed adults. All people are adults; no children, school, lessons or instructors. A couple strolls ankle-deep along the waterline, a deckhand catches a mooring line, a guest fastens a life jacket, two friends carry cold drinks from the buffet and a group chats beneath two striped parasols. Include the cook, the fire circle and a lifeguard in the total. Vary silhouettes, skin tones, swimwear, linen shirts, hats and gestures. Arrange people in small groups with clear paths between them rather than evenly scattering figures across the sand.
- Environment and small discoveries: Give the tower splayed stilts, cross braces, a shaded lookout, exterior steps and a windsock. Arc six crooked coconut palms over the sand with individually folded fronds. Scatter sea grapes, driftwood and dune grass in sheltered patches. Add paired footprints darkening near the wash, sandals beside a folded towel, a gull perched on a piling and a sleeping dog in the tower's striped shadow.
- Style: crisp faceted forms (flatShading: true), small bevels catching sunlight, matte painted wood and a few selective glossy accents. Use warm honey light, cool violet-blue shadows and saturated tropical midtones. Keep it bright enough to see through the water; the fire and lanterns are warm accents, not a night scene. Finish the rear and side views to the same standard as the opening shot.

ANIMATION
- Rotate a single parent group containing the entire exhibit, including its base, around the vertical Y axis once every 48 seconds. Keep the camera and studio lights stationary until the viewer interacts. Start mid-action with a fully formed curl, sunlight on the yellow hull and the fire already glowing.
- Signature motion: Over 11 seconds a swell lifts out of deeper water, steepens, peels along the shore from left to right, folds over and spills into a thin expanding fan of wash. Let the water run farther up the sand in shallow scallops, pause, then draw back in narrow streaks, leaving a glossy band of wet sand that slowly fades. Stagger two ribbons and soften them at birth and collapse so the sea never resets visibly. Tie foam, spray and shoreline wetness to the same local wave phase.
- In the protected inlet, use a much gentler swell. Sample the local water height at bow, stern and sides to drive each hull's bob, pitch and roll. Give the boats slightly different rhythms, let their mooring lines slacken and tighten, and keep the floating pontoon and jet skis in contact with the water.
- Bring the gathering to life with small, readable gestures: the cook turns a skewer, friends raise glasses, a seated guest leans toward the fire and the couple walks a short stretch of shoreline before turning back. Animate feet to avoid sliding. Flicker the flame shapes and warm light subtly, send up an occasional ember and let the smoke follow the same breeze as the windsock, awnings and palm tips.
- A crab darts sideways out of the advancing wash, pauses with raised claws, then returns. Send a pair of tiny silver fish through the moving caustics in the cut face.
- Use elapsed time and smooth periodic motion, not frame counts. Keep moving parts, particles and local lights in exhibit coordinates so the turntable never separates them from their surroundings. Recycle particles and stagger idle gestures to avoid mechanical synchrony.

RENDERING
- Use WebGLRenderer with antialiasing, sRGB output, ACESFilmic tone mapping and PCFSoftShadowMap. Light the miniature with a warm directional key (2048 shadow map, tightly fitted frustum, gentle normal bias), soft hemisphere fill and a faint rim light that catches the wave lip. Use one short-range non-shadow-casting point light for the fire and emissive materials for the lanterns. Add a soft contact shadow under the base and a subtle vignette, keeping the miniature sharp.
- Use an orthographic camera starting around 31 degrees above the horizon. Fit the full swept bounds, including the highest moving element and the diagonal of the base, with comfortable margins in portrait and landscape. OrbitControls with damping, zoom and rotation enabled, pan and autoRotate disabled; prevent viewing from below the base. Handle resize and cap devicePixelRatio at 2.
- Overlay only a small, elegant, letter-spaced serif title “SUNSLICE COVE” in the top-left corner, with “Salt air, woodsmoke & the evening tide” beneath it. Use system fonts and sufficient contrast against the background. Keep the text fixed, outside the silhouette and unobtrusive.
- Aim for smooth real-time playback under ~300k visible triangles. Instance repeated details, batch compatible static geometry and avoid allocations in the render loop. Keep translucent layers sparse, sort them deliberately and avoid coplanar surfaces.

CODE REQUIREMENTS
- Everything in one HTML file. Pin three.js r160+ and its addons to the same CDN version via an importmap. Import OrbitControls as an ES module. No downloaded models, images, fonts or additional libraries.
- Generate all geometry, colours and textures in code using seeded randomness, procedural meshes, canvas textures or shaders. Use a consistent scale and make every visible contact, joint and support believable.
- Organise the code into focused functions for shoreline signed distance, water height, curling wave sections, foam and wash masks, palm fronds, tower joinery, boat hulls and moorings, rental hut, buffet, fire circle, adult figures and gestures, plus shared materials, lighting, controls, resize and the animation loop.
- Output only the complete runnable HTML file, no Markdown fences or explanation.

The memorable frame: look through the sunlit green curl to the little yellow boat rocking in still water beyond it. Across the sand, the scarlet tower casts a long striped shadow and a handful of friends turn their skewers over the fire. Keep the foreground spacious, the shoreline lively and the whole cove visible at once.
```

More GPT-6.3 Astra motion design: [motionvideo.xyz/model/gpt-6-3-astra](https://motionvideo.xyz/model/gpt-6-3-astra?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6-3-astra-motion-design)
