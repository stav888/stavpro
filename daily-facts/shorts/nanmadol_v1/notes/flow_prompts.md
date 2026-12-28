# Nan Madol (v1) — Flow motion prompts

For Flow Veo 3.1 Lite, 720p, 9:16, about 8 s, start frame + end frame (frame-to-frame). Do not click Flow's Agent button. Stage 2 stops before any clip is generated.

Pairs: 1→2, 3→4, 5→6, 7→8, 9→10. Each pair is one slow one-way camera move with only subtle natural motion (water ripples, leaves, drifting clouds). Common tail for every prompt:

> Soft watercolor illustration, thin ink lines, muted pastel palette, paper texture, vertical 9:16. Smooth continuous motion from the start image to the end image. No morphing, no dissolve, no cut, no new objects, no text, no letters, no captions.

---

## Pair 1 — img01 → img02 (lagoon wide → canal between basalt walls)

Slow continuous descent and push forward from the high view over the stone islets down toward water level, ending between two tall walls of stacked dark basalt columns in a calm canal. Water ripples gently, clouds drift, leaves stir. No people, no boats. The islets keep their rectangular shape. [common tail]

## Pair 2 — img03 → img04 (basalt quarry shore → raft on the lagoon)

The islanders ease the long column onto the lashed-log raft with levers and ropes, then the raft slowly pushes off from the shore and the camera pulls back and swings out onto the open lagoon, ending with the paddlers on the raft carrying the stacked basalt columns. Same four people count roughly, same raft, same cliff behind. Water ripples, small gentle paddle strokes. No metal, no sails, no motor. [common tail]

## Pair 3 — img05 → img06 (ceremonial center in its prime → chief on the terrace)

Slow glide down and forward from the wide elevated view of the living ceremonial center toward one high-walled islet, ending close on the chief and two attendants standing on the basalt terrace above the canals. Tiny islanders and canoes move slightly, thatch and garland sway in a light breeze, thin cooking smoke drifts. Faces stay calm and do not morph. [common tail]

## Pair 4 — img07 → img08 (walled burial islet → sea wall on the reef)

Slow continuous pull back and sideways drift along the water from the walled burial islet, widening to the long basalt sea wall meeting the reef, with surf lines moving softly in the foreground. Mangrove leaves stir. No people, no boats. The walls keep their stacked-column pattern and do not melt or change. [common tail]

## Pair 5 — img09 → img10 (overgrown ruins → stone city in the rising tide)

Gentle slow settle over the abandoned islets as light changes from hazy gold-green to dusk lavender and gold, while silver-turquoise tide rises quietly in the canals; vines and leaves sway slightly. Camera barely moves, a slight slow push forward. Ends on the quiet, empty stone platforms in the rising tide. No people, no boats, no smoke. [common tail]

---

## Notes for the Flow stage

- Start/end frames are the stills in `scenes/img01.png` to `scenes/img10.png`. In each pair both frames share the same setting and palette, so the move is a plain camera move, not a scene change. Pair 2 and pair 4 are the biggest changes (framing); pair 2 keeps the same cliff, raft, and people count, pair 4 keeps the same walls.
- Pair 5: the end frame is dusk and the start frame is gold-green day; that is a lighting change over 8 s, so Flow may drift to day-night mid-clip. If it looks like a dissolve, re-prompt with "lighting changes slowly and continuously".
- Flow audio is muted in the edit anyway.
- Credits: about 50 per video (5 clips), same as Terracotta. C2 refresh at 22:59 Israel time per earlier notes; do not use other accounts. Do not buy credits.
