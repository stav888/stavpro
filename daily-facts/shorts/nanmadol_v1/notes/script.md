# Nan Madol (v1) — script for approval

Stage 1 only: script plus one sample frame. No Flow clips, no full image set, no audio.

Fresh production only. Nothing reused from earlier Arete folders. New project: `/workspace/arete/nanmadol_v1/`.

10 parts. English is for the video (Kokoro `af_heart` at speed 0.88, 0.40 s gaps). Hebrew is for StavKing's review.

Word count: **153 words** (lengthened in stage 2 from 126, after a first rebuild came in at 60.1 s and lines 6 and 9 were trimmed). Final measured narration: **58.01 s**, -16.4 LUFS, true peak -1.5 dBTP. Still shorter than Terracotta (~68 s).

No long em dashes. No aliens or conspiracy framing. Transport is described as a scholarly hypothesis (rafts, ropes, and levers), not as an unsolved or "impossible" mystery. "City of stone" is a hook shorthand; the site is a ceremonial, administrative, and mortuary center, not an urban city.

---

## English (narration)

1. Off a Pacific island, a city of stone rises from the sea. Who built it?
2. This is Nan Madol, a ceremonial center on Pohnpei, in Micronesia. The name means the spaces between.
3. Nearly a hundred artificial islets sit on a reef, canals between them.
4. Basalt columns were stacked like stone logs, with no mortar and no wheels.
5. The stones came from the main island, some weighing many tons.
6. Scholars think rafts, ropes, and levers did the work. Legend says twin sorcerers, Olisihpa and Olosohpa, began the building.
7. From around twelve hundred, it was the seat of the Saudeleur, who ruled Pohnpei.
8. Palaces, temples, and tombs stood here. At Nan Douwas, the tallest walls rise about seven and a half meters.
9. By the sixteen hundreds the dynasty had fallen. Tradition says Isokelekel overthrew them, and the ruins were overgrown.
10. And still the stone city waits in the tide, as if its rulers might return.

---

## Hebrew (for review)

1. מול אי באוקיינוס השקט, עיר של אבן עולה מן הים. מי בנה אותה?
2. זוהי נן מדול, מרכז טקסי באי פונפיי, במיקרונזיה. השם פירושו הרווחים שביניהם.
3. כמעט מאה איים מלאכותיים יושבים על שונית, וביניהם תעלות.
4. עמודי בזלת נערמו כמו גזעי אבן, בלי מלט ובלי גלגלים.
5. האבנים הגיעו מהאי הראשי, וחלקן שקלו טונות רבות.
6. חוקרים משערים שרפסודות, חבלים ומוטות עשו את העבודה. האגדה מספרת ששני קוסמים תאומים, אוליסיפה ואולוסופה, החלו את הבנייה.
7. בסביבות שנת אלף ומאתיים, כאן היה מושב הסאודלר, ששלטו בפונפיי.
8. עמדו כאן ארמונות, מקדשים וקברים. בנן דוואס, החומות הגבוהות ביותר מתנשאות לגובה של כשבעה מטרים וחצי.
9. בשנות האלף ושש מאות השושלת כבר נפלה. המסורת מספרת שאיסוקלקל הפיל אותם, ואחר כך החורבות כוסו בצמחייה.
10. ועדיין, עיר האבן ממתינה בתוך הגאות, כאילו שליטיה עוד ישובו.

---

## TTS notes

Display text keeps normal spelling. The TTS file (`script.txt` / `audio/script_tts.txt`) uses the spellings that transcribed closest in padded medium-Whisper tests:

- **Nan Madol** (line 2): display `Nan Madol`. TTS: `Nan Ma-doll`. Whisper: "Nan Madal" (best of the set; `Nahn Mahdoll` had come out as "Non Model").
- **Pohnpei** (lines 2 and 7): display `Pohnpei`. TTS: `Pone pay`. Whisper: "Pohn Pei" / "Pohnpei". Avoid `Pawn-pay` and `Pon-pay`, which Whisper heard as "Pompeii".
- **Saudeleur** (line 7): display `Saudeleur`. TTS: `Sau-de-lure`. Whisper: "Saudalur" (closest; `Sow-deh-lur` had come out as "so-daler").
- **Nan Douwas** (line 8): display `Nan Douwas`. TTS: `Nan Dou-wass`. Whisper: "Nanduwas".
- **Olisihpa and Olosohpa** (line 6): display stays the usual English spellings. TTS: `Oh-lee-see-pah and Oh-loh-soh-pah`. Whisper: "Olesipa and Olosopa" / "Oli Sipah and Olo Sopah".
- **Isokelekel** (line 9): display `Isokelekel`. TTS: `Ee-so-keh-leh-kel`. A isolated test transcribed "Isokelekel" exactly; in the full line Whisper sometimes splits it as "Iso Kalekel".
- **twelve hundred** (line 7) and **sixteen hundreds** (line 9): already written in words in both files.
- **islets** (line 3): TTS `eye-lets`. Whisper: "eyelets".
- Lines 1, 3, 4, 5 and 10 were not re-recorded (text and pronunciation already fine). Old takes are in `audio/backup_v1/`.

