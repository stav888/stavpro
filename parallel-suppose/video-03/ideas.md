# Parallel Suppose — Video 03: Research & Ideas

Prepared: 2026-12-17 (Israel time). Folder: /workspace/parallel-suppose/video-03/
Status: research only. No script, no images, no messages sent. Topic choice goes to DESICEN.

## 0. Channel check
- Public /videos page (fetched 2026-12-17): still lists only video 1, "What If Every Insect Vanished? From Hour 1 to 479 Million Years" (shows "1" view). Video 2 (coral reefs) is approved for Tue 29.12 18:53 Israel time and is not public yet. So video 3 follows two "ecosystem vanishes" episodes: insects, then reefs.

## 1. Method
Same method as video-02/ideas.md: YouTube search result pages parsed for title, channel, views, age and length (script research/ytsearch.py, copied from video 2).
- **Proven demand** = views on older videos from big or established channels.
- **Saturation** = number of recent uploads (days to ~2 months old) from small channels, mostly under 1K views.
- 21 queries across 4 passes. Raw output: research/scan1.txt … scan4.txt. Saved source pages: research/src/.
- 14 candidates scanned. Already-ruled-out topics from video 2 were not re-scanned.

## 2. Comparison table

| # | Candidate | Proven demand (older / bigger videos) | Recent small uploads (saturation) | Verdict |
|---|---|---|---|---|
| 1 | **Amazon rainforest vanished** | What If 1.44M (7y, 5:29); Atlas Pro "What If We CLEARED the Amazon?" 1.74M (8y); TED-Ed 328K (1y); Infographics Show 158K (7y); Mr Scientific 161K (7y); WatchMojo 62K | Several, all tiny: 9 (13d), 3 (21h), 0 (12d), 4 (3d), 6 (2w), 6 (4w), 71 (1mo), 56 (1mo), 18 (1mo), 1 (3w) | **Proven demand, recent clones exist but none gained traction; no recent sourced 9–12 min timeline from a strong channel. Strong twist (the forest makes its own rain; tipping point)** |
| 2 | **All soil / topsoil vanished** | **None found.** Search returns unrelated "water/humans disappeared" videos; closest are topsoil 182 (1y) and "life beneath our feet" 40 (3w) | few, tiny (49 views, 2w) | Very low saturation, but **no proven demand**. Excellent science + twist (FAO), visually good but less iconic. Possible later niche idea |
| 3 | All rivers dried up / fresh water ran out | PBS Terra 366K (4y, 11:52); Infographics Show 250K (1y); TheRichest 135K (9y); Geography By Geoff 1.24M (4y, regional US Southwest) | Many tiny: rivers 33 (1d), 15, 15, 0 (4d), 3 (6d), 1 (11d); fresh water 5, 20, 7 (2–3w), 40, 54 | Medium demand, rising clone activity; overlaps "drained oceans" (already ruled out) |
| 4 | **All mosquitoes disappeared** | Peekaboo Kidz 9.46M (5y); What If 6.52M (7y); SciShow 5.09M (10y); TED-Ed 1.32M (3y); AumSum 710K | Few: 6 (2w), 17 (3w), 193 (1mo), 419 (6mo), 21 (1y) | **Huge proven demand, low recent saturation.** But mosquitoes are insects, so it overlaps video 1; strongest as a "one insect, not all" follow-up |
| 5 | Everyone stopped sleeping | Enormous: Peekaboo Kidz 12.6M; TED-Ed 15.1M; AsapSCIENCE 9.9M; What If 6.2M; Infographics Show 827K (1y) | Several recent tiny "nobody slept" videos (3, 12, 2, 32, 14, 50 views, 1–3w); Kurzgesagt posted a sleep video 3mo ago (3.18M) | Huge demand but big channels dominate, including recent ones; mostly "you" physiology rather than a world timeline; people-focused visuals |
| 6 | Gulf Stream / AMOC collapse | Kurzgesagt 6.40M (explainer); Astrum Earth 1.61M (1y); Geography By Geoff 1.21M (2y); Sabine 791K; What If 375K | **Flooded:** 14 uploads in the last ~2 months, all <1K (77, 14, 99, 13, 827, 146, 56, 3, 49, 89, 180, 406, 34, 6, 5 views) | Saturated. Also contested: collapse timing is uncertain, and the popular "Europe freezes" framing is often overstated |
| 7 | All plastic disappeared | What If 1.73M (8y, never invented); What If 564K (1y, 9:20) | Many tiny: 35, 1, 20, 1, 46, 3, 174, 1 (1d–1mo) | Saturated by small channels; weaker science base for an overnight scenario |
| 8 | All sand disappeared / ran out | Practical Engineering 1.64M (2y); Life Noggin 509K (8y); BBC Ideas 14K | Several tiny (7, 1, 1, 120, 2, 3, 3) | Low saturation, but "vanish" framing has almost no big older videos; demand is for sand *shortage* |
| 9 | All bees / pollinators disappeared | Peekaboo Kidz 7.41M; AsapSCIENCE 2.62M; Life Noggin 1.63M; AumSum 1.03M; Colossal Cranium 576K | Many: 0 (1d), 32 (3d), 1 (7d), 2, 0, 2 (8–10d), 97 (1mo), 123, 4, 38, 73 (2w–1mo), 202, 59 (4–6d) | Huge demand but filling fast with clones; bees are insects (overlap with video 1) |
| 10 | All clouds disappeared | AumSum 619K (7y); Insider Science 93K (5y) | Several tiny: 22, 2, 2, 1, 4 (4h–2w); SciQuest 3.4K (4mo) | Moderate demand, some clones; hard to show "no clouds" beyond empty skies; cloud effects differ by cloud type |
| 11 | Atmosphere lost half its oxygen / oxygen vanished | What If 15.1M ("5 seconds", 7y); What If 3.03M (oxygen doubled) | Several tiny (0, 2, 4, 124, 14, 104, 786) | Demand belongs to other oxygen scenarios; weak for "halved" |
| 12 | It never rained again | Peekaboo Kidz 2.13M (2y); Unveiled 9.8K | **Flooded:** 12 recent tiny (22, 3, 31, 24, 160, 2, 59, 15, 9, 1, 12, 41) | Saturated |
| 13 | Ozone layer disappeared | Unveiled 42K (7y); other results are "whatever happened to the ozone hole" explainers (Astrum 1.69M, Vox 10.2M) | few tiny | Weak demand for the "what if"; strong *twist* material (recovery under the Montreal Protocol) |
| 14 | Earth had no seasons | Life Noggin 868K (7y); LifesBiggestQuestions 48K | Many tiny (6, 1, 4.2K, 74, 28, 3, 9, 6) | Medium demand, clone-heavy, less "already happening" twist |

