# TAT_Mind — metadata fix packages (REVIEW ONLY, nothing applied)

Prepared Dec 2, 2026 (Israel time). Channel: https://www.youtube.com/@TAT_Mind (UCJKXCxgPHE2lmizyJcHJrtw).

**Nothing was changed on YouTube, Buffer or GitHub.** TAT_Mind is not connected in Composio; every item below is a proposal for StavKing's review. Titles stay unchanged.

## How the data was read

Public data only, read with yt-dlp from the public channel pages (Videos tab 20 + Shorts tab 59 = 79 public videos; all 79 read, 0 unreadable). Title, description, duration and tags come from each public watch page. The public page lists a video's tags (page `keywords`); a video with none shows no keywords. So 'no tags' is **verified from the public page** (spot-checked by hand on 2 videos with curl). It is still worth a quick look in Studio before applying, because this is not the owner API.

## Counts

| Fix type | Videos | Status |
|---|---|---|
| Empty description (add description + hashtag line) | 6 | verified (description is empty on the public page) |
| Description has no hashtags (append hashtag line) | 61 | verified |
| Wrong hashtags (`#1 #2` pasted from a tool UI) | 1 | verified (e5eNFqD9aBI) |
| No tags (add up to 15 tags) | 33 | verified from the public page (not via the owner API; quick Studio glance advised) |

Total videos needing at least one fix: **73 of 79**. Already fine (hashtags + tags present, no empty description): 6 — I6ij6F7aTbo, arwt4QTSZa4, iOlxWoXKaQ4, 62MilFz4N2Q, h7w5TftP3SE, 6e-aTtrXCZY.

The 5 Transurfing Shorts already have a good description and 5 hashtags; they only lack tags.

## Rules applied

- Hashtag line = 3 hashtags. Shorts (Shorts tab) end with `#shorts`: 2 topical + `#shorts`. Regular videos (Videos tab, incl. the ones with `#shorts` in the title): 3 topical, no `#shorts`.
- Hashtag line goes at the very end of the existing description, after a blank line. For the 61 non-empty ones this is the **only** change.
- Descriptions for empty ones use only the video's own title (no new facts). Language: English, same as the videos.
- Tags: up to 15 (here 9-14), specific to broad, built only from the title and the existing text, under 500 characters. Keep the existing tags of videos that have them (they are not in this file).
- Titles are not touched. Note: the YouTube API call that sets tags REPLACES all existing tags, which is irrelevant here because every video below has 0 tags.

## Things I noticed (no action proposed)

- **Duplicate uploads.** Same title and same text appear on several videos (e.g. r-Mhehgsc3o / _9zOBVA75wg / PSAp6DMFdRc; c8wpSH6H_JM / VamHyVnOQ8w / qqKMDdyT5ok; pMM9Wi7KOVk / cWHOfAIc_ak). I gave each its own package; I did not suggest deleting anything.
- **Title does not match the text:** Wyh_H6RXq-0 is titled 'The Power of Analytics: Unlocking Success in the Digital World' but its text is about 'goo' and 'prickles' (not digital analytics). Its hashtags follow the title; the title may deserve a look by StavKing (not changed here).
- **e5eNFqD9aBI** description is full of pasted tool UI text (`Result matches`, `LOW-RES PREVIEW`, `99/100`, feedback paragraphs, `#1`, `#2`). The proposal replaces the description with only the real narration text from it (the 2nd paragraph) plus the hashtag line. It is the only item where I propose removing text, because the `#1 #2` hashtags sit inside that junk.
- Several magnetic-field videos (60zE_2Hta6U, DVu1c67zehs, rzgAOoxTblQ, CUR9vfzgnDM, e5eNFqD9aBI) make health claims in their text. I only tag them by what they say; consider whether they fit the channel's monetization goals.
- Tab note: the 5 Transurfing Shorts are 67-73 s (Shorts tab). Book: *Reality Transurfing* by Vadim Zeland (named in their own descriptions).