---

## Fact caveats and sources

Conservative wording throughout. Main sources: UNESCO World Heritage listing 1503 (inscribed 2016) and the nomination file; McCoy, Alderson, Hemi, Cheng and Lawrence, *Quaternary Research* 86 (2016), U-Th coral dating of early monument building; IARII / J. Stephen Athens project overview; Smarthistory (Billie Lythberg) on the name and construction; McCoy, Alderson and Thompson 2015 field survey (islet counts).

- **What it is.** Hook uses "city of stone," a common popular nickname (also "Venice of the Pacific," which the script does not use). Athens and others stress it was not an urban city, but a special ceremonial, administrative, and mortuary center reserved for elites, ritual, and burial. Line 2 names it a ceremonial center.
- **Islet count.** UNESCO says "more than 100 islets." Field surveys vary: about 90+, 95, or 94–98 islets, plus breakwater walls (McCoy et al. 2015 mapped 98 islet polygons and 12 breakwater segments). "Nearly a hundred" covers the range without picking one contested total.
- **Dates.** Early occupation of the area is about 2,000 years ago; some artificial islet work may begin by about AD 900. The distinctive megalithic basalt phase is later: McCoy et al. (2016) place the start of monument building, including the tomb of the first island-wide chief, at **AD 1180–1200**. UNESCO often summarizes the main megalithic phase as 1200–1500 CE; construction continues into the 1500s–early 1600s. "From around twelve hundred" follows the U-Th start date and does not claim a single foundation year.
- **Construction.** Walls use naturally prismatic/columnar basalt in a header-and-stretcher (log-cabin) pattern, with coral fill, and no mortar. The UNESCO nomination notes the work was done without pulleys, levels, metal tools, or wheels. Line 4 mentions no mortar and no wheels; it does not pile on extra "impossible technology" language.
- **Stone sources and weight.** Geochemical work links columns to quarries elsewhere on Pohnpei, including sources on the other side of the island (for example Sokehs). The script says only "the main island," not a specific mileage. Popular figures such as 50, 60, or 90 tons for the largest boulders, or thousands of tons moved per year, are estimates and vary by islet, so the script says only "some weighing many tons."
- **Transport.** Oral tradition and archaeologists point to rafts or flotation within the reef, plus ropes, levers, and inclined coconut-palm trunks. This has not been experimentally settled, so line 6 is phrased as "scholars think," not as proven fact, and not as an unsolvable mystery.
- **Saudeleur.** Nan Madol was the seat of the Saudeleur dynasty, which unified Pohnpei. Line 7 ties their seat to the megalithic period from around 1200, which matches the mainstream chronology.
- **Fall and abandonment.** Construction fades and the dynasty falls around the early 1600s (Athens: early AD 1600s; UNESCO links the end of major building to 1500–1600). Nineteenth-century visitors found the site abandoned and already overgrown with mangroves; people were no longer living there by the 1820s. Line 9 says the dynasty had fallen by the sixteen hundreds, and that the ruins were overgrown, without a precise collapse year.
- **Name.** "Nan Madol" is commonly translated as "in the space between things" or "spaces between," referring to the canals (Smarthistory; later popular sources). Line 2 now uses the short form "the spaces between."
- **Wall height.** Line 8 says the tallest walls, at Nan Douwas (also written Nan Dawas / Nandauwas), rise "about seven and a half meters." Popular and site guides often give 7.5 m (about 25 ft) for the Nan Douwas walls; UNESCO describes monumental walls of about 6–7 m, and a JCIC survey mentions walls around 8 m. "About seven and a half" is the commonly cited tallest figure, hedged with "about," and it is tied to that one compound rather than to the whole site.
- **Olisihpa and Olosohpa.** Line 6 presents them only as legend: twin sorcerers (also spelled Olsihpa and Olsohpa) who, in Pohnpeian oral tradition, began the building of Nan Madol. This is not treated as archaeology.
- **Isokelekel.** Line 9 keeps the conservative date ("by the sixteen hundreds the dynasty had fallen") and adds, as tradition only, that a warrior named Isokelekel overthrew them. Archaeology does not independently confirm the name or a single battle; the overthrow is oral history, associated with the end of the Saudeleur and the later Nahnmwarki order.
- **Numbers avoided on purpose.** No headcount for residents, no island-wide population, no total tonnage, no "2,000 tons a year," and no claim that it is the oldest or only site of its kind in the Pacific.

---

## Pair plan (for later images and Flow)

