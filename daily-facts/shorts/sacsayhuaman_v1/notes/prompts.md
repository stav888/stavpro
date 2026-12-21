# Sacsayhuamán (v1) — Krea prompts

Model: `krea/krea-2/medium-turbo` (Krea 2 Turbo), aspect 9:16, resolution 1K (768x1376), creativity low, style LoRA `vwfhk77u8` (Daily Facts Arete Watercolor) strength 0.85. Cost: 2 compute units per image.

Common tail (appended to every prompt):

> cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D

Rules for all scenes: Inca people are ordinary human size, dignified, simple woven tunics and cloaks. No metal tools, no wheels, no carts, no cranes, no modern tourists. Stones are irregular many-sided limestone blocks with tight seams. No aliens, no glowing effects.

## USED (exactly as sent) — img01, job 9859df09-a316-4660-9c01-d437477fdd68, seed not fixed

```
A monumental dry-stone wall of enormous irregular many-sided grey-beige limestone blocks fitted tightly together with hairline seams and no mortar, rising in the foreground of a green Andean hillside, leaning slightly inward. Far below, a small terracotta-roofed city in a misty valley. A tiny Inca stonemason in a simple woven tunic stands at the base of the wall for scale, one hand resting on a stone that towers over him. Warm golden early-morning light, soft lavender mountains, pale mist. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

Result note: good watercolor look, warm palette, paper edges. Known quirks: the stonemason is a bit cartoony, and the blocks are slightly more rectangular than true polygonal Inca masonry. Later scenes (4, 5, 8) should say "polygonal, interlocking, many angles" more strongly.

## PLANNED (not generated). Pairs for later animation: 1→2, 3→4, 5→6, 7→8, 9→10

### img02 (line 2): no iron, no wheels
A small group of Inca workers in simple woven tunics and cloaks stand on a grassy slope beside one huge raw limestone boulder, with thick plant-fiber ropes, long wooden poles and round hand-held hammerstones laid at their feet. A single llama carrying a light woven bundle waits nearby. No wheels, no carts, no metal tools. Soft morning haze, Andean ridges behind. [tail]

### img03 (line 3): the zigzag walls above Cusco
A wide view of three stepped terraces of zigzag stone walls climbing a green hillside, the folds of the walls like a saw or a row of teeth, all built from huge grey-beige limestone blocks. In the valley below, a small terracotta-roofed city under soft gold-lavender light. A few tiny Inca figures on the grass for scale, no tourists. [tail]

### img04 (line 4): many-sided blocks, seamless joints
A close view of a stone wall made of irregular, many-angled interlocking limestone blocks, each a different shape, with hairline seams between them. An Inca stonemason in a woven tunic runs a hand along one joint, studying the fit. Warm side light, soft moss and grass at the base. No mortar, no text. [tail]

### img05 (line 5): shaping with hammerstones
Inca stoneworkers kneel and stand around a half-shaped limestone block, pecking its surface with rounded hard hammerstones, stone dust rising softly, a worker holding up a small clay-colored template stone to test the fit against a neighbouring block. Simple woven clothing, sunlight on the hillside, no metal tools. [tail]

### img06 (line 6): the Spanish take the smaller stones
A hillside with a dismantled upper wall: small and medium blocks removed, only the largest lower blocks left in place. Spanish-era men in simple 16th-century clothes and a few Andean laborers load stones onto wooden carts at the edge of the frame, heading down toward a growing colonial town with red-tile roofs and a church tower. Muted gold-grey light, quiet sorrowful mood, no violence. [tail]

### img07 (line 7): earthquakes, Inca walls stand
A calm morning-after view of a Cusco street: a colonial wall with a cracked arch and some fallen roof tiles on one side, while an old Inca stone wall beside it stands intact, its large polygonal blocks unmoved. A few residents in simple clothes look on quietly. Dust in the air, soft lavender-grey sky. No dramatic destruction, no fire. [tail]

### img08 (line 8): lean and settle
A side view of an Inca terrace wall leaning slightly inward against the hillside, its interlocking many-sided blocks tight at the seams, with a thin hint of motion lines in the grass as if the ground is gently shaking and the stones are settling back. A small Inca builder stands at the base looking up. Soft gold light, no glowing effects, no arrows, no diagrams. [tail]

### img09 (line 9): ropes, ramps, workers
Dozens of Inca workers in woven tunics haul a gigantic limestone block up a long earthen ramp with thick plant-fiber ropes, others guide it with wooden levers, a supervisor with a simple staff watches from the side. Hills and a half-built zigzag wall in the background. Dust and hazy gold light, muted pastel colors. No wheels, no metal. [tail]

### img10 (line 10): loop, back to the wall
The same great wall as the opening frame, now at quiet blue-lavender dusk, with the single small Inca stonemason seen from behind, standing with a hand on the stone and looking out over the misty valley and distant city lights. Mirrors the composition of img01, softer and quieter. [tail]

---

## Cover thumbnail (added scope)

File: `thumbnail/cover.png`, 1080x1920. No extra Krea image was generated (0 extra units). Base is `scenes/img01.png`, scaled to 1080 wide and center-cropped to 1080x1920, contrast +12%, color +8%, a soft dark gradient over the top third for text legibility.

Thumbnail text (exact, two lines, white, dark brown outline plus soft shadow, Montserrat ExtraBold 128 px, top third):

```
NO WHEELS.
NO IRON.
```

Teases the title without repeating it (the title already covers the stones and the mortar). No dashes. Made with Pillow; the scene-1 frame itself stays text-free.


## USED (exactly as sent), scenes 2 to 10, generated 2026-12-09

Settings: Krea 2 Turbo, 9:16, 1K (768x1376), creativity low, LoRA vwfhk77u8 at strength 0.85 (kept identical to the approved img01 for style consistency; the brief said 1, but img01 was made at 0.85). Seed not fixed. 2 units each, 18 units total, no retries. Job ids in krea_jobs.json. Scene 2 was generated first and checked against img01 before the rest.

Prompt changes vs PLANNED:
- img02: llama removed (line 2 says no hauling animals); added 'No animals'.
- img04, img05, img08: pushed 'polygonal, interlocking, many-angled, fitted like a jigsaw puzzle, no rectangular bricks'.
- img06: wooden carts removed (avoids showing wheels in a video about no wheels); now 'carry and drag'.
- img08: 'motion lines' replaced by 'a faint haze of dust ... as if they have just settled after a tremor'.
- img09: added 'no animals'.
- img10: rewritten standalone (no reference to img01), dusk, figure from behind.

Result notes: img03 reads more as stepped terraces than a sharp zigzag; img09 ramp has step-like edges; both kept (not clearly wrong).

### img02
```
A small group of Inca workers in simple woven tunics and cloaks stand on a grassy Andean slope beside one huge raw grey-beige limestone boulder, with thick plant-fiber ropes, long wooden poles and round hand-held hammerstones laid on the grass at their feet. No animals, no wheels, no carts, no metal tools. Soft morning haze, lavender Andean ridges behind, warm golden light. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img03
```
A wide view of three stepped terraces of zigzag stone walls climbing a green hillside, the folds of the walls like a saw or a row of teeth, all built from huge grey-beige limestone blocks. In the valley below, a small terracotta-roofed city under soft gold-lavender light. A few tiny Inca figures in woven tunics on the grass for scale, no tourists. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img04
```
A close view of an Inca stone wall made of polygonal, interlocking limestone blocks with many angles, each block a different irregular shape with six, seven or eight sides, fitted like a jigsaw puzzle with hairline seams and no mortar, no rectangular bricks. An Inca stonemason in a woven tunic runs a hand along one joint, studying the fit. Warm side light, soft moss and grass at the base. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img05
```
Inca stoneworkers in simple woven clothing kneel and stand around a half-shaped polygonal limestone block, pecking its surface with round hand-held hammerstones, soft stone dust rising. Beside it stands a finished wall of polygonal, interlocking many-angled blocks fitted like a jigsaw puzzle, and one worker lifts the new block's edge to test its fit against a neighbouring stone. Sunlight on the hillside, no metal tools. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img06
```
A hillside with a dismantled upper wall: small and medium blocks removed, only the largest lower blocks left in place. Spanish colonial-era men in simple 16th-century clothes and a few Andean laborers carry and drag smaller stones downhill toward a growing colonial town with red-tile roofs and a church tower. Muted gold-grey light, quiet sorrowful mood, no violence. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img07
```
A calm morning-after view of an old Cusco street: a colonial wall with a cracked arch and some fallen roof tiles on one side, while an old Inca stone wall beside it stands intact, its large polygonal blocks unmoved. A few residents in simple clothes look on quietly. Dust in the air, soft lavender-grey sky. No dramatic destruction, no fire. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img08
```
A side view of a tall Inca terrace wall leaning slightly inward against the hillside, built of polygonal, interlocking many-angled limestone blocks fitted like a jigsaw puzzle with tight hairline seams, no rectangular bricks. A faint haze of dust drifts off the stones as if they have just settled after a tremor. A small Inca builder stands at the base looking up. Soft gold light, no glowing effects, no arrows, no diagrams. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img09
```
Dozens of Inca workers in woven tunics haul a gigantic limestone block up a long earthen ramp with thick plant-fiber ropes, others guide it with long wooden levers, a supervisor with a simple staff watches from the side. Hills and a half-built zigzag wall in the background. Dust and hazy gold light. No wheels, no animals, no metal. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```

### img10
```
A monumental dry-stone wall of enormous irregular many-sided grey-beige limestone blocks fitted tightly together, at quiet blue-lavender dusk, with a single small Inca stonemason in a simple woven tunic seen from behind, standing with one hand on a stone and looking out over a misty valley with the faint warm lights of a distant small city. Calm, soft and quiet, first stars in the sky. cartoon illustration style, true watercolor illustration, paint soaking into textured paper, soft blotches and bleeding edges, white paper edges around the painting, thin delicate ink outlines, muted pastel colors, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no writing, not photorealistic, not 3D
```