## Three quick examples

### ykPtZAlwY9s — Reality Transurfing — Part 5: Change the Image, Not the Reflection #Shorts

- Link: https://www.youtube.com/watch?v=ykPtZAlwY9s  |  Short, 67 s
- What's broken: no tags (verified from public page)
- Tags (13):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, change the image, the world is a mirror, reality transurfing part 5, TAT_Mind
```

### tbRXNSz7ucA — Manifest Your Desires: Align with the Universe's Energy #ManifestationJourney #AlignWithTheUniverse

- Link: https://www.youtube.com/watch?v=tbRXNSz7ucA  |  Short, 49 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Manifest Your Desires: Align with the Universe's Energy.
A short video about manifesting your desires by aligning with the universe's energy.

#manifestationjourney #alignwiththeuniverse #shorts
```
- Tags (10):

```
manifest your desires, manifestation journey, align with the universe, universe's energy, manifestation, energy, intention, mindset, mind, TAT_Mind
```

### jxSo6GhnyVQ — Unlock the Power of Your Mind: How to Change Your Brain's Limitations

- Link: https://www.youtube.com/watch?v=jxSo6GhnyVQ  |  Short, 35 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#brainwaves #meditation #shorts
```

## All packages (chronological by upload date)

### A. Empty descriptions (6)

### CC0whJMb78E — Protect Your Energy: Embrace Harmony Over Discord #shorts

- Link: https://www.youtube.com/watch?v=CC0whJMb78E  |  Short, 41 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Protect Your Energy: Embrace Harmony Over Discord.
A short video about protecting your energy and choosing harmony over discord.

#energy #harmony #shorts
```
- Tags (9):

```
protect your energy, harmony over discord, harmony, discord, energy, inner peace, mindset, mind, TAT_Mind
```

### qqKMDdyT5ok — Unlock Your Brain's Potential: Harnessing the Power of Alpha State

- Link: https://www.youtube.com/watch?v=qqKMDdyT5ok  |  Short, 34 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Unlock Your Brain's Potential: Harnessing the Power of Alpha State.
A short video about the alpha state and what it can mean for your brain's potential.

#alphastate #brainwaves #shorts
```
- Tags (9):

```
alpha state, alpha brainwaves, brainwaves, subconscious mind, unlock your brain's potential, brain potential, mindset, mind, TAT_Mind
```

### rJYuDJA52_o — Harnessing Earth Energy: Spiritual Rituals with Nature #NatureEnergy  #EnergyFlow #IntentionPower

- Link: https://www.youtube.com/watch?v=rJYuDJA52_o  |  Short, 53 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Harnessing Earth Energy: Spiritual Rituals with Nature.
A short video about earth energy and spiritual rituals with nature.

#natureenergy #energyflow #shorts
```
- Tags (11):

```
earth energy, harnessing earth energy, spiritual rituals, nature energy, energy flow, intention power, nature, spirituality, energy, mind, TAT_Mind
```

### JCb_nAFwTg4 — Crafting Your Reality: The Art of Intentional Manifestation#ManifestationArt #CreateYourReality

- Link: https://www.youtube.com/watch?v=JCb_nAFwTg4  |  Short, 58 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Crafting Your Reality: The Art of Intentional Manifestation.
A short video about crafting your reality through intentional manifestation.

#manifestationart #createyourreality #shorts
```
- Tags (10):

```
crafting your reality, create your reality, intentional manifestation, art of manifestation, manifestation, manifestation art, intention, mindset, mind, TAT_Mind
```

### tbRXNSz7ucA — Manifest Your Desires: Align with the Universe's Energy #ManifestationJourney #AlignWithTheUniverse

- Link: https://www.youtube.com/watch?v=tbRXNSz7ucA  |  Short, 49 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
Manifest Your Desires: Align with the Universe's Energy.
A short video about manifesting your desires by aligning with the universe's energy.

#manifestationjourney #alignwiththeuniverse #shorts
```
- Tags (10):