- 1→2 a wide lagoon view of the stone islets, then a closer path down a tidal canal between the basalt walls
- 3→4 a basalt quarry on the main island, then a raft carrying columns across the lagoon
- 5→6 the ceremonial center in its prime, then a high-status figure on a basalt terrace looking out over the canals
- 7→8 the great walled burial compound, then high sea walls facing the reef
- 9→10 the same islets overgrown with mangrove and trees, then the stone city waiting in the incoming tide (visual rhyme with img01)

---

## 10-scene image plan

Channel style, used on every prompt:

> arete style, soft watercolor illustration, thin delicate ink outlines, muted pastel colors, paper texture, dreamy historical atmosphere, vertical 9:16, no text, no letters, no captions, no numbers, no inscriptions, no writing, not photorealistic

Settings for later production (same as Pompeii): Krea 2 Turbo (`krea/krea-2/medium-turbo`), style **Daily Facts Arete Watercolor** (`vwfhk77u8`) at strength **1**, `aspect_ratio` **9:16**, `resolution` **1K**, `creativity` **low**. No on-image text. No modern objects, tourists, signs, fences, docks, motor boats, or machinery. People, when present, are ordinary-sized, in simple traditional Micronesian dress, with no fantasy crowns or stereotyped costumes.

### img01 — part 1, stone islets rising from the lagoon (SAMPLE)

arete style, a wide vertical view of Nan Madol, an ancient ceremonial complex of many rectilinear artificial islets rising from a shallow turquoise Pacific lagoon off a lush tropical island, the islets have high walls built from dark grey prismatic basalt columns stacked in a crisscross log-cabin header-and-stretcher pattern, tidal canals of calm water run between the stone platforms, a few weathered trees and mangroves grow at the edges, the densely forested green island of Pohnpei rises in the background, soft gold late-afternoon light and a pale gold and rose sky, no people, no modern boats, no motors, no tourists, no docks, no signs, no fences, no metal, not a European castle, not Greek marble ruins, not pale limestone temples, dark volcanic stone only, quiet and mysterious, [common tail]

Sample saved at: `scenes/sample_img01.png`.

### img02 — part 2, closer down a tidal canal

The same lagoon and gold-rose sky, now closer, looking along a narrow tidal canal between two high walls of stacked dark prismatic basalt columns. Calm turquoise water reflects the stone. Weathered trees lean from the islet edges. No people, no modern boats, no docks, no signs. [common tail]

### img03 — part 3, basalt quarry on the main island

A hillside outcrop of naturally prismatic dark basalt columns on tropical Pohnpei, jungle and soft gold light behind. A few ordinary-sized islanders in simple traditional wraps use wooden levers, hibiscus-fiber ropes, and manpower only to free a long column. No metal tools, no wheels, no pulleys, no machinery, no modern clothing. All people correctly scaled and small against the cliff of columns. [common tail]

### img04 — part 4, rafting columns across the lagoon

A lashed-log raft on a calm turquoise lagoon, carrying several long dark basalt columns. Ordinary-sized paddlers in simple traditional wraps move the raft. The lush green coast of Pohnpei lies in the background under a soft gold sky. Not a modern barge, no sails with emblems, no metal, no motors. [common tail]

### img05 — part 5, the ceremonial center in its prime

A wide elevated view of Nan Madol as a living ceremonial center: many rectilinear basalt-walled islets, canals between them, thatched structures on the stone platforms, tiny correctly scaled people on the islets and in canoes. High dark column walls, lush forest behind, warm late-day light. No European palaces, no modern boats, no flags with writing. [common tail]

### img06 — part 6, a Saudeleur-era chief on a terrace

A closer mid-distance view on one high-walled islet. A high-status Pohnpeian figure in a finely made traditional wrap, no crown and no fantasy headdress, stands on a basalt terrace and looks out over the canals and other islets. A few attendants in simple wraps stand farther back, all ordinary human size. Thatched elite buildings sit behind the terrace, dark column walls in the foreground. Soft gold light. No European thrones, no metal armor, no writing. [common tail]

### img07 — part 7, the walled burial compound

Inspired by Nan Douwas, but not labeled. A solemn enclosure of massive double walls made of stacked dark basalt columns in a header-and-stretcher pattern, the walls rising to about two or three times a person's height. A quiet inner court and a closed stone crypt. Soft shaded light, a sliver of pale sky. No skeletons on display, no people, no signs, no modern objects. [common tail]

### img08 — part 8, high walls facing the sea

The same dark basalt sea walls seen from the reef, stacked columns meeting shallow turquoise water and a soft line of surf. Lush island forest behind, gold and rose sky. No people, no modern boats, no lighthouses, no docks. [common tail]

### img09 — part 9, the ruins overgrown

