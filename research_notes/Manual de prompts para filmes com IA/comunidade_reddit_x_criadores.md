# Community-sourced prompting knowledge for AI filmmaking (Reddit / X / creators / GitHub) — state as of 4 Dec 2026

> **Read this first (method and limits).** Research run on 2026-12-04 in two passes: first with a restricted network, then (after the network was opened) a second pass that re-opened the pages previously known only from search summaries.
> - **Reddit could not be read directly at any point.** reddit.com refuses automated fetches and I did not try to get around that; web search also returned zero primary Reddit threads. **There are no Reddit upvote counts in these notes.** Claims attributed to "Reddit" by third parties are flagged as second-hand.
> - **Still not read:** medium.com and pjace.beehiiv.com (HTTP 403), huggingface.co, x.com posts themselves, YouTube videos, any Discord.
> - **Read directly in the second pass:** Thread Reader App unrolls of @PJaccetturo threads (2026), YouMind prompt page, HackerNoon, CinePrompt field notes, vc.ru, two Gabe Michael Substack posts (free portion only), Heather Cooper's Substack (one 2024 post + 2026 archive titles), lilachbullock.com, saturation.io podcast notes.
> - **GitHub (raw files + API)** was read directly throughout. Three community libraries there mirror creator posts from X **verbatim with the original post URL, like count and count date**, and one re-runs prompts on a second model and publishes failures. X posts cited "via mirror" were read in the mirror, not on x.com.
> - Every item carries a **read-status tag**: **[READ]** = I opened and read the page (or the mirror/unroll of it); **[SNIPPET]** = seen only in a search-result summary, page not opened.
> - Everything is a **community claim**. Evidence labels: **[SHOWN+LIKES]** = prompt published with its output video and a recorded engagement count; **[CORPUS]** = pattern distilled by a curator from many source-checked cases; **[RETEST]** = re-run on a second model with published verdict; **[PRODUCTION]** = disclosed by a team as used on a released film/series (self-reported budgets and view counts); **[ANECDOTE]** = single author, no shown output verified.
> - All GitHub-sourced items in sections 1, 3, 4, 5 and 6 are **[READ]** unless they carry a [SNIPPET] tag.
> - Thread Reader shows dates without a year; the year 2026 for the PJ Ace threads is inferred from tweet-ID order and the models named (Seedance 2.5, Seedream 5.5).
> - Model landscape visible in these sources in late 2026: Seedance 2.0 / 2.5, Kling 3.0 / 3.0 Turbo / 4.0, Veo 3 / 3.1, Gemini Omni, MiniMax H3 / H3 Max, Grok Imagine, Wan, image models GPT Image 2.5 / 2.6, Seedream 5.5, Nano Banana Pro. Material about Veo 3 JSON prompting, Sora 2 and Kling 2.x dates from 2025 and is marked **[OLDER]**.

---

## 1. Most upvoted / shared prompt techniques and full prompts (2026)

### Takeaway
I could not read any subreddit, so "most upvoted on Reddit" is unanswered; the best open evidence is X posts mirrored on GitHub with like counts (Oct–Nov 2026). The dominant winning shape there is not a keyword list but a **production document**: a global look line, a fixed character/wardrobe block stated once, a **timed shot list with one action per beat**, an audio block, and a closing lock/negative block.

### Cited Findings