```
manifest your desires, manifestation journey, align with the universe, universe's energy, manifestation, energy, intention, mindset, mind, TAT_Mind
```

### vtRqd6z6Y4o — The Power of Words in Manifesting Abundance#InnerReflection #AffirmationMagic #HermeticPrinciples

- Link: https://www.youtube.com/watch?v=vtRqd6z6Y4o  |  Short, 49 s
- What's broken: description is EMPTY (verified); no tags (verified from public page)
- Set the description to:

```
The Power of Words in Manifesting Abundance.
A short video about the power of words in manifesting abundance.

#innerreflection #affirmationmagic #shorts
```
- Tags (11):

```
power of words, manifesting abundance, abundance, affirmations, affirmation magic, inner reflection, hermetic principles, manifestation, mindset, mind, TAT_Mind
```

### B. Wrong hashtags (1)

### e5eNFqD9aBI — How Can We Harmonize with Earth's Energies? 🌍✨ #shorts

- Link: https://www.youtube.com/watch?v=e5eNFqD9aBI  |  Video, 75 s
- What's broken: wrong hashtags `#1 #2` inside pasted tool text (verified); no tags (verified from public page)
- Replace the whole description with:

```
We must take responsibility for our own magnetic field and strive to keep it in balance and harmony with the natural world around us. In European esoteric philosophy alchemy was practiced as a means of transforming and transmuting energies which are similar to the energies found in magnetism. It is important to recognize the inherent value of everything we encounter whether it is a simple pebble or a crystal. Crystals are formed through a unique rate of vibration that is specific to each element and this vibration can be found throughout the mineral vegetable and animal kingdoms. Each kingdom has its own magnetic core and individuals within those kingdoms are individually conditioned within those magnetic fields. By maintaining integrity and keeping faith with this natural process we can achieve security survival and world peace. It is surprising to learn that even a potato has its own magnetic field as every cell within the potato generates its own magnetic field

#magneticfield #energy #nature
```
- Tags (13):

```
harmonize with earth's energies, earth energies, magnetic field, alchemy, crystals, vibration, energy transformation, esoteric philosophy, harmony with nature, balance and harmony, energy, mind, TAT_Mind
```

### C. No hashtags in a non-empty description (61)

### 4eyTnGP3VJk — Unlock the Power of Meditation: How Brain Waves Transform in a Four-Day Workshop

- Link: https://www.youtube.com/watch?v=4eyTnGP3VJk  |  Video, 104 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#meditation #brainwaves #mindfulness
```

### jzx6dQOPUe0 — Unlocking the Power of Brainwave Coherence for Optimal Health

- Link: https://www.youtube.com/watch?v=jzx6dQOPUe0  |  Short, 51 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#brainwaves #consciousness #shorts
```

### jxSo6GhnyVQ — Unlock the Power of Your Mind: How to Change Your Brain's Limitations

- Link: https://www.youtube.com/watch?v=jxSo6GhnyVQ  |  Short, 35 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#brainwaves #meditation #shorts
```

### WmRo14OlCwM — Breaking the Cycle: Rewiring Your Brain for Change

- Link: https://www.youtube.com/watch?v=WmRo14OlCwM  |  Short, 35 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfregulation #subconscious #shorts
```

### VRpcim1pjZU — Unlocking the Power of Mindfulness: Transforming Your Brain for Coherence

- Link: https://www.youtube.com/watch?v=VRpcim1pjZU  |  Video, 131 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindfulness #brain #coherence
```

### l5XcBwe_0Dg — How Meditation Transformed Lives: Unbelievable Results in Just 7 Days

- Link: https://www.youtube.com/watch?v=l5XcBwe_0Dg  |  Video, 74 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#meditation #brainwaves #transformation
```

### RgXC4CSwJuY — Attaining Nirvana: The Ultimate Path to Peace and Liberation

