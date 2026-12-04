# Prompting techniques for Western AI video models (Google Veo / Flow / Gemini Omni, OpenAI Sora, Runway) — state as of 4 Dec 2026

**Read this first — how reliable these notes are**

- Research date: 2026-12-04. Sources are open web only.
- **Network limitation:** this session could only open `cloud.google.com`, `github.com` and `raw.githubusercontent.com`. These hosts were blocked: `cookbook.openai.com`, `help.runwayml.com`, `runway.com`, `ai.google.dev`, `docs.cloud.google.com`, `deepmind.google`. Anything from those hosts below comes from **search-engine summaries of the page, not from reading the page**, and is tagged **[search summary]**.
- Tags used on every finding:
  - **[read directly]** — I opened the source and read the text myself (only the Sora 2 cookbook notebook, pulled from OpenAI's GitHub repo).
  - **[fetched, model-extracted]** — the page was fetched and a small model extracted the text; prompts are very likely verbatim but were not checked character by character by me.
  - **[search summary]** — claim comes from a search-result summary; the exact page among the listed links is sometimes ambiguous. Treat as a lead to verify.
  - **[community, unverified]** — blog/GitHub/creator claim with no shown test.
- **No Runway prompt in this file is verbatim from Runway**, because Runway's sites were unreachable. That is the largest gap.
- I did not run any prompt in any model. "Tested" below only means "published in the vendor's own guide alongside an output", as stated per item.

---

## 1. What are the current model versions and specs as of late 2026?

### Takeaway
The landscape changed sharply in 2026: **OpenAI discontinued Sora** (app/web on 26 Apr 2026, API on 24 Sep 2026), so Sora 2 prompting is now historical reference rather than a usable tool. Google's newest video model is **Gemini Omni Flash** (launched at I/O, May 2026; versions 1.1 and 1.2 are referenced by third parties) sitting alongside **Veo 3.1** in Google Flow; no "Veo 4" exists per the sources found. Runway's flagship remains **Gen-4.5** (no Gen-5 found), plus Aleph (a "2.0" is reported by third parties) and Act-Two.

### Cited Findings

**OpenAI Sora — discontinued**
- OpenAI's Help Center states the Sora web and app experiences were discontinued on April 26, 2026, and the Sora API on September 24, 2026; data is permanently deleted after any final export window. [search summary] — [OpenAI Help: What to know about the Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
- Leonardo.Ai says Sora 2 and Sora 2 Pro are no longer available on its platform after a provider-side change by OpenAI. [search summary] — [Leonardo.ai Sora prompt guide](https://www.leonardo.ai/news/sora-prompt-guide)
- OpenAI gave no reason in its notices; one third-party page attributes to the Wall Street Journal a report that compute and staff were redirected to productivity tools. Secondhand, unconfirmed. [search summary] — [invideo: Sora 2, what it was, why it ended](https://invideo.io/blog/sora-ai-video-generator/)
- No Sora version newer than Sora 2 / Sora 2 Pro was found. [search summary] — [pixelbin Sora prompt guide](https://www.pixelbin.io/blog/sora-prompt-guide)
- Last documented Sora 2 API specs (cookbook, "Updated - March 2026") [read directly] — [OpenAI Cookbook notebook on GitHub](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb):
  - Models: `sora-2`, `sora-2-pro`.
  - Sizes: sora-2 → 720x1280, 1280x720. sora-2-pro → also 1024x1792, 1792x1024, 1080x1920, 1920x1080.
  - `seconds`: "4", "8", "12", "16", "20" (default "4").
  - Up to two uploaded characters per generation (Characters API; reference clip MP4, 2–4 s, 720p–1080p, 16:9 or 9:16). The guide says "You can create characters out of any animals or objects."
  - Extension: "Individual extensions of up to 20 seconds are supported. A video can be extended up to 6 times, for a total of 120s."
  - Image input (`input_reference`) is a first-frame anchor; it must match the target size; jpeg/png/webp.

**Google Veo 3.1**
- `veo-3.1-generate-001` is listed as generally available on Vertex AI with a release date of November 17, 2025; a Veo 3.1 Fast variant is also listed. [search summary] — [Vertex AI Veo 3.1 model page](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-1-generate)
- Google's migration notice says Veo 3.0 endpoints should move to 3.1 before June 30, 2026. [search summary] — [Vertex AI Veo 3.0 model page](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/veo/3-0-generate?authuser=1)
- Google Cloud's Veo 3.1 guide states: resolution 720p or 1080p; aspect ratio 16:9 or 9:16; clip length 4, 6 or 8 seconds; first/last frame takes two images; all outputs carry a SynthID watermark; "Add/remove object" uses the Veo 2 model and generates no audio. [fetched, model-extracted] — [Google Cloud blog: Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- A third-party review titles Veo 3.1 as having "Native Audio & 4K Video Gen". Not confirmed against Google docs here. [search summary] — [hokai.io Veo 3.1 review](https://hokai.io/hub/models/veo-3.1)

**Google Gemini Omni Flash (new in 2026)**
- No model called Veo 4 has been announced or released as of late Oct 2026; the DeepMind Veo page still lists Veo 3.1 as latest. A few sites claiming Veo 4 exists conflict with this and look like SEO content. [search summary] — [oakgen.ai: Is there a Veo 4?](https://oakgen.ai/blog/veo-4-first-look-whats-new); [aireiter.com: Veo 4 confirmed vs rumor](https://aireiter.com/blog/veo-4)
- At I/O 2026 Google launched Gemini Omni Flash under the Gemini name; the consumer version launched May 19, 2026 in the Gemini app, YouTube Shorts and Google Flow; "Flow" was renamed "Google Flow". [search summary] — [lumeflow.ai: Veo 4 release date / I/O 2026](https://www.lumeflow.ai/ai-tools/veo-4-release-date/)
- Google's Gemini API page says Omni Flash "generates a video with audio based on your text description", and that by default it "will try to create a video with a few different shots"; a single scene requires an explicit prompt. [search summary] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- A third-party API-wrapper guide (says it scraped DeepMind's Omni prompt guide on 2026-07-09; its API fields are the wrapper's own, not Google's) reports: durations 4, 6, 8, 10, 12, 15 s (default 8); 12 and 15 s only with text alone, 1–3 reference images, or a first frame alone; max 10 s with start+end frames, a reference video, or 4+ images; aspect ratio 9:16 or 16:9 only; resolutions can include 360p, 720p, 1080p, 4k; prompt limit 20,000 characters; no audio input. [fetched, model-extracted; community] — [novoads/agent-skills Omni Flash guide](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Duration figures conflict across third-party guides (3–10 s; up to 15 s; 8 s). [search summary] — [openart.ai Omni Flash prompt guide](https://openart.ai/blog/gemini-omni-flash-prompt-guide/); [pixeldojo Omni Flash 1.1 guide](https://pixeldojo.ai/guides/google-gemini-omni-flash-prompting-guide)
- Versions "Omni 1.1 Flash" and "Omni 1.2 Flash" are named by third parties. [search summary] — [morphic: Gemini Omni 1.2 Flash guide](https://morphic.com/resources/how-to/gemini-omni-flash-1-2-guide)

**Google Flow (tool) — credits and feature availability; all third-party**
- Free tier: 50 Flow credits per day for 18+ Google accounts in supported countries. A Veo 3.1 Lite clip costs 10 credits; Veo 3.1 Quality costs 100. Free users can use Omni 1.2 Flash (up to 10 s), Veo 3.1 Lite and Nano Banana. [search summary] — [wavespeed: Google Flow pricing 2026](https://wavespeed.ai/blog/cost-and-billing/google-flow-pricing-2026/)
- Ingredients work with Veo 3.1 Lite and Fast at 8 s and with Gemini Omni Flash at any length, but not with Veo 3.1 Quality. [search summary] — [dreamdrive: Flow Ingredients and Scenebuilder](https://www.dreamdrive.ai/learn/google-labs/flow-ingredients-and-scenebuilder-consistency/)
- Extend — sources conflict: the most recent says Veo Extend was retired on November 5, 2026 and extending now requires Plus or higher and Omni Flash 1.2; older guides say Extend works on 8-second Veo 3.1 clips via Veo 3.1 Lite. No official confirmation found. [search summary] — [dreamdrive: longer Veo videos in Flow](https://www.dreamdrive.ai/learn/google-labs/veo-longer-videos-flow-extend/)
- Scenebuilder: add keepers via More → Add to Scene, drag into order, trim ends. [search summary] — [dreamdrive: Flow Ingredients and Scenebuilder](https://www.dreamdrive.ai/learn/google-labs/flow-ingredients-and-scenebuilder-consistency/)

**Runway**
- Gen-4.5 official specs: 12 credits per second; durations 2–10 seconds; 720p output; 24 or 25 fps; six aspect ratios from 16:9 (1280x720) to 21:9 (1584x672); ProRes/PNG-sequence export adds 5 credits/s on Max, Unlimited (Legacy) and Enterprise. [search summary] — [Runway Help: Creating with Gen-4.5](https://help.runwayml.com/hc/en-us/articles/46974685288467-Creating-with-Gen-4-5)
- Third-party pages disagree (25, 100 or 200 credits/s; 1080p; only 5 s/10 s; text-to-video limited to 16:9). These conflict with the help-center figures. [search summary] — [runway-gen-4-5.github.io](https://runway-gen-4-5.github.io/); [dima-ai Gen-4.5 guide](https://dima-ai.com/docs/media-generator/understand-runway-4-5-video-generator)
- Gen-4.5 was announced December 1, 2025 (one source says November 2025) and scored 1,247 Elo on the Artificial Analysis text-to-video leaderboard at launch. [search summary] — [eWeek: Runway launches Gen-4.5](https://www.eweek.com/news/runway-ai-video-model/)
- On December 11, 2025 Runway announced native audio (dialogue, sound effects, background audio, audio editing) and multi-shot editing for Gen-4.5, alongside the GWM-1 world model. Runway's own post phrased it as "Soon you will be able to". [search summary] — [TechCrunch 2025-12-11](https://techcrunch.com/2025/12/11/runway-releases-its-first-world-model-adds-native-audio-to-latest-video-model/); [Runway on X](https://x.com/runwayml/status/1999190925965217935)
- Contradiction on audio: one 2026 guide says Gen-4.5 "outputs silent video" and audio must be added via Veo 3.1 or Seedance 2.0 inside the same workspace; another says Gen-4.5 has native dialogue, foley and music. Not resolved. [search summary] — [invideo Gen-4.5 guide](https://invideo.io/blog/runway-gen-4-5-complete-guide/); [queststudio Runway prompts](https://queststudio.io/blog/runway-prompts)
- Runway hosts third-party models: its own resources page describes using "models like Veo 3" on Runway for synchronized audio. [search summary] — [Runway: AI video prompting guide](https://runway.com/resources/ai-video-prompting-guide)
- Act-Two official: 5 credits per second, 3-second minimum, up to 30 seconds per clip, output sizes topping out at 1280x720 for 16:9 at 24 fps. [search summary] — [Runway Help: Performance Capture with Act-Two](https://help.runwayml.com/hc/en-us/articles/42311337895827-Performance-Capture-with-Act-Two)
- Aleph: third parties report "Aleph 2.0" at 140 credits per 5 s (28/s on API), source clip 2–30 s up to 32 MB, prompt and/or up to 5 keyframe images; output resolution disputed (1080p vs 720p default with upscaling). Older (2025) guides cite ~5 s per generation and ~15 credits/s. [search summary] — [nhimg.org: Runway AI explained](https://nhimg.org/runway-ai-explained); [cinemagiq: Runway Aleph 2.0](https://cinemagiq.com/resources/models/runway-aleph); [Blue Lightning 2025 Aleph tutorial](https://bluelightningtv.com/2025/08/27/runway-aleph-tutorial-ai-vfx-without-after-effects-5-second-clips-4k-upscale-2/)
- Plans: Standard reported at $15/month; no refunds for disliked results; Standard/Pro credits reset at billing date, Max credits roll over one month. Third-party. [search summary] — [theexpertranking Runway review 2026](https://theexpertranking.com/tools/runway/); [nhimg.org](https://nhimg.org/runway-ai-explained)

### Inferences
- For a Brazilian novela/microdrama pipeline in Dec 2026, the practical Western options are Google (Veo 3.1 + Omni Flash in Flow) and Runway (Gen-4.5, Aleph, Act-Two, plus hosted third-party models). Sora techniques remain useful as a prompt-writing discipline, since the cookbook's structure transfers to other models, but Sora itself cannot be used.
- Veo 3.1's 8-second cap versus Omni Flash's reported 10–15 seconds and default multi-shot behaviour suggests Omni is the better fit for dialogue beats longer than about 19 words; this is my inference from third-party specs, not a vendor statement.

### Gaps
- Could not open Google's official Omni docs, DeepMind's Omni prompt guide, the Vertex AI Veo pages, or any Runway page. Official specs for Omni Flash (duration, resolution, pricing) and whether Veo 3.1 4K, Veo Extend retirement, and Gen-4.5 native audio are live are unconfirmed.
- No reliable pricing found for Google AI Plus/Pro/Ultra tiers or Vertex per-second Veo prices.
- Whether Sora remains reachable through any enterprise or Azure channel after 24 Sep 2026 was not checked.

---

## 2. What prompt formula does each vendor officially recommend?

### Takeaway
Google (Veo 3.1) publishes a five-part formula: **[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]**, with audio written as separate labelled sentences. OpenAI's Sora 2 cookbook recommends a storyboard-style prose description followed by labelled blocks (Cinematography / Actions / Dialogue / Background Sound). Runway's Gen-4 guidance, as reported, is simple positive-phrased prompts focused on motion (subject motion, camera motion, scene motion, style), iterating by adding one element at a time.

### Cited Findings

**Google Veo 3.1 (official)** [fetched, model-extracted] — [Google Cloud blog: Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Formula: `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`
  - Cinematography: "Define the camera work and shot composition."
  - Subject: "Identify the main character or focal point."
  - Action: "Describe what the subject is doing."
  - Context: "Detail the environment and background elements."
  - Style & ambiance: "Specify the overall aesthetic, mood, and lighting."
- Vocabulary listed: camera movement (dolly shot, tracking shot, crane shot, aerial view, slow pan, POV shot); composition (wide shot, close-up, extreme close-up, low angle, two-shot); lens & focus (shallow depth of field, wide-angle lens, soft focus, macro lens, deep focus).
- Audio syntax:
  - Dialogue: quotation marks, e.g. `A woman says, "We have to leave now."`
  - Sound effects: `SFX: thunder cracks in the distance`
  - Ambient: `Ambient noise: the quiet hum of a starship bridge`
- Negative prompts: "describe what you wish to exclude. For example, specify "a desolate landscape with no buildings or roads" instead of "no man-made structures"."
- Prompt enhancement: use Gemini to enrich a simple prompt with more descriptive, cinematic language.

**Google Gemini Omni Flash** (third-party digest of DeepMind's guide) [fetched, model-extracted; community] — [novoads/agent-skills Omni Flash guide](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Five elements, any mix: shot framing and motion; style; lighting; location (overall intent rather than every detail); action.
- Core principle reported: spend detail on aesthetic intent, not on physics or facts the model already knows.
- Camera terms said to be followed literally: "one continuous shot" / "oner"; "static", "locked off", "fixed"; "push in", "punch in", "dolly zoom"; "natural smartphone zoom", "film camera", "webcam style".
- Explicit exclusions written in the prompt (no added text, no music) suppress default embellishments; there is no separate negative-prompt field. [search summary] — [atlabs.ai Omni Flash guide](https://www.atlabs.ai/blog/ultimate-gemini-omni-flash-prompting-guide-2026)

**OpenAI Sora 2 (official; product discontinued)** [read directly] — [OpenAI Cookbook: Sora 2 Prompting Guide](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- "Think of prompting like briefing a cinematographer who has never seen your storyboard."
- "detailed prompts give you control and consistency, while lighter prompts open space for creative outcomes."
- "A clear prompt describes a shot as if you were sketching it onto a storyboard. State the camera framing, note depth of field, describe the action in beats, and set the lighting and palette."
- "Each shot should have one clear camera move and one clear subject action."
- Duration, resolution and character references are API parameters and "will not change based on prose like “make it longer.”"
- "If your project allows, you may see better results by stitching together two 4 second clips in editing instead of generating a single 8 second clip."
- Official template, verbatim:

```text
[Prose scene description in plain language. Describe characters, costumes, scenery, weather and other details. Be as descriptive to generate a video that matches your vision.]

Cinematography:
Camera shot: [framing and angle, e.g. wide establishing shot, eye level]
Mood: [overall tone, e.g. cinematic and tense, playful and suspenseful, luxurious anticipation]

Actions:
- [Action 1: a clear, specific beat or gesture]
- [Action 2: another distinct beat within the clip]
- [Action 3: another action or dialogue line]

Dialogue:
[If the shot has dialogue, add short natural lines here or as part of the actions list. Keep them brief so they match the clip length.]
```

- Weak → strong pairs, verbatim:
  - “A beautiful street at night” → “Wet asphalt, zebra crosswalk, neon signs reflecting in puddles”
  - “Person moves quickly” → “Cyclist pedals three times, brakes, and stops at crosswalk”
  - “Cinematic look” → “Anamorphic 2.0x lens, shallow DOF, volumetric light”
  - `Actor walks across the room.` → `Actor takes four steps to the window, pauses, and pulls the curtain in the final second.`
  - `Lighting + palette: brightly lit room` → `Lighting + palette: soft window light with warm lamp fill, cool rim from hallway` / `Palette anchors: amber, cream, walnut brown`
- "Naming three to five colors helps keep the palette stable across shots."
- Character continuity: "Keep descriptions consistent across shots, reuse phrasing for continuity, and avoid mixing traits that may compete."

**Runway Gen-4 / Gen-4.5** [search summary — Runway pages not opened]
- Official Gen-4 guide highlights as reported: use positive phrasing and avoid negative prompts; refer to subjects in general terms like "the subject"; begin with a simple prompt and iterate by adding details. Gen-4 "is designed to interpret prompts that describe what should happen in your video, not what should be avoided." — [Runway Help: Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)
- Same guide, as reported: "attempting to dictate each second of the video with multiple scene changes, subject actions, or style shifts may provide unintended results." — [Runway Help: Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)
- Image-to-video: the input image is required on both Gen-4 models and the text prompt "should be almost entirely focused on describing the desired motion". — [Runway Help: Creating with Gen-4 Video](https://help.runwayml.com/hc/en-us/articles/37327109429011-Creating-with-Gen-4-Video)
- DataCamp reports the structure from Runway's guide for Gen-4.5 as: `[Camera] shot of [a subject/object] [action] in [environment]. [Supporting component descriptions]` — [DataCamp Gen-4.5 tutorial](https://www.datacamp.com/tutorial/runway-gen-4-5)
- A third-party guide attributes to Runway the checklist: subject appearance, environment, lighting, composition and style, plus subject action, environmental motion and camera movement. — [nomiaqm Gen-4.5](https://nomiaqm.com/en/models/runway-gen-4-5)
- Community example of positive phrasing: "No camera movement" may produce the opposite; write "Camera holds completely static." [community, unverified] — [cliprise Gen-4 Turbo prompts](https://www.cliprise.app/learn/guides/model-guides/runway-gen4-turbo-prompts)
- Aleph (video-to-video editing): describe only the change and leave the rest of the clip as shot. [community, unverified] — [cinemagiq: Runway Aleph 2.0](https://cinemagiq.com/resources/models/runway-aleph)

### Inferences
- The three vendors converge on the same skeleton: camera → subject → action → setting → look, with audio as its own labelled lines. A filmmaker can keep one house template and adapt only the dialogue syntax and the negative-instruction style per model.
- The vendors differ on negatives: Google and Omni accept "describe the absence" in prose; Runway says avoid negatives entirely. Sora's own examples use plain exclusions ("Avoid signage or corporate branding.", "No added score.").

### Gaps
- Runway's official Gen-4.5 prompting guide text and its example prompts were not obtained.
- DeepMind's Omni prompt guide was not read directly; the element list comes from a third-party digest.

---

## 3. How do you prompt dialogue with lip-sync, prevent unwanted subtitles, and get Brazilian Portuguese dialogue?

### Takeaway
Officially, Veo wants the line in quotation marks after a speaker description, and Sora wanted a labelled `Dialogue:` block with speaker names. Subtitle suppression is **not covered by any official guide I could read**; the widely repeated fixes (colon instead of quotes, "no subtitles" in the prompt) are community claims with no published test data and they contradict Google's own quote-based syntax. For Brazilian Portuguese, only Brazilian blog advice was found: keep the prompt in English, write the spoken line in Portuguese, and name the language explicitly.

### Cited Findings

**Official dialogue syntax**
- Veo 3.1: "Use quotation marks for specific speech (e.g., `A woman says, "We have to leave now."`)". Delivery can be described inline, e.g. "says in a weary voice". [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Sora 2: "Dialogue must be described directly in your prompt. Place it in a <dialogue> block below your prose description so the model clearly distinguishes visual description from spoken lines." [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Sora 2: "For multi-character scenes, label speakers consistently and use alternating turns; this helps the model associate each line with the correct character’s gestures and expressions." [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Sora 2 timing: "a 4-second shot will usually accommodate one or two short exchanges, while an 8-second clip can support a few more. Long, complex speeches are unlikely to sync well and may break pacing." [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Sora 2 silent shots: suggest pacing with one small sound such as “distant traffic hiss” or “a crisp snap.” [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Runway (for audio-capable models hosted on Runway such as Veo 3): keep dialogue explicit and concise, with the speaker and the line in quotes; "the character will speak these exact words with appropriate lip sync". [search summary] — [Runway: AI video prompting guide](https://runway.com/resources/ai-video-prompting-guide)

**Omni Flash dialogue rules** [fetched, model-extracted; community digest with the repo's own measurements dated 2026-10-30 and 2026-11-08] — [novoads/agent-skills Omni Flash guide](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Quote only the spoken line; any other quoted words may appear on screen, so describe gestures in plain words.
- Close the prompt with (verbatim): "Nothing else is spoken, nothing after the last word. No captions, no added text."
- Line length: about 2.8 words per second after the first second — 8 words for 4 s, 14 for 6 s, 19 for 8 s, 25 for 10 s, 30 for 12 s, 39 for 15 s. Lines that are too long may cut mid-word.
- Long scripts: split at sentence ends, one call per clip, then stitch. For a consistent voice, repeat the same voice description and person reference in each clip and listen at the joins.
- Conflicting claim: one blog says that in Omni a colon after the speaker's action triggers speech while quotation marks produce text burned into the frame. This contradicts the item above. [search summary; community, unverified] — [aristotto.ai Omni 1.1 Flash guide](https://aristotto.ai/blog/gemini-omni-1-1-flash-review-and-prompting-guide)

**Subtitle prevention in Veo (all community, none official)**
- Several guides say dialogue written after a colon produces fewer burned-in subtitles than dialogue in quotation marks, e.g. "A guy says: My name is Ben". [search summary; community, unverified] — [akool Veo 3.1 prompt guide](https://akool.com/blog-posts/google-veo-3-1-video-prompt-guide); [LCKuo/veo-3-prompting-guide](https://github.com/LCKuo/veo-3-prompting-guide)
- Appending "(no subtitles!)" or "no subtitles, no captions, no on-screen text" is the most common advice; sources admit it is not foolproof. One guide says the tag is more reliable in 3.1 than in 3. [search summary; community, unverified] — [veo3ai.io: remove subtitles fix 2026](https://www.veo3ai.io/blog/veo-3-remove-subtitles-captions-fix-2026)
- A 2026 guide says auto-captions still appear in Veo 3.1 for dialogue-heavy prompts. [search summary; community, unverified] — [veo3ai.io](https://www.veo3ai.io/blog/veo-3-remove-subtitles-captions-fix-2026)
- The LCKuo GitHub guide claims "95% subtitle prevention success" for the colon format and calls its tips "community-verified" and "battle-tested", but gives no data, sample size or links. Treat as unverified. [fetched, model-extracted] — [LCKuo/veo-3-prompting-guide](https://github.com/LCKuo/veo-3-prompting-guide)
- Same guide's other dialogue tips: respell names phonetically; keep speech to about 8 seconds; single words can produce silence or gibberish; state the expected background audio (e.g. "no audience sounds") to stop invented laughter or music. [community, unverified] — [LCKuo/veo-3-prompting-guide](https://github.com/LCKuo/veo-3-prompting-guide)
- Post-production fallbacks (crop, inpaint, caption removers) are covered by tool vendors. [search summary] — [yapper.so: remove Veo 3 subtitles](https://yapper.so/articles/remove-veo3-subtitles)

**Brazilian Portuguese dialogue (Brazilian blogs; not official)**
- Advice: write the prompt in English and only the spoken lines in Portuguese, with the language stated up front, e.g. "Voices: Brazilian Portuguese". [search summary; the summary did not say which of these pages carries it] — [CNN Brasil: como criar vídeos com o Veo 3](https://www.cnnbrasil.com.br/tecnologia/saiba-como-criar-videos-gerados-por-ia-com-o-veo-3-do-google/); [M2BR Academy](https://m2br.academy/como-usar-o-veo3-guia-pratico-com-exemplos-reais/); [treinamentosaf: 27 prompts](https://treinamentosaf.com.br/veo-3-como-usar/)
- Example reported (not confirmed character-for-character): "A man named Henrique demonstrates flying shoes while saying in Portuguese: 'Nunca mais chegue atrasado para nenhuma reunião.'" [search summary; same three candidate pages] — [CNN Brasil](https://www.cnnbrasil.com.br/tecnologia/saiba-como-criar-videos-gerados-por-ia-com-o-veo-3-do-google/)
- If the language is not specified, Veo 3 generates English audio even when the scene is set in Brazil; state the regional accent explicitly if wanted. [search summary; community] — [iablog.com.br Veo 3](https://iablog.com.br/veo-3/)
- Keep each line to about 8–10 words for more accurate lip-sync; ask for no subtitles, which "still generates errors frequently". [search summary; community] — [kairosafiliados: prompts para Veo 3](https://kairosafiliados.pt/prompts-veo-3-videos-virais/)
- Omni Flash: the third-party digest lists language as "supported" without detail. [fetched, model-extracted; community] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)

**Wrong-speaker fixes**
- Sora 2: consistent speaker labels and alternating turns (quoted above). [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Veo 3.1: Google's own dialogue workflow puts **one speaker per shot** — a medium shot of the detective for his line, then a separate shot "focusing on the woman" for hers. [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

### Inferences
- The safest pattern for novela dialogue is shot/reverse-shot with one speaking character per clip, which is what Google's official example does and which sidesteps wrong-speaker errors.
- A workable Brazilian Portuguese line for an 8-second Veo clip is roughly 8–19 words, combining the Brazilian blog figure and the Omni words-per-second measurement; neither number was measured on Portuguese.
- Because Google's guide prescribes quotes and the community prescribes a colon, both should be A/B tested on the user's own account; neither side has published evidence for the subtitle effect.

### Gaps
- No official Google statement on preventing burned-in subtitles was reachable (the Vertex AI prompt guide host was blocked).
- No tested, shown-output evidence for Brazilian Portuguese accent quality or lip-sync in Veo 3.1 or Omni Flash was found.
- No Reddit threads (r/VEO3, r/aivideo, r/runwayml) were retrieved; search did not surface them.
- No information on Runway Gen-4.5 native-audio dialogue syntax or language support.

---

## 4. How does multi-shot / timestamp / sequence prompting work in each model?

### Takeaway
Veo 3.1 officially supports bracketed timestamp blocks inside one 8-second prompt (`[00:00-00:02] ...`). Sora 2 officially supported multiple distinct shot blocks and a timed shot list in one prompt. Omni Flash produces several shots by default and must be told to hold one take. Runway's Gen-4 guidance warns against scripting every second; longer sequences are built clip by clip.

### Cited Findings

**Veo 3.1 — timestamp prompting, official example, verbatim** [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

```text
[00:00-00:02] Medium shot from behind a young female explorer with a leather satchel and messy brown hair in a ponytail, as she pushes aside a large jungle vine to reveal a hidden path.

[00:02-00:04] Reverse shot of the explorer's freckled face, her expression filled with awe as she gazes upon ancient, moss-covered ruins in the background. SFX: The rustle of dense leaves, distant exotic bird calls.

[00:04-00:06] Tracking shot following the explorer as she steps into the clearing and runs her hand over the intricate carvings on a crumbling stone wall. Emotion: Wonder and reverence.

[00:06-00:08] Wide, high-angle crane shot, revealing the lone explorer standing small in the center of the vast, forgotten temple complex, half-swallowed by the jungle. SFX: A swelling, gentle orchestral score begins to play.
```

**Veo 3.1 — first and last frame, official three-step workflow, verbatim** [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Start frame (image model): "Medium shot of a female pop star singing passionately into a vintage microphone. She is on a dark stage, lit by a single, dramatic spotlight from the front. She has her eyes closed, capturing an emotional moment. Photorealistic, cinematic."
- End frame (image model): "POV shot from behind the singer on stage, looking out at a large, cheering crowd. The stage lights are bright, creating lens flare. You can see the back of the singer's head and shoulders in the foreground. The audience is a sea of lights and silhouettes. Energetic atmosphere."
- Veo 3.1 prompt: "The camera performs a smooth 180-degree arc shot, starting with the front-facing view of the singer and circling around her to seamlessly end on the POV shot from behind her on stage. The singer sings "when you look me in the eyes, I can see a million stars.""

**Veo 3.1 — Ingredients to Video dialogue scene, official, verbatim** [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Shot 1: "Using the provided images for the detective, the woman, and the office setting, create a medium shot of the detective behind his desk. He looks up at the woman and says in a weary voice, "Of all the offices in this town, you had to walk into mine.""
- Shot 2: "Using the provided images for the detective, the woman, and the office setting, create a shot focusing on the woman. A slight, mysterious smile plays on her lips as she replies, "You were highly recommended.""
- The example uses three reference images (two characters and a setting); the page states no maximum.

**Sora 2 — multi-shot** [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- "Describing multiple shots in a single prompt is also valid if you need to cover a sequence. When you do this, keep each shot block distinct: one camera setup, one subject action, and one lighting recipe at a time."
- Timed shot list from the official ultra-detailed example, verbatim:

```text
Optimized Shot List (2 shots / 4 s total)

0.00–2.40 — “Arrival Drift” (32 mm, shoulder-mounted slow dolly left)
Camera slides past platform signage edge; shallow focus reveals traveler mid-frame looking down tracks. Morning light blooms across lens; train headlights flare softly through mist. Purpose: establish setting and tone, hint anticipation.

2.40–4.00 — “Turn and Pause” (50 mm, slow arc in)
Cut to tighter over-shoulder arc as train halts; traveler turns slightly toward camera, catching sunlight rim across cheek and phone screen reflection. Eyes flick up toward something unseen. Purpose: create human focal moment with minimal motion.
```

- Extension used "the full original clip as context", up to 6 extensions and 120 s total.
- Edits: "Editing is for nudging, not gambling." Make one change at a time, e.g. “same shot, switch to 85 mm,” or “same lighting, new palette: teal, sand, rust.”

**Gemini Omni Flash**
- Multi-shot is the default; a single scene needs an explicit instruction. [search summary] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Wording reported to force one take: "single continuous shot, no scene cuts". [search summary; community] — [atlabs.ai Omni Flash guide](https://www.atlabs.ai/blog/ultimate-gemini-omni-flash-prompting-guide-2026)
- Timecoded blocks such as [0-3s], [3-7s], [7-10s] are suggested for sequenced action. [search summary; community] — [openart.ai Omni Flash prompt guide](https://openart.ai/blog/gemini-omni-flash-prompt-guide/)
- Storyboard-as-reference prompt quoted from DeepMind's guide by the digest: "Show me in this story. Follow the story exactly in order starting top left. Entire story in 10 seconds. Cinematic" [fetched, model-extracted; community digest] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Conversational edit prompts quoted by the same digest: "Change the camera angle to be over the violinist's shoulder." and "Don't add seahorses. No voice cuts at the end. Don't add text." [fetched, model-extracted; community digest] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Edit advice: keep edit prompts short and add "keep everything else the same"; draft at 360p or 720p and upscale only the keeper. [search summary; community] — [openart.ai](https://openart.ai/blog/gemini-omni-flash-prompt-guide/)
- Reference images are addressed as `@Image1`…`@ImageN` in that wrapper API — this is the wrapper's convention, not confirmed as Google's. [community] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)

**Runway**
- Gen-4: dictating each second with multiple scene changes, actions or style shifts "may provide unintended results". [search summary] — [Runway Help: Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)
- Gen-4.5: timestamps are commonly suggested by third parties for sequencing, with the warning that unrealistic timecodes make the model speed up motion unnaturally or skip beats. [search summary; community] — [opten.space Gen-4.5](https://opten.space/en/models/runway-gen4.5)
- Gen-4.5's selling point per reviewers is adherence to detailed, sequenced camera direction inside one prompt. [search summary] — [invideo Gen-4.5 guide](https://invideo.io/blog/runway-gen-4-5-complete-guide/)
- Multi-shot editing announced Dec 2025: change the initial scene and propagate it through the video; coverage cites up to one minute with character consistency. [search summary] — [TechCrunch 2025-12-11](https://techcrunch.com/2025/12/11/runway-releases-its-first-world-model-adds-native-audio-to-latest-video-model/)

### Inferences
- An 8-second Veo clip split into four 2-second timestamp blocks leaves very little room for speech; Google's own timestamp example has no dialogue. For dialogue scenes, the Ingredients one-speaker-per-shot pattern is the documented route.
- Omni's default multi-shot behaviour means every novela prompt should state either "one continuous shot" or the intended shot list.

### Gaps
- No verbatim Runway multi-shot or timestamp example from Runway itself.
- Official maximum number of reference images for Veo 3.1 Ingredients and for Omni not confirmed.
- JSON-structured prompting: no vendor guidance found in the sources I could read; it is not mentioned in the Google Cloud Veo 3.1 guide or the Sora cookbook. Community use of JSON prompts for Veo was not researched to a citable level.

---

## 5. Verbatim example prompts (cinematic, narrative, dialogue) and which were demonstrably tested

### Takeaway
Seventeen prompts below are copied from vendor guides: nine from Google's Veo 3.1 guide (published with output videos on the page) and eight from OpenAI's Sora 2 cookbook (the two image-to-video and two edit prompts are shown with output GIFs; the long text prompts are presented as examples without embedded outputs in the notebook). No verbatim Runway prompts could be obtained.

### Cited Findings

**Google Veo 3.1 — official** [fetched, model-extracted; the Google page pairs these with example videos] — [Google Cloud blog: Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

1. Formula example:
```text
Medium shot, a tired corporate worker, rubbing his temples in exhaustion, in front of a bulky 1980s computer in a cluttered office late at night. The scene is lit by the harsh fluorescent overhead lights and the green glow of the monochrome monitor. Retro aesthetic, shot as if on 1980s color film, slightly grainy.
```
2. Crane shot:
```text
Crane shot starting low on a lone hiker and ascending high above, revealing they are standing on the edge of a colossal, mist-filled canyon at sunrise, epic fantasy style, awe-inspiring, soft morning light.
```
3. Shallow depth of field:
```text
Close-up with very shallow depth of field, a young woman's face, looking out a bus window at the passing city lights with her reflection faintly visible on the glass, inside a bus at night during a rainstorm, melancholic mood with cool blue tones, moody, cinematic.
```
4. Ingredients dialogue, shot 1 — see section 4 ("Of all the offices in this town, you had to walk into mine.").
5. Ingredients dialogue, shot 2 — see section 4 ("You were highly recommended.").
6. First/last frame arc shot with sung line — see section 4.
7. Start-frame image prompt (pop star, front) — see section 4.
8. End-frame image prompt (POV from behind) — see section 4.
9. Four-block timestamp prompt (jungle explorer) — see section 4.

**OpenAI Sora 2 — official (product discontinued; useful as templates)** [read directly] — [OpenAI Cookbook: Sora 2 Prompting Guide](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)

10. Short dialogue prompt:
```text
In a 90s documentary-style interview, an old Swedish man sits in a study and says, "I still remember when I was young."
```
11. Interrogation dialogue scene:
```text
A cramped, windowless room with walls the color of old ash. A single bare bulb dangles from the ceiling, its light pooling onto the scarred metal table at the center. Two chairs face each other across it. On one side sits the Detective, trench coat draped across the back of his chair, eyes sharp and unblinking. Across from him, the Suspect slouches, cigarette smoke curling lazily toward the ceiling. The silence presses in, broken only by the faint hum of the overhead light.

Dialogue:
- Detective: "You’re lying. I can hear it in your silence."
- Suspect: "Or maybe I’m just tired of talking."
- Detective: "Either way, you’ll talk before the night’s over."
```
12. 1970s romantic drama (two speakers inside the Actions list):
```text
Style: 1970s romantic drama, shot on 35 mm film with natural flares, soft focus, and warm halation. Slight gate weave and handheld micro-shake evoke vintage intimacy. Warm Kodak-inspired grade; light halation on bulbs; film grain and soft vignette for period authenticity.

At golden hour, a brick tenement rooftop transforms into a small stage. Laundry lines strung with white sheets sway in the wind, catching the last rays of sunlight. Strings of mismatched fairy bulbs hum faintly overhead. A young woman in a flowing red silk dress dances barefoot, curls glowing in the fading light. Her partner — sleeves rolled, suspenders loose — claps along, his smile wide and unguarded. Below, the city hums with car horns, subway tremors, and distant laughter.

Cinematography:
Camera: medium-wide shot, slow dolly-in from eye level
Lens: 40 mm spherical; shallow focus to isolate the couple from skyline
Lighting: golden natural key with tungsten bounce; edge from fairy bulbs
Mood: nostalgic, tender, cinematic

Actions:
- She spins; her dress flares, catching sunlight.
- Woman (laughing): "See? Even the city dances with us tonight."
- He steps in, catches her hand, and dips her into shadow.
- Man (smiling): "Only because you lead."
- Sheets drift across frame, briefly veiling the skyline before parting again.

Background Sound:
Natural ambience only: faint wind, fabric flutter, street noise, muffled music. No added score.
```
13. Animated robot (single line of dialogue):
```text
Style: Hand-painted 2D/3D hybrid animation with soft brush textures, warm tungsten lighting, and a tactile, stop-motion feel. The aesthetic evokes mid-2000s storybook animation — cozy, imperfect, full of mechanical charm. Subtle watercolor wash and painterly textures; warm–cool balance in grade; filmic motion blur for animated realism.

Inside a cluttered workshop, shelves overflow with gears, bolts, and yellowing blueprints. At the center, a small round robot sits on a wooden bench, its dented body patched with mismatched plates and old paint layers. Its large glowing eyes flicker pale blue as it fiddles nervously with a humming light bulb. The air hums with quiet mechanical whirs, rain patters on the window, and the clock ticks steadily in the background.

Cinematography:
Camera: medium close-up, slow push-in with gentle parallax from hanging tools
Lens: 35 mm virtual lens; shallow depth of field to soften background clutter
Lighting: warm key from overhead practical; cool spill from window for contrast
Mood: gentle, whimsical, a touch of suspense

Actions:
- The robot taps the bulb; sparks crackle.
- It flinches, dropping the bulb, eyes widening.
- The bulb tumbles in slow motion; it catches it just in time.
- A puff of steam escapes its chest — relief and pride.
- Robot says quietly: "Almost lost it… but I got it!"

Background Sound:
Rain, ticking clock, soft mechanical hum, faint bulb sizzle.
```
14. Ultra-detailed production brief (train platform), verbatim excerpt of its section headers and first blocks; the two-shot timed list is in section 4:
```text
Format & Look
Duration 4s; 180° shutter; digital capture emulating 65 mm photochemical contrast; fine grain; subtle halation on speculars; no gate weave.

Lenses & Filtration
32 mm / 50 mm spherical primes; Black Pro-Mist 1/4; slight CPL rotation to manage glass reflections on train windows.

Grade / Palette
Highlights: clean morning sunlight with amber lift.
Mids: balanced neutrals with slight teal cast in shadows.
Blacks: soft, neutral with mild lift for haze retention.

Lighting & Atmosphere
Natural sunlight from camera left, low angle (07:30 AM).
Bounce: 4×4 ultrabounce silver from trackside.
Negative fill from opposite wall.
Practical: sodium platform lights on dim fade.
Atmos: gentle mist; train exhaust drift through light beam.

Location & Framing
Urban commuter platform, dawn.
Foreground: yellow safety line, coffee cup on bench.
Midground: waiting passengers silhouetted in haze.
Background: arriving train braking to a stop.
Avoid signage or corporate branding.

Wardrobe / Props / Extras
Main subject: mid-30s traveler, navy coat, backpack slung on one shoulder, holding phone loosely at side.
Extras: commuters in muted tones; one cyclist pushing bike.
Props: paper coffee cup, rolling luggage, LED departure board (generic destinations).

Sound
Diegetic only: faint rail screech, train brakes hiss, distant announcement muffled (-20 LUFS), low ambient hum.
Footsteps and paper rustle; no score or added foley.
```
(The original continues with "Optimized Shot List", "Camera Notes (Why It Reads)" and "Finishing" sections.)
15. Image-to-video, shown with output GIF: “She turns around and smiles, then slowly walks out of the frame.”
16. Image-to-video, shown with output GIF: “The fridge door opens. A cute, chubby purple monster comes out of it.”
17. Edit prompts, shown with before/after GIFs: "Change the color of the monster to orange" and "A second monster comes out right after"
- Also in the cookbook: character-reference prompt "A cinematic shot of Alfie running through wet grass at sunrise" (shown with output GIFs of an uploaded dog character), and the background-sound line "The hum of espresso machines and the murmur of voices form the background."

**Community prompt collection (not copied verbatim; excerpts only were returned)**
- LCKuo's GitHub Veo 3 guide (dated to a "2025 Professional Format", so possibly outdated) proposes a seven-part layout — Subject / Action / Scene / Style / Dialogue / Sounds / Technical (Negative Prompt) — and includes dialogue examples such as a street-interview and a "(thats where the camera is)" selfie-vlog formula. No testing method or outputs are documented. [fetched, model-extracted; community, unverified] — [LCKuo/veo-3-prompting-guide](https://github.com/LCKuo/veo-3-prompting-guide)

### Inferences
- The strongest "tested" evidence available is vendor-published prompt/output pairs. The Google page's dialogue and timestamp examples and the Sora image-to-video and edit prompts qualify; everything else is example text.
- Sora examples 11–13 are directly reusable as layouts for Veo or Omni, but the multi-speaker block in example 11 is the pattern most at risk of wrong-speaker errors on Veo, given Google's own one-speaker-per-shot example.

### Gaps
- Zero verbatim prompts from Runway (Gen-4, Gen-4.5, Aleph, Act-Two) — hosts blocked.
- Zero verbatim prompts from DeepMind's Omni prompt guide beyond short fragments relayed by a third party.
- No creator-tested prompts with linked outputs (Replicate, fal.ai, Curious Refuge, YouTube, Reddit) were retrieved.
- Prompts 1–9 passed through an extraction model; spot-check against the live Google page before publishing them as "verbatim".

---

## 6. Known failure modes and fixes

### Takeaway
Vendor-documented fixes are few and general: shorten clips, simplify to one camera move and one action, reuse identical character wording, set duration/resolution through parameters rather than prose. Most specific fixes (subtitles, audio hallucination, drifting faces) come from community guides without published evidence.

### Cited Findings
- Shot keeps misfiring → "strip it back: freeze the camera, simplify the action, clear the background. Once it works, layer additional complexity step by step." [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Instructions ignored in long clips → "The model generally follows instructions more reliably in shorter clips." [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Character identity drift → "small changes in phrasing can alter identity, pose, or the focus of the scene itself. Keep descriptions consistent across shots, reuse phrasing for continuity". [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Colour/lighting mismatch between clips → keep lighting logic consistent and name three to five palette anchors. [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Lip-sync breaks on long speeches → keep lines short; match line count to clip length. [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Veo character consistency → use Ingredients (reference images for each character and the setting) and restate "Using the provided images for…" in each shot prompt. [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Veo unwanted elements → describe the absence positively in the scene ("a desolate landscape with no buildings or roads"). [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Omni adds cuts, text or music on its own → state "one continuous shot", "no on-screen text, no captions, no subtitles", "no music". [community digest] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Omni line cut mid-word → shorten to about 2.8 words per second. [community digest, own measurements] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)
- Omni jittery motion → do not stack two motion types in a 3–10 s clip. [search summary; community] — [openart.ai](https://openart.ai/blog/gemini-omni-flash-prompt-guide/)
- Runway camera moves when it should not → positive phrasing ("Camera holds completely static.") rather than "No camera movement". [community, unverified] — [cliprise](https://www.cliprise.app/learn/guides/model-guides/runway-gen4-turbo-prompts)
- Runway image-to-video distorts → do not redescribe the input image; describe only the motion. [search summary] — [promptmake: Runway Gen-4 prompts](https://promptmake.net/blog/runway-gen-4-prompts-guide)
- Community table for Veo (all unverified): burned-in subtitles → colon syntax plus repeated "no subtitles"; invented laughter/music → specify the full audio environment; poor lip-sync → lines under 8 seconds, specify accent/delivery; character changes between shots → identical description each time; "Generation failed" → shorten and remove content that may violate policy. [fetched, model-extracted; community, unverified] — [LCKuo/veo-3-prompting-guide](https://github.com/LCKuo/veo-3-prompting-guide)

### Inferences
- Across vendors, the general fix order is: shorten the clip → one move, one action → lock the wording of the character → add complexity back one item at a time.

### Gaps
- No vendor-documented fix for wrong speaker or burned-in subtitles in Veo was reachable.
- No data on how often each failure occurs.

---

## 7. What content restrictions matter to filmmakers, and how to work within them legitimately?

### Takeaway
Only third-party descriptions of the Google and Runway policies were reachable. They agree that identifiable real people without consent, sexual content, minors in unsafe contexts and graphic violence are blocked, and that Runway's moderation cannot be turned off. The legitimate route is fictional characters built from original or licensed reference images, generic brands, and implied rather than graphic violence.

### Cited Findings
- Google: policies restrict realistic depictions of identifiable real people without consent; filters block real public figures, violence, sexual content, hate speech and other categories in the Generative AI Prohibited Use Policy. [search summary; third-party] — [simpliaxis: What is Google Flow](https://www.simpliaxis.com/resources/what-is-google-flow)
- Flow has a "prominent person" block that can also flag uploaded faces that look real or recognisable; rejected prompts can still cost credits per the article title. [search summary; third-party] — [creatide: Veo content violation](https://creatide.ai/blog/veo-content-violation-why-flow-rejects-prompts-and-wastes-credits)
- A 2025 guide lists Google's blocks as: graphic violence, sexual content, minors in unsafe contexts, public figures without permission, copyrighted characters, misinformation scenarios, illegal activities. Possibly outdated. [search summary; third-party] — [humai.blog Veo 3.1 setup guide](https://www.humai.blog/how-to-generate-ai-videos-with-sound-using-google-veo-3-1-step-by-step-guide/)
- Runway: prohibits using another person's image, video or audio without permission; prohibits non-consensual intimate imagery; bars generating work in the style of a known living artist. [search summary; third-party digest of the policy] — [conductatlas: Runway usage policy](https://conductatlas.com/platform/runway/runway-usage-policy/)
- Comparison matrix: Google restricts "gratuitous" violence with tier/region-dependent controls; Runway prohibits graphic violence (organs, bones, muscle) and its moderation cannot be disabled or allowlisted. [search summary; third-party] — [grailogic: AI video censorship 2026](https://grailogic.com/articles/ai-video-censorship-2026/)
- Working within limits: substitute fictional or generic elements for real faces, logos, news footage or branded audio. [search summary; third-party] — [veo3ai.io: Veo 3 safety filters 2026](https://www.veo3ai.io/blog/veo-3-safety-filters-real-faces-logos-audio-prompt-rewrites-2026)
- Commercial use of a clip showing a recognisable real person can violate right-of-publicity law even if nothing was copied. [search summary; third-party, not legal advice] — [ratedwithai: AI video copyright risk 2026](https://ratedwithai.com/blog/ai-video-generation-copyright-risk-2026)
- Sora's own example prompts model the practice: "Avoid signage or corporate branding." and "LED departure board (generic destinations)". [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Sora's Characters API was documented for "any animals or objects" — the cookbook does not describe uploading human likenesses through the API. [read directly] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- All Veo outputs carry a SynthID watermark. [fetched, model-extracted] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Omni moderation outcome via one wrapper API: a job can end `blocked` or `failed` with reason `moderation`, with credits returned (that wrapper's behaviour, not confirmed for Google's own surfaces). [community] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)

### Inferences
- For a novela cast, the compliant workflow is: design original characters as generated or commissioned reference images (or use actors who have signed consent), then drive consistency through Ingredients (Google) or References/Act-Two (Runway). Realistic faces uploaded to Flow may still trip the "prominent person" filter, so keep consent paperwork and expect some false positives.
- Stage violence the way broadcast soap operas do — reaction shots, sound, aftermath — which aligns with the reported bans on graphic injury detail.

### Gaps
- Official Google Prohibited Use Policy, Flow help pages and Runway's Usage Policy were not read directly.
- No source found on Veo person-generation regional settings (e.g. restrictions on generating people or minors by region) or how they apply in Brazil.
- No source found on Act-Two consent requirements for the driving performer or the character image.
- No source found on current commercial-use/ownership terms for Flow or Runway outputs.
