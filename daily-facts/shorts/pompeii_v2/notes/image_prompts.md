# Pompeii (v2) — image prompts

All stills: **Krea 2 Turbo** (`krea/krea-2/medium-turbo`) only.
Style: **Daily Facts Arete Watercolor** (`vwfhk77u8`) at strength **1**.
Settings: `aspect_ratio` **9:16**, `resolution` **1K**, `creativity` **low**.
Output size: **768×1376**. No image-to-image. No on-image text, letters, numbers or captions.
New folder only: `/workspace/arete/pompeii_v2/`. Nothing reused from `/workspace/arete/pompeii`.

Common prompt tail used on every call:

> soft watercolor illustration, thin delicate ink outlines, muted pastel colors, paper texture, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic

Pairs for later animation: 1→2, 3→4, 5→6, 7→8, 9→10.

## Units

- Preflight: **2 compute units** per image (exact, not estimated).
- Balance before first generate: **575.43** units.
- Generations: 10 first-pass + 2 first regenerations (img03, img10) = **12** jobs.
- **Total used: 24 units.** Balance after: **551.43**.

---

## Final prompts (the files in `scenes/img01.png`–`img10.png`)

### img01 — part 1, wide morning city, Vesuvius behind (v1, kept)

Job `6146c15b-3ae3-455d-ad63-0434a196b4b5`
URL `https://gen.krea.ai/images/4ce2f563-feb1-4a82-9fa6-76ed5fbf4ade.png`

arete style, a wide elevated view of the ancient Roman city of Pompeii in early morning light, the camera looks down from a nearby hillside path so the pale terracotta-roofed city fills the middle of the frame, many tiny ordinary-sized people walk the streets and open shops, a peaceful green mountain, Mount Vesuvius, rises quietly behind the city in the far background, only one mountain, soft gold and rose dawn light, calm blue sky, no smoke, no eruption, the people do not look at the mountain, everyday Roman life, all human figures are small and correctly scaled to the streets and houses, no giant people, no modern objects, no clocks, no street signs, [common tail]

### img02 — part 2, street bakery, baths and painted walls (v1, kept)

Job `521e79f1-726c-42f3-bcb3-4bc6c56a9a0f`
URL `https://gen.krea.ai/images/91670348-4414-4301-a6d1-020b8501df96.png`

arete style, eye-level view down a busy ancient Pompeii street in late morning, a bakery with a stone counter and round loaves of bread on the left, a tavern doorway and a public bathhouse colonnade further along the street, walls decorated with painted fresco panels of plants and simple mythological figures but with no letters and no writing of any kind, ordinary-sized Roman townspeople talking and shopping, all people of correct human scale, no giant figures, warm ochre, terracotta and fresco red palette, sunlit cobbled street, a glimpse of the Bay of Naples at the far end of the street, no mountain dominating the frame, close human-scale street life, no shop signs, no writing on walls, no modern objects, [common tail]

### img03 — part 3, peaceful vineyard-covered Vesuvius (v2)

Job `dc58b67d-cb9c-4b7b-ae4b-41a08748275d`
URL `https://gen.krea.ai/images/5a5a5692-7ee9-44d4-929f-bfe76da98c52.png`

arete style, a calm mid-distance view of Mount Vesuvius as a peaceful rounded green mountain covered in vineyards and terraces, late morning clear light, lush greens and soft earth, two or three tiny ordinary-sized Roman farmers in simple short tunics and bare legs tend vines on the lower slopes, they carry wicker baskets and wooden hoes only, no hats, no survey equipment, no tripod, no easel, no camera, no modern tools, all people correctly scaled and very small against the mountain, pale blue sky with soft clouds, no smoke, no crater fire, no eruption, no flag, no pole, no antenna, no tower on the summit, the summit is a smooth natural green peak, the city of Pompeii is only a small pale cluster of terracotta roofs far below at the foot of the mountain, one single mountain only, no second mountain, pastoral and quiet, camera on the vineyard slopes looking gently up toward the rounded green summit, no modern objects, [common tail]