- Link: https://www.youtube.com/watch?v=RgXC4CSwJuY  |  Short, 19 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#nirvana #peace #shorts
```
- Tags (13):

```
attaining nirvana, nirvana, nirvana meaning, nirvana sanskrit, blow out, supreme peace, liberation, abandon desire, inner peace, spirituality, philosophy, mind, TAT_Mind
```

### j949lyyuwmQ — Unlock Your Full Potential: The Power of Holistic Alignment

- Link: https://www.youtube.com/watch?v=j949lyyuwmQ  |  Short, 41 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#brainwaves #meditation #shorts
```

### Tbz1wkstg3k — Unlock the Power of the Quantum Field: Embracing Awareness and Possibility

- Link: https://www.youtube.com/watch?v=Tbz1wkstg3k  |  Short, 37 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#quantumfield #awareness #shorts
```

### mhWDS_hucB8 — How to Express Your Genius: Unleashing Your Creative Techniques

- Link: https://www.youtube.com/watch?v=mhWDS_hucB8  |  Video, 74 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#genius #creativity #selfexpression
```
- Tags (13):

```
express your genius, genius, how genius works, creativity, creative technique, learn a technique, self expression, music technique, personal growth, mindset, philosophy, mind, TAT_Mind
```

### 69Wm3CBagS0 — Unlock Your Potential: The Key to Getting Out of Your Own Way

- Link: https://www.youtube.com/watch?v=69Wm3CBagS0  |  Video, 98 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#personalgrowth #mindset #genius
```
- Tags (12):

```
get out of your own way, getting out of your own way, personal growth, growth, technical ability, self expression, genius, mindset, self improvement, philosophy, mind, TAT_Mind
```

### 5ePkMx8IXxE — Unlocking the Secrets of Perception: Exploring the Illusory Nature of Reality

- Link: https://www.youtube.com/watch?v=5ePkMx8IXxE  |  Video, 78 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#perception #reality #consciousness
```
- Tags (11):

```
nature of reality, perception, illusory nature of reality, is reality an illusion, external world, nervous system, neurology, consciousness, philosophy, mind, TAT_Mind
```

### W7VXS-TLE0M — Unlock Your Full Potential: Embrace Freedom From Self-Sabotage

- Link: https://www.youtube.com/watch?v=W7VXS-TLE0M  |  Short, 40 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#personalgrowth #mindset #shorts
```
- Tags (11):

```
self sabotage, freedom from self sabotage, stop self sabotage, getting in your own way, self improvement, personal growth, mindset, inner peace, philosophy, mind, TAT_Mind
```

### cVlUyMlOK3I — Unveiling the Mysteries of the Human Brain: How Genius Surprises Us

- Link: https://www.youtube.com/watch?v=cVlUyMlOK3I  |  Short, 47 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#genius #brain #shorts
```
- Tags (11):

```
human brain, how genius surprises us, genius, how the brain works, neurology, brain mystery, intelligence, consciousness, mindset, mind, TAT_Mind
```

### r-Mhehgsc3o — Unlocking the Power Within: A Journey to Self-Discovery

- Link: https://www.youtube.com/watch?v=r-Mhehgsc3o  |  Short, 29 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfdiscovery #mindset #shorts
```
- Tags (12):

```
self discovery, journey to self discovery, wisdom, human nature, selfishness, fear of death, cooperation, personal growth, philosophy, mindset, mind, TAT_Mind
```

### _9zOBVA75wg — Unlocking the Power Within: A Journey to Self-Discovery

- Link: https://www.youtube.com/watch?v=_9zOBVA75wg  |  Short, 29 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfdiscovery #mindset #shorts
```
- Tags (12):

```
self discovery, journey to self discovery, wisdom, human nature, selfishness, fear of death, cooperation, personal growth, philosophy, mindset, mind, TAT_Mind
```

### ifBvnzu6cVo — Watch and Learn: The Power of Observing Reactions

