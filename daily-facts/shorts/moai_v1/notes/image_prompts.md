# Moai of Rapa Nui (v1) — image and motion prompts (stage 1 plan)

Images in the Daily Facts Arete channel style: true watercolor, soft paint bleeding into paper, thin ink lines, muted pastel palette, paper texture, dreamy historical mood, 9:16 vertical. No on-image text, letters, numbers, captions, inscriptions or writing.

Stage 1 generated only the sample for scene 1. No other stills, and no Flow, in this stage.

Model for the sample: Krea `krea/krea-2/medium`, aspect 9:16, resolution 1K, creativity low, style LoRA `vwfhk77u8` ("Daily Facts Arete Watercolor") at strength 0.85. Cost: 9 compute units. Output: `scenes/sample_img01.png` (768×1376 PNG).

Common prompt tail used on every image:

> cartoon illustration style, true watercolor illustration, soft paint bleeding into textured paper, thin delicate ink outlines, muted pastel colors, paper texture, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic, not 3D, not cinematic CGI

Pairs for later animation: 1→2, 3→4, 5→6, 7→8, 9→10.

Important likeness rules for later stills:

- Moai are head-and-torso ancestor statues. They have no legs. The body ends in a carved stone base.
- Road or in-transit moai should have no carved eye sockets. Finished ahu moai may have eye sockets, and may wear red scoria pukao only in coastal platform scenes if needed. Prefer no hats in the walking scenes.
- The walking method uses three ropes from the head: two side ropes to rock the statue, and one rear rope to keep it from falling forward. Do not wrap the main ropes around the base, and do not show wheels, logs, sleds, cranes, or modern tourists.
- People are ordinary human size, Polynesian Rapa Nui, in simple traditional bark-cloth, portrayed with dignity. No caricature.

---

## Image prompts

### img01 — part 1, walking a stone giant (sample kept)

A towering grey-brown moai, a head-and-torso ancestor statue with a long sloping nose, strong brow, prominent chin, and (for later revisions) no carved eye sockets, standing on a wide D-shaped stone base, slightly leaning forward as if taking a step. No legs. Around it, a small group of Rapa Nui people of ordinary human size, in simple traditional bark-cloth wraps, work thick hemp ropes to rock the giant forward along a grassy island path. For later revisions, attach the ropes at the head: two side teams and a rear team, not a tug around the base. Soft gold late-afternoon sky, low volcanic hills, pale ocean haze. The stone figure dwarfs the people. [common tail]

Sample generated 2026-12-02, 22:44 Israel time. Kept as the stage 1 approval still. Known quirks listed in `notes/script.md`.

### img02 — part 2, nearly a thousand still stand

A wide coastal view on Rapa Nui. A long stone ahu platform holds a row of completed grey-brown moai facing inland, toward grassy slopes, with the ocean and a gold-lavender sky behind them. The statues stand quietly, no living people, no tourists, no signs, no modern buildings. Same warm watercolor light as img01. [common tail]

### img03 — part 3, carved at the volcanic quarry

The inner slope of a volcanic crater quarry (Rano Raraku). Several moai are still attached to the tuff face, half freed from the rock. Rapa Nui carvers of ordinary size, in simple bark-cloth, work with stone hand picks, no metal tools, no scaffolding. Other finished statues stand or rest on the grassy slope. Soft daylight, muted greens and greys, no modern visitors. [common tail]

### img04 — part 4, tradition said the moai walked

The same island, later light. A road-style moai with no eye sockets leans slightly forward on a grassy path, being walked by a small rope team: two side lines and one rear line from the head. A respectful, dreamy procession, not magical, no glowing effects, no supernatural aura. Low hills and a hint of ocean. [common tail]

### img05 — part 5, abandoned along the old roads

A quiet grassy road, slightly concave, leading away from the quarry hills. One large grey-brown moai lies on its back, parallel to the path, clearly left in transit. No platform, no eye sockets, no people, no tourists. Soft gold evening light and long shadows. [common tail]

### img06 — part 6, forward lean and wide rocking base

A closer view of an upright road moai on the same kind of path. The statue leans clearly forward. Its base is wide and D-shaped, with a flatter back edge and a rounded front edge made to roll from side to side. No eye sockets, no living people, no diagrams, no arrows, no text. [common tail]