### img04 — part 4, midday eruption, pine-tree cloud (v1, kept)

Job `89b5fc0d-61a8-4162-91fd-8d7ecc867c69`
URL `https://gen.krea.ai/images/4c883ba6-6578-491f-aef3-10edb7a1ae31.png`

arete style, Mount Vesuvius exploding around midday, the same green mountain now roaring, a towering vertical column of grey-brown ash and stone shooting miles into a pale sky, the cloud swelling at the top like a giant stone pine tree, dramatic upward composition, the camera slightly lower looking steeply up so the eruption cloud dominates the upper two thirds of the frame, a few tiny far-off rooftops at the very bottom for scale, harsh midday light turning dusty and dim, no people in close view, only one mountain, no second volcano, no modern objects, [common tail]

### img05 — part 5, young Pliny watching from across the bay (v1, kept)

Job `7fdf99e1-ae76-43e7-b685-1425e45e266a`
URL `https://gen.krea.ai/images/e0b98f2c-7b94-4b38-b92e-ad127bd48271.png`

arete style, a young Roman man, Pliny the Younger, a teenager of ordinary human size in a simple white tunic, stands on a seaside villa terrace across the Bay of Naples, he looks out over the water toward the far shore, in the distance across the bay a huge pine-tree-shaped grey ash cloud rises from Vesuvius, afternoon light on calm water, the terrace and the young man occupy the lower left foreground, the wide bay fills the middle, the distant eruption is small but clear on the horizon, only one watcher, correct human scale, he is not a giant, no modern objects, no telescopes, [common tail]

### img06 — part 6, ash and pumice raining on the street (v1, kept)

Job `256c7d29-3001-4563-bb99-4a6dcf55713b`
URL `https://gen.krea.ai/images/e33ed994-4ace-4806-a163-92c1e9403f46.png`

arete style, a Pompeii street under a heavy rain of ash and pale pumice stones, grey flakes falling through dim afternoon air, tiled roofs sagging and collapsing under the weight, the cobbled street already half buried, ordinary-sized Roman townspeople of correct human scale sheltering under a colonnade and hurrying with cloaks over their heads, no giant figures, no gore, no injuries shown, muted grey, ochre and dusty rose palette, eye-level view looking along the street, buildings close on both sides, the mountain is not visible, no modern objects, no signs, [common tail]

### img07 — part 7, pyroclastic surge racing down the mountain (v1, kept)

Job `9ade9eb2-75df-42c9-bf08-304fc1176922`
URL `https://gen.krea.ai/images/462eb750-c1bc-42b2-9fd4-d7e26f250bed.png`

arete style, the next morning, a scorching ground-hugging cloud of gas and grey ash racing diagonally down the dark slopes of Vesuvius toward the pale city of Pompeii far below, the surge is faster than a runner, dramatic side view from a high hillside, stormy grey-violet and dull orange morning light, the city is small in the lower third, the rolling burning cloud dominates the middle, no close-up of people, no gore, one mountain only, no second volcano, terrifying but painterly, no modern objects, [common tail]

### img08 — part 8, forgotten city buried under ash (v1, kept)

Job `314c2abc-9e85-40af-8140-510a838ee0db`
URL `https://gen.krea.ai/images/6a7f2b27-e36b-485b-a81a-46325597a4a2.png`

arete style, a quiet desolate landscape centuries later where Pompeii once stood, a wide pale field of smooth grey-lavender ash and low shapeless mounds, only the broken tip of a single buried column and a faint roof corner barely poke from the ash, empty countryside, no people, no standing city, overcast soft light, forgotten and still, distant hazy hills, no eruption, Vesuvius is a far calm grey silhouette if visible at all, only one distant mountain, no modern objects, no roads, no signs, [common tail]

### img09 — part 9, 1748 excavation, bread and frescoes (v1, kept)

Job `474c6cae-b78d-4495-8571-2e197eefa41f`
URL `https://gen.krea.ai/images/17770bba-f5a8-4d1a-963c-d8eefc78380d.png`