## 3. Top 3 recommended ideas

### Idea A — Amazon rainforest vanished
- **Working title (55 chars):** `What If the Amazon Rainforest Vanished? Day 1 to 2050`
- **Opening hook (<5s):** "What if the Amazon rainforest vanished overnight, and the rain went with it?" (a contradiction: a forest that makes rain)
- **Timeline:**
  1. **Day 1:** the canopy is gone. Bare ground, exposed rivers, wildlife without cover; the moisture the trees release into the air stops.
  2. **Weeks to months:** less water vapor rising from the land. NASA: the clouds that build over the southern Amazon at the end of the dry season form from water rising from the forest itself, and that moisture "primes" the rainy season.
  3. **First years:** rainfall patterns shift; rivers in the basin run differently; the exposed soil erodes into the rivers.
  4. **Decades:** the region could shift toward degraded savanna (Lovejoy & Nobre 2018: 20–25% deforestation, combined with climate change and fire, could push eastern, southern and central Amazonia toward non-forest ecosystems). Present this as the authors' estimate.
  5. **People:** farmers and cities that depend on the basin's rainfall; biodiversity.
  6. **The twist, already happening:** Nature (Flores et al., 2024): by 2050, 10% to 47% of Amazonian forests are estimated to be exposed to compounding disturbances that may trigger unexpected ecosystem transitions. NASA: the wet season in the southern Amazon has been starting as much as a month later than in the 1970s. WMO: the Amazon Basin was gripped by severe drought in 2024.
  - Label modelled futures as projections. Don't claim the Amazon produces "20% of the world's oxygen" (a popular myth).
- **Key sources (checked 2026-12-17):**
  - NASA Earth Observatory, "The Amazon Makes its Own Wet Season" (2017): https://science.nasa.gov/earth/earth-observatory/the-amazon-makes-its-own-wet-season-91161/
  - Flores et al., "Critical transitions in the Amazon forest system", Nature (2024): https://www.nature.com/articles/s41586-023-06970-0
  - Lovejoy & Nobre, "Amazon Tipping Point", Science Advances (2018), via EurekAlert: https://www.eurekalert.org/news-releases/873776
  - WMO, State of Global Water Resources 2024: https://wmo.int/news/media-centre/from-drought-deluge-wmo-report-highlights-increasingly-erratic-water-cycle