- Link: https://www.youtube.com/watch?v=ifBvnzu6cVo  |  Short, 16 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindfulness #awareness #shorts
```
- Tags (11):

```
observing reactions, watch your reactions, watch what happens, mindfulness, self awareness, observation, awareness, personal growth, mindset, mind, TAT_Mind
```

### pxAAJ597o88 — Unlocking Grace: Transforming Selfish Will into Unselfish Will

- Link: https://www.youtube.com/watch?v=pxAAJ597o88  |  Short, 22 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#grace #spirituality #shorts
```
- Tags (11):

```
grace, divine grace, will of God, selfish will, unselfish will, transformation, spirituality, religion, philosophy, mind, TAT_Mind
```

### pMM9Wi7KOVk — Transforming Your Mind: The Ultimate Guide to Unlocking Your Potential

- Link: https://www.youtube.com/watch?v=pMM9Wi7KOVk  |  Short, 29 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindset #transformation #shorts
```
- Tags (11):

```
transform your mind, mind transformation, can the mind be transformed, vicious circle, human mind, unlock your potential, personal growth, mindset, philosophy, mind, TAT_Mind
```

### hPnGRjCdGSk — The Myth of Self-Improvement: Embracing Acceptance and Finding Peace

- Link: https://www.youtube.com/watch?v=hPnGRjCdGSk  |  Video, 76 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfimprovement #acceptance #mindset
```

### g6xWs1AprXI — Unlocking the Secrets of Perception: Exploring the Illusory Nature of Reality

- Link: https://www.youtube.com/watch?v=g6xWs1AprXI  |  Video, 78 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#perception #reality #consciousness
```

### xL0dzz1I0ms — The Beauty of Virtue: Embracing Life's Greatest Gems

- Link: https://www.youtube.com/watch?v=xL0dzz1I0ms  |  Short, 50 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#virtue #philosophy #shorts
```

### e1udDUyTKf8 — Unmasking the Ego: How to Rise Above and Transcend the Ordinary Game

- Link: https://www.youtube.com/watch?v=e1udDUyTKf8  |  Short, 30 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#ego #spirituality #shorts
```

### e8PTeQbcbYw — The True Value of Money: Pursuing Passion vs Chasing Wealth

- Link: https://www.youtube.com/watch?v=e8PTeQbcbYw  |  Video, 125 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#passion #money #mindset
```

### 91C6wjs6N4I — Unlock Your Full Potential: The Ultimate Guide to Personal Transformation

- Link: https://www.youtube.com/watch?v=91C6wjs6N4I  |  Video, 62 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfimprovement #personalgrowth #transformation
```

### voeVgJcmCI8 — The Battle of Virtues: Unmasking the Illusion

- Link: https://www.youtube.com/watch?v=voeVgJcmCI8  |  Video, 68 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#virtue #righteousness #philosophy
```

### eIi0h-Iab40 — Unlocking the Secrets of Human Consciousness: Understanding the Complexity of Our Minds #motivation

- Link: https://www.youtube.com/watch?v=eIi0h-Iab40  |  Short, 36 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#consciousness #mindset #shorts
```

### 2b345TxEHLE — Breakfree from Boredom: Engaging Conversations in Philosophy and Religion

- Link: https://www.youtube.com/watch?v=2b345TxEHLE  |  Short, 31 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#philosophy #religion #shorts
```

### pa21Xl9niWs — Unlocking the Mystery: Discovering the True Self within

- Link: https://www.youtube.com/watch?v=pa21Xl9niWs  |  Short, 41 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#trueself #spirituality #shorts
```

### p2wdcmC2ehA — Discover the True Meaning of Virtue from Lao Tzu's Wisdom

- Link: https://www.youtube.com/watch?v=p2wdcmC2ehA  |  Short, 20 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#laotzu #virtue #shorts
```

### v5L_ImFZP5U — Achieving Higher Self: The Art of Mindful Meditation