arete style, an eighteenth-century archaeological excavation in Pompeii around the mid 1700s, a sunlit trench cut into grey ash, mid-distance view, workers and a few gentlemen in mid-eighteenth-century Neapolitan dress of ordinary human size, they uncover a stone bakery counter with blackened round loaves of bread still sitting in place, beside them a freshly revealed wall of bright ancient Roman frescoes painted with plants, birds and a simple mythological scene, the frescoes have no letters, no captions and no writing, maybe a few faint illegible scratches on one plaster patch, warm gold light on the colors against the grey ash, wooden baskets and simple hand tools, all people of correct human scale, no giant figures, no modern hard hats, no cameras, no measuring rods with numbers, no calendars, [common tail]

### img10 — part 10, quiet excavated street, soft ash form (v2)

Job `b9967ff5-149d-457b-ba5f-93e57fddadc9`
URL `https://gen.krea.ai/images/75bcea8e-b5b5-4de0-8094-c14fd4d5de27.png`

arete style, a quiet excavated Pompeii street at soft dawn, empty doorways and muted faded walls receding into the distance, the cobbled street is still partly covered in pale grey ash, in the middle of the street a single soft pale plaster form is mostly buried under ash, only a gentle vague human-like mound with no visible face, no visible body details, no nudity, no gore, no skeletons, no blood, two small archaeologists of ordinary human size stand far down the street in simple eighteenth-century coats and hats, they gently brush the ash with small hand brushes, they are not wearing modern overalls or hard hats or boots, a whole silent street frozen under a wash of morning gold light, respectful, quiet and dreamy, cool pale greys and soft gold, no cameras, no signs, no modern objects, [common tail]

---

## Rejected attempts (in `scenes/rejects/`)

| File | Why rejected |
|---|---|
| `img03_v1.png` | Farmers used a modern-looking survey tripod or easel, and a thin pole or flag sat on the summit. Clothing also read a bit later than the first century. Job `19e03a56-f6d2-46ba-9283-01cebaccca71`, URL `https://gen.krea.ai/images/849da919-9bca-4a0d-8a02-f045b0cec2c5.png`. |
| `img10_v1.png` | Plaster casts were too graphic: clear faces and body-like nude forms in the foreground. Archaeologists wore modern-looking overalls. Job `48280b04-f104-492c-92b9-502a7ca2eb27`, URL `https://gen.krea.ai/images/f829c84a-d91a-4644-a5dc-9bb3e9a8dc8f.png`. |

---

## QA notes on the finals

- All ten are 768×1376, Arete watercolor, no readable text, letters, numbers or captions. Fresco areas on img02 and img09 were cropped and checked: plants, birds and a mythological figure only.
- Compositions are clearly different: dawn city (01), street bakery (02), vineyard mountain (03), vertical eruption (04), bay terrace watcher (05), falling pumice in a street (06), lateral surge (07), pale buried wasteland (08), 1748 trench with bread and frescoes (09), quiet excavated street (10).
- Pair continuity: 1→2 is a push from hillside into the street. 3→4 holds the mountain as the cloud rises. 5→6 is the weakest spatial seam (bay terrace to city street) but can be a single travel across the water. 7→8 is the surge covering the city, then a quiet later landscape. 9→10 stays in the excavation, trench to street.
- img03 v2: shovels are a little modern in shape, and one farmer has a small cap, but there is no tripod and no summit pole. People are correctly scaled in the foreground vineyard.
- img04: a tiny unexplained thin white pole or chimney sits among the rooftops at the lower left. The mountain has a slightly split peak. The pine-tree cloud is strong.
- img05: Pliny reads a bit younger than 17 or 18. His hands are hidden behind his back. Scale and setting are good.
- img06: a large grey hillside or ash mass sits very close behind the houses, so the geography feels tight. Roofs are not clearly collapsing and the street is not yet half buried, but falling stones and people sheltering tell the line.
- img10 v2: the foreground form is a soft ash mound rather than a clearly human plaster shape. That was intentional, to stay tasteful and avoid gore. Eighteenth-century excavators are correctly dressed and scaled.
- No further regenerations (max 2 per image, only 1 used on img03 and img10).
