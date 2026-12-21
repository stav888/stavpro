# Newgrange (v1) - Krea prompts

Settings for every scene: Krea 2 Turbo (`krea/krea-2/medium-turbo`), style Daily Facts Arete Watercolor (`vwfhk77u8`) at strength 1, `aspect_ratio` 9:16, `resolution` 1K, `creativity` low. Output 768x1376.

Common tail (append to every prompt): soft watercolor illustration, thin delicate ink outlines, muted pastel colors, paper texture with white paper edges, paint soaking into paper with soft blotches, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic

Common negatives written into every prompt: no modern buildings, no fences, no signs, no vehicles, no tourists. Newgrange is a round grass-topped mound with a steep wall of pale white quartz stones in front, a ring of large kerbstones at the foot (the entrance kerbstone carries spirals), and a narrow dark doorway with a small slot (roof box) directly above it.

## Prompts actually used

### img01 (scene 1, hook) - job 4ce926b1-487a-4f3a-9463-45d64664814f, 1 attempt, kept

arete style, a great round Neolithic burial mound in the Irish countryside at winter sunrise, the front of the mound is a steep wall of pale white quartz stones with a low dark doorway, a row of large rounded kerbstones with carved spiral patterns at its foot, a thin horizontal glowing slot above the doorway where one single narrow beam of golden sunlight enters, green grass and a few bare winter trees, low pink and gold sky with soft clouds, no people, no modern buildings, no fences, no signs, no vehicles, quiet and mysterious, soft watercolor illustration, thin delicate ink outlines, muted pastel colors, paper texture with white paper edges, paint soaking into paper with soft blotches, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic

Result note: style is right (true watercolor, white paper edges, thin ink lines, pastel sky). Weak points: the quartz facade reads as grey stone blocks and the beam floats across the mound instead of entering the slot. Good enough as the hook frame; if a re-run is wanted, add "bright white quartz cobbles" and "the beam travels from the sun straight into the slot above the door".

## Planned prompts (not yet generated)

Pairs for later Flow clips: 1→2, 3→4, 5→6, 7→8, 9→10.

### img02 (line 2, the secret stays hidden)
arete style, the same great round mound seen from further back in soft morning mist, covered in dry grass with a worn path leading to a dark doorway, a few fallen white stones on the ground, long quiet shadows, a small hidden slot above the door barely visible, no people, no modern buildings, no fences, no signs, empty and mysterious, [tail]

### img03 (line 3, Newgrange built around 3200 BC)
arete style, Neolithic builders in simple wool and hide clothes dragging a huge flat stone slab on a wooden sledge with ropes across green farmland beside a wide river, a half-built round stone mound in the background with a growing white stone wall, golden afternoon light, only stone and wood tools, no metal, no wheels, no modern objects, [tail]

### img04 (line 4, 19 m passage to the chamber)
arete style, inside a long narrow stone passage lined with tall upright stone slabs, looking toward a dark chamber far ahead, a few carved spiral patterns on the stones, cool dim blue shadows, a faint warm glow at the far end, no people, no modern objects, no lamps, [tail]

### img05 (line 5, the passage slopes upward)
arete style, a simple watercolor cutaway diagram of a stone passage tomb inside a round mound, the passage floor rising gently toward a dark chamber, pale arrows of light from the doorway hitting the sloping floor and stopping short, no people, no letters, no arrows with text, no labels, [tail]

### img06 (line 6, the hidden roof box)
arete style, close view of the stone entrance of a Neolithic tomb, a low dark doorway and just above it a narrow horizontal slot between large stone slabs, a soft thread of golden dawn light touching the slot, the lintel stone above carries simple carved diamond patterns, white quartz stones around, no people, [tail]

### img07 (line 7, O'Kelly, 1963)
arete style, a 1960s archaeologist in a flat cap, rolled-up shirt sleeves and work trousers, seen from behind, kneeling and carefully brushing loose stones away from a narrow slot in a stone tomb entrance, piles of fallen cairn stones around him, overcast Irish light, no hard hat, no camera, no logos, no vehicles, no modern machinery, [tail]

### img08 (line 8, waiting in the dark, 1967)
arete style, a lone man in a coat seen from behind sitting on the ground inside a dark stone chamber, a long narrow passage ahead of him showing a pale blue pre-dawn glow at the far doorway, deep shadows, quiet waiting mood, no lamp, no camera, no modern objects, [tail]

### img09 (line 9, the beam lights the chamber)
arete style, a thin golden beam of sunrise light travelling down a long stone passage and spreading across the floor of a corbelled stone chamber, carved spiral patterns on the stone glowing warm gold, dust motes in the beam, dark cool shadows around, no people, no modern objects, [tail]

### img10 (line 10, loop back to the opening)
arete style, the great round mound with its white quartz front wall seen at winter sunrise, low gold and rose sky, a single narrow beam of sunlight reaching the slot above the dark doorway, kerbstones with carved spirals in front, frost on the grass, a few bare trees, no people, no modern buildings, no fences, no signs, calm and timeless, same composition and light as the opening frame, [tail]

## Cover thumbnail (1080x1920)

File: `thumbnail/cover.png`. No extra Krea image, no extra Krea prompt: it is built from `scenes/img01.png` (scene 1 stays text-free).
Build: Lanczos scale to cover and centre crop to 1080x1920, contrast x1.18, colour x1.12, soft dark gradient over the top third, then Pillow text.
Thumbnail text (exact, two lines): `THE HIDDEN` / `SLOT`
Font: Montserrat Bold (variable font, Bold instance) 150 px, white, 9 px dark outline plus soft shadow, top third. No dashes.