**Where the verbatim prompts come from**
- `ai-boost/awesome-image-video-prompts` (3,665 GitHub stars, last push 2026-12-01) states: "Every prompt below is quoted verbatim from its source: the model maker's own guide or model card, or a creator's post on X with the video attached… creator posts are sorted by likes, counted on the date shown." Category sizes: cinematic 196 entries, action 252, sci-fi/fantasy 108, anime 85, ads 142, phone footage/vlogs 199. — [GitHub: ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts)
- `LearnPrompt/awesome-seedance` (2,748 stars, updated 2026-12-04): 1,130 Seedance cases (820 for 2.5, 310 for 2.0) from 252 unique authors, each "checked against the creator's original post"; prompts "reverse-engineered from the output video only, with no source… are rejected outright". Curator is tied to the commercial site goodcase.ai (conflict of interest to note). — [GitHub: LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance)
- Other large community libraries found via GitHub search (stars on 2026-12-04, not opened in depth): `ZeroLu/awesome-seedance` 2,899; `YouMind-OpenLab/awesome-seedance-2-prompts` 2,272; `songguoxs/seedance-prompt-skill` 3,048; `dexhunter/seedance2-skill` 4,633; `UnderleveledBuilder/awesome-short-drama-skills` 3,093; `songguoxs/awesome-video-prompts` 601 (Veo3/3.1/Kling/Hailuo, last push 2025-10, **[OLDER]**). — [GitHub search API](https://api.github.com/search/repositories?q=seedance+prompts&sort=stars)

**Verbatim prompt A — live-action comedy/action, text-to-video. [SHOWN+LIKES] 10,056 likes on 2026-10-27, Seedance 2.5, @AIwithSynthia.** Source post: https://x.com/AIwithSynthia/status/2108760866422415701 (read via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts))
```text
Create a live-action cinematic revenge-comedy video set in a Seoul subway station. Use realistic handheld camera movement, cold fluorescent lighting, teal-green accents, and real-time action.
A Korean woman in her 20s with a black bob, sunglasses on her head, a fitted crop top, high-waisted blue jeans, black boots, and a brown shoulder bag descends the subway stairs holding a takeaway coffee. A Korean man with messy dark hair and blonde tips, wearing a dark-green bomber jacket, suddenly hits her from behind and laughs as she stumbles against the handrail. Furious, she chases him onto the platform as he boards a train and mocks her through the closing glass doors.
She punches the glass, creating a dramatic crack and opening. As she confronts him, her coffee cup slips from her hand, falls to the platform, and spills visibly across the floor. She grabs his jacket, forcefully throws him through the air, and sends him crashing into a large metal rubbish bin. The bin rattles and wobbles as he lands inside, looking terrified and humiliated.
She leans toward him and says, "Don't mess around." She then calmly walks away while he remains stuck in the bin.
Maintain identical faces, hairstyles, outfits, and location throughout. Include realistic physics, expressive reactions, cinematic close-ups, subway ambience, and clear white subtitles. Keep the action non-gory, the coffee spill visible, and the final dustbin landing unmistakable.
```
Curator's note on why it works: "Sets the camera language in the first line (handheld, fluorescent, real time), then plays the gag in clear beats and spells out what must stay visible at the end."

**Verbatim prompt B — "raw phone video" realism, text-to-video. [SHOWN+LIKES] 18,124 likes on 2026-10-31, Seedance 2.5, @techhalla.** Source post: https://x.com/techhalla/status/2093364330985136572 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts))
```text
RAW HOME PHONE VIDEO. One continuous 30-second clip recorded on a current smartphone from a facing balcony. Amateur handheld, natural micro-shake, occasional clumsy pinch-zooms in and out. No film look, no cinematic grade, no grain recipe. Overcast gray daylight, peeling block facade, rust, smoke, wet concrete, cheap plastic. Trash metal blasting from the black speaker. Feels like a neighbor filmed it.
Characters
A big bald man with beard and mullet, balcony, grill, Jack Daniel's tap, blue inflatable pool, rubber ducks, speaker, railing and building. Man with receding hair with long sides, gold chain, black SLAYER tank, belly and seated posture.
TIMELINE
0-10s: [Handheld phone wide] The man sits dead-calm in the tiny blue kiddie pool, cigarette in his right hand, living like a king. Serious, unhurried, enjoying. Trash metal pounds. With his free left hand he reaches to the smoking grill, picks up a sausage, smells it, then puts it back exactly where it was. Steam rolls. The phone slowly zooms toward his face, then clumsily zooms back out. He never stands.
10-20s: [Handheld, lazy zoom] His large wife in a floral dress steps out the open door with an empty glass. She fills it from the Jack Daniel's tap with apple juice the same amber color as whiskey, and hands it to him. He takes a long swallow without getting up. She hikes the dress and climbs into the cramped pool with him. They splash. Ducks bob. He stays seated, still smoking, still unbothered. Camera wobbles in on the pour, then out to both of them.
20-30s: [Handheld widening, more shake as it gets worse] A black cat walks out the door and crosses the rusty railing. Only after the cat passes along the railing does the terrace start to crack: hairline fractures spread through the slab. The balcony slowly sags. The inflatable pool tilts; water sloshes over the rim. The couple slide with the tipping pool. The cat jumps out of frame. Concrete splits, railing twists, grill and speaker shift. The terrace gives way and they fall with the water as the clip ends.
AUDIO
Loud trash metal from the speaker the entire time. Grill sizzle, tap pour, splash, groaning metal, cracking concrete, rushing water. Distant courtyard noise. No dialogue. No extra score. No cinematic sound design.
STYLE & QUALITY
Looks like a real phone video from today: auto exposure, slightly crushed highlights, ordinary digital noise, real weight and water physics, wet skin and fabric, collapsing structure with coherent debris.
```

**Verbatim prompt C — multi-shot action in four numbered shots. [SHOWN+LIKES] 2,533 likes on 2026-10-27, Kling 3.0. Posted by @higgsfield_ai, a vendor account, so treat as promotional.** Source: https://x.com/higgsfield_ai/status/2019083976682684558 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts))
```text
Shot 1: A side profile, medium shot of a muscular African American man in athletic wear, intensely dribbling a basketball on an outdoor concrete court towards a hoop against a high white wall under a bright blue sky.
Shot 2: A dynamic, low-angle wide shot showing the man jumping remarkably high into the air, performing a backflip while holding the basketball, with the white wall and sky in the background.
Shot 3: A close-up, slow-motion shot of the man mid-air and upside down during his flip, showing his focused expression and the basketball held firmly in his hands against the sky.
Shot 4: A dramatic, low-angle shot focusing on the basketball hoop as the man, still upside down from his acrobatic jump, powerfully dunks the ball into the net.
```

**Verbatim prompt D — 30-second horror-action with one beat per second. [SHOWN+LIKES] 2,425 likes on 2026-10-27, Seedance 2.5, @auqibhabib.** Source: https://x.com/auqibhabib/status/2099725768310009982 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)). Global header and tail verbatim; beats 5–29 omitted here, full text at source.
```text
Cinematic sci-fi horror-action short film set in a research laboratory, opens with an immediate strong hook, natural realistic pacing, grounded practical-effects style. Lab filled with steel equipment, glass containment tubes, monitors, specimen tables, harsh fluorescent lighting. Five scientists in lab coats work at various stations. Natural handheld camera work, muted authentic color grading, all sound fully natural and diegetic — no music, no artificial sound design until the tension score kicks in.
[0-1s] Hard cut: a containment tube shatters violently, glass exploding across the lab floor.
[1-2s] A small dark parasite creature skitters out fast, latching instantly onto a scientist's neck.
[2-3s] He screams, collapsing to his knees, the others recoiling in shock.
[3-4s] Dark veins pulse rapidly beneath his skin, visible even through his collar, his body convulsing.
[… beats 4s–29s omitted, one visible change per second …]
[29-30s] Final shot: the three survivors lean against the sealed door, breathing hard, alarm lights flashing red across their exhausted faces. Cut to black.
Natural diegetic sound throughout — glass shattering, guttural convulsions, screaming, metal impacts, alarm klaxon, heavy breathing — layered with a tense instrumental score building through the fight and easing at the end. No text overlay, no watermark. Natural handheld camera with realistic shake during action, muted clinical color grading.
```
Curator's note: "Asks for an immediate hook and grounded practical effects, which keeps the creature from looking like CGI."

**Verbatim prompt E — image-to-video montage with REF / BEATS / CAMERA / LIGHT / AUDIO / LOCK blocks. [SHOWN+LIKES] 1,542 likes on 2026-11-17, Seedance 2.5, @GlitterPixely.** Source: https://x.com/GlitterPixely/status/2102028142294483208 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)). Cuts 03–19 omitted.
```text
UPLOAD MAP:
@Image 1 = Character A identity, face, hairstyle, outfit, fantasy animation style
30 seconds, 16:9, image-to-video, rapid morning-routine micro-cut montage.
[REF] Preserve @Image 1 as Character A: original white-haired elf dragon-slayer, pointed ears, pale hair, face smudges, feathered outfit, soft painterly fantasy animation. No franchise logos or recognizable game symbols.
[BEATS]
Cut 01, 0.0-1.2s: extreme close-up, her eyes snap open as a tiny smoking dragon-scale alarm charm rattles.
Cut 02, 1.2-2.2s: she slaps the charm silent without looking; a puff of scale-smoke.
[… Cut 03 – Cut 19 omitted …]
Cut 20, 27.2-30.0s: held heroic close-up, tiny determined smile, distant dragon shadow crosses the warm sky.
[CAMERA] Fast clean cuts, snappy close-ups, rostrum-style 2D push-ins and pans. No long slow holds except the final heroic frame. Name every cut as a hard cut, not a morph.
[LIGHT] warm dawn light, golden dust motes, soft painted rim light, cozy hut interior shifting to bright outdoor glow.
[AUDIO] No music, no dialogue, no subtitles.
Ambience: cozy wooden-hut morning room tone, then outdoor dawn wind.
SFX: <alarm rattle, slap, blanket rustle, water splash, braid tug, boot thud, buckle click, leather wrap pull, charm click, pouch snap, toast crunch, map sizzle, strap slap, blade sheath, door creak, distant dragon rumble>
[LOCK] keep her face, ears, hair, outfit logic, painterly style, and body scale stable across every cut; keep hands simple; no text; no logos; no recognizable game symbols.
```

**Verbatim prompt F — two characters + separate style reference, 8 timed shots. [SHOWN+LIKES] 19,513 likes on 2026-11-03 (highest count I recorded), Seedance 2.5, @aimikoda.** Source: https://x.com/aimikoda/status/2115446648704827633 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)). Header verbatim, shots 2–8 omitted.
```text
References:
@[ref1]: Yuki. Shoulder-length silver-white hair with long bangs, olive-green eyes, small round silver earrings, loose pale camisole, flat deadpan face.
@[ref2]: Sumi. Short black bob with uneven bangs, brown eyes, small gold earrings, cream camisole under an oversized off-white shirt, loud and easily flustered.
@[ref3]: the style reference. Hand-drawn look, line quality and palette only; not its pose or layout.
Visual style: Rough hand-drawn anime sketch, loose black ink lines, flat watercolor washes, muted grey, sage and beige palette, soft indoor daylight. Shot as a phone front camera video: handheld, restless, constantly bobbing and tilting with whoever holds it, quick crash zooms and whip pans.
Avoid: No subtitles. No background music. No slow motion. No other people. Yuki and Sumi never merge or swap faces.
Two friends goof around nonstop with a phone camera through a small apartment, each new spot in front of a different strange painting. Every change of place comes through a whip pan or a cut from the phone itself; nobody stands still. A visible gap always separates their faces. Sound: footsteps, phone rustle, shrieks, laughter, one line. Shot list: 8 shots, about 30 seconds.
Scene 1: Continuous, in front of an orange painting with two huge round owl eyes.
Shot 1 (0-4s): Close two-shot, high angle; the camera bobs quickly with Sumi, who holds the phone with her raised right arm from the top right corner. Yuki springs up into frame from below on screen left and flashes a V sign with both hands, face completely deadpan. Sumi sticks out her tongue and shakes her head side to side, her black bob flying. Cut as Yuki snatches the phone from Sumi's hand; the camera whips left in a blur.
[… Shots 2–8 omitted …]
```
Two details worth copying: the style reference is scoped ("line quality and palette only; not its pose or layout") and identity bleed is blocked in plain words ("never merge or swap faces", "A visible gap always separates their faces").

**Verbatim prompt G — product macro, text-to-video. [SHOWN+LIKES] 2,534 likes on 2026-10-27, Kling 3.0, @higgsfield_ai (vendor account).** Source: https://x.com/higgsfield_ai/status/2019088049448362164 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts))
```text
Ultra-realistic cinematic macro shot of a vintage wristwatch held between two fingers, extreme close-up framing focused on the watch face and crystal, with the camera positioned inches away to reveal fine dust particles, micro scratches on the glass, worn metal edges, engraved numerals, and subtle patina on the hands. Shallow depth of field isolates the dial while the background dissolves into soft, dark bokeh. The lighting is moody and directional, a single warm key light grazing the surface to create delicate reflections along the curved crystal and metallic rim, emphasizing texture and age. The second hand moves subtly, creating a sense of quiet tension and time passing. Skin texture of the fingers is visible at the edges of the frame, slightly out of focus, adding scale and realism. High contrast, cinematic color grading, soft film grain, precise focus breathing, and a tactile, intimate macro perspective that feels handcrafted and timeless.
```

**Verbatim prompt H — single continuous take from a start frame, with CAMERA RULES and END FRAME blocks. [SHOWN+LIKES] 2,357 likes on 2026-10-27, Kling 3.0 image-to-video, @higgsfield_ai (vendor account).** Source: https://x.com/higgsfield_ai/status/2019101323317375400 (via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)). Middle detail lists omitted.
```text
Use the provided image as the exact starting frame.
Cinematic video, single continuous shot, duration 5–7 seconds.
Single take. No cuts. No transitions.
CAMERA & ACTION (CONTINUOUS MOTION)
The camera starts static, framing a turntable in warm analog studio light.
A human hand lowers the tonearm onto a spinning vinyl record.
The record begins rotating smoothly. Immediately after contact, the camera accelerates forward in one continuous movement, a fast, rigid robot-bolt push-in directly toward the stylus needle. No easing. No cinematic zoom. Pure mechanical forward motion. As the camera reaches extreme macro distance, it locks onto the needle tip, as if physically bolted to it, without any cut. From this moment on, the camera moves together with the needle, perfectly synchronized.
[… MACRO DETAIL / SOUND DESIGN / VISUAL STYLE lists omitted …]
CAMERA RULES
One continuous take
No cuts, no edits, no montage
No handheld shake
No floating camera
Robo-cam, bolt-mounted feel only
END FRAME
Camera stays locked to the needle,
vinyl spinning endlessly beneath it,
hypnotic, mechanical, intimate.
```

**Other high-engagement entries (opening lines only; full text at source)**
- 20-shot, 15-second character detail montage "face revealed last", MiniMax H3 reference-to-video, @aimikoda, 3,281 likes on 2026-10-28. Opens: "Use @[character reference] for the character's identity, anatomy, costume, colors, materials and visual style… Invent no anatomy or accessories." and specifies "Use one abrupt camera move per shot… Connect selected cuts through similar shapes or motion vectors, without morphing. Real-time action, no slow motion or freeze frames." — https://x.com/aimikoda/status/2100258514132217859 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- One-take FPV glide written as a single continuous camera path with ordered focus hand-offs, MiniMax H3 image-to-video, @CharaspowerAI, 1,863 likes on 2026-11-10. Contains the identity guard "She remains visually identical to the reference… no redesign, no change of pose logic." — https://x.com/CharaspowerAI/status/2090091561506009588 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)

**Corpus-level statistics on what top prompts contain [CORPUS]**
- Timed segments appear in 63 of 207 analysed cases (30%), rising to 45% among Seedance 2.5 cases; the curator calls the second-by-second timeline "the single most load-bearing structure in the corpus" and reports that un-segmented prompts with only a stated duration "visibly drift after roughly six seconds". — [LearnPrompt timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- 78 of 207 cases (38%) carry quoted dialogue inline; 16 explicitly manage lip sync. — [LearnPrompt dialogue template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/dialogue-performance-beats.md)
- Largest template categories by filed cases: handheld UGC vlog 132, combat choreography 127, epic fantasy/sci-fi 86, 3D cartoon character short 78, cinematic narrative short 77, fashion lookbook 56, early-2000s DV home video 48. — [LearnPrompt README](https://github.com/LearnPrompt/awesome-seedance)

### Inferences
- The viral 2026 prompts are 150–900 words long and structured; the 2025-era advice "keep it to 3–6 sentences" (found in a Veo 3 guide, [SNIPPET], [tenten.co](https://developer.tenten.co/veo-331-pro-json-prompting-step-by-step)) appears outdated for Seedance 2.5 / Kling 3.0+ / H3-class models, though length here is structure, not adjectives.
- Popularity skews to comedy, phone-footage realism and anime gags, not to drama. Like counts measure shareability of the clip, not prompt reliability; only the retest data in section 3 speaks to reliability.
- Seedance dominates the mirrored corpus, so "what works" is biased toward that model family.

### Gaps
- **No Reddit data at all; Reddit could not be read directly** (r/aivideo, r/VEO3, r/SoraAi, r/KlingAI_Videos, r/runwayml, r/StableDiffusion, r/comfyui, r/midjourney, r/Filmmakers, r/singularity): reddit.com refuses automated fetches (not circumvented) and search did not surface threads. Upvote-ranked findings must come from a person browsing Reddit manually.
- I did not open the X posts themselves; like counts and "verbatim" status rely on the mirrors' own claims.
- ComfyUI/open-weights (Wan, LTX) workflows and Midjourney video prompt practice were not found.

---

## 2. What respected AI filmmakers and educators publish as their workflows

### Takeaway
The richest open disclosures in 2026 are PJ Accetturo's ("PJ Ace") weekly "Prompts & Process" threads for his Dreamina-sponsored series *Nexus*, plus his breakdowns of Gossip Goblin, Kavan the Kid, Malik Zenger and Higgsfield's *Hellgrind*. They converge on the same method: build hundreds of reference stills and per-state character sheets first, let an LLM (Claude) split the script into 30-second sequence prompts, write behaviour instead of emotion, lock scale/geography/props with explicit "LOCK" lines, and expect to pay for many takes. Sponsorship is pervasive (Dreamina, Higgsfield, Magnific), so tool praise should be discounted; the prompt structures are the usable part.

### Cited Findings

**PJ Accetturo / PJ Ace — who he is now.** His X bio reads "Viral AI madman - CEO of [genre studio link] - 300M+ Views | Featured in Variety, Hollywood Reporter." His threads end with a pitch for a free newsletter with "18,000+ other readers". He runs *Nexus*, described as a "@dreamina_ai Original Series", with "New episodes every week". **[READ]** — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo); [thread 2112899203701547153](https://threadreaderapp.com/thread/2112899203701547153.html)

**Costs he discloses (self-reported) [READ][PRODUCTION]**
- "This film cost $29,575 and took 10 days to make. AI ≠ Cheap. Our Nexus feature will still cost millions next year." (Sep 16) — [thread 2100218143625073088](https://threadreaderapp.com/thread/2100218143625073088.html)
- "This episode cost $102,725 and took 45 days to make." (Nov 13); "It cost $28,775 to make. To date, Nexus episodes have 62,479,089 views." (Oct 30) — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo)
- "We were spending $2,000 per DAY on generations for WEEKS on this film" because "We'd write a prompt and Seedance would do whatever it wanted. Wrong camera, wrong blocking, ships changing size between shots." (Oct 21) — [thread 2112899203701547153](https://threadreaderapp.com/thread/2112899203701547153.html)
- 2025 baseline **[OLDER]**: with Veo 3 in Google Flow, "roughly 20 cents a slot machine pull, and it takes about 20 generations per shot before a shot is good"; he asked the LLM for prompts "two or three at a time rather than all at once, because a model handed too much returns worse work." — [Saturation podcast notes](https://saturation.io/podcast/episode/pj-accetturo) **[READ]**

**His process, step by step (Jul 31 and Nov 13 threads) [READ][PRODUCTION]** — [thread 2083244298959798629](https://threadreaderapp.com/thread/2083244298959798629.html); [thread 2121249226575511854](https://threadreaderapp.com/thread/2121249226575511854.html)
- Script: he and a writing partner riff on a hook for hours; the transcribed meeting goes to Claude "to put it into screenplay format. I'm not a fan of AI writing but it's really just condensing what we've written". Then "I go through and create a shot list with claude of all the important beats".
- Look dev "always starts in Pinterest"; images are a mix of Seedream, GPT image and Midjourney. For characters: "You need to work hard to deviate from the pull towards the mean. 80% standard and 20% unexpected."
- Ingredients: "Tell Claude to list all the characters/props/vehicles you'll need to create character sheets for." They go "wide" with one image model and "deep (hi res)" on selects with another.
- Location plates: "use Seedream 5.5, a 21:9 aspect ratio, and prompt with as many anamorphic descriptors as you can. A huge part of the look from your footage is determined by your background plate."
- Then "have Claude split your script into scenes and then those scenes by 30 second sequences/prompts."
- Two-pass coverage: "run Dreamina 2.5 Seedance 30 seconds once and have it first generate a bunch of angles based on my shot list"; then "screenshot all the frames that he likes from the first generation, and then he uploads them back to the model to get SPECIFIC with the 'anchor images'". "The first animation pass lets you lock where everyone is, and the second pass has the screenshots anchor those locations but you can get deeper/closer coverage".
- Organisation: scenes laid out as grids on a canvas with the characters for each scene attached, so several animators work in parallel under one director.

**Verbatim prompt — 30-second battle coverage pass (Seedance 2.5 on Dreamina), from the Jul 31 thread [READ][PRODUCTION].** He says: "You can copy and paste my prompt into your claude so you understand the stucuture of the prompt." — [thread 2083244298959798629](https://threadreaderapp.com/thread/2083244298959798629.html)
```text
Characters: The Mother — pale ancient dragon, roughly twenty feet long, elephant-sized, feather-like white scales, antlered horns, amber-gold eyes, white whiskers, four clawed limbs, bursting out into a violent, sweeping assault across the camp. Camp marauders (multiple, throughout) — wolf-helm warriors, dark fur-trimmed hide armor, distinct appearance, headbutted, throwing smoke grenades, caught in fire, set aflame, and one attempting to shoot her before being seized. Weapon: Marauder muskets — one fired at the Mother before its wielder is seized. Multiple smoke grenades — pins pulled, thrown at the Mother, releasing purple smoke. Location: Leviathan Skull Encampment interior — colossal fossilized beast skull looming behind the action, firepits scattered through the camp, snow-covered ground, warm firelight against cold blue-grey stone. Scene context: Six-shot sequence, handheld throughout. Subject of every shot is the Mother's escalating rampage through the camp. Shot one: the Mother bursting out and headbutting several marauders. Shot two: marauders pulling smoke grenade pins and throwing them, purple smoke erupting. Shot three: the Mother curling back and smashing into a firepit, fire splashing across one of the smoke clouds. Shot four: the purple smoke igniting, marauders running and screaming while burning. Shot five: the Mother seizing a marauder attempting to shoot her. Shot six: she leaps and smashes him through the fossilized skull looming behind her. Geography locked: the Mother moves through the camp in a continuous rampage, the firepit and skull positioned within her path throughout. Dusk. Interior firelit, cold exterior light beyond. Handheld throughout. Anamorphic 21:9, asymmetrical framing. Wide shot, the Mother bursting out, headbutting marauders. She surges forward through the camp, swinging her head in wide arcs, cracking skulls and sending several marauders sprawling with each violent headbutt. Medium shot, marauders pulling grenade pins and throwing them. Several marauders yank pins from smoke grenades in a panicked scramble and hurl them at the Mother — the grenades burst open, thick plumes of purple smoke erupting outward and billowing across the space between them. Wide shot, the Mother curling back and smashing into a firepit. She twists her body and slams into a nearby firepit, sending a massive splash of fire and embers erupting outward, engulfing one of the drifting clouds of purple smoke. Wide shot, the purple smoke igniting into flame. The ignited smoke bursts violently, catching several marauders in the blast — they stagger and run, engulfed in fire, screaming as they stumble through the camp. Close on the Mother, seizing a marauder mid-aim. A marauder raises his musket and fires at her — before the shot can find purchase, she snatches him up in her jaws or claws in one swift motion. Wide shot, the Mother leaping and smashing him through the skull. She launches upward and hurls him bodily into the fossilized skull looming behind her, the impact shattering bone and driving him straight through the ancient structure. Sound design: the crack of skulls and bodies hitting the ground with each headbutt, the metallic pop and hiss of grenades releasing purple smoke, the roaring whoosh of fire erupting from the smashed firepit, a violent ignition as the purple smoke catches flame, panicked screaming from marauders engulfed in fire, the musket's crack, a wet seizing grab, the heavy impact and shattering crunch as the Mother smashes him through the skull, no music. Please add a lot more shots to add to the chaos, shaky camera, intense battle scene, quick angle changes, intense. Use these images as references and suggestions. Make sure you're cutting every few seconds from different angles, and there's just a general air of chaos and battle (they're firing at the dragon with their muskets) No music. quick editing.
```

**Verbatim prompt — 8-second acting beat with voice spec, posture lock and performance order, from the Sep 16 thread [READ][PRODUCTION].** Introduced with: "Never prompt emotions. Prompt behavior. Type 'she is afraid' and you get the cliche version of afraid. Bad: 'Jace feels sorry for the air-fish.' Good: 'Jace stops mid-stride. His eyes move cage to cage. Jaw tightens. He lowers the pistol a few inches.'" — [thread 2100218143625073088](https://threadreaderapp.com/thread/2100218143625073088.html). Shots two and the repeated lock lines are abridged where marked.
```text
SKY LINE HEIST - JACE REACTION / SABLE LOOK BACK BEAT
(NO MUSIC)
NO MUSIC. Generate absolutely no musical soundtrack, melody, instruments, tonal bed, or ambient music. Use only diegetic sound effects, ambience, dialogue, and foley written inside <>. Sound design only, no music.
@ jace - Look reference only. Dark tousled hair, blue eyes, black scarf mask over lower face the entire time, cream rolled-sleeve shirt under black suede vest, black fingerless gloves. NO weapon visible. BOTH ARMS FOLDED ACROSS HIS CHEST the entire time. Character appearance only.
JACE VOICE - Use Jace's established canonical voice. 27-year-old male, light casual working-class British accent, street-level London-adjacent ESTUARY, NOT cockney. Warm mid-range, youthful, relaxed, slightly rough with a light rasp. For this moment, the delivery is dry, tired, mildly incredulous younger-brother exasperation. Understated, not shouted.
@ sable - Look reference only. Dark hair loose and half braided, blue eyes, freckles, purple scarf mask UP over lower face the entire time, purple velvet military jacket with gold filigree over white blouse. ONE rapier only, using the pommel / handle as the striking weapon. Character appearance only.
@ tank_fish - Look reference only. Small schooling fish, 3 to 4 inches long, iridescent teal and gold scales, matching the kitchen reference fish. Creature only.
Scene context: SAME moving kitchen car during Sable's fish-tank-smashing sequence. Dark navy/teal walls with gold trim, black iron stoves, gold-framed glass side-wall fish cages / tanks. Freed fish fly through the room and in the foreground. Sable is smashing FISH CAGES ONLY. She is NOT striking any train windows, side windows, exterior glass, or architectural windows. She only hits the gold-framed fish cages / tanks mounted inside the kitchen car. 24 FPS real-time motion. Handheld camera, shallow depth of field, anamorphic 2.39:1, ARRI Alexa, full highlight/shadow rolloff, no lens flare.
JACE POSTURE HARD LOCK: Jace is STANDING UPRIGHT the entire time. BOTH FEET planted on the kitchen floor. He casually leans backward against the waist-high black iron stove with the BACK OF HIS WAIST / HIPS lightly pressed against it. His torso remains upright. BOTH ARMS stay folded across his chest.
FOUR SHOTS ONLY, 8 seconds total, 2 seconds each.
SHOT ONE, 2 sec, 24fps - MEDIUM CLOSE-UP ON JACE. He is standing against the stove, arms folded, fish flying through the extreme foreground. In the heavily blurred background, Sable SWINGS her rapier pommel into another FISH CAGE / TANK. The cage SHATTERS behind Jace. Jace WINCES at the sharp sound, eyes squeezing shut briefly, body still planted against the stove. Sable remains active and blurred in the background.
CUT -
[… SHOT TWO omitted: tired sigh through the nose, "IMPORTANT: his eyes stay OPEN during the sigh" …]
CUT -
SHOT THREE, 2 sec, 24fps - MEDIUM CLOSE-UP ON JACE, same position. Fish sweep through the foreground. Sable remains active in the blurred background near the fish cages. Jace turns his head toward Sable while staying leaned against the stove, arms still folded, and says with dry tired disbelief:
{Really, sis?}
DELIVERY: understated, mildly incredulous, younger-brother annoyance with warmth underneath. Estuary British accent. No shouting.
CUT -
SHOT FOUR, 2 sec, 24fps - MEDIUM CLOSE-UP HANDHELD PUSH-IN ON SABLE.
[…]
WINK HARD LOCK: exactly ONE eye closes. The other eye remains OPEN and fixed directly on Jace. This is a clear intentional wink, NOT a blink. Do NOT close both eyes. Do NOT repeat the wink.
PERFORMANCE ORDER:
FINISH FISH-CAGE SWING → SWING SWORD FLUIDLY OUT TO HER SIDE → LOOK DIRECTLY AT JACE → DEVIOUS SMILE WITH HER EYES → ONE SINGLE-EYE WINK.
Do not reverse the order.
[… SABLE PERFORMANCE LOCK / FISH CAGE LOCK / FOREGROUND FISH LOCK lines omitted …]
(NO MUSIC)
Sound design only, no music.
```

**More PJ Ace tips from the same threads [READ][PRODUCTION]**
- "Tip 2: One character sheet is not enough. Build a reference for every story state. Beaumont at the start and then Beaumont after he's splash with liquid gold." — [thread 2100218143625073088](https://threadreaderapp.com/thread/2100218143625073088.html)
- "Tip 3: Lock your scale. Goldie kept coming out comically oversized. The model had nothing to compare him to. So we made one clean shot of Jace holding Goldie on his shoulder. Plain cloud backdrop, proper lighting. We used it as a reference in every scene… Then we stated Goldie's size in inches as a hard rule. He never drifted again." — same thread
- "References first: Before any animation, we generated hundreds of image references. Every potential character, creature, location and prop." — same thread
- He distributes a Claude skill that "takes your script, splits it into 30-second sequences and writes the prompts for you" (Google Doc link in thread, not opened). — same thread
- Previs trick (Oct 21): "We had Claude run Blender for us" to block scale and camera, but Blender camera work is "stiff and unnatural", so "having Claude screenshot the blender sequences as storyboards and then re-writing our Seedance prompts on Dreamina, attaching storyboards… we don't actually upload a blender video at all… It made all the cuts and camera work feel way more natural." And: "It's also much cheaper to just add reference images than uploading reference videos." — [thread 2112899203701547153](https://threadreaderapp.com/thread/2112899203701547153.html)
- Gray-box sets (Sep 30): lock the location image first ("Base look in Midjourney. Then Nano Banana and Seedream 5 to edit it into 5 distinct variants"), then upload it to Claude with the Blender connector and "Ask for a low-poly, gray-boxed scale model"; "Nobody on our team had opened Blender before this film." His long prompts use blocks named ACTIVE REFERENCES (each ending "Location only." / "Character only." / "Prop only."), LOCATION MAP, and per-prop definitions. — [thread 2105285283298115670](https://threadreaderapp.com/thread/2105285283298115670.html)
- Nov 13 production prompt header shows his naming and lock conventions: `[NEXUS - PRISON BREAK - P1 SC5S - INT. MECHANIC BAY - … - CAMERA A, ENGINE ROOM - 28s - 8 SHOTS, ENTIRE SCENE HANDHELD … - v10]`, references declared as "the AUTHORITATIVE location. Architecture, materials and lighting only, not the framing", stills marked "REFERENCE ONLY, NEVER A SHOT… Never its framing, never a first or last frame", and lines such as "CAST LOCK, ABSOLUTE: ONLY TWO PEOPLE are in the bay for the whole scene", "COSTUME LOCK", "BRACELET LOCK", "FINAL LOOK LOCK". The "v10" suffix indicates ten prompt revisions. — [thread 2121249226575511854](https://threadreaderapp.com/thread/2121249226575511854.html)
- Close-up look line from the same thread: "Anamorphic 2.39:1, 21:9, no lens flare. Heavy grain. Very shallow DOF, lens close on the face. Near total darkness, a single low candle as the only light, tiny warm pool on the skin, deep crushed blacks everywhere else, no fill." — same thread
- On prompts as a moat **[OLDER, 2025 podcast]**: "Accetturo used to believe there was a moat around his prompts. He has since tested the prompts of every top AI filmmaker he could find, and none of them outperforms the others." Quote: "I don't think the moat is around the cinematic like look of things anymore because it's easy to prompt for that too. I think the moat is like top of funnel." — [Saturation podcast notes](https://saturation.io/podcast/episode/pj-accetturo) **[READ]**

**Gossip Goblin (Zach) — *The Patchwright*, as told to PJ Ace (May 13 thread; "10M+ views" per PJ) [READ][PRODUCTION]** — [thread 2054567105924899147](https://threadreaderapp.com/thread/2054567105924899147.html)
- "4 months of work for 20 minutes of film"; he had been "making 2 to 3 episodes a week in this universe for 11 months", with "tens of thousands of midjourney images to pull from… the accumulated story bible is doing a huge amount of the heavy lifting".
- "The real lever, though, isn't prompt syntax or some fancy JSON prompt. It's spending real time building custom profile codes that reflect your taste, then layering them with mood boards and style refs… Prompt templates alone don't really get you there."
- "no image starts in nano banana. Nano banana is just our photoshop." Midjourney for exploration ("v7 still beats 8.1 for this kind of work" in his view), Nano Banana to insert consistent characters into Midjourney "plate shots".
- "Whatever the default agent gives you is going to look like what it gave the next thousand people who asked." (the interrogation room became a panopticon).
- "Modular character coverage, not a master sheet": close-ups, mediums, wides and rear shots generated separately and assembled per shot: "back angle of the Patchwright, butcher character, environment plate, prompt."
- "no multi-shot, pure frame animations… They didn't use any omni-ref or multi-shot features." All animation in Kling; lip sync supplemented with Sync, described as "finicky".
- "baked something like 90% of the final grade into the images themselves"; "no upscaling. Every upscaler currently shipping exaggerates artifacts, oversharpens skin"; add grain "because AI's default surface is just too clean and waxy".
- "Every discernible line in The Patchwright is a real voice actor."
- "AI is not going to behave the way you want. It's like wet clay."; "An editor fluent in AI's specific failure modes might be the single most underrated role".

**Kavan the Kid — *The Chronicles of Bone* (Magnific original series), as told to PJ Ace (May 14 thread) [READ][PRODUCTION]** — [thread 2054926128314450129](https://threadreaderapp.com/thread/2054926128314450129.html)
- Multi-angle rule for character sheets: "Wides (for blocking), Mediums (for interaction), and Close-ups (for textures/markings)"; explicitly prompt unique identifiers ("solid white eyes", "facial scars").
- "Black Video" voice-consistency hack: generate a voice once in Seedance, extract it, "Convert your audio into a video of a solid black screen… black videos with audio are better for lip sync"; use clean audio with no background so the model adds room reverb from the visual prompt; "The black video provides the 'Voice Print,' but the text prompt provides the 'Emotion.'"; with several characters, 3–5 seconds of reference per character because reference video totals are capped at 15 seconds.
- Environment: four master angles of every set ("North, South, East, and West"), a clean fly-through video, screenshots re-uploaded to Nano Banana to "add HD textures", then used as the static location reference.
- Verbatim prompt and suffix:
```text
NO MUSIC NATURAL SOUND ONLY
extreme low angle close up shot of @ ORLA who has solid white eyes and no iris and @ VAREK ~ as he smirks and speaks " You are the last remaining Slade (short pause) sp do right by your families name." Use the volce from the reference video @ Video 1 for VAREK. Use the reference image @ Image 1 for their blocking positions and eye-line. Varek turns to face the door and places his black gloved hand on her shoulder and then walks away towards the door as the camera slowly pushes in on Orla's shocked face as she is looking. Masterful style fantasy film. The lighting and cinematography are masterful and expertly accomplished but slow and deliberate.
```
  Template: every prompt ends with "[Camera Type] Masterful style fantasy film. The lighting and cinematography are masterful and expertly accomplished but slow and deliberate." Only the camera move changes.
- Eyelines: generate a "background body" as an anchor for where a character must look; give characters short nicknames to tag voice to image reference.
- Takes: "For complex action, he might run 20-50 generations"; keep "golden fragments" (3 good seconds out of 15) and assemble in the edit.
- Violence wording: describe the action verb rather than result nouns such as "blood" or "gore". Note: PJ frames this as getting past safety filters; I record it as a disclosed practice, not a recommendation.

**Malik Zenger (Cannes-awarded music-video director, Higgsfield Originals) — 22-minute Viking film in 7 days, as told to PJ Ace (Apr 20 thread) [READ][PRODUCTION]; vendor-affiliated** — [thread 2046290571355156879](https://threadreaderapp.com/thread/2046290571355156879.html)
- "Face-Blur" hack: blur faces on wide-shot character reference sheets; "Left un-blurred, the model reads the miniature faces on the card and hallucinates exaggerated, cartoonish features onto the final video character."
- Location stress-testing: "certain 'beautiful' locations produced 'sloppy' character animations"; he tested five or six environments until characters moved realistically.
- Claude as "prompt architect": he describes a shot (e.g. "Handheld, narrow grain, Mel Gibson's Apocalypto style") and Claude writes the technical block; camera information goes before the action.
- Verbatim technical block for a character-sheet image:
```text
— TECHNICAL BLOCK —
Flat frontal fill lighting directly from camera position — even, soft, shadowless. Minimal contrast across face and body. No side light, no directional key light, no rim light, no dramatic shadows. The light should feel like a large softbox mounted directly above and around the camera lens, wrapping evenly around all surfaces. Neutral white light temperature.
Shot on ARRI Alexa Mini, Kodak Vision3 250D film emulation, subtle organic film grain. Natural skin with subsurface scattering, visible imperfections — pores, fine lines, uneven skin tone. Fabric texture captured naturally — rough weave, pilling, loose threads. Shallow depth of field with natural optical falloff on close-up view, full sharpness on full-body views. Clean silhouette edges, arms clearly separated from torso in full-body views. Consistent face, body proportions, clothing, and hair across all three angles. No text, no labels, no watermark, no other people, no props in hands, no colored lighting, no ornate decoration. No CGI look, no plastic skin, no airbrushing, […]
The image should feel like a behind-the-scenes wardrobe test photo from a Robert Eggers or Andrei Tarkovsky film — grounded, tactile, lived-in.
```

**Higgsfield's *Hellgrind* playbook (studio-published, summarised by PJ Ace, Aug 4 thread; "$500,000 feature film", prompts/keyframes/assets released) [READ][PRODUCTION]; vendor source** — [thread 2084717165387858371](https://threadreaderapp.com/thread/2084717165387858371.html)
- Asset = descriptor text + reference image; the descriptor "goes into every prompt, word for word".
- Character sheet = face close-up, full body front, full body back, "And the front full-body figure has no head… On wide shots the model kept taking the face from the small full-body figure on the sheet". Best-understood sheets have "a large portrait in 3/4 view".
- "Keep the sheet boring on purpose. Neutral grey background. Flat light. Real skin with visible pores… If you bake film grain and cinematic lenses into the sheet, the character will carry that look into every scene and stop reacting to new light."
- Wardrobe/scars/blood as masked point changes: "an image never runs through a model twice in full. Every extra pass destroys the texture and drifts the colors".
- Stress test: "Ten generations in different poses and different light. The character must be recognizable in ten out of ten… If the test fails, the problem is your description, not the model."
- Voice locked in the descriptor and pasted unchanged, example: "Voice: deep, gravelly bass-baritone; slow, calculated pacing; London street accent; menacing calm — he never raises his voice."
- Behaviour profile: one paragraph per hero written before shooting (how he moves, what his hands do, habits, how he breaks under pressure).
- Prompt skeleton, fixed order: header "EXACT N CHARACTERS — NO DUPLICATES"; character descriptions word for word; location references; a STRICT block; GEO SPATIAL LAYOUT; short scene context; action beat by beat; the same Style Prefix at the end. Closing tags: "Photoreal. NON-IP. [aspect ratio]. [duration]s. SFX only. NO CGI. Cinematic."
- Density: "up to three sentences per beat, eight to fourteen sentences for a fifteen-second prompt. If you overload a beat, the model smears it." "On difficult shots, a bilingual prompt (English first, Chinese below) makes the result noticeably more stable."
- GEO SPATIAL LAYOUT: a floor plan in a few lines, written once per scene and pasted unchanged into every shot; "Sides exist only from the camera: 'frame-left' and 'frame-right' — the model does not understand 'to the left of the hero.'" Positions from landmarks and in meters; state which line the camera never crosses.
- "The first second is always a wide shot… Remove that second, and characters start swapping places." Hack: "have someone say one short word — like 'hm' — during that second".
- Acting: "write behavior, not feelings"; give goal and obstacle and change tactics through the scene; "Write physics, not adjectives"; one line of unspoken intention marked INNER; phased blinking "one lazy blink → a quick DOUBLE-BLINK → one HARD reset-blink"; one micro-event every one or two seconds; "calming phrases like 'nobody moves' freeze the frame themselves".
- "Write actions only in positive form — the model ignores 'does NOT fall on his back,' or does the opposite; write 'falls on his stomach.'"
- Dialogue line format: "the voice and its emotion → the line in quotes → the physical action → the facial reaction", e.g. `Tense voice, low register — "We can't stay here" — he steps back from the table, eyes scanning the door, jaw locked.` Hard block: everyone speaks only the quoted line. Seam tricks: feed the tail of the previous line into the next prompt; "open every new generation with the line that closed the previous one".
- Iteration: "one line changes, everything else stays word for word", log every version; "the ten-to-fifteen rule: if a shot did not come together in that many iterations, the problem is not the wording. Simplify the shot".
- Hard action goes first: "he is ALREADY mid-swing, the door ALREADY cracking", with the approach as a separate shot. Crowds: one crowd asset, state the number ("20+"). Giants: a scale comparison in every prompt. Colour forks: "deep BLOOD-RED — NOT orange, NOT amber, NOT pink."
- Space transitions: both location assets in one prompt with a doorway and light contrast as the seam.
- Edit: "cut more aggressively than feels right, and plan to trim the first and last half-second of every clip — the edges drift." "SFX only. No music." is mandatory because music belongs to post.

**Gabe Michael (The Creative Possible, Substack) and Dave Clark [READ — free portion only; OLDER, July 2025]**
- Gabe Michael writes that he "first came across structured JSON prompting for Veo 3 from my friend and Promise Studios founder Dave Clark, who shared how he was formatting detailed JSON blocks to guide the look and feel of generative clips throughout a film project." His own verdict: "In my own tests, I've seen structured JSON prompts outperform natural language, but also the other way around. Structure matters, but format is flexible. I don't believe JSON is a magic key." The JSON example itself is behind the paywall. — [Should You Prompt in JSON?](https://creativepossible.substack.com/p/should-you-prompt-in-json) (Jul 25, 2025)
- His two formulas: `[Subject] in a [Location], shot with a [Shot Type] using [Camera Movement], in [Lighting Style].` with the example "A lone cowboy standing in the desert at sunset, shot with a medium wide shot using a slow dolly-in, in dramatic golden-hour lighting. Cinematic. 35mm Film. Muted Colors"; and a "5W + H" stack (WHO, WHAT "one physical moment", WHERE, WHEN, WHY/MOOD, HOW) with the example "An astronaut drifts weightless past stained-glass shards inside a shattered cathedral orbiting Mars, dusk red light pouring in, year 2125, slow dolly-in, 35mm lens, shallow DOF, 16:9, soft teal-orange grade." — [The Cinematic AI Prompt Method](https://creativepossible.substack.com/p/the-cinematic-ai-prompt-method) (Jul 7, 2025)

**Heather Cooper (Visually AI, Substack) [READ]**
- Still publishing in 2026; archive titles include "The four layers that actually make AI video work" (Apr 3), "How I built a Claude AI workflow that generates images and video on demand" (Apr 16), "The shift from prompting to agentic workflows" (Jun 16), "The video model race → Seedance 2.5, MiniMax H3, Flux 3 & Wan 3.0 have all launched" (Aug 31), "Claude Opus 5.5 for video → Six things it can do, and a brief you can copy" (Sep 29). Post bodies were not read. — [Visually AI archive](https://heatherbcooper.substack.com/archive)
- The one post read is from Dec 20, 2024 **[OLDER]** and shows her short-prompt style then, e.g. "A close-up tracking shot of a ballet dancer practicing alone in a sunlit studio. Natural light streams through tall windows, casting dramatic shadows. Camera circles smoothly around her as she performs a perfect pirouette. Shallow depth of field focusing on her serene expression. Shot on 85mm lens with soft, dreamy lighting". — [Evolving tools redefine AI video](https://heatherbcooper.substack.com/p/evolving-tools-redefine-ai-video)

**Other handles and community skills**
- Handles with the highest recorded like counts on prompt-with-output posts in Oct–Nov 2026 (as mirrored): @aimikoda (19,513; 3,281), @techhalla (18,124), @AIwithSynthia (10,056), @AIwithkhan (6,187), @Mayz1169 (5,165), @Scenario_gg (3,287), @auqibhabib (2,425), @CharaspowerAI (1,863), @GlitterPixely (1,542), @abxxai (1,017). **[READ via mirror]** — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- `smixs/visual-skills` (821 stars) requires a scene formula before any prompt: `desire + obstacle + geometry + gaze + rhythm`. Its example rewrite **[READ][ANECDOTE]**:
```text
Emotion: hunger as loneliness. Object: last sausage.
Final image: fridge light dying on his face.
Shot 1 · 0.0-1.6s · wide, 24mm, static
Dark kitchen. He stands with one hand on the fridge
door, not opening it. Only the wall clock moves.
Cut · 1.6-3.4s · medium, 50mm, push-in
The push starts the frame he sees the shelf is empty
— that is what changed. Cold blue light, jaw sets,
one stomach growl, then nothing.
Cut · 3.4-5.0s · macro, 100mm
Two fingers close on the last sausage. Half-beat hold.
Door swings shut, the light dies on his face.
```
  — [smixs/visual-skills README](https://github.com/smixs/visual-skills)
- `DirectorSKILL` (464 stars) encodes: subtext breakdown → beat sheet → shot list → keyframe prompts → image-to-video motion prompts → continuity bible → QC/repair. **[READ]** — [wuwangzhang1216/DirectorSKILL](https://github.com/wuwangzhang1216/DirectorSKILL)

### Inferences
- Three independent sources (PJ Ace's own series, Higgsfield's *Hellgrind* playbook, the Seedance corpus templates) state the same rule in nearly the same words: write behaviour, not emotion. That is the strongest cross-confirmed prompting lesson in this research.
- The working professionals disagree on multi-shot generation: PJ Ace leans on 30-second multi-shot passes with anchor screenshots, while Gossip Goblin refuses multi-shot and reference features entirely for control. Both report large audiences, so this is a style/cost trade-off, not a settled best practice.
- "Prompt" in 2026 professional use means a versioned production document (v10 in a header, logged iterations), mostly drafted by an LLM from a script and a shot list, not a hand-typed sentence.
- Nearly every disclosed workflow is sponsored by the tool it uses; budgets, view counts and "we solved it" claims are self-reported.

### Gaps
- No 2026 disclosures found or read for The Dor Brothers, Nem Perez, Tim Simmons / Theoretically Media, Matt Wolfe, Curious Refuge, MattVidPro, Rory Flynn, Jon Finger, Halim Alrasihi, Christopher Fryant, László Gaál, Billy Boman, Blaine Brown, Ari Kuschnir, Uncanny Harry, Dustin Hollywood, Machine Cinema or Escape.ai creators; YouTube content was not read.
- Dave Clark appears only second-hand (via Gabe Michael, 2025).
- The Google Docs holding PJ Ace's Claude skill and Blender guide, the Hellgrind asset pack (Style Prefix and GEO example were images), and the paywalled parts of Gabe Michael's posts were not read.
- pjace.beehiiv.com returned 403, so his newsletter posts remain unread.

---

## 3. Hacks: JSON, meta-prompting, camera tokens, anti-AI look, contact sheets, chains, acting, fights, wardrobe, 9:16

### Takeaway
The best-evidenced hacks are structural: timed beats with one action each, named reference tokens with an explicit **do-not-inherit** list, a storyboard sheet fed back as a reference, and realism bought by **listing camera defects of a named consumer device while switching cinematic polish off**. JSON prompting is contested and its evidence is weak and old.

### Cited Findings

**Timeline / multi-shot scripting [CORPUS]** — [LearnPrompt timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- Keep segments 2–5 seconds; write closed intervals that touch (`0-4s`, `4-8s`) and sum to the stated duration: "Declaring 30 seconds but listing only 24 makes the model stretch the last beat to fill the gap."
- "Give each segment exactly one main action. Two actions in one segment get half-finished at both ends."
- Hand state over explicitly between segments (opening state, main event, ending state).
- Order of blocks: global (duration, aspect, style) → fixed (characters, wardrobe, props, location) → timeline → global negatives last.
- "Timing to 0.01s precision without an audio input. Text-only generation resolves to about 0.5s, so finer numbers only add noise."
- Put camera terminology in English in the segment header even when the prose is in another language ("Mixed headers hold better than fully translated ones").

**Consistent character and wardrobe [CORPUS]** — [LearnPrompt identity-lock template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/character-reference-lock.md)
- Name each reference with a stable token (`@image1`, `@location1`, `@hands1`) and reuse it verbatim.
- Enumerate what to inherit instead of "keep her consistent"; one cited case lists thirteen attributes (identity, features, face shape, skin tone, apparent age, hairstyle, hair colour, height, build, body proportion, clothing, footwear, overall bearing).
- "Always add the do-not-inherit clause. Without it the reference's background, pose and lighting come along."
- Wardrobe: "Compressing wardrobe into same outfit" fails; "Every working case in the corpus breaks the outfit into individually named garments and accessories."
- Counter-intuitive: "Repeating wardrobe and hairstyle inside every segment… triggers appearance mutation between beats; state it once in the fixed block and add a whole-clip lock line." — [timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- "Uploading a reference without any textual lock. The model then treats it as a style reference, not an identity reference."
- Identity "drifts hardest during head turns, occlusion and fast motion"; restate the same-face requirement for those segments.
- Sketch references need "use only as design blueprints, render as fully realistic live-action humans, or the line-art survives into the video."

**Storyboard grid / contact sheet → video [CORPUS, 14 cases]** — [LearnPrompt storyboard template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/storyboard-grid-to-video.md)
- Two stages: an image model makes one sheet of numbered panels; the sheet is then the video model's reference and "owns order, framing and timing".
- Tie panel count to runtime in the image prompt (example header `TOTAL VIDEO TIME: 12 SECONDS`, `8 SHOTS`, footer `8 shots × 1.5s = 12 seconds`); plan 1.5–3 seconds per panel.
- Give character sheet and storyboard separate jobs and say which wins: `Do not copy any pose or layout from the Master Character Set`.
- Video-prompt rules quoted from a case: `Follow the sequence exactly from 1 to 8`, `One shot per panel, approximately 1.5 seconds each`, `No skipped steps`.
- Pitfalls: timecodes drawn on the sheet get rendered into the video (write `No timestamps`); panels that describe a picture without movement come out as a slideshow (`Every panel must contain visible motion`).
- 3×3 contact sheet from one input image (Nano Banana Pro, Nov 2025): page now read; the full verbatim prompt is under "Second-pass additions" below. **[READ]** — [YouMind prompt 724](https://youmind.com/prompts/33-cinematic-storyboard-contact-sheet-from-one-input-image-724)
- A ComfyUI community workflow does the same with Nano Banana: nine variations from one prompt plus reference, then regenerate the chosen frame at higher quality. **[SNIPPET]** — [comfy.org 3x3 Contact Sheet](https://comfy.org/es/hub/workflows/3x3-contact-sheet/)
- Verbatim opening of a 2×2 variant from the open-source Nano Banana Pro library (10,000+ prompts, sourced mainly from X): "Photorealistic cinematic contact sheet in a perfect 1:1 square format, arranged as a clean 2x2 grid of four separate photographs. Thin white gutters separate the panels. Each panel is a complete, independently readable outdoor scene… Subject: use the supplied reference image as the identity reference. Preserve the subject's facial features, hairstyle, skin tone, body proportions and recognizable identity across all four panels." Each panel then gets pose, outfit, light, and "Camera at chest height, 35mm lens". — [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)

**Anti-AI look, handheld and imperfection cues**
- [CORPUS, 132 cases] "Buy believability with camera defects. Name a specific consumer camera era, list its flaws as requirements, and switch cinematic polish off by hand." Defect vocabulary: "hand shake, focus hunting, exposure breathing, drifting composition, uneven zooms, occasional accidental face cropping." Named devices cited: "mini DV camcorder, 16mm, VHS, iPhone 16 Pro, chest-mounted action cam. A named device carries a whole optical signature that the word realistic does not." Explicit off-switches: "no cinematic emulation, no stabiliser, no film-style camera moves, no beauty filter, no skin smoothing." — [LearnPrompt handheld UGC template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/handheld-ugc-vlog.md)
- Same template: "Asking for handheld authenticity and 4K cinematic lighting in the same prompt… the result lands in plastic territory"; and cap the tightest framing at chest-up "because big close-ups expose AI faces".
- [SHOWN+LIKES, 6,187 likes on 2026-10-27, Seedance 2.5, @AIwithkhan] verbatim camera block and closing block of a text-only DV-camcorder prompt — https://x.com/AIwithkhan/status/2092971211169100048 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts):
```text
CAMERA / VISUAL AESTHETIC
Raw personal footage casually recorded by a friend on an early-2000s consumer DV camcorder.
Strong handheld shake, imperfect framing, autofocus hunting, exposure shifts, occasional motion blur, faded colors, soft digital detail, mild noise, accidental zooms and natural camera imperfections.
No stabilization, drone footage, gimbal movement, dramatic lighting or polished commercial cinematography.
[…]
FINAL FEEL
The entire video should feel like a forgotten summer recording from the early 2000s.
Warm, feminine, casual, slightly playful, intimate and nostalgic.
No dramatic events, no exaggerated acting, no model poses and no polished cinematic shots.
The realism should come from ordinary surroundings, natural expressions, small accidents, realistic environmental movement and imperfect camcorder operation.
```
- [RETEST] That same "Seoul summer vlog" case and a "Mini DV Coffee ASMR Vlog" case were re-run on MiniMax H3 Max and judged "reproduced" (scores 75.7 and 77.3). — [LearnPrompt cross-model retests](https://github.com/LearnPrompt/awesome-seedance#-cross-model-retests)
- [SHOWN+LIKES, 18,124 likes] the phrase set "No film look, no cinematic grade, no grain recipe… Feels like a neighbor filmed it" and "auto exposure, slightly crushed highlights, ordinary digital noise" (prompt B above).
- [SHOWN+LIKES, 1,017 likes on 2026-10-27, Seedance 2.5, @abxxai] UGC ad that opens "A 15-second vertical (9:16) ultra-photorealistic close-up vlog clip, filmed on a phone held at arm's length. Not an ad. A girl talking to her own camera at the end of the day, the way people actually film themselves." with "No ring light, no fill, no glam lighting", "one quick autofocus hunt between her face and the jar", "Freckles, pores and natural under-eye shadows stay visible". — https://x.com/abxxai/status/2095179656802844727 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- [ANECDOTE] [OLDER — about 13 months old, Sora 2; medium.com returned 403, still unread] A Medium author reports vague "subtle handheld shake" was inconsistent, while naming a camera model (an iPhone 16 Pro) gave small organic imperfections. — [Medium, @arshthakkar127](https://medium.com/@arshthakkar127/the-secret-language-sora-2-understands-how-i-finally-made-my-ai-videos-stop-looking-like-bad-cgi-a883fa4008ad) **[SNIPPET]**
- Image-side variant [SHOWN+LIKES, 2,646 likes on 2026-10-27, GPT Image 2.5, @DeepBlueX0]: the whole prompt is `Vertical 3×3 failed photos × {Character}`; asking for failed photos makes the model invent motion blur, finger occlusion, awkward crops and mid-blink faces. — https://x.com/DeepBlueX0/status/2099481521983995971 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)

**"Shot on" camera / lens tokens**
- In the high-like prompts, lens language appears as focal length "feel" per shot rather than camera-body brand names: "35mm feel, moderate depth of field", "85mm feel, shallow focus", "100mm macro feel", "ultra-wide 18mm feel, gentle handheld breathing" (cafe reshoot prompt, 3,287 likes), and "Camera at chest height, 35mm lens" in image contact sheets. — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts); [YouMind-OpenLab repo](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- For realism the tokens that carry weight are consumer devices and eras (see above), not cinema bodies. — [LearnPrompt handheld UGC template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/handheld-ugc-vlog.md)

**Real acting, emotion and dialogue [CORPUS]** — [LearnPrompt dialogue template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/dialogue-performance-beats.md)
- "Write the reaction as a chain, not a checklist: hears it, brief pause to understand, expression starts to shift, body follows, residue of the previous expression lingers, then the next state. Listing eyebrows, eyes, nose and mouth separately produces sticker-style switching."
- "Asking for a blush yields a uniform pink filter; asking for the eyes to look away, the mouth corner to slip, the speech to slow and the hand to pause yields shyness."
- Declare the spoken language on its own line and wrap the line in quotes or braces; tag the speaker; end each beat with an explicit end state.
- "A line longer than roughly eight words in a three-second beat will desync. Shorten the line before touching anything else."
- "Two characters speaking in the same beat splits the lip-sync budget. Give one the line and the other a physical reaction."
- Continuous dialogue needs `no silent moments and no voice-over`, "otherwise the model delivers music plus a mouth moving."
- "Proper nouns and digits are the least reliable part of any generated line. Move brand names and numbers out of the dialogue and into on-screen text added in post."
- Independent agreement **[READ]**: CinePrompt field note (quotes under "Second-pass additions" below). — [CinePrompt field notes](https://cineprompt.io/field-notes/prompting-for-performance)
- [SNIPPET] "Most bad lip sync comes from giving it too many performance notes, not too few." — [seedance.tv blog](https://www.seedance.tv/blog/seedance-2-0-lip-sync) (vendor-adjacent)

**Re-angling an existing take (coverage from one performance) [SHOWN+LIKES, 3,287 likes on 2026-10-27, Seedance 2.5 video edit, @Scenario_gg]** — https://x.com/Scenario_gg/status/2102365054389899695 via [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts). Key blocks verbatim:
```text
ONE FINISHED TAKE, RE-PHOTOGRAPHED
@video1 is one finished take: a single locked-off wide, 19.53 s, with its original audio, a young man at an outdoor cafe table talking to one camera. Do not restage, re-perform, re-time or reinterpret it. Re-photograph the identical event from thirteen new camera positions, as if thirteen extra cameras had been rolling around him in the same moment. […] Keep the audio of @video1 unchanged and in sync.
DO NOT CHANGE
Performance, body, hands and what they hold, head angle, eyeline, lip movement, blink timing, movement speed, action start and end times, lighting, exposure, white balance, colour grade, wardrobe, props, set. The only variable is camera position and lens.
SPEECH WINDOWS (measured from the audio of @video1)
SPEAKING: 0.00-1.65, 2.05-4.80, 5.95-6.90, 9.65-11.75, […]
EYELINE RULE
He performed to ONE camera, the A-camera […] He never looks for or turns toward a new camera.
TEMPO RULE
Real time, 1:1 with @video1. No speed ramps, added slow motion, freeze frames or time remaps.
```

**Action and fight scenes [CORPUS, 127 cases filed / 40 analysed]** — [LearnPrompt combat template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/combat-choreography.md)
- "Fights read as real when the prompt specifies biomechanics, contact points and an attack chain. Adjectives like epic produce two people swinging at air."
- Write chains: "straight punch into hook into low kick, met with parry, slip under, check, then an immediate counter body kick", plus "no passive waiting, idle stance, reset, teleportation or position jumps."
- Ban ragdolling in words; one case writes "NEVER ragdoll, NEVER limp, NEVER floppy, core always engaged, every movement has muscle intention".
- "Orbit the camera around the contact point and say that the camera and background rotate rather than the characters spinning".
- Lock weapon count and grip (two blades total, hands only behind the guard).
- "Over-cutting. Beyond about four segments in a 7 to 10 second fight, the action stops being legible."
- State the gore ceiling, or "Safety filtering then softens the whole sequence"; one case substitutes "black digital particles and glitch fragments and writes No blood".
- Add an explicit do-not-cross-the-axis line.
- Conflicting advice [SNIPPET, vendor blogs]: generate one distinct combat action per clip and build the exchange in the edit. — [seedance2pro.io fight guide](https://seedance2pro.io/zh/blog/seedance-2-fight-scene-guide); the 30-second single-generation horror fight in prompt D (2,425 likes) contradicts this for Seedance 2.5.

**Fixing morphing and failed shots**
- Name cuts as cuts: "Name every cut as a hard cut, not a morph" (prompt E) and "Connect selected cuts through similar shapes or motion vectors, without morphing" (20-shot montage). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- Community failure manual: two or more distinct failures in one clip "means the shot is over-scoped"; at three, "it is three shots". After three failed generations "stop editing the prompt" and re-plan. Worked example: an 8-second shot carrying a face, a hand action and an occlusion is split into three 3–4 s shots so that "the disappearance becomes an edit". **[ANECDOTE: one author's manual, no output evidence]** — [DirectorSKILL failure-modes.md](https://github.com/wuwangzhang1216/DirectorSKILL/blob/main/references/failure-modes.md)
- Same manual maps vague complaints to causes: "it looks like AI" → melting geometry, then hands/eyes/teeth, then rubbery speed; "it feels fake" → weight, contact, gravity. — [DirectorSKILL failure-modes.md](https://github.com/wuwangzhang1216/DirectorSKILL/blob/main/references/failure-modes.md)
- **[READ]** One practitioner article argues longer negative prompts rarely fix physics problems and can make output more sterile; name the single flaw you see (details under "Second-pass additions"). — [HackerNoon](https://hackernoon.com/negative-prompts-dont-fix-ai-video-glitches-heres-the-checklist-that-does)

**Start/end frames, chaining and extending**
- "Use the provided image as the exact starting frame" plus an explicit END FRAME block (prompt H, 2,357 likes). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- [SNIPPET] [OLDER — Kling 2.6] Using one clip's final frame as the next clip's input to build longer sequences. — [fal.ai Kling 2.6 guide](https://fal.ai/learn/devs/kling-2-6-pro-prompt-guide) (vendor)
- [SNIPPET] Generate stills of every shot first, use them as references, then tie shots together with start and end frames. — [Jonny Elwyn, Beginner's Guide to AI Video](https://jonnyelwyn.co.uk/film-and-video-editing/the-beginners-guide-to-ai-video/)
- Extend seams are a named failure class ("Visible seam, pose reset, or pulse at an extend point"). — [DirectorSKILL failure-modes.md](https://github.com/wuwangzhang1216/DirectorSKILL/blob/main/references/failure-modes.md)

**Meta-prompting with an LLM as prompt writer**
- The most widely packaged 2026 form is "template + any chat LLM": the user pastes a block and the LLM returns a model-ready prompt. Verbatim wrapper: "I want to make a clip scripted second by second. [It shows: a courier delivering the last order of the night through neon-lit rain.] [Total length 15 seconds, vertical 9:16.] Using the prompt template below, rewrite it into one ready-to-use Seedance video prompt for me:" followed by the template's guidance, structure and pitfalls. — [LearnPrompt timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- System-prompt-style "skills" for coding agents are the 2026 equivalent of shared system prompts: `dexhunter/seedance2-skill` (4,633 stars), `songguoxs/seedance-prompt-skill` (3,048), `smixs/visual-skills` (821), `jnMetaCode/ai-shortfilm-prompts` (584), `DirectorSKILL` (464), `Rylaispirit/cinematic-video-prompt-skill` (217). — [GitHub search API](https://api.github.com/search/repositories?q=seedance+prompts&sort=stars)
- Verbatim operating stance from one such skill: "Act as a working director and previs supervisor, not a critic and not a prompt decorator… The enemy is adjective soup. `cinematic, dramatic, masterpiece, 8K` tells a model nothing about where the camera is, what the body does, where the action ends, or what must not change. Replace it with observable physical description and explicit constraints." — [DirectorSKILL SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)
- Caveat from a blind evaluation of screenwriting skills: every skill's draft came "夹着编号和自检表" (mixed with numbering and self-check tables) that must be deleted before handing to the video model. — [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills)

**JSON prompting [mostly OLDER — Veo 3 era, 2025]**
- Claims in favour are blog-level; one guide cites a single developer's informal numbers (about 4.2 vs 1.6 iterations). **[SNIPPET][ANECDOTE]** — [dev.to, yigit-konur](https://dev.to/yigit-konur/best-practices-of-json-prompting-for-video-generation-models-examples-for-veo-31-1mc0)
- What a typical viral Veo 3 JSON prompt looked like **[READ] [OLDER — posted Jul 9, 2025]**; opening of the example on a dev.to "JSON format hack" post (no engagement count captured, no controlled comparison on the page):
```json
{
 "shot": {
 "composition": "Medium tracking shot, 50mm lens, shot on RED V-Raptor 8K with Netflix-approved HDR setup, shallow depth of field",
 "camera_motion": "smooth Steadicam walk-along, slight handheld bounce for naturalistic rhythm",
 "frame_rate": "24fps",
 "film_grain": "clean digital with film-emulated LUT for warmth and vibrancy"
 },
 "scene": {
 "location": "a quiet urban street bathed in early morning sunlight",
 "time_of_day": "early morning",
 "environment": "empty sidewalks, golden sunlight reflecting off puddles and windows, occasional birds fluttering by, street slightly wet from overnight rain"
 },
 "cinematography": {
 "lighting": "natural golden-hour lighting with soft HDR bounce, gentle lens flare through morning haze",
 "tone": "playful, stylish, vibrant",
 "notes": "STRICTLY NO on-screen subtitles, lyrics, captions, or text overlays. Final render must be clean visual-only."
 }
}
```
  (subject, visual_details and audio objects omitted here; full text at source) — [dev.to, therealmrmumba](https://dev.to/therealmrmumba/how-to-create-any-google-veo-3-video-styles-with-json-format-hack-1ond)
- The vc.ru "BUSTED" test and Gabe Michael's Substack essay were read in the second pass; see "Second-pass additions" below. **[READ]**
- None of the ten highest-like 2026 prompts I recorded uses JSON; they use labelled plain-text blocks (TIMELINE, AUDIO, [LOCK], CAMERA RULES). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)

**Vertical 9:16**
- Declared in the first line together with duration ("A 15-second vertical (9:16)… clip", "[Total length 15 seconds, vertical 9:16.]"). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts); [LearnPrompt timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- [SNIPPET, vendor blogs] Compose for 9:16 from the first prompt instead of cropping horizontal; favour close-ups and mediums because wides feel distant on a phone. — [invideo micro-drama guide](https://invideo.io/blog/ai-micro-drama/)
- Wrong aspect/cropped heads is a named failure code (F17). — [DirectorSKILL failure-modes.md](https://github.com/wuwangzhang1216/DirectorSKILL/blob/main/references/failure-modes.md)

**Series / micro-drama production**
- A curated list of 121 agent skills for AI short drama (script adaptation, episode outlines, hooks and paywall points, storyboards, character assets, video prompts) ran blind evals: in round 1 (2026-10-18) four screenwriting skills beat a no-skill control in all three runs under two AI judges; in round 3 (2026-10-31, 60-episode series skeletons) only four skills were ranked top-five and above the control by both judges, and six ranked below the control. Judges were LLMs and disagreed on 298 of 630 pairs in round 3. — [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills)

**Second-pass additions (pages read directly after the network opened)**

*3×3 contact sheet — verbatim [READ][SHOWN+LIKES] [OLDER — published Nov 29, 2025; Nano Banana Pro].* Credited on the page to X user "@松果先森" (original language Chinese, shown in English translation); page lists 3.8K likes, 1.3M views, 4.2K bookmarks, 548 shares. — [YouMind prompt 724](https://youmind.com/prompts/33-cinematic-storyboard-contact-sheet-from-one-input-image-724)
```text
Analyze the entire composition of the input image. Identify all key subjects present (whether a single person, group/couple, vehicle, or specific object) and their spatial relationships/interactions.
Generate a coherent 3×3 "contact sheet" grid that shows 9 different shots of exactly these subjects within the same environment.
You must adapt standard cinematic shot types to fit the content (for example, if it's a group, keep the group together; if it's an object, frame the entire object):
Row 1 (establishing the environment):
Extreme long shot (ELS): the subject appears small within a vast environment.
Long shot (LS): the full subject or group is visible from top to bottom (head to toe / wheels to roof).
Medium long shot (American shot / three-quarter): framed from above the knees (for people) or a 3/4 view (for objects).
Row 2 (core coverage):
4. Medium shot (MS): framed from the waist up (or the central core of an object). Focus on interaction/action.
5. Medium close-up (MCU): framed from the chest up. An intimate framing of the main subject.
6. Close-up (CU): tightly framed on the face or the "front" of the object.
Row 3 (details and angles):
7. Extreme close-up (ECU): intense focus on key features (eyes, hands, signs, textures) with macro-like detail.
8. Low-angle shot (worm's-eye): look up at the subject from ground level (epic/heroic feeling).
9. High-angle shot (bird's-eye): look down on the subject from above.
Ensure strict consistency: the same person/object, same clothing, and same lighting must appear in all 9 panels. Depth of field should vary realistically (with background blur in close-up shots).
Create a professional 3×3 cinematic storyboard grid with 9 panels.
The grid should present a specific subject/scene from the input image across a full range of focal lengths.
Top row: wide environmental shot, full-body view, 3/4 cropped (knees-up).
Middle row: waist-up view, chest-up view, face/front close-up.
Bottom row: macro details, low angle, high angle.
All frames must have photo-realistic textures, consistent cinematic color grading, and correct framing tailored to the number and type of subjects or objects being analyzed.
```

*Contact-sheet logic applied to video in 2026 [READ][PRODUCTION]:* PJ Ace's team runs one 30-second multi-angle pass, screenshots the best frames and re-uploads them as "anchor images" for a second, closer pass; and replaces reference videos with storyboard screenshots because "It's also much cheaper to just add reference images than uploading reference videos." — [thread 2083244298959798629](https://threadreaderapp.com/thread/2083244298959798629.html); [thread 2112899203701547153](https://threadreaderapp.com/thread/2112899203701547153.html)

*JSON prompting — now read at source [READ] [OLDER, 2025, Veo 3 era]*
- A vc.ru author (posted 03.12.2025) took a public JSON prompt and generated it twice: once as JSON, once rewritten as plain structured text "without curly braces and junk parameters like length or FPS". Result (my translation): the videos were very close in quality and scene logic, and any difference looked like the model's natural variance. Three myths he lists: that Veo "understands code better"; that JSON gives higher image quality; and that fields like `duration: 3 seconds`, `fps: 60`, `resolution: 4k` are obeyed in the web interface (he notes they are interface/API settings, not prompt text). He concedes JSON's one real benefit is forcing the writer to structure the scene. Single author, one comparison. **[ANECDOTE]** — [vc.ru: JSON-промты в VEO 3 - BUSTED](https://vc.ru/ai/2630266-json-promting-mify-i-realnost)
- Gabe Michael (Jul 25, 2025): the method is "use a language model to generate your visual prompt in JSON format"; "Some are using actual JSON objects sent through APIs. Others are writing text that looks like JSON to stay organized. And some argue that it doesn't matter much at all, because Veo often does whatever it wants anyway. That last part isn't wrong." Verdict: "Structure matters, but format is flexible." — [The Creative Possible](https://creativepossible.substack.com/p/should-you-prompt-in-json)
- Gossip Goblin, 2026: "The real lever, though, isn't prompt syntax or some fancy JSON prompt." — [thread 2054567105924899147](https://threadreaderapp.com/thread/2054567105924899147.html)

*Acting and emotion — now read at source [READ]*
- CinePrompt field note (March 4, 2026), author's own tests, no outputs shown **[ANECDOTE]**: "Physical description over emotional labels. Every time. Across every model." Examples: "'slight smile, eyes narrowed, chin tilted down' gets closer on Runway and Kling than any emotional adjective will"; "'Arms crossed, shoulders raised, weight shifted to back foot' works better" than "Defensive posture"; "'Slowly runs fingers through hair while looking away' outperforms 'nervously plays with hair' on four of five models"; "'A woman experiencing grief' is a vibe request. 'A woman with red-rimmed eyes, mouth pressed into a thin line, staring at something in her hands that the camera cannot see' is a direction." — [CinePrompt: The face works. The performance doesn't.](https://cineprompt.io/field-notes/prompting-for-performance)
- Same note, per model (as of March 2026): Veo 3.1 "interprets emotional keywords as atmosphere, not as facial direction… 'Melancholy' in a Veo prompt changes the lighting, the color grade, the pace of ambient motion"; Kling 3.0 "defaults to neutral beauty… Reference images with the desired expression carry more weight than text description"; Seedance 2.0 holds identity best but "emotional range is narrow"; state transitions (calm → startled) are the hardest because most models "average the two states into a blended expression". Also: "Gaze direction is promptable. Gaze meaning is not." and "A person sitting alone at a table set for two communicates something no amount of facial expression prompting will match."
- The same rule from two production teams: PJ Ace ("Never prompt emotions. Prompt behavior.") and *Hellgrind* ("write behavior, not feelings… Write physics, not adjectives", INNER monologue line, phased blinking, micro-event every 1–2 s, positive-form actions only). Full quotes in section 2. — [thread 2100218143625073088](https://threadreaderapp.com/thread/2100218143625073088.html); [thread 2084717165387858371](https://threadreaderapp.com/thread/2084717165387858371.html)

*Negative prompts and glitch repair — now read at source [READ][ANECDOTE]* — Frank Houbre, founder of a filmmaker tool (ScreenWeaver), Aug 7, 2026 — [HackerNoon](https://hackernoon.com/negative-prompts-dont-fix-ai-video-glitches-heres-the-checklist-that-does)
- "A negative prompt tells the model what a frame should not look like. It says nothing about what a sequence of frames should not do."
- "a negative prompt earns its place only when it names an exact, recurring flaw ('warped product label,' 'duplicate cable,' 'six fingers on left hand'), never a vague quality wish. Vague negative prompts written like a checklist against bad 2023-era outputs are mostly dead weight on 2026 models".
- His order of operations: shorten the clip ("A 3-4 second segment that cuts on action hides far less than an 8-second take"); isolate the one failing element; use motion tools/sliders before text; lock a reference or seed for the unstable element; rewrite the positive prompt to be specific about motion; only then add one exact negative; "Review at full resolution, not the compressed preview. Drift hides in compression."
- He says this "explains almost every 'why does my negative prompt not work' thread on Discord and Reddit right now" (second-hand reference to Reddit; threads not seen).

*More production hacks read in the second pass [READ][PRODUCTION]* (full quotes and URLs in section 2)
- Headless full-body figure and blurred small faces on character sheets, so wide shots stop borrowing a tiny blurry face (Hellgrind; Malik Zenger).
- Boring, flat-lit, grey-background character sheets; the cinema look lives in locations and video prompts (Hellgrind).
- A reference per story state (clean vs gold-splashed) rather than one sheet (PJ Ace); masked point edits for wardrobe changes, never a second full pass through a model (Hellgrind).
- Scale lock: one clean reference of creature next to human plus size in inches (PJ Ace); scale comparison in every prompt for giants (Hellgrind).
- GEO SPATIAL LAYOUT floor plan pasted unchanged into every shot of a scene; sides given as frame-left/frame-right; first second always a wide (Hellgrind).
- "NO MUSIC… Sound design only" at the top and bottom of prompts; music added in post (PJ Ace, Kavan, Hellgrind).
- Voice consistency: fixed voice descriptor pasted verbatim (Hellgrind; PJ Ace's "JACE VOICE" block) or a short clean voice clip wrapped as a black-screen video reference (Kavan).
- Bilingual prompt (English, then Chinese) for difficult Seedance shots (Hellgrind; single-source claim).
- Start hard actions already in progress ("ALREADY mid-swing") and make the approach a separate shot (Hellgrind).
- Trim the first and last half-second of every clip; no upscalers; add grain; bake ~90% of the grade into the stills (Hellgrind; Gossip Goblin).
- Gray-box 3D previs via an LLM driving Blender, then screenshots as storyboards instead of video references (PJ Ace).

### Inferences
- Positive locks plus scoped negatives ("inherit X; do not inherit background, pose, lighting") look more load-bearing than long generic negative prompts.
- "Imperfection" works when it is specified as device behaviour (autofocus hunt, auto exposure, pinch-zoom) rather than as an adjective; this also explains the older anecdote that "subtle handheld shake" was unreliable.
- For narrative series, the storyboard-sheet-as-reference method and the fixed-block-once rule are the two techniques most directly aimed at cross-shot consistency.

### Gaps
- No verbatim JSON prompt with shown results and no 2026 test of JSON vs prose on current models.
- No community LLM system prompt from a named filmmaker was read in full: PJ Ace's and Higgsfield's Claude skills sit in Google Docs / download packs that I did not open.
- Nothing on clip-extension settings, seeds, or LoRA/ComfyUI consistency workflows from primary community posts.

---

## 4. What does not work / myths

### Takeaway
Community sources agree that quality tags and mood adjectives ("cinematic", "epic", "8K", "masterpiece") do nothing useful in current video models, and that a prompt which worked once is not proof: in the one public retest set, about a quarter of popular prompts degraded or failed on a second model.

### Cited Findings
- "Banned everywhere: `cinematic` · `epic` · `stunning` · `masterpiece` · `beautiful lighting` · `dynamic camera` · `he is sad`. Each one is a placeholder for a detail the writer failed to invent, and not one of them renders." **[ANECDOTE: author position]** — [smixs/visual-skills](https://github.com/smixs/visual-skills)
- "`cinematic, dramatic, masterpiece, 8K` tells a model nothing about where the camera is, what the body does, where the action ends, or what must not change." — [DirectorSKILL SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)
- A tool-maker's blog that claims "tens of thousands of generations across LTX-Video, Veo 3.1, Kling, and Grok 3" lists: "'Masterpiece, best quality, 8k, ultra detailed' — does nothing, wastes tokens"; "'Cinematic shot' — too vague, the model picks something"; "'Beautiful composition' — does nothing useful"; and "'Cinematic' doesn't work. 'Moody chiaroscuro lit by single candle from below' works." Its bad-prompt example ends "…cinematic composition, 8k, masterpiece, trending on artstation". Same page notes one model "Loves cinematic vocabulary. 'Anamorphic,' 'shallow depth of field,' 'film grain' all work." No data shown. **[READ][ANECDOTE]** — [loremotion blog](https://loremotion.pages.dev/blog/ai-video-prompt-engineering-guide)
- A second vendor blog makes the same "8K/masterpiece" point. **[SNIPPET]** (page downloaded but the specific sentence was not located in my check) — [dev.to, genra_ai](https://dev.to/genra_ai/how-to-write-ai-video-prompts-that-actually-work-2026-guide-33jn)
- Working professionals do still use camera-body and stock tokens inside otherwise concrete prompts: "anamorphic 2.39:1, ARRI Alexa, full highlight/shadow rolloff, no lens flare" (PJ Ace) and "Shot on ARRI Alexa Mini, Kodak Vision3 250D film emulation, subtle organic film grain" (Malik Zenger's sheet block). **[READ][PRODUCTION]** — [thread 2100218143625073088](https://threadreaderapp.com/thread/2100218143625073088.html); [thread 2046290571355156879](https://threadreaderapp.com/thread/2046290571355156879.html)
- Negative phrasing of actions fails: "the model ignores 'does NOT fall on his back,' or does the opposite; write 'falls on his stomach.'"; and vague negative lists are "mostly dead weight on 2026 models". **[READ]** — [thread 2084717165387858371](https://threadreaderapp.com/thread/2084717165387858371.html); [HackerNoon](https://hackernoon.com/negative-prompts-dont-fix-ai-video-glitches-heres-the-checklist-that-does)
- JSON as a quality booster: one side-by-side test found no meaningful difference (2025, Veo 3); Gossip Goblin dismisses "some fancy JSON prompt" as the lever. **[READ]** — [vc.ru](https://vc.ru/ai/2630266-json-promting-mify-i-realnost); [thread 2054567105924899147](https://threadreaderapp.com/thread/2054567105924899147.html)
- "AI is cheap": PJ Ace reports $28,775 to $102,725 per episode and "AI ≠ Cheap". Upscaling as a finishing step is rejected by Gossip Goblin ("exaggerates artifacts, oversharpens skin"). **[READ][PRODUCTION]** — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo); [thread 2054567105924899147](https://threadreaderapp.com/thread/2054567105924899147.html)
- Caveat: several high-like prompts still contain words such as "Ultra-realistic cinematic macro shot" and "cinematic color grading" (prompt G) or "ultra-photorealistic" (UGC ad), always alongside concrete physical description. — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- [RETEST] 481 cases re-run (494 runs): 363 reproduced, 123 degraded, 8 failed. Reproduction rate 73% on MiniMax H3 Max (243 runs) and 74% on Grok Imagine (240 runs). "A prompt that only ever worked once, for its author, on one model, is a screenshot; a prompt that survives a re-run is a method." Example of a degraded one: "Frozen Time and Rewind in a 1950s Diner" (score 63.9). Judging method is the curator's own scoring. — [LearnPrompt cross-model retests](https://github.com/LearnPrompt/awesome-seedance#-cross-model-retests)
- Emotion labels fail: "he is sad" is banned; a blush request "yields a uniform pink filter"; listing facial parts separately "produces sticker-style switching". — [smixs/visual-skills](https://github.com/smixs/visual-skills); [LearnPrompt dialogue template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/dialogue-performance-beats.md)
- "Epic fight scene" produces "two people swinging at air"; scale should be "bought with reference objects and low angles rather than words like massive". — [LearnPrompt combat template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/combat-choreography.md); [LearnPrompt README](https://github.com/LearnPrompt/awesome-seedance)
- Stating a duration without segmenting it; over-precise timecodes; repeating wardrobe in every beat; mixing handheld realism with "4K cinematic lighting"; using "same outfit" as a wardrobe lock; uploading references with no text lock. — [LearnPrompt templates](https://github.com/LearnPrompt/awesome-seedance/tree/main/docs/templates/en)
- Prompt quality is not the differentiator for reach: PJ Accetturo "tested the prompts of every top AI filmmaker he could find, and none of them outperforms the others"; "Stop guarding your prompts and guard the hook." **[READ] [OLDER, 2025]** — [Saturation podcast page](https://saturation.io/podcast/episode/pj-accetturo)
- Asking for a whole film in one prompt: a HackerNoon piece titled "Can AI Make a Whole Movie From One Prompt? Here's Where It Breaks" exists; content not read. **[SNIPPET]** — [HackerNoon](https://hackernoon.com/can-ai-make-a-whole-movie-from-one-prompt-heres-where-it-breaks)
- A Skool community post claims character consistency is "a solved problem"; other sources found in the same search do not support that. **[SNIPPET][ANECDOTE]** — [Skool AI Film Hub](https://www.skool.com/ai-film-hub-7110)

### Inferences
- "8K/masterpiece is useless" is an agreed position among prompt-tool authors, but I found no controlled A/B test, so it is consensus, not proof; quality words appear harmless when concrete detail is present.
- A 73–74% cross-model reproduction rate implies any prompt manual should present structures and expect roughly one in four copied prompts to need adaptation per model.

### Gaps
- No Reddit "this is a myth" threads could be read. No A/B evidence on long keyword soups, negative prompts, or seed tricks for late-2026 models.

---

## 5. Paid prompt packs, marketplaces and "secret/leaked" prompts versus free resources

### Takeaway
Evidence is thin and not video-specific, but it points one way: large free, source-linked libraries with outputs exist, top practitioners publish full production prompts for free as marketing, and the one buyer account read says paid packs are largely repackaged public posts. I found no community evidence that "secret" or "leaked" prompts outperform free ones.

### Cited Findings
- Free libraries with provenance: 1,130 source-checked Seedance cases with 494 public retests; 10,000+ Nano Banana Pro prompts "Free & open source"; a multi-model library where each prompt comes "with its real output and source". — [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance); [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts); [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts)
- One marketing consultant (Lilach Bullock, 2026 site) bought five packs in one week, priced £9 to £67 — **these were ChatGPT packs for small-business content, not video packs** (correction to my first-pass summary). Her words: "Many sellers scraped their '200 secret prompts' from public Reddit threads, Twitter posts, and free blog content, then repackaged it with a nice cover and a countdown timer." "The price tells you almost nothing about the quality." Buying test: ask for three sample prompts; pay only if they contain "specific structure, sequencing, or context you wouldn't have thought to include". "A pack more than a year or two old is worth testing rather than trusting." She sells her own services on the same page. **[READ][ANECDOTE]** — [lilachbullock.com](https://www.lilachbullock.com/ai-prompt-packs-worth-buying/)
- Working filmmakers give their material away as marketing: PJ Ace publishes prompts weekly and a free Claude skill ("You get to copy our entire playbook each week"); Higgsfield "opened-sourced all the prompts, keyframes, and assets" for *Hellgrind*. PJ's bio also sells: "Steal my playbook & 100x views on your AI videos". **[READ]** — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo); [thread 2084717165387858371](https://threadreaderapp.com/thread/2084717165387858371.html)
- PJ Accetturo's stated view that prompts are not a moat (section 4) is the clearest creator statement against "secret prompt" value. **[READ]** — [Saturation podcast notes](https://saturation.io/podcast/episode/pj-accetturo)
- Price points seen on sales pages: a $19 bundle of "5,000+" video prompts; a subscription at $8.99 a month. Reviews of video prompt packs that surfaced read as promotional, with order links and upsells. **[SNIPPET]** — [getly.store listing](https://www.getly.store/product/5000-ai-video-prompt-bundle-cinematic-viral-reels-anime-horror-fan); [Gumroad listing](https://thinkaiprompt.gumroad.com/l/jkhvch); [digitips review](https://digitips.beehiiv.com/p/mega-prompt-ad6c)
- The free libraries are not neutral either: awesome-seedance funnels to goodcase.ai, the Nano Banana library to YouMind, and the short-drama list's maintainer runs a paid script site (disclosed in the README: "它不影响收录和排名"). — [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance); [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills)
- Many low-star "prompt" repositories are API-reseller advertising rather than prompt collections (repo descriptions quote per-image and per-second prices). — [GitHub search API](https://api.github.com/search/repositories?q=sora+2+prompts&sort=stars)

### Inferences
- With verbatim, source-linked, retested prompts available at no cost, the residual value of a paid pack is curation and onboarding, not secrecy.

### Gaps
- No Reddit or creator-community discussion of paid packs or PromptBase-style marketplaces could be read; no data on "leaked system prompt" claims for video tools. I did not look for leaked material, per the constraints.

---

## 6. Newsletters, Discords and channels worth following

### Takeaway
The sources I could confirm as active and prompt-dense in late 2026 are PJ Ace's weekly process threads, a handful of daily-updated GitHub libraries that mirror X posts with provenance, Heather Cooper's and Gabe Michael's Substacks, and CinePrompt's field notes. Discords, YouTube channels and the communities named in the brief could not be assessed.

### Cited Findings
- Actively maintained, source-linked libraries (last push within days of 2026-12-04): ai-boost/awesome-image-video-prompts (2026-12-01), LearnPrompt/awesome-seedance (2026-12-04, "Case data syncs daily"), ZeroLu/awesome-seedance (2026-12-04), YouMind-OpenLab/awesome-seedance-2-prompts (2026-11-28), UnderleveledBuilder/awesome-short-drama-skills (2026-11-30). — [GitHub search API](https://api.github.com/search/repositories?q=ai+video+prompts+cinematic&sort=stars)
- The ai-boost list also indexes community skills and a MiniMax H3 case library (`SkyNotSilent/awesome-MiniMax-H3-cases`, `liyue-aigc/seedance-2-5-video-director`). — [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts)
- X accounts whose prompt-with-output posts ranked highest in those mirrors (Oct–Nov 2026): @aimikoda, @techhalla, @AIwithSynthia, @AIwithkhan, @Mayz1169, @Scenario_gg, @auqibhabib, @CharaspowerAI, @GlitterPixely, @abxxai, @DeepBlueX0. — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- **[READ]** @PJaccetturo on X / Thread Reader: weekly "Prompts & Process" threads with full production prompts (Jun–Nov 2026), plus breakdowns of other filmmakers; free newsletter claimed at "18,000+ other readers" (newsletter site itself returned 403). — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo)
- **[READ]** Visually AI by Heather Cooper (Substack): active through Oct 2026 with model-race roundups and Claude-driven workflow posts (titles in section 2). — [Visually AI archive](https://heatherbcooper.substack.com/archive)
- **[READ]** The Creative Possible by Gabe Michael (Substack): cinematography-first prompt method; key posts partly paywalled; the two posts read are from July 2025. — [The Cinematic AI Prompt Method](https://creativepossible.substack.com/p/the-cinematic-ai-prompt-method)
- **[READ]** CinePrompt Field Notes: a numbered series decomposing vague words ("cinematic", "emotional") into promptable components, with per-model notes; run by a prompt-builder product. — [CinePrompt field notes](https://cineprompt.io/field-notes/prompting-for-performance)
- **[READ]** Editor Jonny Elwyn's newsletter list recommends "AIography – AI news and apps for video professionals", described as covering "the latest news, tools, techniques & creators in AI filmmaking", and "Cut/daily – All things Post-Production with an AI edge". — [Jonny Elwyn newsletter list](https://jonnyelwyn.co.uk/film-and-video-editing/the-best-video-editing-and-colour-grading-newsletters/)
- Creators named in the threads read, worth following on their own channels (not verified beyond the threads): Gossip Goblin (Zach), @Kavanthekid, @TheoDudley, @chriscapelyt, Malik Zenger. — [Thread Reader: @PJaccetturo](https://threadreaderapp.com/user/PJaccetturo)
- Earlier first-pass leads, unchanged: **[SNIPPET]** — [pjace.beehiiv.com](https://pjace.beehiiv.com/p/oops-we-started-the-next-trend-7160f3eff5d53162); [heatherbcooper.substack.com](https://heatherbcooper.substack.com/p/evolving-tools-redefine-ai-video); [creativepossible.substack.com](https://creativepossible.substack.com/p/the-cinematic-ai-prompt-method); [Jonny Elwyn newsletter list](https://jonnyelwyn.co.uk/film-and-video-editing/the-best-video-editing-and-colour-grading-newsletters/)
- Community leads: Skool groups "AI Filmmaking Crew" and "AI Film School" surfaced; one Skool career group posts a weekly "Best AI Films This Week" thread on X. **[SNIPPET]** — [Skool AI Filmmaking Crew](https://www.skool.com/ai-filmmaking-crew-7139); [Skool AI Filmmakers career group](https://www.skool.com/aifilmmakerscareeragents)

### Inferences
- In late 2026 the fastest-updating open "community memory" appears to be GitHub awesome-lists that mirror X, more than long-form newsletters.

### Gaps
- Machine Cinema, Theoretically Media, Curious Refuge, Escape.ai and any Discord server could not be confirmed as current or assessed; the only audience figure obtained is PJ Ace's self-reported newsletter count.
- Reddit could not be read directly (automated fetches refused; not circumvented). medium.com and pjace.beehiiv.com answered 403 and were left. YouTube descriptions/transcripts were not attempted.
