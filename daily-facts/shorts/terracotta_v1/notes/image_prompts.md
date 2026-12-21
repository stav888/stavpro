# Terracotta Army (v1) — image and motion prompts

Images in the Daily Facts Arete channel style: soft watercolor illustration, fine thin ink lines, muted pastel colors, paper texture, dreamy historical atmosphere, 9:16 vertical. No on-image text, letters, numbers, captions, inscriptions or writing.

This volume does **not** use Krea. All ten stills were generated with the built-in GenerateImage tool, using prior Arete stills (Pompeii `img01`, `img02`, and later this volume's own keepers) as style references. A Wikimedia Commons warrior close-up (`refs/warrior_close.jpg`) was used only for artifact likeness. Nothing is reused from earlier videos.

Output: 720×1280 PNG, vertical 9:16. No photorealism. Contact sheet: `scenes/contact_sheet.jpg`.

Common prompt tail used on every image:

> soft watercolor illustration, thin delicate ink outlines, muted pastel colors, paper texture, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic, not 3D, not cinematic CGI

Pairs for later animation: 1→2, 3→4, 5→6, 7→8, 9→10.

---

## Image prompts (final kept stills)

### img01 — part 1, 1974 well, clay head in the earth (v3)

Same composition as the approved sample, with the haircut fix: three ordinary-sized 1974 Chinese farmers in simple faded blue cotton work jackets and loose trousers lean in around a freshly dug earthen well pit near Xi'an. Their hair is short cropped 1970s men's hair, no topknots, no buns, no ancient hairstyles. In the pit, a life-sized grey-brown terracotta warrior head and armored shoulders emerge from yellow loess, with a sculpted mustache and a tight topknot. Only the statue has a topknot. A timber well shelter and a low brick well curb stand on the right, with wooden buckets and a coil of rope. Grey-tiled village roofs and pale fields under a gold late-afternoon sky. No plastic, logos, cameras, wristwatches, machinery, or hard hats. [common tail]

### img02 — part 2, the pit widens, buried army appearing

The same 1974 well site, same gold sky, village, timber shelter, brick curb, buckets and rope. The pit has been widened into a shallow earthen trench. Several life-sized terracotta warriors appear in a broken cluster, still half buried, complete figures only. The same three short-haired farmers in blue jackets stand at the nearer rim. Two simply dressed 1970s investigators in tan jackets, also with short hair, stand at the far rim. No topknots on living people. No hard hats, cameras, logos, plastic, or modern machinery. [common tail]

### img03 — part 3, Qin Shi Huang looks out over a unified land (v2)

China in 221 BC. A Qin-era emperor of ordinary human size, seen from behind, in dark charcoal ceremonial robes and a tall beaded imperial crown, stands on a rammed-earth and wood palace terrace with a simple wooden railing, not a crenellated castle wall. He looks out over a wide landscape. In the middle distance a huge smooth grassy burial mound rises, with a small open earth pit and tiny workers at its foot. A pale river, city walls, and settlements lie beyond under a gold morning sky. A few small attendants in period robes stand farther along the terrace. No flags with writing, no modern buildings, no highways, no cars. [common tail]

### img04 — part 4, workers filling underground pits by the mound

A closer view of the same mound and pit the emperor was looking toward. The smooth green burial mound rises immediately in the background. In the foreground, a vast open timber-edged pit is being filled with life-sized clay soldiers, a clay chariot, and horses. Ordinary-sized Qin-era laborers in simple tunics, with period topknots, place statues using ropes, wooden poles, and carts. Ranks of finished figures already stand along the far wall. No cranes, hard hats, metal scaffolding, or writing. [common tail]

### img05 — part 5, wide underground ranks

A wide view looking down the length of a vast excavated earth pit packed with silent ranks of complete life-sized terracotta soldiers receding into the distance. High yellow-brown earth walls, soft daylight, a sliver of pale blue sky at the top. No tourists, people, railings, signs, walkways, scaffolding, or cameras. [common tail]

### img06 — part 6, officers, archers and cavalry, distinct faces

A closer mid-distance view inside the same pit, same earth walls and daylight. Foreground mixed formation: standing officers in lamellar armor, kneeling archers with clay bows, and a cavalryman with a terracotta horse. Every face is different. All figures intact. Ranks continue behind. No tourists, railings, signs, or modern objects. [common tail]

### img07 — part 7, warriors still bearing original paint (v2)

Inside a dim underground earth chamber, a few life-sized terracotta warriors stand in the foreground with pale flesh-colored faces, black hair and topknots, and mixed vermillion, malachite green, and purple armor details. Not one solid color per statue, and no green or purple faces. Tiny flakes of color may lift into the air. Ranks fade into shadow behind. At the top, a pit opening shows pale sky and the edge of a large grassy burial mound, so a camera can later rise out. No living people, railings, signs, or modern objects. [common tail]

### img08 — part 8, the unopened burial mound

A wide quiet landscape: the same smooth grassy green burial mound, sealed and untouched, with pale gold light and lavender mist around its slopes. Farmland and low trees in the foreground, a faint earth pit scar in the field, a far river in the haze. No excavation trenches on the mound, no modern buildings, highways, cars, tourists, fences, or signs. [common tail]

### img09 — part 9, a dreamy vision beneath the sealed mound (v2)

Two layers. Upper half: the sealed grassy mound in misty farmland under a pale gold and blue sky, no modern buildings, no people. A soft brown band of soil crosses the middle. Lower half, under the ground: a faint translucent watercolor vision of palaces and a winding silvery mercury river glowing in the earth, painterly and ghostlike, not a labeled diagram, not a map, no arrows. No people, no modern instruments, no text. [common tail]

### img10 — part 10, the silent army still waiting underground

Deep underground in a dim earth-walled pit, row upon row of life-sized terracotta warriors standing in darkness. A soft gold wash of light grazes the front ranks. No palaces, no rivers, no living people, no scaffolding, no electric lamps, no signs. All figures complete. [common tail]

---

## Motion prompts

Written after all ten images existed, from the kept frames. Full text also lives in `prompts/pair1.txt` through `prompts/pair5.txt` and in `terracotta_flow_prompts.txt`. Each pair is one single slow one-way action, second by second (0-1 / 1-3 / 3-5 / 5-7 / 7-8), for Flow Veo 3.1 Lite, 720p, 9:16, with start and end frames. Do not click Flow's Agent button.

### Pair 1 — img01 → img02

One action: a continuous slight pull back as the round well pit widens into a shallow trench, and more half-buried clay warriors are uncovered. The three farmers stay the same living men and do not morph. Only the statue has a topknot.

0-1: start on img01, short-haired 1974 farmers around a round pit, one clay warrior in the earth, well shelter on the right, gold sky.
1-3: camera eases back, the pit begins to widen, more clay heads appear in the soil.
3-5: the trench opens further, two tan-jacketed 1970s investigators resolve at the far rim.
5-7: a cluster of half-buried warriors fills the trench, village and well stay in place.
7-8: settles on img02.

### Pair 2 — img03 → img04

One action: a continuous push from the palace terrace toward the grassy mound, then down into the open pit at its foot. The emperor and attendants leave the frame and do not morph into the workers.

0-1: start on img03, emperor on the wooden-railed terrace, mound and tiny pit in the middle distance.
1-3: push past the emperor, terrace leaves the bottom, mound and pit grow.
3-5: emperor gone, camera descends toward the pit, laborers become visible.
5-7: inside the pit, workers place statues, the same mound stays large behind.
7-8: settles on img04.

### Pair 3 — img05 → img06

One action: a continuous slow push down the same earth corridor, so the near ranks grow larger and resolve into officers, kneeling archers, and a cavalryman with a horse. Faces do not morph.

0-1: start on img05, wide daylight ranks between earth walls.
1-3: push forward, near faces and armor grow.
3-5: a horse and kneeling bowmen begin to resolve in the foreground.
5-7: mixed formation becomes clear, ranks still recede behind.
7-8: settles on img06.

### Pair 4 — img07 → img08

One action: a continuous rise up and out through the pit opening, then a pull back into a wide quiet view of the same sealed grassy mound. The painted warriors leave the bottom. Only one mound.

0-1: start on img07, painted warriors in a dim chamber, mound visible through the opening above.
1-3: camera rises, warriors drift out the bottom, the mound grows.
3-5: out into open air, mist and gold light gather around the mound.
5-7: pull back to a wide landscape, farmland and a faint pit scar appear.
7-8: settles on img08.

### Pair 5 — img09 → img10

One action: a continuous descent from the surface landscape down through the earth. The mound leaves the top, the ghost palaces and mercury river fade upward and out, and we arrive among the dark gold-lit ranks. The vision does not return.

0-1: start on img09, mound and fields above, soil band, palaces and silver river below.
1-3: camera sinks, the mound rises toward the top, we enter the underground vision.
3-5: surface leaves the frame, palaces and river fade, dim clay figures resolve below.
5-7: inside a long earth-walled pit, gold light grazes the front ranks.
7-8: settles on img10.

---

## Generation log

- img01 v1 (rejected): living farmer in the pit instead of a clay statue. `scenes/rejects/img01_v1.png`.
- img01 v2 (rejected for hair only): composition and statue approved, but the three 1974 farmers had ancient topknots. `scenes/rejects/img01_v2.png`.
- img01 v3 (kept): same scene, farmers now have short 1970s cropped hair; only the warrior has a topknot. `scenes/img01.png`.
- img02 v1 (kept): same well site, widened trench, short hair on all living people, two investigators at the far rim.
- img03 v1 (rejected): anachronistic crenellated stone castle wall. `scenes/rejects/img03_v1.png`.
- img03 v2 (kept): same view of the mound and distant pit, but a wooden-railed Qin terrace.
- img04 v1 (kept): workers filling the pit at the foot of the same mound. Minor: a few laborers wear blue jackets that read a little later than the third century BC, and the clay horses on the cart are a bit lumpy.
- img05 v1 (kept): wide daylight ranks, no modern museum furniture.
- img06 v1 (kept): closer mixed formation in the same corridor, with archers and a horse.
- img07 v1 (rejected): each foreground statue painted one solid color, including a green face. `scenes/rejects/img07_v1.png`.
- img07 v2 (kept): flesh-colored faces, mixed red, green, and purple armor details, mound visible through the pit opening.
- img08 v1 (kept): sealed mound in mist, faint pit scar, no modern structures.
- img09 v1 (rejected): palaces and river sat on the surface in front of the mound, not under the earth. `scenes/rejects/img09_v1.png`.
- img09 v2 (kept): clear soil band, mound above, ghost palaces and mercury river below.
- img10 v1 (kept): dim gold-lit ranks, no palaces or people.

All ten stills: 720×1280, no readable text, no gore, no missing heads, no Flow generation and no repo push in this stage.