- Link: https://www.youtube.com/watch?v=v5L_ImFZP5U  |  Short, 53 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#meditation #highself #shorts
```

### bo2GdjmtA3w — Unlock Your Potential: Empower Yourself to Take Control #shorts

- Link: https://www.youtube.com/watch?v=bo2GdjmtA3w  |  Short, 48 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfimprovement #philosophy #shorts
```

### yGe8FLtFhWc — Watch What Happens: The Surprising Power of Observing

- Link: https://www.youtube.com/watch?v=yGe8FLtFhWc  |  Short, 15 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindfulness #observation #shorts
```

### 4w9plSw5dzg — Watch and Learn: The Power of Observing Reactions

- Link: https://www.youtube.com/watch?v=4w9plSw5dzg  |  Short, 16 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindfulness #awareness #shorts
```

### dXo_Q0S4zBk — Maintaining Diversity: The Key to a Thriving Society

- Link: https://www.youtube.com/watch?v=dXo_Q0S4zBk  |  Short, 21 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#diversity #society #shorts
```

### ui244Klh6dU — Unlock Your Full Potential: Mastering Self-Consciousness

- Link: https://www.youtube.com/watch?v=ui244Klh6dU  |  Short, 27 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfimprovement #consciousness #shorts
```

### UkU61c6hG4E — Discover the Hidden Virtue of Seeing: How to Appreciate the Miracles of Color and Form

- Link: https://www.youtube.com/watch?v=UkU61c6hG4E  |  Short, 25 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#virtue #perception #shorts
```

### Mv-7CYZRz-w — Revolutionary Governments: Controlled Anarchy vs Clear Setup of Control

- Link: https://www.youtube.com/watch?v=Mv-7CYZRz-w  |  Short, 34 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#government #politics #shorts
```

### LR8sNXIMN9w — Unlock the Power of Self-Awareness: Secrets to Personal and Societal Transformation

- Link: https://www.youtube.com/watch?v=LR8sNXIMN9w  |  Short, 50 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfawareness #transformation #shorts
```

### MyOK8Z0C4CM — Unlocking the Mind: Controlling Thoughts and Following Divine Grace

- Link: https://www.youtube.com/watch?v=MyOK8Z0C4CM  |  Short, 56 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindset #grace #shorts
```

### iDoSAzCmgrw — Discover the Secrets of Chinese Calligraphy: A Beginner's Guide to Writing Chinese Characters

- Link: https://www.youtube.com/watch?v=iDoSAzCmgrw  |  Short, 30 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#chinesecalligraphy #learning #shorts
```

### sxxy8_PD5s8 — Unlocking the Mystery Within: Exploring the Complexity of Self #rewireyourbrain #shorts

- Link: https://www.youtube.com/watch?v=sxxy8_PD5s8  |  Short, 42 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#rewireyourbrain #consciousness #shorts
```

### 8WT2pbwxnIc — Unlock Your Potential: How to Overcome Challenges and Transform Your Life

- Link: https://www.youtube.com/watch?v=8WT2pbwxnIc  |  Short, 37 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfdiscovery #personalgrowth #shorts
```

### wt1EwqRBWLE — Unlock Your Potential: How to Break Free from Emergency Mode & Build Long-Term Success

- Link: https://www.youtube.com/watch?v=wt1EwqRBWLE  |  Video, 61 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#stress #personalgrowth #energy
```

### PSAp6DMFdRc — Unlocking the Power Within: A Journey to Self-Discovery

- Link: https://www.youtube.com/watch?v=PSAp6DMFdRc  |  Short, 29 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#selfdiscovery #mindset #shorts
```

### 74M2pyN2Qvw — Unlock Your Potential: Master Your Brain for Ultimate Success #motivation #brainactivity #shorts

- Link: https://www.youtube.com/watch?v=74M2pyN2Qvw  |  Short, 25 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#motivation #brainactivity #shorts
```

### loJ3vNgfcXM — Rewire Your Brain: The Power of Positive Thoughts #motivation