## Production run (2026-12-09): prompts actually used for scenes 2 to 10 and cover v2

Same settings as above (Krea 2 Turbo, LoRA vwfhk77u8 strength 1, 9:16, 1K, creativity low). Every prompt below ends with the common tail. Job ids are in `krea_jobs.json`.
Changes vs the planned prompts: front of the mound always "tall bright white wall made of white quartz cobbles"; the slot is always "a small dark rectangular slot directly above the door"; beams are described as entering that slot. img05 asked for a cutaway (Krea gave a passage view instead, kept). img10 needed one retry.

- img02 (66b5baf9): arete style, a great round grass-topped burial mound seen from further back in soft morning mist, its curved front is a tall bright white wall made of white quartz cobbles that glows pale against the green, a low dark doorway in the middle of the white wall with a small dark rectangular slot directly above the door, a ring of large grey kerbstones at the foot, a worn path through dry grass leading to the doorway, long quiet shadows, no people, no modern buildings, no fences, no signs, empty and mysterious, [tail]
- img03 (48e9c739): arete style, Neolithic builders in simple wool and hide clothes dragging a huge flat grey stone slab on a wooden sledge with ropes across green farmland beside a wide calm river, a half-built round mound in the background with a growing bright white quartz stone wall at its front, golden afternoon light, only stone and wood tools, no metal, no wheels, no modern objects, [tail]
- img04 (49a66e41): arete style, inside a long narrow stone passage lined with tall upright stone slabs and roofed with flat stone slabs, looking toward a dark chamber far ahead, a few carved spiral patterns on the stones, cool dim blue shadows, a faint warm glow at the far end, no people, no modern objects, no lamps, [tail]
- img05 (035a1df6): arete style, a side cutaway view of a stone passage tomb inside a round grassy mound, the long stone passage floor rises gently uphill from the low entrance toward a dark chamber deep inside, soft pale morning light enters at the doorway and fades on the rising floor long before the chamber, the chamber stays in darkness, no people, no labels, no arrows, [tail]
- img06 (6d900b90): arete style, close view of the stone entrance of a Neolithic tomb set in a bright white quartz wall, a low dark doorway and directly above it a small separate rectangular opening framed by stone slabs, a thin ray of golden dawn light shining straight into that small opening above the door, the lintel stone above it carries simple carved diamond patterns, a large kerbstone with carved spirals in front, no people, [tail]
- img07 (06021f5c): arete style, a 1960s archaeologist in a flat cap, rolled-up shirt sleeves and work trousers, seen from behind, kneeling on top of a stone tomb entrance and carefully lifting loose rubble stones away to reveal a small rectangular stone opening above the doorway, piles of fallen grey cairn stones around him, overcast soft Irish light, no hard hat, no camera, no logos, no vehicles, no modern machinery, [tail]
- img08 (deb32d09): arete style, a lone man in a dark coat seen from behind sitting on the stone floor at the back of a dark stone chamber, looking down a long narrow stone passage toward a small pale blue pre-dawn glow at the far entrance, deep shadows, quiet waiting mood, no lamp, no camera, no modern objects, [tail]
- img09 (97496776): arete style, view from inside a dark stone chamber looking back down a long stone passage, a thin golden beam of sunrise light enters through a small rectangular opening high above the far entrance and travels down the passage, spreading a warm gold band across the stone floor of the chamber, carved spiral patterns on the stone glowing warm gold, dust motes in the beam, dark cool shadows around, no people, no modern objects, [tail]
- img10 v1 (64dbadec, REJECTED: the beam fell vertically from the sky into the mound): arete style, a great round grass-topped Neolithic mound at winter sunrise, its curved front is a tall bright white wall of white quartz cobbles glowing pale gold, a low dark doorway in the white wall and a small dark rectangular slot directly above the door, one narrow beam of golden sunlight travels from the low rising sun straight into that slot above the doorway, large kerbstones with carved spirals in front, frost on the grass, a few bare trees, low gold and rose sky, no people, no modern buildings, no fences, no signs, calm and timeless, [tail]
- img10 v2 (bdbb261f, kept): arete style, a great round grass-topped Neolithic mound at winter sunrise seen from the side at a three-quarter angle, its curved front is a tall bright white wall of white quartz cobbles glowing pale gold, a low dark doorway in the white wall with a small dark rectangular slot directly above the door, the sun is a small bright disc sitting low on the horizon at the left edge, one thin nearly horizontal ray of golden light runs low across the frosty grass from the sun into the small slot above the doorway, no vertical light, no light from the sky above, large kerbstones with carved spirals in front, a few bare trees, low gold and rose sky, no people, no modern buildings, no fences, no signs, calm and timeless, [tail]
- cover v2 source (6c4becc0, `thumbnail/src/cover_krea.png`): arete style, the dark inside of a long stone passage tomb seen from the chamber, a strong bright golden sunbeam enters through a small rectangular roof-box opening above the far entrance and falls in a glowing gold band onto the stone chamber floor in the foreground, high contrast between deep dark shadows and brilliant gold light, a small human silhouette standing near the bright entrance for scale, carved spirals faintly visible on the stones, dust motes in the beam, bold simple composition with one clear focal point, [tail]

Cover v2: `thumbnail/cover.png` (1080x1920) + `thumbnail/cover.jpg`; old cover kept as `thumbnail/cover_v1.png`. Text (exact, two lines): `1 DAY` / `A YEAR`. Montserrat Bold 170 px, white, 10 px dark outline + blurred shadow, upper third, contrast x1.25, dark gradient on top.