The same rectilinear islets as img01, now abandoned: mangroves and tropical trees grow over the basalt walls, canals partly silted and green, quiet melancholy gold-green light. No people, no boats, no modern objects. [common tail]

### img10 — part 10, the stone city waiting in the tide

Visual rhyme with img01. Dusk or early tide at the same lagoon: water filling the canals between the dark basalt islets, the stone city standing silent in the incoming tide, a little greenery on the walls, pale gold and lavender sky, empty of people. Quiet, waiting. No modern objects, no signs. [common tail]

---

## Stage 1 sample

- Model: Krea 2 Turbo (`krea/krea-2/medium-turbo`)
- Style: Daily Facts Arete Watercolor (`vwfhk77u8`) at strength 1
- Settings: 9:16, 1K, creativity low
- File: `scenes/sample_img01.png` (768×1376 PNG)
- Job: `40814f76-3759-4992-b472-c4675854f9ef`
- URL: `https://gen.krea.ai/images/provenance/40814f76-3759-4992-b472-c4675854f9ef/0-2087b335c152.png`
- Cost for this job: **2 compute units** (preflight exact). Generated 2026-12-02, 22:45 Israel time (UTC+2).
- Workspace balance at the start of this task: 5551.43 compute units. After this generate: 5536.43. The plan bucket dropped by 15 units in that window, so other concurrent Krea work (another approved video is also in stage 1) may account for part of the drop. This sample itself was quoted and should be billed at 2.
- One image only. No retries.

### Sample QA

The still matches the channel look: true watercolor, thin ink lines, muted pastel gold-and-green palette, paper bleed, 9:16, no people, no modern boats, and no on-image text. It reads as a stone complex of rectilinear islets in a turquoise lagoon, with a forested tropical island and a gold-rose sky, which fits the line 1 hook.

Caveat for later production, not a reason to reject the sample: some platforms look a bit like stepped block masonry. The distinctive Nan Madol walls are stacked prismatic basalt columns in a header-and-stretcher, log-cabin pattern. The foreground sides already hint at vertical columns. If the script is approved, later stills should push that column stacking more clearly.


---

## Stage 2 log (2026-12-02, Israel time)

Stills: `scenes/img01.png` (the approved sample, job 40814f76) and `img02`–`img10`, all Krea 2 Turbo + style `vwfhk77u8` at strength 1, 9:16, 1K (768×1376), creativity low. Contact sheet: `scenes/contact_sheet.jpg`. Rejected: `scenes/rejects/img10_v1.png` (islets read as scattered rocks, stray ink wisp in sky; regenerated once, new job `eb7cca15-f3a1-4217-8438-6a0447f31b1c`).

Jobs: img02 c28e0244, img03 972efc4e, img04 92ef65ee, img05 e74e4a24, img06 b2385e97, img07 9aca5fdd, img08 c6be0cbf, img09 b3dc5a2b, img10 eb7cca15 (v2). Total this stage: 10 generations × 2 units = 20 units (22 with the stage-1 sample).

Prompt text follows the plan above with these changes: img03 is a coastal basalt cliff with a lashed-log raft at the shore (so 3→4 share a setting); img07 is the walled islet from a canal at low eye level (not an interior), so 7→8 is a pull back to the sea wall; img09 and img10 are both elevated views like img01 so 9→10 is a lighting/tide change; all walls name "header-and-stretcher / log-cabin" column stacking.

Known small points: img05 has a thin cooking-smoke thread, img04 and img03 have a small mist curl near the cliff (read as mist or cooking smoke); img06's chief reads as a woman in a woven wrap with a flower garland (no crown); oral tradition names male Saudeleur, so this is a generic "Pohnpeian chief" figure and is not named in the narration.

Narration: `audio/narration.wav` (48 kHz after loudnorm), 44.89 s, -16.5 LUFS, true peak -1.5 dBTP. See `audio/narration_REPORT.json`. Shorter than the 55–62 s target (see report to parent).


---

## Narration rebuild (after stills, 2026-12-02, Israel time)

The first mix of the 126-word script ran **44.89 s**, under the 55–62 s target. StavKing had delegated approvals ("תאשר אתה הכל"). The script was lengthened to 10 lines (no 11th line, so it still maps 1:1 onto the ten stills) by enriching lines 2, 6, 8 and 9 only. Hook (line 1) and loop ending (line 10) were left unchanged.

A first lengthened take (159 words) ran **60.13 s**, a little over the 55–58 s aim, because the new clauses also added internal 0.20 s pauses. Lines 6 and 9 were trimmed slightly (153 words). Final mix:

- File: `audio/narration.wav` (48 kHz, loudnorm)
- Duration: **58.01 s**
- Loudness: **-16.4 LUFS**, true peak **-1.5 dBTP**
- Report: `audio/narration_REPORT.json`
- Previous short mix backed up in `audio/backup_v1/`

No Flow clips were generated.