- Link: https://www.youtube.com/watch?v=loJ3vNgfcXM  |  Short, 31 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#rewireyourbrain #motivation #shorts
```

### 1towABT2zpc — Transformative Power: Science Confirms Mind-Body Healing

- Link: https://www.youtube.com/watch?v=1towABT2zpc  |  Short, 39 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindbody #healing #shorts
```

### Wyh_H6RXq-0 — The Power of Analytics: Unlocking Success in the Digital World

- Link: https://www.youtube.com/watch?v=Wyh_H6RXq-0  |  Short, 26 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#analytics #success #shorts
```

### F6n3txKE844 — The Power of Knowledge: Embracing Limitations for Success #motivation #selfliberation #brainactivity

- Link: https://www.youtube.com/watch?v=F6n3txKE844  |  Short, 59 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#motivation #selfliberation #shorts
```

### vRSJxvzQlDM — Unlock Your Brain's Potential: Harness Theta Brainwaves for Inner Transformation

- Link: https://www.youtube.com/watch?v=vRSJxvzQlDM  |  Short, 40 s
- What's broken: no hashtags in the description (verified)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#brainwaves #theta #shorts
```

### 60zE_2Hta6U — The Healing Geometry: Exploring the Power of Symmetry and Magnetic Fields #HealingGeometry #shorts

- Link: https://www.youtube.com/watch?v=60zE_2Hta6U  |  Video, 66 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#healinggeometry #magneticfield #symmetry
```
- Tags (14):

```
healing geometry, symmetry, magnetic fields, magnetic field of the body, geometric shapes, Pythagoras, temple therapy, perfect proportion, subconscious, visualization, energy, health, mind, TAT_Mind
```

### DVu1c67zehs — The Hidden Magnetic Fields of Potatoes and Nutrition #shorts

- Link: https://www.youtube.com/watch?v=DVu1c67zehs  |  Video, 154 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#magneticfield #nutrition #potatoes
```
- Tags (12):

```
potato magnetic field, magnetic fields, nutrition, nutrition and magnetic fields, cell energy, energy fields, integrity, food additives, energy, health, mind, TAT_Mind
```

### rzgAOoxTblQ — Protect Your Magnetic Field: Secrets to Vitality #shorts

- Link: https://www.youtube.com/watch?v=rzgAOoxTblQ  |  Video, 76 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#magneticfield #vitality #health
```
- Tags (11):

```
protect your magnetic field, magnetic field, vitality, integrity of the magnetic field, life energy, energy fields, laws of nature, health, energy, mind, TAT_Mind
```

### sgwZGuObF-0 — Transforming Lives in 7 Days: Navy SEALs, Prisoners, and Trauma Survivors Share Their Stories

- Link: https://www.youtube.com/watch?v=sgwZGuObF-0  |  Short, 19 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#transformation #mindset #shorts
```
- Tags (11):

```
transform in 7 days, transformation, Navy SEALs, prisoners, trauma survivors, trauma, abuse and trauma, personal transformation, mindset, mind, TAT_Mind
```

### c8wpSH6H_JM — Unlock Your Brain's Potential: Harnessing the Power of Alpha State

- Link: https://www.youtube.com/watch?v=c8wpSH6H_JM  |  Short, 34 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#alphastate #brainwaves #shorts
```
- Tags (11):

```
alpha state, alpha brainwaves, brainwaves, conscious and subconscious mind, subconscious mind, analytical mind, rewrite your program, creative brain, unlock your brain's potential, mind, TAT_Mind
```

### cWHOfAIc_ak — Transforming Your Mind: The Ultimate Guide to Unlocking Your Potential

- Link: https://www.youtube.com/watch?v=cWHOfAIc_ak  |  Short, 29 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#mindset #transformation #shorts
```
- Tags (11):

```
transform your mind, mind transformation, can the mind be transformed, vicious circle, human mind, unlock your potential, personal growth, mindset, philosophy, mind, TAT_Mind
```

### 0S6-UCGMuJQ — How to Break Free from the Cycle of Limiting Beliefs

- Link: https://www.youtube.com/watch?v=0S6-UCGMuJQ  |  Short, 53 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#limitingbeliefs #mindset #shorts
```
- Tags (11):