### img07 — part 7, the replica test, mid-step

An open grassy field in warm daylight. A slightly smaller grey moai replica, about three metres tall, is being walked by a small team with three hemp ropes from the head: two side teams rocking it, and a rear team holding the lean. The statue is tilted a little to one side, mid-step, shuffling forward. About eighteen people, all ordinary human size, in simple mixed field clothing that can read as a modern experiment without logos, machines, or a crane. [common tail]

### img08 — part 8, eighteen people were enough

The same field and the same replica, a few steps farther along the path. The team is clearly small. The statue has taken another forward shuffle. No extra crowds, no vehicles, no crane, no spectators with cameras in the foreground. Same gold light. [common tail]

### img09 — part 9, ropes, rhythm, and shaped stone

A close mid-shot: taut hemp ropes, hands, and the wide D-shaped stone base mid-rock on soft earth. No wheels, no logs, no machines. Dust and grass in muted pastel. No faces need to dominate; the stone and the ropes are the subject. [common tail]

### img10 — part 10, stone ancestors on the shore

Quiet dusk on the coast. A row of moai stands on an ahu, facing inland, with the ocean and a gold-lavender sky behind them. No people, no tourists, no fences, no signs. The same statues feel settled, as if they walked there and stayed. [common tail]

---

## Motion prompts

To be written after all ten images exist, from the kept frames, in the terracotta pattern: one slow one-way action per pair, second by second, for Flow Veo 3.1 Lite, 720p, 9:16, with start and end frames.

Planned actions only:

- Pair 1 (img01→img02): pull back from the walked giant on the path to a wide coastal ahu with many standing moai.
- Pair 2 (img03→img04): leave the quarry face and follow a finished statue as it sets off along the road with ropes.
- Pair 3 (img05→img06): move from the fallen roadside statue to a closer upright road moai, settling on the leaning base.
- Pair 4 (img07→img08): one continuous walking shuffle of the replica, mid-step to the next step.
- Pair 5 (img09→img10): ease back from the ropes and base to the quiet coastal line of ancestors.

---

## Generation log

- img01 sample v1 (kept for stage 1 approval): Krea 2 Medium, LoRA `vwfhk77u8` at 0.85, 9 CU, job `86bad83f-1653-4667-a038-e11290baa673`. Strong channel watercolor, no text, no legs on the moai, people at a human scale. Quirks: carved eye sockets; ropes around the base rather than the head; only a mild forward lean. Saved as `scenes/sample_img01.png`.
- img02–img10: not generated in stage 1.

### Stage 2 (Krea 2 Turbo `krea/krea-2/medium-turbo`, LoRA `vwfhk77u8` at 0.85, 9:16, 2 CU each)

Final prompts are in `prompts/img_prompts.json`. Fixes applied: road moai have smooth blank eyes (no sockets), three ropes tied at the head, strong forward lean, no legs.

- img01 v1 (kept, job 96ab0399): head ropes, strong lean, blank eyes. Tiny stray stick in the sky at left.
- img02 v1 (kept): wide ahu row at dusk (five statues drawn, not seven).
- img03 v1 (kept): quarry with carvers using hand picks.
- img04 v1 (rejected): stray log at the lower right. v2 (rejected): identical image, same seed. v3 seed 2026 (kept, job 6c074806): clean.
- img05 v1 (kept): moai head and shoulders rising from the earth beside the road, not fully lying on its back.
- img06 v1 (kept): single leaning moai on a wide base with stones under the front edge.
- img07 v1 (rejected): replica drawn with legs. v2 (rejected): legs again. v3 seed 4711 (kept, job b8c75315): no legs, three head ropes, team in plain clothes.
- img08 v1 (rejected): two panels in one image. v2 (kept, job 31560344): image-to-image from img07 at strength 0.55, same replica and team, next step.
- img09 v1 (kept): rope-pulled stone block (does not read as a moai on its own).
- img10 v1 (kept): row of moai on ahu at dusk.
- Rejects in `scenes/rejects/`. Contact sheet: `scenes/contact_sheet.jpg`. Total stage 2 jobs: 15 at 2 CU = 30 CU.
