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
- **No Reddit data at all** (r/aivideo, r/VEO3, r/SoraAi, r/KlingAI_Videos, r/runwayml, r/StableDiffusion, r/comfyui, r/midjourney, r/Filmmakers, r/singularity): reddit.com fetches were refused and search did not index threads. Upvote-ranked findings must come from another researcher or a session with reddit.com allowed.
- I did not open the X posts themselves; like counts and "verbatim" status rely on the mirrors' own claims.
- ComfyUI/open-weights (Wan, LTX) workflows and Midjourney video prompt practice were not found.

---

## 2. What respected AI filmmakers and educators publish as their workflows

### Takeaway
I could verify almost nothing first-hand about the named creators; the only one with usable (secondary) detail is PJ Accetturo, whose disclosed method is LLM-written scripts and prompts plus heavy regeneration, and who reportedly concluded that the hook matters more than the prompt. Who is "currently influential" in Dec 2026 is better evidenced by X handles with high-like prompt posts than by the 2024–25 names in the brief.

### Cited Findings
- PJ Accetturo ("PJ Ace"): a May 2025 podcast episode describes his process as using ChatGPT to write scripts and turn them into Veo 3 prompts, then generating clips; press coverage says he also uses Gemini and Midjourney and that each clip often needs many regenerations. **[SNIPPET] [OLDER — mid-2025]** — [Pocket Casts episode page](https://pocketcasts.com/podcast/the-startup-ideas-podcast/0ee144c0-205a-013a-d5de-0acc26574db2/google-veo3-create-viral-videos-in-45-minutes-full-tutorial/4a12ba03-6ed6-4373-8680-80706d2b65a0); [Business Insider NL](https://www.businessinsider.nl/the-filmmaker-behind-the-ai-generated-kalshi-ad-built-an-ai-studio-it-didnt-kick-off-until-veo-3-launched/)
- His own newsletter describes the Kalshi NBA Finals spot as a two-day build that starts with "write a rough script", and claims 30M+ views from the workflow (self-reported). **[SNIPPET] [OLDER]** — [PJ's Newsletter](https://pjace.beehiiv.com/p/i-can-t-believe-disney-allowed-us-to-run-this-ai-ad-during-the-nba-finals-f77e73388ab4ca62)
- A podcast description reports he came to see the hook, not the prompts, as the real advantage, noting prompts from top AI filmmakers did not outperform one another. **[SNIPPET]** — [Saturation podcast page](https://saturation.io/podcast/episode/pj-accetturo)
- Handles with the highest recorded like counts on prompt-with-output posts in Oct–Nov 2026 (as mirrored): @aimikoda (19,513; 3,281), @techhalla (18,124), @AIwithSynthia (10,056), @AIwithkhan (6,187), @Mayz1169 (5,165), @Scenario_gg (3,287), @auqibhabib (2,425), @CharaspowerAI (1,863), @GlitterPixely (1,542), @abxxai (1,017). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- Heather Cooper publishes a Substack that covers AI video tooling ("Evolving tools redefine AI video" surfaced in search); content not read. **[SNIPPET]** — [heatherbcooper.substack.com](https://heatherbcooper.substack.com/p/evolving-tools-redefine-ai-video)
- A community "director" skill encodes a workflow many educators describe: subtext breakdown → beat sheet → shot list → keyframe prompts → image-to-video motion prompts → continuity bible → QC/repair, with the rule that the "enemy is adjective soup". — [wuwangzhang1216/DirectorSKILL SKILL.md](https://github.com/wuwangzhang1216/DirectorSKILL) (464 stars, MIT, last push 2026-08-31)
- `smixs/visual-skills` (821 stars) argues "Model syntax is worth nothing until the dramaturgy is there" and requires a scene formula before any prompt: `desire + obstacle + geometry + gaze + rhythm`. Its example rewrite:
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
— [smixs/visual-skills README](https://github.com/smixs/visual-skills) **[ANECDOTE: author's own before/after, no engagement metric]**

### Inferences
- The publicly rewarded "formula" has shifted from named gurus' secret prompts to openly shared structured shot lists; several 2024–25 names in the brief did not surface in any 2026 result I could reach, which may reflect my blocked sources rather than their relevance.
- Accetturo's reported conclusion (hook over prompt) is consistent with the like data: the top posts are strong comedic premises executed with a standard structure.

### Gaps
- **No verified 2026 disclosures** found for Dave Clark, The Dor Brothers, Nem Perez, Tim Simmons / Theoretically Media, Matt Wolfe, Curious Refuge, MattVidPro, Rory Flynn, Jon Finger, Halim Alrasihi, Christopher Fryant, László Gaál, Billy Boman, Blaine Brown, Ari Kuschnir, Uncanny Harry, Dustin Hollywood, Machine Cinema or Escape.ai creators. One targeted search returned nothing about them; YouTube, X, Substack and beehiiv were unreachable.
- The Accetturo prompt thread itself (threadreaderapp) could not be opened, so no verbatim prompt of his is recorded.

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
- 3×3 contact sheet from one input image (Nano Banana Pro): a prompt dated 2025-11-29 builds a nine-panel grid keeping identity, clothing and lighting consistent with a row-by-row shot plan (establishing wide on top; macro, low- and high-angle on the bottom). **[SNIPPET] [OLDER — Nov 2025]; verbatim text not retrievable (host blocked).** — [YouMind prompt 724](https://youmind.com/prompts/33-cinematic-storyboard-contact-sheet-from-one-input-image-724)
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
- [ANECDOTE] [OLDER — about 13 months old, Sora 2] A Medium author reports vague "subtle handheld shake" was inconsistent, while naming a camera model (an iPhone 16 Pro) gave small organic imperfections. — [Medium, @arshthakkar127](https://medium.com/@arshthakkar127/the-secret-language-sora-2-understands-how-i-finally-made-my-ai-videos-stop-looking-like-bad-cgi-a883fa4008ad) **[SNIPPET]**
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
- Independent agreement [SNIPPET]: a practitioner field note says emotion words in Veo mostly shift lighting and pacing, and "slight smile, eyes narrowed, chin tilted down" gets closer on Runway and Kling than any emotional adjective. — [CinePrompt field notes](https://cineprompt.io/field-notes/prompting-for-performance)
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
- [SNIPPET] One blog argues longer negative prompts rarely fix physics problems and can make output more sterile; name the single flaw you see. — [HackerNoon](https://hackernoon.com/negative-prompts-dont-fix-ai-video-glitches-heres-the-checklist-that-does)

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
- A Russian-language video-test article titled "JSON-промты в VEO 3 - BUSTED" argues the advantages are overstated. **[SNIPPET]** — [vc.ru](https://vc.ru/ai/2630266-json-promting-mify-i-realnost)
- A Substack essay asks "Should you prompt in JSON?" (verdict not read). **[SNIPPET]** — [The Creative Possible](https://creativepossible.substack.com/p/should-you-prompt-in-json)
- None of the ten highest-like 2026 prompts I recorded uses JSON; they use labelled plain-text blocks (TIMELINE, AUDIO, [LOCK], CAMERA RULES). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)

**Vertical 9:16**
- Declared in the first line together with duration ("A 15-second vertical (9:16)… clip", "[Total length 15 seconds, vertical 9:16.]"). — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts); [LearnPrompt timeline template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/timeline-shot-script.md)
- [SNIPPET, vendor blogs] Compose for 9:16 from the first prompt instead of cropping horizontal; favour close-ups and mediums because wides feel distant on a phone. — [invideo micro-drama guide](https://invideo.io/blog/ai-micro-drama/)
- Wrong aspect/cropped heads is a named failure code (F17). — [DirectorSKILL failure-modes.md](https://github.com/wuwangzhang1216/DirectorSKILL/blob/main/references/failure-modes.md)

**Series / micro-drama production**
- A curated list of 121 agent skills for AI short drama (script adaptation, episode outlines, hooks and paywall points, storyboards, character assets, video prompts) ran blind evals: in round 1 (2026-10-18) four screenwriting skills beat a no-skill control in all three runs under two AI judges; in round 3 (2026-10-31, 60-episode series skeletons) only four skills were ranked top-five and above the control by both judges, and six ranked below the control. Judges were LLMs and disagreed on 298 of 630 pairs in round 3. — [awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills)

### Inferences
- Positive locks plus scoped negatives ("inherit X; do not inherit background, pose, lighting") look more load-bearing than long generic negative prompts.
- "Imperfection" works when it is specified as device behaviour (autofocus hunt, auto exposure, pinch-zoom) rather than as an adjective; this also explains the older anecdote that "subtle handheld shake" was unreliable.
- For narrative series, the storyboard-sheet-as-reference method and the fixed-block-once rule are the two techniques most directly aimed at cross-shot consistency.

### Gaps
- No verbatim JSON prompt with shown results and no 2026 test of JSON vs prose on current models.
- No verbatim 3×3 contact-sheet prompt (source host blocked); no community LLM system prompt from a named filmmaker.
- Nothing on clip-extension settings, seeds, or LoRA/ComfyUI consistency workflows from primary community posts.

---

## 4. What does not work / myths

### Takeaway
Community sources agree that quality tags and mood adjectives ("cinematic", "epic", "8K", "masterpiece") do nothing useful in current video models, and that a prompt which worked once is not proof: in the one public retest set, about a quarter of popular prompts degraded or failed on a second model.

### Cited Findings
- "Banned everywhere: `cinematic` · `epic` · `stunning` · `masterpiece` · `beautiful lighting` · `dynamic camera` · `he is sad`. Each one is a placeholder for a detail the writer failed to invent, and not one of them renders." **[ANECDOTE: author position]** — [smixs/visual-skills](https://github.com/smixs/visual-skills)
- "`cinematic, dramatic, masterpiece, 8K` tells a model nothing about where the camera is, what the body does, where the action ends, or what must not change." — [DirectorSKILL SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)
- Blog guides say stacking "8K" and "masterpiece" at the end of a video prompt does almost nothing and that these are leftovers from image-generation workflows; one contrasts "Cinematic" (does not work) with "Moody chiaroscuro lit by single candle from below" (works). **[SNIPPET]** — [dev.to, genra_ai](https://dev.to/genra_ai/how-to-write-ai-video-prompts-that-actually-work-2026-guide-33jn); [loremotion blog](https://loremotion.pages.dev/blog/ai-video-prompt-engineering-guide)
- Caveat: several high-like prompts still contain words such as "Ultra-realistic cinematic macro shot" and "cinematic color grading" (prompt G) or "ultra-photorealistic" (UGC ad), always alongside concrete physical description. — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- [RETEST] 481 cases re-run (494 runs): 363 reproduced, 123 degraded, 8 failed. Reproduction rate 73% on MiniMax H3 Max (243 runs) and 74% on Grok Imagine (240 runs). "A prompt that only ever worked once, for its author, on one model, is a screenshot; a prompt that survives a re-run is a method." Example of a degraded one: "Frozen Time and Rewind in a 1950s Diner" (score 63.9). Judging method is the curator's own scoring. — [LearnPrompt cross-model retests](https://github.com/LearnPrompt/awesome-seedance#-cross-model-retests)
- Emotion labels fail: "he is sad" is banned; a blush request "yields a uniform pink filter"; listing facial parts separately "produces sticker-style switching". — [smixs/visual-skills](https://github.com/smixs/visual-skills); [LearnPrompt dialogue template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/dialogue-performance-beats.md)
- "Epic fight scene" produces "two people swinging at air"; scale should be "bought with reference objects and low angles rather than words like massive". — [LearnPrompt combat template](https://github.com/LearnPrompt/awesome-seedance/blob/main/docs/templates/en/combat-choreography.md); [LearnPrompt README](https://github.com/LearnPrompt/awesome-seedance)
- Stating a duration without segmenting it; over-precise timecodes; repeating wardrobe in every beat; mixing handheld realism with "4K cinematic lighting"; using "same outfit" as a wardrobe lock; uploading references with no text lock. — [LearnPrompt templates](https://github.com/LearnPrompt/awesome-seedance/tree/main/docs/templates/en)
- Prompt quality is not the differentiator for reach: reported view that prompts from top AI filmmakers did not outperform one another and the hook mattered. **[SNIPPET]** — [Saturation podcast page](https://saturation.io/podcast/episode/pj-accetturo)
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
Evidence is thin, but what exists points one way: large free, source-linked libraries with outputs now exist, while paid packs are reported (by one buyer) to be largely repackaged public posts. I found no community evidence that "secret" or "leaked" prompts outperform free ones.

### Cited Findings
- Free libraries with provenance: 1,130 source-checked Seedance cases with 494 public retests; 10,000+ Nano Banana Pro prompts "Free & open source"; a multi-model library where each prompt comes "with its real output and source". — [LearnPrompt/awesome-seedance](https://github.com/LearnPrompt/awesome-seedance); [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts); [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts)
- One blogger who bought five packs says many sellers scraped their "200 secret prompts" from public Reddit threads, Twitter posts and free blogs, and that a pack can still help a beginner who needs a starting point; packs more than a year or two old should be tested, not trusted. **[SNIPPET][ANECDOTE]** — [lilachbullock.com](https://www.lilachbullock.com/ai-prompt-packs-worth-buying/)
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
I could not verify the usual newsletter/Discord recommendations. What I can evidence is a set of actively maintained GitHub libraries and the X accounts they mirror; treat everything else below as leads.

### Cited Findings
- Actively maintained, source-linked libraries (last push within days of 2026-12-04): ai-boost/awesome-image-video-prompts (2026-12-01), LearnPrompt/awesome-seedance (2026-12-04, "Case data syncs daily"), ZeroLu/awesome-seedance (2026-12-04), YouMind-OpenLab/awesome-seedance-2-prompts (2026-11-28), UnderleveledBuilder/awesome-short-drama-skills (2026-11-30). — [GitHub search API](https://api.github.com/search/repositories?q=ai+video+prompts+cinematic&sort=stars)
- The ai-boost list also indexes community skills and a MiniMax H3 case library (`SkyNotSilent/awesome-MiniMax-H3-cases`, `liyue-aigc/seedance-2-5-video-director`). — [ai-boost/awesome-image-video-prompts](https://github.com/ai-boost/awesome-image-video-prompts)
- X accounts whose prompt-with-output posts ranked highest in those mirrors (Oct–Nov 2026): @aimikoda, @techhalla, @AIwithSynthia, @AIwithkhan, @Mayz1169, @Scenario_gg, @auqibhabib, @CharaspowerAI, @GlitterPixely, @abxxai, @DeepBlueX0. — [ai-boost mirror](https://github.com/ai-boost/awesome-image-video-prompts)
- Newsletter leads (existence only, content unread): PJ's Newsletter – AI Filmmaking (beehiiv); Heather Cooper's Substack; The Creative Possible (Substack, "The Cinematic AI Prompt Method"); AIography, described on one personal blog's list as a free newsletter on news, tools, techniques and creators in AI filmmaking. **[SNIPPET]** — [pjace.beehiiv.com](https://pjace.beehiiv.com/p/oops-we-started-the-next-trend-7160f3eff5d53162); [heatherbcooper.substack.com](https://heatherbcooper.substack.com/p/evolving-tools-redefine-ai-video); [creativepossible.substack.com](https://creativepossible.substack.com/p/the-cinematic-ai-prompt-method); [Jonny Elwyn newsletter list](https://jonnyelwyn.co.uk/film-and-video-editing/the-best-video-editing-and-colour-grading-newsletters/)
- Community leads: Skool groups "AI Filmmaking Crew" and "AI Film School" surfaced; one Skool career group posts a weekly "Best AI Films This Week" thread on X. **[SNIPPET]** — [Skool AI Filmmaking Crew](https://www.skool.com/ai-filmmaking-crew-7139); [Skool AI Filmmakers career group](https://www.skool.com/aifilmmakerscareeragents)
- Field-notes style blog on performance prompting: CinePrompt. **[SNIPPET]** — [cineprompt.io field notes](https://cineprompt.io/field-notes/prompting-for-performance)

### Inferences
- In late 2026 the fastest-updating open "community memory" appears to be GitHub awesome-lists that mirror X, more than long-form newsletters.

### Gaps
- Machine Cinema, Theoretically Media, Curious Refuge, Escape.ai and any Discord server could not be confirmed as current or assessed; no subscriber counts or activity levels were obtained for any newsletter.
- Hosts that would need to be allowed to close the main gaps: reddit.com, x.com or threadreaderapp.com, substack.com subdomains, beehiiv.com, medium.com, youmind.com, youtube.com.