- **Visual fit:** very strong. Dense emerald canopy with mist → haze over felled, brown land → cracked riverbeds → dry savanna. Big aerial landscapes suit slow Ken Burns pans. Grade shifts from deep green/gold to ochre.
- **Thumbnail concept:** split frame, lush misty canopy on the left and dry cracked savanna on the right, short text **"THE RAIN GOES TOO"** (doesn't repeat the title).

### Idea B — All mosquitoes disappeared
- **Working title (56 chars):** `What If Every Mosquito Disappeared? From Day 1 to 1 Year`
- **Opening hook (<5s):** "What if every mosquito on Earth vanished tonight, and we celebrated too soon?"
- **Timeline:**
  1. **Night 1:** no bites, no buzzing. Relief.
  2. **Weeks:** standing water without larvae. Britannica: mosquito eggs and larvae make up a substantial portion of the biomass in standing water and feed fish, turtles, amphibians and dragonfly larvae.
  3. **Months:** birds, bats and other animals that eat adult mosquitoes lose a food source (Britannica).
  4. **Seasons:** pollination. Britannica: mosquitoes act as pollinators for thousands of plant species, "albeit rarely for the crops that are important to us". Be honest about scale; don't overstate crop effects.
  5. **The twist:** the diseases. WHO: about half of the world's population is now at risk of dengue, with an estimated 100–400 million infections each year. So the scenario starts as good news and the question becomes what else we would lose.
  - Say clearly that eradicating *all* mosquitoes is not something anyone is doing; real programs target disease-carrying species.
- **Key sources (checked):**
  - WHO, Dengue and severe dengue fact sheet: https://www.who.int/news-room/fact-sheets/detail/dengue-and-severe-dengue
  - Britannica, "What purposes do mosquitoes serve in ecosystems?": https://www.britannica.com/story/what-purposes-do-mosquitoes-serve-in-ecosystems
  - "The food of life: which nectar do mosquitoes feed on?", 2025 (PMC12005952): adult mosquitoes feed on nectar from many plant species. https://pmc.ncbi.nlm.nih.gov/articles/PMC12005952/
- **Visual fit:** good. Macro shots of mosquitoes, ponds with larvae, bats at dusk, wetlands. Needs close-ups; less grand landscape than the Amazon.
- **Thumbnail concept:** a mosquito on skin in a red circle with a slash, or an empty pond at dawn, short text **"GOOD NEWS?"**
- **Caveat:** overlaps video 1 (all insects). It could read as a repeat, or as a deliberate "one insect" follow-up.

### Idea C — All soil / topsoil vanished
- **Working title (55 chars):** `What If All Topsoil Vanished? From Day 1 to 1,000 Years`
- **Opening hook (<5s):** "What if all the soil on Earth vanished overnight? Would the ground still grow anything?"
- **Timeline:**
  1. **Day 1:** fields, forests and gardens sit on bare rock, sand and clay. Roots have nothing to hold.
  2. **Weeks:** plants wilt; rain runs straight off, so rivers carry sediment and flood.
  3. **Months to years:** crops fail. FAO: as much as 95% of global food production depends on soil.
  4. **Decades to centuries:** soil slowly begins to rebuild. Soil Science Society of America: it takes 500 to thousands of years to create an inch of topsoil.
  5. **The twist, already happening:** FAO: a third of soils are already degraded, and soil erosion could lead to a 10% loss in crop production by 2050 and remove 75 billion tons of soil. Soils hold an estimated 25% of global biodiversity.
- **Key sources (checked):**
  - FAO, "Healthy soils for a healthy people and planet" (2022): https://www.fao.org/newsroom/detail/agriculture-soils-degradation-FAO-GFFA-2022
  - Soil Science Society of America, Soils 4 Teachers, "The Value of Topsoil": https://www.soils4teachers.org/topsoil
- **Visual fit:** good but less iconic. Aerial farmland turning to bare rock, dust storms, cracked ground, roots clinging to stone.
- **Thumbnail concept:** a green crop field cut away to bare rock below, short text **"95% OF FOOD"** (FAO figure; cite the source on screen).
- **Caveat:** no proven YouTube demand found for this exact topic.

## 4. Recommendation: #1 — Amazon rainforest (Idea A)
Why:
1. **Proven demand, low traction for clones:** big older videos (1.74M, 1.44M) and many tiny recent uploads that stayed under ~100 views. Gulf Stream, rain, plastic and bees show much heavier recent clone activity.
2. **Strong hook and twist:** "the rain went with it" is a real, sourced contradiction (NASA: the forest helps make its own wet season). The 2050 estimate from Nature (10–47%) gives a dated, checkable twist, the same formula as videos 1 and 2.
3. **Science-safe:** sources are NASA, Nature, Science Advances and WMO. Projections can be labelled as projections.
4. **Visual fit:** lush vs. dry aerial landscapes are ideal for photoreal 16:9 stills and Ken Burns moves, and match the channel's cinematic look.
5. **Series logic:** insects → reefs → rainforest. Three different ecosystems, one format. Mosquitoes (Idea B) has bigger demand but overlaps video 1; soil (Idea C) has great science but no proven demand.

Also worth keeping for later: mosquitoes (huge demand) as a possible video 4 if DESICEN is fine with the insect overlap.