```
limiting beliefs, break free from limiting beliefs, unconscious beliefs, habits of thought, neuroplasticity, change your thoughts, conscious and unconscious, personal growth, mindset, mind, TAT_Mind
```

### CUR9vfzgnDM — Unleashing Your Body's Magnetic Field for Vitality

- Link: https://www.youtube.com/watch?v=CUR9vfzgnDM  |  Video, 63 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#magneticfield #vitality #health
```
- Tags (11):

```
body's magnetic field, magnetic field, vitality, integrity, life energy, laws of nature, energy field, health, energy, mind, TAT_Mind
```

### NpOLcfCeqIo — Supercharge Your Manifestation Powers: The Science Behind Coherent Brain and Heart Frequencies

- Link: https://www.youtube.com/watch?v=NpOLcfCeqIo  |  Short, 55 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#manifestation #coherence #shorts
```
- Tags (12):

```
manifestation, manifestation powers, coherent brain and heart, heart frequency, heart magnetic field, brainwaves, intention, emotions, coherence, mindset, mind, TAT_Mind
```

### VamHyVnOQ8w — Unlock Your Brain's Potential: Harnessing the Power of Alpha State

- Link: https://www.youtube.com/watch?v=VamHyVnOQ8w  |  Short, 34 s
- What's broken: no hashtags in the description (verified); no tags (verified from public page)
- Append this line to the END of the existing description (after a blank line; change nothing else):

```
#alphastate #brainwaves #shorts
```
- Tags (11):

```
alpha state, alpha brainwaves, brainwaves, conscious and subconscious mind, subconscious mind, analytical mind, rewrite your program, creative brain, unlock your brain's potential, mind, TAT_Mind
```

### D. Tags only — description and hashtags are fine (5 Transurfing Shorts)

### mhD9itbsjgM — Reality Transurfing — Part 1: Choose Your Path #Shorts

- Link: https://www.youtube.com/watch?v=mhD9itbsjgM  |  Short, 73 s
- What's broken: no tags (verified from public page)
- Tags (13):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, space of variations, choose your path, reality transurfing part 1, TAT_Mind
```

### 9yjU7swoG24 — Reality Transurfing — Part 2: Stop Forcing It #Shorts

- Link: https://www.youtube.com/watch?v=9yjU7swoG24  |  Short, 73 s
- What's broken: no tags (verified from public page)
- Tags (14):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, live your slide, find your goal, stop forcing reality, reality transurfing part 2, TAT_Mind
```

### 9EeX4iWTvE0 — Reality Transurfing — Part 3: Energy, People, and Second Chances #Shorts

- Link: https://www.youtube.com/watch?v=9EeX4iWTvE0  |  Short, 73 s
- What's broken: no tags (verified from public page)
- Tags (13):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, protect your energy, second chances, reality transurfing part 3, TAT_Mind
```

### b9xN9MHu3Ik — Reality Transurfing — Part 4: Wake Up and Rule Your Reality #Shorts

- Link: https://www.youtube.com/watch?v=b9xN9MHu3Ik  |  Short, 72 s
- What's broken: no tags (verified from public page)
- Tags (13):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, pendulums, wake up inside the dream, reality transurfing part 4, TAT_Mind
```

### ykPtZAlwY9s — Reality Transurfing — Part 5: Change the Image, Not the Reflection #Shorts

- Link: https://www.youtube.com/watch?v=ykPtZAlwY9s  |  Short, 67 s
- What's broken: no tags (verified from public page)
- Tags (13):

```
reality transurfing, vadim zeland, reality transurfing vadim zeland, reality transurfing summary, book summary, book to video, mindset, self improvement, personal development, change the image, the world is a mirror, reality transurfing part 5, TAT_Mind
```
