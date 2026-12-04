# Prompting techniques for Western AI video models (Google Veo / Flow / Gemini Omni, OpenAI Sora, Runway) — state as of 4 Dec 2026

**Read this first — how reliable these notes are (second pass, 2026-12-04)**

- This file was rewritten after a verification pass. Most official pages that were only cited through search summaries in the first pass have now been downloaded and read directly.
- Tags on every finding:
  - **[page read]** — I downloaded the page and read its text myself. Prompts under this tag are copied from the page text. Line breaks inside prompts were joined; bold/italic markup was lost in extraction.
  - **[search summary]** — claim comes from a first-pass search-result summary and was **not** re-verified. Treat as a lead.
  - **[community]** — blog/GitHub/creator claim. "outputs shown" means the page embeds the generated videos next to the prompts; "no evidence shown" means it does not.
- **Still not read (site refused automated access; I did not try to get around it):**
  - `help.runwayml.com` (Cloudflare "Just a moment" challenge). So Runway's Gen-4 Video Prompting Guide, "Creating with Gen-4.5", the Act-Two article and the Aleph/Edit Studio article remain **[search summary]**. Runway material tagged [page read] comes from `runway.com` articles/research/pricing/changelog and `docs.dev.runwayml.com`.
  - Reddit (login wall / 403). No Reddit thread is cited anywhere in this file.
- **Search:** no search engine was available in the second pass (two substitute attempts returned nothing usable and were abandoned). Community coverage is therefore limited to pages already known from the first pass plus GitHub.
- I ran no prompt in any model. "Tested" below always means "the source page shows the output", never my own test.
- Several Google facts below change **tomorrow (5 Dec 2026)**: Flow retires Veo 3.1 Fast, Veo 3.1 Quality and Omni Flash 1.1 on that date.

---

## 1. What are the current model versions and specs as of late 2026?

### Takeaway
Sora is gone (app 26 Apr 2026, API 24 Sep 2026). Google has shifted its centre of gravity from Veo to **Gemini Omni Flash 1.2** (GA 5 Nov 2026): in Google Flow only Omni Flash 1.2 and Veo 3.1 Lite survive after 5 Dec 2026, Veo Extend was retired on 5 Nov 2026, and the Veo 3.1 preview in the Gemini API was shut down on 22 Oct 2026 (Veo 3.1 remains GA on Google Cloud). Runway's own video model is still **Gen-4.5**, which Runway itself says "doesn't generate embedded audio"; talking scenes on Runway go through Act-Two, hosted third-party models (Veo 3.1, Omni, Kling, Seedance) or separate audio tools.

### Cited Findings

**OpenAI Sora — discontinued (confirmed)**
- "The Sora web and app experiences were discontinued on April 26, 2026." "The Sora API was discontinued on September 24, 2026." Data is permanently deleted after any final export window; export via sora.chatgpt.com/sunset; purchased ChatGPT/Sora credits can still be used for Codex. No reason is given on the page. [page read] — [OpenAI Help: What to know about the Sora discontinuation](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation)
- Last documented Sora 2 API specs ("Updated - March 2026"): models `sora-2`, `sora-2-pro`; sizes 720x1280 / 1280x720 (sora-2) plus 1024x1792, 1792x1024, 1080x1920, 1920x1080 (sora-2-pro); `seconds` "4", "8", "12", "16", "20"; up to two uploaded characters ("any animals or objects"); "A video can be extended up to 6 times, for a total of 120s." [page read] — [OpenAI Cookbook: Sora 2 Prompting Guide](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- Runway's changelog once listed "Sora 2 Pro" among hosted models; Runway's current developer model list (75 models) contains no Sora video model. [page read] — [Runway changelog](https://runway.com/changelog); [Runway Dev: Available AI Models](https://docs.dev.runwayml.com/guides/models/)
- WSJ-attributed reason for the shutdown (compute and staff redirected) remains secondhand. [search summary] — [invideo: Sora 2, what it was, why it ended](https://invideo.io/blog/sora-ai-video-generator/)

**Google Veo 3.1 — on Google Cloud (Gemini Enterprise Agent Platform, formerly Vertex AI)** [page read] — [Google Cloud: Veo 3.1 model page](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate)

| | `veo-3.1-generate-001` | `veo-3.1-fast-generate-001` | `veo-3.1-lite-generate-001` |
|---|---|---|---|
| Stage / release | GA, Nov 17 2025 | GA, Nov 17 2025 | Preview, Apr 2 2026 |
| Retirement | May 4, 2027 or later | May 4, 2027 or later | not listed |
| Lengths | 4, 6 or 8 s; "reference image to video only supports 8 seconds" | 4, 6 or 8 s | 4, 6 or 8 s |
| Output resolution | 720p, 1080p, **4K** | 720p, 1080p | 720p, 1080p |
| Reference ("asset") images | Supported | Supported | **Not supported** |
| Extend, first/last frame, sound | Supported | Supported | Supported |

  - All three: aspect ratios 9:16 and 16:9; 24 FPS; max 4 output videos per prompt; input image max 20 MB; **"Prompt languages: English"**; region us-central1; C2PA Content Credentials supported.
- Veo extension on Google Cloud: input 1–30 s MP4 at 24 fps, "can be extended by 7 seconds (up to 37 seconds total)". [page read] — [Google Cloud: Extend videos](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/extend-videos)
- **Gemini API:** "Veo 3.1 Preview (`veo-3.1-generate-preview`, `veo-3.1-fast-generate-preview`, and `veo-3.1-lite-generate-preview`) in the Gemini API was shut down on **October 22, 2026**"; users are told to migrate to Omni Flash or to Veo on the Agent Platform. [page read] — [Gemini API docs: Video generation](https://ai.google.dev/gemini-api/docs/video)
- Google Cloud's Veo 3.1 blog guide (written at the 3.1 launch) states 720p or 1080p, 16:9 or 9:16, 4/6/8 s. It predates the 4K row above. [page read] — [Google Cloud blog: Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- No "Veo 4": DeepMind's site navigation lists only "Veo" and "Gemini Omni" as video models. [page read] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/). Third-party pages saying the same: [search summary] — [oakgen.ai](https://oakgen.ai/blog/veo-4-first-look-whats-new)

**Google Gemini Omni Flash 1.2** (model ID `gemini-omni-1.2-flash`)
- GA on Google Cloud, release date November 5, 2026, retirement "November 5, 2027 or later". Output "with synchronized audio up to 15 seconds at 360p, 720p, 1080p, or 4K". Aspect ratios 16:9, 9:16. Max 3 videos per prompt. Max 10 images per prompt. Audio input not supported. Sound generation: "Speech, music, sound effects". [page read] — [Google Cloud: Gemini Omni 1.2 Flash](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/omni-1-2-flash)
- Duration: "any whole second from 3 to 15 seconds"; default 10 s; a duration set in the API overrides any length written in the prompt; over 15 s returns an error. First+last frame: 3–10 s only. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Resolution: default 720p; `1080p` and `4k` are labelled "(upscaled)"; 360p is a cheaper draft mode. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- References: "up to 6 reference images per request (up to 3 images per character for up to 2 characters)". Reference videos: 1 (up to 3 s) for 11–15 s outputs, up to 3 for 3–10 s outputs; audio in a reference video is ignored. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Extension: 3–10 s per turn using the last 10 s as context. Total length stated differently by surface: "up to a total video length of 30 seconds" (Gemini API) versus "a total output duration of up to 40 seconds" (Google Cloud) and "in 10 second intervals, up to 40 seconds total" (DeepMind, written for Omni 1.1). [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni); [Google Cloud: Extend videos](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/extend-videos); [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)
- `gemini-omni-1.1-flash` requests route to 1.2 from December 3, 2026. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Languages: "English (EN) is fully supported, but other languages have not been evaluated, so they may work but results can vary." [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Not supported: system instructions, temperature, negative-prompt field ("you can put your negatives in the regular prompt: e.g., "Do not do X""), voice editing, audio uploads. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- All generated videos carry SynthID; content made in the Gemini app, Flow or YouTube also carries C2PA credentials. [page read] — [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)
- Correction to first pass: the third-party figures "4, 6, 8, 10, 12, 15 s only" and "12/15 s blocked with 4+ images" described one reseller's wrapper, not Google's API. Google's own limits are the ones above. — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md) [community]

**Google Flow (the filmmaking tool)** [page read] — [Flow Help: models & supported features](https://support.google.com/flow/answer/16352836?hl=en); [Flow Help: credits](https://support.google.com/flow/answer/16526234?hl=en); [Flow Help: edit videos & build scenes](https://support.google.com/flow/answer/16935718?hl=en)
- "On December 5, 2026, Veo 3.1 Fast, Veo 3.1 Quality, and Omni Flash 1.1 will be retired." Recommended replacements: Omni Flash 1.2 or Veo 3.1 Lite.
- "On November 5, 2026, Veo Extend was retired. To extend a video, you must be a Google AI Plus, Pro, or Ultra subscriber and use Omni Flash 1.2." (This resolves the first-pass conflict: the retirement is real, in Flow. Veo extension still exists on Google Cloud.)
- Omni Flash 1.2 in Flow: 3–10 s without a subscription; 3–15 s with Google AI Plus/Pro/Ultra; text, frames, ingredients/references and video-to-video editing; Omni Extend adds 3–10 s with up to 3 image references (subscribers only); upscale to 1080p, or 4K for Ultra.
- Veo 3.1 Lite in Flow: 720p; 4/6/8 s; ingredients "8s videos only"; no video editing, no extend.
- Veo 3.1 Quality (until 5 Dec): no Ingredients, no editing, no extend.
- Credits: everyone gets 50 Flow credits per day (unused do not roll over); Plus +200/month, Pro +1,000, Ultra $100 +10,000, Ultra $200 +25,000. Non-subscribers may be unable to generate video at peak hours (about 2–5 PM UTC).
- Costs: Omni 1.2 at 720p = 3 credits/s up to 10 s, 6 credits per extra second for 11–15 s; at 360p = 1 credit/s (2 for 11–15 s). Veo 3.1 Lite = 10 credits per clip (5 for Ultra). Retiring models: Veo 3.1 Fast 20, Veo 3.1 Quality 100 per clip. 4K upscale = 50 credits flat for 1–10 s (Ultra only). Edits cost the same per second as generations.
- Uploaded video for editing: up to 60 s / 1 GB, trimmed to 30 s; edit a segment of up to 10 s (15 s for subscribers); "up to 3 conversational turns without losing the context of your previous edits".
- Scenebuilder: arrange, reorder, trim, preview and download a sequence (More → Add to Scene).
- Flow UI language list includes Portuguese and the country list includes Brazil, but: "For best results with our tools, we recommend using English prompts." [page read] — [Flow Help: where you can use Flow](https://support.google.com/flow/answer/16353544?hl=en)

**Runway**
- Gen-4.5: announced December 1, 2025; "ranked #1 on the Artificial Analysis Text-to-Video benchmark with 1,247 Elo points" (leaderboard as of November 30, 2025). [page read] — [Runway Research: Gen-4.5](https://runway.com/research/introducing-runway-gen-4.5)
- **Gen-4.5 has no native audio:** "A video generated with Runway's Gen-4.5 model, which doesn't generate embedded audio itself, can go straight into Runway's generative audio tools for voice, sound effects and music". (Article dated September 12, 2026. This resolves the first-pass conflict. The December 2025 announcement of native audio for Gen-4.5 is not reflected in any changelog entry I could find.) [page read] — [Runway: Can AI generate videos with sound?](https://runway.com/articles/can-ai-generate-videos-with-sound); [Runway changelog](https://runway.com/changelog)
- Gen-4.5 clip length 2–10 seconds; "Camera-directed image to video with references for consistent characters and scenes"; "Newer models now go further on shot length and reference capacity." [page read] — [Runway: Can AI generate cinematic video footage?](https://runway.com/articles/ai-generate-cinematic-video)
- Gen-4.5 cost: 12 credits per second is consistent with Runway's own pricing page ("625 credits monthly = 52s of Gen-4.5"); API price $0.12/sec. 720p, 24/25 fps and six aspect ratios remain [search summary] from the blocked help article. [page read] — [Runway pricing](https://runway.com/pricing); [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/). [search summary] — [Runway Help: Creating with Gen-4.5](https://help.runwayml.com/hc/en-us/articles/46974685288467-Creating-with-Gen-4-5)
- Plans: Free 125 one-time credits; Standard $15/month ($12 billed annually), 625 credits; Pro $35 ($28), 2,250 credits; Max $95 ($76), 9,500 credits with one-month rollover. Standard and up: no watermarks, 4K upscaling. [page read] — [Runway pricing](https://runway.com/pricing)
- Aleph 2.0 exists (confirmed): "Edit a frame the way you want, and Aleph 2.0 — our upgraded video editing model, now in Edit Studio — edits the rest of your video to match." API: `aleph2`, $0.28/sec, "in-context video editing model with keyframe-guided control". Removal needs no mask: "describe what to remove, "remove the trash can," for example". The old mask-based Inpainting tool was retired on July 30, 2026. [page read] — [Runway changelog](https://runway.com/changelog); [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/); [Runway: AI video inpainting](https://runway.com/articles/ai-video-inpainting)
- Aleph 2.0 input limits (2–30 s, 32 MB, up to 5 keyframes) and output resolution remain unverified. [search summary] — [cinemagiq: Runway Aleph 2.0](https://cinemagiq.com/resources/models/runway-aleph)
- Act-Two: API `act_two`, "Runway's motion capture model", $0.05/sec; voice can be changed inside the Act-Two interface. The 30-second limit and 1280x720 output remain [search summary]. [page read] — [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/); [Runway changelog](https://runway.com/changelog). [search summary] — [Runway Help: Act-Two](https://help.runwayml.com/hc/en-us/articles/42311337895827-Performance-Capture-with-Act-Two)
- Runway hosts other vendors' models. API prices listed: Veo 3.1 from $0.20/sec, Veo 3.1 Fast from $0.10/sec, Gemini Omni 1.2 Flash from $0.02/sec, Kling 4.0 from $0.157/sec, Seedance 2.5 from $0.20/sec. Inside Runway, Omni "generates 3–10 second shots at 720p". [page read] — [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/); [Runway: cinematic video](https://runway.com/articles/ai-generate-cinematic-video)
- Multi-Shot Video recipe (API): auto mode from one story prompt (max 2,500 characters) or custom mode with "3–5 shots, each with a prompt (3–512 characters) and a duration"; total 5, 10 or 15 s; 720p or 1080p ratios; optional first frame; audio defaults to true. [page read] — [Runway Dev: Multi-Shot Video recipe](https://docs.dev.runwayml.com/recipes/multi-shot-video/)
- Gen-4.5 and Aleph 2 can export ProRes 4444 with PCM audio or PNG sequences; there is a Runway panel for Premiere Pro and After Effects. [page read] — [Runway changelog](https://runway.com/changelog)

### Inferences
- For Brazilian novela/microdrama work in December 2026 the practical Google route is Flow with Omni Flash 1.2 (dialogue, references, voices, extend) plus Veo 3.1 Lite as a cheap 8-second option; full Veo 3.1 with 4K and reference images now lives on Google Cloud, not in Flow.
- Any tutorial that tells you to pick "Veo 3.1 Quality" or "Veo 3.1 Fast" in Flow, or to use Veo Extend / Scene Builder extend, is out of date from 5 Dec 2026.
- On Runway, Gen-4.5 is a picture-only tool. A dialogue scene there means one of: Act-Two performance transfer, a hosted audio-native model, or lip-sync/dialogue apps added afterwards.

### Gaps
- Runway help-center specs (Gen-4.5 resolution/fps/ratios, Act-Two limits, Aleph 2.0 limits) could not be read.
- Google Cloud per-second prices for Veo 3.1 and Omni were not collected.
- Whether Veo 3.1 (full) stays available in the Gemini app after 5 Dec 2026 was not checked.

---

## 2. What prompt formula does each vendor officially recommend?

### Takeaway
All three vendors converge on camera → subject → action → setting → look, with audio written as its own sentences. Google now publishes one shared prompt guide for Omni Flash and Veo; Runway publishes a four-part formula with strict "one action, positive phrasing" rules; OpenAI's Sora template survives as a layout.

### Cited Findings

**Google — Veo 3.1 launch guide** [page read] — [Google Cloud blog: Ultimate prompting guide for Veo 3.1](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`
- Audio: dialogue in quotation marks (`A woman says, "We have to leave now."`), `SFX: thunder cracks in the distance`, `Ambient noise: the quiet hum of a starship bridge`.
- Negatives: "specify "a desolate landscape with no buildings or roads" instead of "no man-made structures"."

**Google — shared prompt guide for Gemini Omni Flash and Veo (page last updated 2026-12-01)** [page read] — [Google Cloud: Video generation prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/video-gen-prompt-guide)
- Prompt elements named on the page include subject, action, audio, cinematic terms and negative prompts; "You don't need to use all elements in every prompt".
- Audio: "Clearly specify if you want audio. We recommend that you use separate sentences in your prompt to describe the audio."
- Dialogue examples use a colon, not quotes: "the man in the red hat says: Where is the rabbit?", "a voiceover with a polished British accent speaks in a serious, urgent tone", "two people discuss a movie."
- Negative prompt field (Veo): "Not recommended: using instructive language or words such as "no" or "don't"" … "Recommended: Describe what you don't want to see. For example, "wall, frame"". Example negative prompt: "urban background, man-made structures, dark, stormy, or threatening atmosphere."
- Cinematic terms the page says you can use: "match cut", "jump cut", "establishing shot sequence", "montage", "split diopter effect."

**Google — best practices (page last updated 2026-12-01)** [page read] — [Google Cloud: Best practices for generating videos](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice)
- Clear over chatty. Recommended: "Low-angle close-up shot of a man with a somber expression. The scene is dimly lit, conveying a melancholic mood".
- "Focus short videos on a single scene … Trying to chain multiple distinct events (A then B then C) in one prompt for a short video often leads to muddled or incomplete videos." Generate each part as a separate clip.
- Character and voice consistency: give the character a name and a voice style; "Copy and paste the entire, unchanged character description into your prompt for every new scene"; "use the same seed parameter".
- Image-to-video: "Prompt for motion only"; refer to the character as "the subject", "the woman", "he", "she"; three movement types — camera motion ("Slow dolly in on the subject."), subject animation, environmental animation.

**Google DeepMind — Veo 3 prompt page** [page read] — [DeepMind: How to create effective prompts with Veo 3](https://deepmind.google/models/veo/prompt-guide/)
- Elements: shot framing and motion, style, lighting, character descriptions, location, action, dialogue. "Veo 3 can generate dialogue. You can either pick a topic for characters to talk about, or give characters specific things to say."
- "You can integrate audio cues into your prompt, or include them in a separate section."

**Google DeepMind — Gemini Omni prompt page** [page read] — [DeepMind: How to create effective prompts with Gemini Omni](https://deepmind.google/models/gemini-omni/prompt-guide/)
- Five elements: shot framing and motion; style; lighting; location; action.
- "With Veo, you need to share precise instructions to get the best results. But with Gemini Omni, you don't have to be as prescriptive with your prompt."
- Camera wording: "If you want a continuous shot, ask for “one continuous shot” or “oner”. Try out specific angles – like “static”, “locked off”, or “fixed”. Explore different movements, like “push in”, “punch in”, or “dolly zoom”." Camera types: "natural smartphone zoom", "film camera", "webcam style".

**Google — Omni Flash prompt guide inside the API docs** [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Single scene must be requested: "In a single unbroken scene", "In a single continuous shot", "No scene cuts".
- Unwanted elements: "No dialogue", "No embellishments", "No extra sound effects".
- Editing: "Simple prompts work best for video editing. Overly descriptive prompts can lead to unintended changes." Add "Keep everything else the same".
- Audio: describe it, "especially important if you want music": "Include calm background music", "The video has a high energy techno beat".
- Meta prompting lines offered by Google, e.g. "Consider micro-detail, expression and timing to create a very rich, detailed but entirely natural scene."
- "Do not include control strings (such as `<FIRST_FRAME>`, `<LAST_FRAME>`, `<IMAGE_REF_0>`, or `<VIDEO_REF_0>`) in your text prompts. These tags are deprecated and unsupported in future models. Describe how each image or video should be used in natural language instead."

**Google Flow** [page read] — [Flow Help: Create videos](https://support.google.com/flow/answer/16353334?hl=en)
- "Be specific about the subject, action, environment, lighting, and style."
- "Your text prompt should complement, not contradict, your visual inputs." "provide subject or product references on a plain or segmented background."

**Runway** [page read] — [Runway: AI Video Prompting Guide: 92 Ready-to-Use Prompts](https://runway.com/articles/ai-video-prompting-guide) (dated November 4, 2025 — possibly outdated, but still the live page)
- Formula: `[Camera Movement] + [Scene] + [Action] + [Details]`. Said to work "across all major models hosted on Runway, including Gen-4, Veo 3.1, and others".
- Model example: "Slow dolly forward through misty forest. Ancient trees tower overhead. Figure in red coat walks away from camera. Sunlight pierces through canopy."
- Rules, verbatim:
  - "Use positive phrasing: … When you write "No camera shake," the AI might focus on the word "shake" and give you exactly that. Instead, write "Smooth, stable camera movement""
  - "Keep it under 10 seconds"
  - "One action per prompt: "Woman walks to door" not "Woman walks to door, opens it, walks through, closes it, walks down hallway.""
  - "Avoid temporal references: Don't use "then," "next," "after that." Each prompt is independent."
  - "Specify the shot type first"
  - "Choose one primary movement per prompt. Multiple camera directions in a single prompt confuse the AI"
  - "Combine one speed with one quality for best results: "Slow motion with smooth glide""
  - "Expect iteration. Professional creators generate 5-10 variations before landing on the perfect shot."
- Per-shot fields for sequences: "subject, action, location, camera angle, camera movement, lighting and visual style, plus an approximate duration." [page read] — [Runway: Multi-shot AI video generator](https://runway.com/articles/multi-shot-ai-video-generator)
- Runway's realistic-video advice as quoted in its cinematic guide: four parts — "subject, motion, lighting and physics" — in "20–50 words". [page read] — [Runway: cinematic video](https://runway.com/articles/ai-generate-cinematic-video)
- Gen-4 help-center guide (positive phrasing, "the subject", start simple and iterate, image-to-video prompts focus on motion) — unchanged from first pass, still unread. [search summary] — [Runway Help: Gen-4 Video Prompting Guide](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)
- Aleph 2.0 editing: state the change in one instruction ("remove the trash can"); for broader edits it "applies the same Aleph 2.0 model across a whole scene while protecting the person or object in focus". [page read] — [Runway: AI video inpainting](https://runway.com/articles/ai-video-inpainting)

**OpenAI Sora 2 (discontinued; layout still reusable)** [page read] — [OpenAI Cookbook: Sora 2 Prompting Guide](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- "Think of prompting like briefing a cinematographer who has never seen your storyboard."
- "Each shot should have one clear camera move and one clear subject action."
- Template, verbatim:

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

- Weak → strong: “A beautiful street at night” → “Wet asphalt, zebra crosswalk, neon signs reflecting in puddles”; `Actor walks across the room.` → `Actor takes four steps to the window, pauses, and pulls the curtain in the final second.`; "Naming three to five colors helps keep the palette stable across shots."

**Community formula (Replicate, June 2025, Veo 3 — outputs shown)** [community] — [Replicate blog: How to prompt Veo 3 for the best results](https://replicate.com/blog/using-and-prompting-veo-3)
- Elements: subject, context, action, style, camera motion, composition, ambiance, plus audio.
- "For the same prompt, even one that's fairly simple, Veo 3 will output very similar results" — change the prompt, not the seed, when exploring. Written for Veo 3; not re-tested on 3.1 or Omni.

### Inferences
- Negative instructions differ by surface: Veo's negative-prompt field wants bare nouns ("wall, frame"); Omni has no such field and accepts plain "No …" sentences in the prompt; Runway says avoid negatives. One house template needs three variants of its "exclusions" line.
- Runway's "one action, no 'then'" rule and Google's "single scene per short clip" rule say the same thing: plan coverage as separate clips.

### Gaps
- Runway's help-center Gen-4/Gen-4.5 prompting guide, Aleph prompting guide and Act-Two guide were not read.

---

## 3. How do you prompt dialogue with lip-sync, prevent unwanted subtitles, and get Brazilian Portuguese dialogue?

### Takeaway
**Correction to the first pass:** the colon rule is official. Google's current best-practices page says to "use a colon (:) after the speaker's action to denote speech and avoid using quotation marks" to stop the model rendering text. Google's older pages (the Veo 3.1 launch blog, DeepMind's pages) still show dialogue in quotes, so Google's own material is inconsistent; the colon page is the most recently updated. For Brazilian Portuguese there is still no official guidance beyond "English is fully supported, other languages not evaluated"; Brazilian creators report it works when the line is written in Portuguese and the language is named.

### Cited Findings

**Official: colon instead of quotation marks** [page read] — [Google Cloud: Best practices for generating videos](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice)
- Heading "Avoid quotation marks": "To prevent the model from rendering text in the video, use a colon (:) after the speaker's action to denote speech and avoid using quotation marks (")."
  - Not recommended: `A woman says: "My name is Clara."`
  - Recommended: `A woman says: My name is Clara.`
- The page covers both "Gemini Omni and Veo".
- Official dialogue example in colon style (shown with a video on the page): "A medium shot in a dimly lit interrogation room. The seasoned detective says: Your story has holes. The nervous informant, sweating under a single bare bulb, replies: I'm telling you everything I know. The only other sounds are the slow, rhythmic ticking of a wall clock and the faint sound of rain against the window" [page read] — [Google Cloud: Video generation prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/video-gen-prompt-guide)

**Official pages that still use quotes (inconsistency)**
- Veo 3.1 launch blog: `A woman says, "We have to leave now."` and the detective Ingredients prompts. [page read] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- DeepMind Veo 3 page: the old-sailor prompt and `Camper: "I'm one with nature now!"`. [page read] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/)
- DeepMind Omni page: extension prompts such as `The man in the blue sweater replies: "Did your father go out on the boat too?"` (colon and quotes together). [page read] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)

**Community evidence for the colon and "(no subtitles)"**
- Replicate (June 2025, Veo 3; prompts shown with their output videos): "it's very common to see poorly spelled and incorrect subtitles in the outputs". Fixes listed:
  - "put the speech you want to hear after a colon, like: “A guy says: My name is Ben” rather than in quotes"
  - "put “(no subtitles)” in the prompt, negatives work well in Veo 3 prompts"
  - "if all else fails, keep saying No subtitles. No subtitles! Multiple times."
  [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3)
- Runway's own audio advice for Veo on Runway: "Character turns to camera and says: Welcome to the future of creativity. (no subtitles)" [page read] — [Runway: AI Video Prompting Guide](https://runway.com/articles/ai-video-prompting-guide)
- A 2026 blog template (calls itself "tested" but shows no test data): `[SPEAKER] says: [spoken line, plain text, no quotes, no apostrophes].` then `(no subtitles, no captions, no on-screen text)` placed "immediately after the spoken line", plus the negative-prompt field: `subtitles, captions, on-screen text, text overlay, watermark, words on screen`. [community, no evidence shown] — [veo3ai.io: remove subtitles](https://www.veo3ai.io/blog/veo-3-remove-subtitles-captions-fix-2026)
- Omni: one reseller blog states the same rule — "A woman says: My name is Clara. → she speaks the line aloud, lip-synced." versus quotes → "the words appear as text in the frame". The example is identical to Google's best-practices page, so this looks like a restatement of Google rather than independent testing. [community, no evidence shown] — [aristotto.ai: Omni 1.1 Flash](https://aristotto.ai/blog/gemini-omni-1-1-flash-review-and-prompting-guide)
- A reseller repo's measured line lengths for Omni (about 2.8 words per second: 19 words for 8 s, 25 for 10 s, 39 for 15 s) and its closing line "Nothing else is spoken, nothing after the last word. No captions, no added text." [community; the repo says it measured this on 2026-10-30 and 2026-11-08, data not shown] — [novoads/agent-skills](https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md)

**Dialogue length, speaker assignment, pronunciation**
- "try to keep your dialogue short. It should be something that can be said in just about 8 seconds." Too much text → the character speaks unnaturally fast; too little → "awkward silences or a character saying nonsensical AI gibberish". Demonstrated with two videos. [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3)
- Wrong speaker: "you will sometimes find that Veo 3 mixes up who says what. This is common when the characters have similar descriptions". Fix by identifying speakers by a visible trait:
  - `The woman wearing pink says: But I’m the one who’s wearing pink`
  - `The man with the glasses replies: No, I’m the one with the glasses`
  [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3)
- Google's official Veo 3.1 dialogue workflow uses one speaker per shot (see section 4). [page read] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- Pronunciation: spell names phonetically — "foh-fur’s and Shreedar’s" (Replicate); "“Run-way” instead of “Runway”" (Runway). [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3); [page read] — [Runway: AI Video Prompting Guide](https://runway.com/articles/ai-video-prompting-guide)
- Unwanted laugh track: "A live studio audience is a common hallucination." Fix: prompt the audio you expect, e.g. "sounds of distant bands, noisy crowd, ambient background of a busy festival field". [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3)
- Voice consistency (official): describe the voice in identical words in every prompt — "In a voice that is crisp and clear, with a thoughtful, analytical tone and a standard American accent, Clara says: …" — and reuse the seed. [page read] — [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice)
- Flow voice references (Omni Flash only, and only with Ingredients): add a preset voice and reference it as `@Voice` (example "@Voice: Andrew."); or create a custom voice from a preset with a description such as “Make the voice sound slightly raspy with a New York accent.” Characters are referenced as `@Name`, e.g. "@CaptainZoro walking through a futuristic city." [page read] — [Flow Help: Create videos](https://support.google.com/flow/answer/16353334?hl=en)
- Omni limits that affect dialogue: you cannot extend an **uploaded** video of someone talking to add more dialogue; multi-turn extension of a generated video can add speech; "Voice editing is not supported." [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Industry caveat quoted by Runway from Google DeepMind: "natural and consistent spoken audio, particularly for shorter speech segments, remains an area of active development." Runway adds: "It's worth testing a short clip before committing to a longer dialogue-heavy sequence". [page read] — [Runway: video with sound](https://runway.com/articles/can-ai-generate-videos-with-sound)
- Sora 2 (historical): `Dialogue:` block with labelled speakers and alternating turns; "a 4-second shot will usually accommodate one or two short exchanges". [page read] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)

**Runway routes to a talking character** [page read] — [Runway: AI lip sync](https://runway.com/articles/ai-lip-sync); [Runway: video with sound](https://runway.com/articles/can-ai-generate-videos-with-sound)
- Three approaches: prompt-to-video with an audio-native model ("you get less say over the exact performance, and sync quality can vary"); a still photo plus an audio clip (Runway's "Add Dialogue" app); performance transfer with Act-Two ("You act out the line on camera, and the model transfers your mouth movements, expressions and timing").
- "Front-facing, well lit, with the mouth clearly visible gives the model the most to work with." "Run a short test first."
- Runway also lists ElevenLabs voice dubbing ("Translate audio into other languages") and multi-speaker dialogue audio among its tools. [page read] — [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/); [Runway changelog](https://runway.com/changelog)

**Brazilian Portuguese**
- Official position: Veo on Google Cloud lists "Prompt languages: English". Omni: "English (EN) is fully supported, but other languages have not been evaluated". Flow: "we recommend using English prompts". [page read] — [Google Cloud: Veo 3.1](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate); [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni); [Flow Help](https://support.google.com/flow/answer/16353544?hl=en)
- Non-English speech can work: a customer quote on DeepMind's Omni page says the model "accurately rendered and synced Punjabi spoken dialogue" (Parth Chadha, Stan). A vendor-selected testimonial, not a test of Portuguese. [page read] — [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)
- CNN Brasil (June 2025): "escreva apenas os diálogos em português e mantenha o restante do prompt em inglês. Logo no início, indique que as falas devem ser em português — por exemplo, escreva: "Voices: Brazilian Portuguese"." Attributed to "alguns usuários". [community, no evidence shown; page read] — [CNN Brasil](https://www.cnnbrasil.com.br/tecnologia/saiba-como-criar-videos-gerados-por-ia-com-o-veo-3-do-google/)
- M2BR Academy: "O prompt precisa ser feito em inglês, mas você pode pedir que os personagens falem português com sotaque brasileiro." Example: `A man named Henrique demonstrates flying shoes while saying in Portuguese: "Nunca mais chegue atrasado para nenhuma reunião."` Also: "É importante também indicar que você não quer legendas, pois isso ainda gera erros com frequência." and results often come "com erros (fala trocada, legendas erradas, bugs visuais)". [community, no evidence shown; page read] — [M2BR Academy](https://m2br.academy/como-usar-o-veo3-guia-pratico-com-exemplos-reais/)
- IA Blog (Brazil) publishes a prompt it says produced the video embedded on its page (Veo 3, Brazilian Portuguese speech). Full prompt in section 5. Its advice: "se o prompt for muito detalhado em relação à movimentação de câmera e ambiente, o modelo pode reduzir a qualidade da fala ou cortá-la antes do fim." [community, output shown per the page; page read] — [iablog.com.br](https://iablog.com.br/veo-3/)
- Treinamentos AF: "limite cada fala a no máximo 10 palavras e divida em múltiplos clipes"; lip-sync is said to slip above 12–15 words; add subtitles afterwards in CapCut or DaVinci Resolve. [community, no evidence shown; page read] — [treinamentosaf.com.br](https://treinamentosaf.com.br/veo-3-como-usar/)
- A Portuguese (Portugal) guide uses the pattern `she says in European Portuguese, excited but hushed: "Não vais acreditar no que descobri…"` — i.e. language name + tone + line. Swap in "Brazilian Portuguese" for Brazil. Ten such prompts on the page; no outputs shown. [community, no evidence shown; page read] — [kairosafiliados.pt](https://kairosafiliados.pt/prompts-veo-3-videos-virais/)
- All Brazilian/Portuguese examples found write the Portuguese line **in quotes**, which is the format Google's current page says can trigger on-screen text.

### Inferences
- Recommended pattern to test first for a Brazilian line (assembled from the sources above, not itself tested): English description, speaker identified by a visible trait, `says in Brazilian Portuguese, [tone]:` followed by the line with **no quotation marks**, about 8–10 words for an 8-second clip, then an explicit audio sentence and a no-captions instruction in the form the surface accepts.
- Because quotes are still used in Google's own older examples and in every Brazilian guide found, expect both formats to produce speech; the difference Google documents is the risk of rendered text.
- For recurring novela characters in Flow, the documented tools for a stable voice are `@Voice` references/custom voices (Omni + Ingredients) and repeating an identical voice description.

### Gaps
- No source showing side-by-side outputs for Brazilian Portuguese accent or lip-sync quality on Veo 3.1 or Omni Flash 1.2.
- No Reddit evidence (site refused access).
- No Runway documentation read on Act-Two with Portuguese audio.
- Whether Flow's preset voices include Brazilian Portuguese voices is not stated on the pages read.

---

## 4. How does multi-shot / timestamp / sequence prompting work in each model?

### Takeaway
Veo 3.1: bracketed timestamps inside one 8-second clip are officially shown, but Google's best-practices page prefers one scene per clip. Omni Flash 1.2: cuts are the default, natural-language timing or a `[0-5s]` timecode syntax both work, and extension timecodes restart at 0. Runway: one action per prompt, sequences built shot by shot with reference images and the last-frame technique, or the Multi-Shot Video app/recipe for 3–5 shots.

### Cited Findings

**Veo 3.1 — timestamp prompt (official, shown with video)** [page read] — [Google Cloud blog: Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

```text
[00:00-00:02] Medium shot from behind a young female explorer with a leather satchel and messy brown hair in a ponytail, as she pushes aside a large jungle vine to reveal a hidden path.

[00:02-00:04] Reverse shot of the explorer's freckled face, her expression filled with awe as she gazes upon ancient, moss-covered ruins in the background. SFX: The rustle of dense leaves, distant exotic bird calls.

[00:04-00:06] Tracking shot following the explorer as she steps into the clearing and runs her hand over the intricate carvings on a crumbling stone wall. Emotion: Wonder and reverence.

[00:06-00:08] Wide, high-angle crane shot, revealing the lone explorer standing small in the center of the vast, forgotten temple complex, half-swallowed by the jungle. SFX: A swelling, gentle orchestral score begins to play.
```

**Veo 3.1 — Ingredients dialogue scene, one speaker per shot (official)** [page read] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- "Using the provided images for the detective, the woman, and the office setting, create a medium shot of the detective behind his desk. He looks up at the woman and says in a weary voice, "Of all the offices in this town, you had to walk into mine.""
- "Using the provided images for the detective, the woman, and the office setting, create a shot focusing on the woman. A slight, mysterious smile plays on her lips as she replies, "You were highly recommended.""

**Veo 3.1 — first and last frame (official)** [page read] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- "The camera performs a smooth 180-degree arc shot, starting with the front-facing view of the singer and circling around her to seamlessly end on the POV shot from behind her on stage. The singer sings "when you look me in the eyes, I can see a million stars.""

**Veo/Omni — separate clips instead of chained events (official)** [page read] — [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice)
- Not recommended: "A detective finds a clue in a library, then drives across the city at night, and then confronts a suspect in a warehouse"
- Recommended: Clip 1: "close-up on a detective's gloved hand brushing dust off an old book in a dark library, revealing a hidden symbol" · Clip 2: "a car driving through a neon-lit city at night, with rain streaking across the windshield, in a film noir style" · Clip 3: "inside a shadowy warehouse, a detective stands opposite a silhouetted figure, creating a tense atmosphere"

**Gemini Omni Flash 1.2 (official)** [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- "By default Omni Flash will try to create a video with a few different shots. It'll attempt to craft an interesting narrative based on the prompt."
- Timing in natural language: "After 3 seconds, a woman enters the scene." · "At 5s the chorus starts in the background audio." · "Every 2s cut to a new frame."
- Timecode syntax, verbatim:

```none
[0-5s] A person is walking down a quiet street
[5-10s] They stop and turn around toward a glowing doorway
[10-15s] They start running into the portal
```

- Extension prompts: `"Extend this video"`, `"The scene continues"`, `"Continue the scene: the camera pans across the mountains"`, `"Show the same characters in the next scene"`, `"The person shown in the reference image enters the scene"`, `"The music continues into the chorus"`.
- "If using timestamps or a timecode syntax, 0s refers to the beginning of the extended part of the video."
- "10-second lookback window … If a character or visual element only appeared before the final 10 seconds, mention it again in your prompt or pass it as a reference image."
- Stateful editing: each turn "builds on the previous result … preserving elements you did not mention".
- Extension with dialogue, from DeepMind's page (shown with video): Prompt 1: `The man in the blue sweater replies: "Did your father go out on the boat too?"` Prompt 2: `The camera pulls back in one continuous movement as he continues his story: "He used to say that this harbour had a soul. And that the boats were a part of us." The music swells.` [page read] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)
- First/last frame: "Clearly define what is in your initial frame, specify the exact camera movement or transition path that takes place in between, and state precisely what the final frame should reveal." [page read] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)
- Storyboard as input: "Show me in this story. Follow the story exactly in order starting top left. Entire story in 10 seconds. Cinematic" [page read] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)

**Runway** [page read] — [Runway: Multi-shot AI video generator](https://runway.com/articles/multi-shot-ai-video-generator)
- "describe one shot at a time rather than asking for the whole sequence in a single prompt."
- Structure: establish the scene → develop the action → reveal/payoff. Progression "wide to medium to close-up".
- Failure table (Runway's own): character drift → reference image in every shot; environment drift → one location reference reused; action discontinuity → "Prompt in terms of continuation, describing where the previous shot ended"; inconsistent camera language → repeat one visual-style phrase; overloaded prompts → one primary action per shot; incompatible cuts → plan the progression.
- "The last-frame technique": "generate shot one, take its last frame, use that frame plus a continuation prompt to generate shot two and repeat."
- Multi-Shot Video app: "up to five connected shots from a single prompt in either an automatic or a shot-by-shot mode". API details in section 1.
- Runway's model-list page gives an official multi-shot prompt for Kling 4.0 hosted on Runway (hard cuts at stated seconds, "SHOT 1 — 0–2 seconds: …"); Kling is outside this file's scope but the pattern is there. [page read] — [Runway Dev: models](https://docs.dev.runwayml.com/guides/models/)

**Sora 2 (historical)** [page read] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)
- "keep each shot block distinct: one camera setup, one subject action, and one lighting recipe at a time."

```text
Optimized Shot List (2 shots / 4 s total)

0.00–2.40 — “Arrival Drift” (32 mm, shoulder-mounted slow dolly left)
Camera slides past platform signage edge; shallow focus reveals traveler mid-frame looking down tracks. Morning light blooms across lens; train headlights flare softly through mist. Purpose: establish setting and tone, hint anticipation.

2.40–4.00 — “Turn and Pause” (50 mm, slow arc in)
Cut to tighter over-shoulder arc as train halts; traveler turns slightly toward camera, catching sunlight rim across cheek and phone screen reflection. Eyes flick up toward something unseen. Purpose: create human focal moment with minimal motion.
```

**JSON / structured prompts**
- No vendor page read in this pass recommends JSON-formatted prompts for Veo, Omni or Runway. Google's and Runway's guides all use prose; Omni's docs say "there is no precise syntax needed and you can use natural language".
- A GitHub collection of 31 Veo 3 prompts "with complete JSON specifications" exists (77 stars, updated 2026-12-01). Its README shows no outputs or tests, and its subjects are brand/transformation clips, not dialogue scenes. [community, no evidence shown; page read] — [liu-kaining/Awesome-Veo3-Prompts](https://github.com/liu-kaining/Awesome-Veo3-Prompts)

### Inferences
- For dialogue scenes, the documented reliable unit is still one speaking beat per clip, cut together in Scenebuilder or an editor. Omni's 15 seconds and timecode syntax make a two-line exchange in one clip plausible, but no official example shows two speakers in a timecoded Omni prompt.
- JSON prompting has no vendor backing and no evidence in the sources I could reach; treat it as a personal organisation format, not a model feature.

### Gaps
- No tested creator write-up on JSON vs prose could be reached without search.
- Runway help-center guidance on Gen-4.5 sequenced prompts not read.

---

## 5. Verbatim example prompts and what evidence each has

### Takeaway
The file now holds verbatim prompts from Google (Cloud blog, Cloud docs, DeepMind, Gemini API docs), Runway (articles and Gen-4.5 research page), OpenAI (cookbook), Replicate, and Brazilian/Portuguese creator pages. Vendor pages show the output video beside the prompt unless stated otherwise.

### Cited Findings

**A. Google Veo — dialogue and character scenes**

1. Interrogation, colon style — see section 3. [page read; video on page] — [Google Cloud: prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/video-gen-prompt-guide)
2. Consistent character and voice across three scenes (official; "generated using the same seed parameter"). [page read; video on page] — [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice)

```text
A medium shot, with the camera slowly dollying forward in a dimly lit, grand Parisian archive. Dust motes dance in a single beam of light from a high window. Clara, a historian in her early 30s, with observant, dark brown eyes that hold a quiet intensity. She has chin-length, black hair styled in a classic bob. She is dressed in a sophisticated, dark navy-blue wool coat, with a silk scarf patterned with subtle gold and cream designs tied around her neck. She stands before a large, ancient wooden table, carefully turning the fragile, yellowed page of a massive, leather-bound book. Her expression is one of deep concentration. In a voice that is crisp and clear, with a thoughtful, analytical tone and a standard American accent, Clara says: It has to be here
```

```text
A wide shot of the Pont des Arts in Paris at twilight, the sky a mix of deep blue and soft orange. The lights of the city are beginning to twinkle on along the Seine. Clara, a historian in her early 30s, with observant, dark brown eyes that hold a quiet intensity. She has chin-length, black hair styled in a classic bob. She is dressed in a sophisticated, dark navy-blue wool coat, with a silk scarf patterned with subtle gold and cream designs tied around her neck. She leans against the railing, looking out at the water, a small, triumphant smile on her face. She pulls a folded, old map from her coat pocket and looks down at it. In a voice that is crisp and clear, with a thoughtful, analytical tone and a standard American accent, Clara says: I knew it. The path starts from here
```

```text
An eye-level shot in a small, hidden Parisian courtyard, overgrown with ivy and lit by a single, warm gas lamp. Clara, a historian in her early 30s, with observant, dark brown eyes that hold a quiet intensity. She has chin-length, black hair styled in a classic bob. She is dressed in a sophisticated, dark navy-blue wool coat, with a silk scarf patterned with subtle gold and cream designs tied around her neck. She kneels down and runs her fingers over an ancient, carved symbol on a stone paver, almost completely obscured by moss. Her eyes light up with discovery. In a voice that is crisp and clear, with a thoughtful, analytical tone and a standard American accent, Clara says: After all these years, I've found it
```

3. Old sailor monologue. [page read; video on page] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/)

```text
A medium shot frames an old sailor, his knitted blue sailor hat casting a shadow over his eyes, a thick grey beard obscuring his chin. He holds his pipe in one hand, gesturing with it towards the churning, grey sea beyond the ship's railing. "This ocean, it's a force, a wild, untamed might. And she commands your awe, with every breaking light"
```

4. Two-speaker comedy, minimal form: `Camping (Stop Motion): Camper: "I'm one with nature now!" Bear: "Nature would prefer some personal space."` [page read; video on page] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/)
5. Audio in a separate section: `A keyboard whose keys are made of different types of candy. Typing makes sweet, crunchy sounds. Audio: Crunchy, sugary typing sounds, delighted giggles.` [page read; video on page] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/)
6. Detective Ingredients shots 1 and 2, first/last-frame arc shot, timestamp prompt — see section 4. Verified character-for-character against the page in this pass. [page read; video on page] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
7. Three cinematic singles from the same page (verified):

```text
Medium shot, a tired corporate worker, rubbing his temples in exhaustion, in front of a bulky 1980s computer in a cluttered office late at night. The scene is lit by the harsh fluorescent overhead lights and the green glow of the monochrome monitor. Retro aesthetic, shot as if on 1980s color film, slightly grainy.
```
```text
Crane shot starting low on a lone hiker and ascending high above, revealing they are standing on the edge of a colossal, mist-filled canyon at sunrise, epic fantasy style, awe-inspiring, soft morning light.
```
```text
Close-up with very shallow depth of field, a young woman's face, looking out a bus window at the passing city lights with her reflection faintly visible on the glass, inside a bus at night during a rainstorm, melancholic mood with cool blue tones, moody, cinematic.
```

**B. Google Gemini Omni Flash**

8. Single continuous scene with sound design and no dialogue. [page read; example in docs] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)

```none
Continuous, unbroken handheld shot of a fluffy tabby cat sitting on a sunny windowsill, looking out into a leafy garden. The cat's tail twitches slowly, and its ears rotate slightly toward ambient noises. Sunbeams illuminate dust motes in the air. Sound design: Gentle breeze, distant bird chirps. No dialogue.
```

9. First/last frame with a forced single take. [page read; video on page] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)

```text
A close-up low-angle shot of a stylish drummer in a beige suit playing a red drum kit in a grand hall transitions as the camera whip-pans to the side, revealing an older saxophonist playing alongside a ballet dancer spinning in a white outfit under soft purple stage lights. One continuous shot, no jump cuts.
```

10. Extension with dialogue (two prompts) — see section 4. [page read; video on page] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)
11. Camera re-direction edit: `Change the camera angle, a close-up on his shoes, quickly tilting up to medium shot, then widening.` and `Change the camera angle to be over the violinist’s shoulder.` [page read; video on page] — [DeepMind: Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/)
12. Edit prompts, avoid → simplify (official): `Add a cat that jumps onto his lap, he begins to pet it. Keep everything else the same.` · `Make the phone invisible. Keep everything else the same.` [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
13. Environment/character swaps on a multi-turn edit: `Transport the violinist to the image environment` → `Make the violin invisible` → `Change the camera angle to be over the violinist’s shoulder.` [page read; video on page] — [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)
14. Voiceover with exclusions: `A skeuomorphism stop motion explainer about how the brain hippocampus works with a compelling voiceover. Don’t add seahorses. No voice cuts at the end. Don’t add text.` [page read; video on page] — [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)
15. Sketch to footage: `turn this into realistic footage, using the drawing only as a guide for movement, do not show the drawing in the final video` [page read; video on page] — [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)
16. Controlled on-screen text (useful for signs/props): `There is a street sign that says: "This is an AI generation by Omni", there is a storefront that says: "All you need AI", there's a car with the number plate: "OMNI1.2"` — note that here quotes are used deliberately to render text. [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)

**C. Runway**

17. Ten "cinematic sequences" prompts (Runway's four-part formula; the page presents them as ready-to-use and does not pair each with an output). Selection, verbatim. [page read] — [Runway: AI Video Prompting Guide](https://runway.com/articles/ai-video-prompting-guide)

```text
Slow push forward through rain-streaked café window. Warm interior, woman sits at corner table writing in leather journal. She looks up toward camera with slight smile. Soft amber lighting, steam rising from coffee cup.
```
```text
Handheld steady following small child walking through carnival. Blurred neon lights flanking both sides, game booths visible. Child walks forward weaving slightly through crowd. Cotton candy in hand, dusk lighting.
```
```text
Static locked shot of empty subway platform. White tile walls, fluorescent lights overhead, yellow safety line. Train arrives and stops, doors open revealing crowded interior. Sound echoes in station.
```
```text
Whip pan left across busy Tokyo intersection. Shibuya crossing at night, hundreds of pedestrians in crosswalk. Camera whips revealing opposite side of intersection. Neon signs, wet pavement reflecting lights.
```
```text
Slow dolly forward through foggy forest. Ancient redwood trees on both sides, moss-covered trunks. Figure in red raincoat walks away from camera. Morning light shafts piercing through fog.
```

18. Character performance (one action each). [page read] — same Runway page

```text
Static shot of elderly couple's hands meeting. Park bench, two people seated side by side. Hands reach across bench and clasp together. Dappled afternoon sunlight, wedding rings visible.
```
```text
Dolly forward on security guard shining flashlight. Dark museum gallery, paintings on walls. Guard aims flashlight beam at specific painting. Beam illuminates artwork, guard's silhouette visible.
```
```text
Close-up on pianist's hands at keys. Grand piano in empty concert hall, single spotlight overhead. Hands strike final chord with force. Fingers extended, sheet music visible on stand.
```

19. Suspense. [page read] — same Runway page

```text
Slow dolly in on cracked door. Bedroom door slightly ajar, darkness beyond. Door opens wider inch by inch. Hallway light casting shadow, hinges silent.
```
```text
Static shot of child's bedroom at night. Toys on floor, small bed against wall. Closet door slowly creaks open revealing darkness. Nightlight casting shadows, complete silence.
```

20. Transition/match cut: `Dolly forward through doorway. Person walks through door from 1920s room. Emerges into 1950s room on other side. Period-appropriate decor both sides, costume changes.` [page read] — same Runway page
21. Dialogue on an audio-capable model hosted on Runway: `Character turns to camera and says: Welcome to the future of creativity. (no subtitles)` [page read] — same Runway page
22. Gen-4.5 launch prompts (shown beside their videos on the research page; as displayed there, some may be shortened). [page read; video on page] — [Runway Research: Gen-4.5](https://runway.com/research/introducing-runway-gen-4.5)

```text
A continuous shot with no scene cut. We see water coming out of a garden faucet filling up a rusty metal bucket. Right below the bucket is a perfect folded white paper boat with a small yellow flower. The boat rides down a small river of water and enters a house, ending the journey in front of a broken TV.
```
```text
A polar bear sits huddled inside a clear frozen ice block, strapped securely to a small silver utility trailer. The camera follows the trailer pulled by a cord at eye level, then pans to the right to reveal a goat pulling the trailer.
```
```text
Orbiting a snowman in New York. Suddenly, a man bursts out from inside of its center and walks away. Handheld documentary style, natural camera shake, indie film aesthetic.
```
```text
A cinematic scene highlights a young woman with striking features, captured in a close-up that emphasizes her intense gaze. The camera focuses on her face, showcasing her platinum blonde hair.
```
  - Note: these Gen-4.5 prompts use sequencing words ("then", "Suddenly"), which the older Runway article tells you to avoid. Gen-4.5 is evidently marketed as handling sequenced action.
23. Per-shot prompt for a sequence: "Close-up shot of a hand placing a coffee cup on a wooden table. Warm afternoon light through a window. Realistic commercial photography. Slow subtle camera push-in." [page read] — [Runway: Multi-shot AI video generator](https://runway.com/articles/multi-shot-ai-video-generator)
24. Character reference image prompts (for the image model, then reused as the reference): "Photorealistic portrait of a man in his 40s with short gray hair, blue eyes, square jaw, wearing round wire-frame glasses and a navy blazer"; write "A woman in her late 20s with shoulder-length black hair in loose waves, almond-shaped brown eyes, high cheekbones, olive skin tone" rather than "A young woman with dark hair". [page read] — [Runway: Create consistent AI characters](https://runway.com/articles/create-consistent-ai-characters)

**D. Replicate — Veo 3, June 2025 (possibly outdated; every prompt shown with its output video)** [community, outputs shown] — [Replicate blog](https://replicate.com/blog/using-and-prompting-veo-3)

25. `A podcast show, a woman in a grey sweater and dark brown tousled hair in an updo, she looks directly at the camera, with strands framing her face. She talks into a mic saying: This is Replicate’s guide to prompting Veo 3…`
26. Reusable character line with dialogue and subtitle suppression: `John, a man in his 40s with short brown hair, wearing a blue jacket and glasses, looking thoughtful, he says: Hello, my name is John, I am a character invented for this blog post (no subtitles!)`
27. Basic vs detailed: `A man answers a rotary phone` versus

```text
A shaky dolly zoom goes from a far away blur to a close-up cinematic shot of a desperate man in a weathered green trench coat as he picks up a rotary phone mounted on a gritty brick wall, bathed in the eerie glow of a green neon sign. The zoom reveals the tension and the desperation etched on his face as he struggles to talk on the phone. The shallow depth of field focuses on his furrowed brow and the black rotary phone, blurring the background into a sea of neon colors and indistinct shadows, creating a sense of urgency and isolation.
```

28. Scripted line with explicit ambience: `a standup comic tells an awkward joke at a music festival: You know what’s great about music festivals? Watching 20,000 people pretend they knew this band before today while filming vertical videos they’ll never watch.`
29. Outro with doubled no-subtitles: `A podcast show, a woman in a grey sweater and dark brown tousled hair in an updo, with strands framing her face. She is in a room with pink and gold uplighting. No subtitles. She is giving an outro and looks directly at the camera as she talks into a mic saying (no subtitles!): So that’s the end of our guide, we hope you found it useful. Feel free to try Veo 3 on Replicate, and don’t forget to follow us on X.`
30. Selfie formula (note this one uses quotes): `A selfie video of a travel blogger exploring a bustling Tokyo street market. She’s wearing a vintage denim jacket and has excitement in her eyes. The afternoon sun creates beautiful shadows between the vendor stalls. She’s sampling different street foods while talking, occasionally looking into the camera before turning to point at interesting stalls. The image is slightly grainy, looks very film-like. She speaks in a British accent and says: “Okay, you have to try this place when you visit Tokyo. The takoyaki here is absolutely incredible, and the vendor just told me it’s been in his family for three generations.” She ends with a thumbs up.`

**E. Portuguese-language dialogue prompts**

31. Brazilian Portuguese, Veo 3; the page says this prompt produced the video embedded above it. [community, output shown per the page] — [iablog.com.br](https://iablog.com.br/veo-3/)

```text
Create an ultra-realistic 8-second cinematic video in a dystopian cyberpunk future. The main character is a Brazilian woman in her 20s, with wet dark hair, visibly tired and breathing fast. She is inside a small, dark room lit only by flickering blue and red lights from emergency screens and distant drones. The environment should feel tense and dangerous, with electronic static, sparks flying from the wall, and a soft alarm sound in the background. There is smoke in the air, and the camera slowly moves toward her face as she speaks directly to it, holding a broken smartphone close to her lips.
The woman speaks in Brazilian Portuguese with desperation in her voice. Use a close-up shot with a subtle handheld camera shake to add realism and urgency. Reflections of binary code flicker on her face as she finishes the message. In the final second, loud mechanical sounds are heard approaching from outside the room, and her eyes widen.
Style: like a high-budget dystopian thriller. Lighting should be dramatic, shadows deep, reflections dynamic. Facial expression: scared but determined.
Portuguese audio (voiceover synced to lip movement):
“Se você tá vendo isso… é porque ainda tem acesso. A inteligência artificial dominou tudo. Nenhum lugar é seguro!.”
```

32. `A man named Henrique demonstrates flying shoes while saying in Portuguese: "Nunca mais chegue atrasado para nenhuma reunião."` [community, no evidence shown] — [M2BR Academy](https://m2br.academy/como-usar-o-veo3-guia-pratico-com-exemplos-reais/)
33. European Portuguese pattern (replace the language name for Brazil). [community, no evidence shown] — [kairosafiliados.pt](https://kairosafiliados.pt/prompts-veo-3-videos-virais/)

```text
Medium close-up, static camera. An elderly Portuguese fisherman with a weathered face and a wool cap, sitting on the edge of his boat at a small harbor, late afternoon sun. He says in European Portuguese, calm and wise: "O meu neto ensinou-me isto no telemóvel. Agora vendo o peixe todo antes das nove." Seagulls and rope creaking.
```
```text
A cozy bedroom at night, fairy lights, a man in his late 20s sitting cross-legged on the bed facing the camera. Slow push-in from medium shot to close-up as tension builds. Warm dim lighting. He says in European Portuguese, lowering his voice: "Eu não devia contar isto… mas já passou um ano." Soft room tone, no music.
```

34. Two-character template written in Portuguese (the page writes whole prompts in Portuguese, contrary to the English-prompt advice elsewhere). [community, no evidence shown] — [treinamentosaf.com.br](https://treinamentosaf.com.br/veo-3-como-usar/)

```text
Plano médio de dois personagens lado a lado — [Personagem A: mulher jovem, cabelo preso, roupa casual] e [Personagem B: homem adulto, barba curta, camisa listrada]. Cenário: [cafeteria movimentada ao fundo, desfocado]. O Personagem A vira para o B e diz: "[Frase 1]". O Personagem B responde com expressão surpresa: "[Frase 2]". Sons ambientes de cafeteria ao fundo. Câmera estática no nível dos olhos.
```

**F. OpenAI Sora 2 (discontinued; reusable layouts)** [page read] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)

35. `In a 90s documentary-style interview, an old Swedish man sits in a study and says, "I still remember when I was young."`
36. Interrogation scene with `Dialogue:` block:

```text
A cramped, windowless room with walls the color of old ash. A single bare bulb dangles from the ceiling, its light pooling onto the scarred metal table at the center. Two chairs face each other across it. On one side sits the Detective, trench coat draped across the back of his chair, eyes sharp and unblinking. Across from him, the Suspect slouches, cigarette smoke curling lazily toward the ceiling. The silence presses in, broken only by the faint hum of the overhead light.

Dialogue:
- Detective: "You’re lying. I can hear it in your silence."
- Suspect: "Or maybe I’m just tired of talking."
- Detective: "Either way, you’ll talk before the night’s over."
```

37. 1970s romantic drama with lines inside the Actions list:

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

38. The cookbook also contains the robot-workshop example and the ultra-detailed train-platform production brief (Format & Look / Lenses & Filtration / Grade / Lighting / Location / Wardrobe / Sound / shot list / Finishing). Image-to-video prompts shown with output GIFs: “She turns around and smiles, then slowly walks out of the frame.” and “The fridge door opens. A cute, chubby purple monster comes out of it.”

### Inferences
- Best-evidenced dialogue prompts for current Google models: items 1, 2 and 10 (official, with video, colon style or current model). Items 25–30 are well evidenced but for Veo 3 in mid-2025.
- The Runway prompts are short by design; they fit Gen-4.5's image-to-video use where the reference image carries the look.

### Gaps
- No verbatim prompts from Runway's help-center Gen-4, Aleph or Act-Two guides.
- No creator-tested prompt for Omni Flash 1.2 dialogue with outputs shown was found.
- No Reddit prompts.

---

## 6. Known failure modes and fixes

### Takeaway
Fixes with vendor backing: colon for speech, one scene and one action per clip, identical character/voice description plus seed, references in every shot, last-frame chaining, explicit audio description, and simple edit prompts ending in "Keep everything else the same".

### Cited Findings
| Failure | Fix | Source and tag |
|---|---|---|
| Burned-in or garbled subtitles (Veo, Omni) | Speech after a colon, no quotation marks | [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice) [page read] |
| Subtitles persist | Add "(no subtitles)"; repeat it; in Veo's negative-prompt field list nouns ("subtitles, captions, on-screen text") | [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community, outputs shown]; [Google Cloud: prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/video-gen-prompt-guide) [page read] for the noun-list form |
| Wrong character speaks | Identify each speaker by a distinct visible trait; or one speaker per shot | [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community, outputs shown]; [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) [page read] |
| Rushed speech / gibberish / silence | Fit the line to the clip (about what can be said in 8 s); not too short either | [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community, outputs shown] |
| Speech cut off or degraded | Reduce camera/environment detail when speech is the priority | [iablog.com.br](https://iablog.com.br/veo-3/) [community] |
| Mispronounced names | Spell phonetically | [Runway](https://runway.com/articles/ai-video-prompting-guide) [page read]; [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community] |
| Laugh track or unwanted music | Describe the exact ambience; in Omni write "No dialogue", "No extra sound effects"; silence must be requested | [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community]; [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni) [page read] |
| Omni cuts between shots when you wanted one take | "In a single continuous shot", "No scene cuts", "one continuous shot" / "oner" | [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni); [DeepMind](https://deepmind.google/models/gemini-omni/prompt-guide/) [page read] |
| Face/costume drift between clips | Paste the unchanged character description; same seed; reference images (Omni: up to 3 per character, 2 characters) | [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice); [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni) [page read] |
| Drift in Runway sequences | Reference image in every shot; location reference; last-frame technique; repeat one style phrase | [Runway: multi-shot](https://runway.com/articles/multi-shot-ai-video-generator) [page read] |
| Character forgotten in an Omni extension | Model only sees the last 10 s — re-mention the character or pass a reference image | [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni) [page read] |
| Muddled multi-event clip | One scene per clip; one action per prompt | [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice); [Runway](https://runway.com/articles/ai-video-prompting-guide) [page read] |
| Camera shakes when told "no shake" (Runway) | Positive phrasing: "Smooth, stable camera movement" | [Runway](https://runway.com/articles/ai-video-prompting-guide) [page read] |
| Image-to-video ignores or distorts the image | Prompt motion only; do not re-describe the image | [Google Cloud: best practices](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/best-practice) [page read] |
| Edit changes too much (Omni) | Short edit prompt + "Keep everything else the same" | [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni) [page read] |
| Model invents background signage text | "it can help to define what it should say" | [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni) [page read] |
| Same prompt keeps giving the same result (Veo 3) | Vary the prompt rather than the seed when exploring | [Replicate](https://replicate.com/blog/using-and-prompting-veo-3) [community, outputs shown] |
| Shot keeps failing (general) | "freeze the camera, simplify the action, clear the background", then add back | [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb) [page read] |

- Google's own stated weak spots for Omni, as quoted by a reseller from the model card: "maintaining complete consistency throughout edits, generating scenes with complex motion, or rendering perfectly accurate text remains a challenge." I did not read the model card itself. [community] — [aristotto.ai](https://aristotto.ai/blog/gemini-omni-1-1-flash-review-and-prompting-guide)

### Inferences
- The subtitle problem and the "quotes render text" behaviour are the same mechanism seen from two sides: quoted strings are treated as text to draw. Use quotes only when you want a sign or caption on screen.

### Gaps
- No frequency data for any failure.
- No vendor fix documented for lip-sync drift on long lines beyond "keep it short".

---

## 7. What content restrictions matter to filmmakers, and how to work within them legitimately?

### Takeaway
Google documents concrete filters: prominent people ("Celebrity"), children, violence, sexual content, third-party content, each with support codes on Google Cloud; Flow additionally blocks generating videos of prominent people and editing speech in uploaded videos. Google's policy allows exceptions on "artistic considerations" but the filters are what you meet in practice. Runway states that repeated moderated requests lead to suspension. The legitimate route is original characters with clean references, consented likenesses (Flow's own avatar feature), generic brands, and violence handled by implication.

### Cited Findings

**Google**
- Flow: restricted features include "Editing uploaded videos of identifiable minors.", "Generating videos of prominent people.", "Editing or generating what people say in uploaded videos. This includes changing what someone says, adding new dialogue, or dubbing their voice." Workaround given by Google: "If you'd like to add speech, try generating a new video from a prompt instead of editing an uploaded one." Rules on minors and prominent people "may vary by region". [page read] — [Flow Help: where you can use Flow](https://support.google.com/flow/answer/16353544?hl=en)
- Omni API: "Uploading and editing images containing certain recognizable people is not supported."; safety filters apply to prompts and outputs and "vary by region". [page read] — [Gemini API docs: Omni](https://ai.google.dev/gemini-api/docs/omni)
- Veo on Google Cloud safety categories with support codes: Child ("Rejects requests to generate content depicting children if personGeneration isn't set to "allow_all" or if the project isn't on the allowlist"), Celebrity ("Rejects requests to generate a photorealistic representation of a prominent person"), Violence, Sexual, Hate, Toxic, Vulgar, Dangerous content, Prohibited content, **Third-party content** ("Guardrails related to third-party content"). "If fewer videos than requested are returned, then some generated output is being blocked". [page read] — [Google Cloud: Responsible AI for Veo](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/responsible-ai-and-usage-guidelines)
- Generative AI Prohibited Use Policy: no content that "Violates the rights of others, including privacy and intellectual property rights"; no "Sexually explicit content"; no "Violence or the incitement of violence"; no "Impersonating an individual (living or dead) without explicit disclosure, in order to deceive." And: "We may make exceptions to these policies based on educational, documentary, scientific, or artistic considerations". [page read] — [Google: Generative AI Prohibited Use Policy](https://policies.google.com/terms/generative-ai/use-policy)
- Legitimate own-likeness route: Flow avatar "featuring your own highly accurate visual and audio likeness", referenced with `@me`; unavailable in the EEA, UK and Switzerland, available to "All users outside of these regions"; avatar data cannot be shared through Tools or public project links. [page read] — [Flow Help: avatar](https://support.google.com/flow/answer/17102997?hl=en)
- Google's own long Veo example models brand avoidance in the prompt: "entirely unidentifiable, and unbranded off-road vehicles … no discernible badging". [page read] — [DeepMind: Veo prompt guide](https://deepmind.google/models/veo/prompt-guide/)
- Google's shared prompt guide lists "Historical figures" among possible subjects, while the filters above block photorealistic prominent people; expect the filter to win for recognisable modern figures. [page read] — [Google Cloud: prompt guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/video-gen-prompt-guide)
- Provenance: SynthID on all outputs; C2PA Content Credentials on Veo 3.1 and Omni. [page read] — [Google Cloud: Veo 3.1](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate); [DeepMind: Gemini Omni](https://deepmind.google/models/gemini-omni/)

**Runway**
- "Runway moderation will evaluate all elements of your request … either an image or text prompt violation." "If your account makes too many requests that get moderated, we will suspend your account." [page read] — [Runway Dev: Content moderation](https://docs.dev.runwayml.com/api-details/moderation/)
- Safety page: classifiers on inputs and outputs; "automatic suspensions for users who repeatedly trigger moderation systems or upload unlawful content"; C2PA provenance. [page read] — [Runway: Safety](https://runway.com/safety)
- Lip-sync/likeness: "Only lip sync faces and voices you have the right to use, and disclose synthetic or dubbed media where your audience would expect a genuine recording." [page read] — [Runway: AI lip sync](https://runway.com/articles/ai-lip-sync)
- Runway's own Gen-4.5 showcase includes firearms prompts ("A scuba diver in the bottom of the ocean firing a machine gun."; a woman who "fires the gun several times, pointed toward the camera"), so non-graphic gun action is evidently permitted. [page read] — [Runway Research: Gen-4.5](https://runway.com/research/introducing-runway-gen-4.5)
- Usage-policy details (no use of another person's image/voice without permission; no living-artist styles; graphic violence prohibited; moderation cannot be disabled) remain third-party descriptions; the policy page itself was not located. [search summary] — [conductatlas: Runway usage policy](https://conductatlas.com/platform/runway/runway-usage-policy/); [grailogic: AI video censorship 2026](https://grailogic.com/articles/ai-video-censorship-2026/)

**OpenAI Sora (historical)**
- Cookbook examples model the practice: "Avoid signage or corporate branding."; "LED departure board (generic destinations)". Characters API documented for "any animals or objects". [page read] — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/sora/sora2_prompting_guide.ipynb)

**General legal caution**
- Commercial use of a clip showing a recognisable real person can raise right-of-publicity claims even if nothing was copied. Third-party commentary, not legal advice. [search summary] — [ratedwithai](https://ratedwithai.com/blog/ai-video-generation-copyright-risk-2026)

### Inferences
- For a novela cast: create original characters (generated or commissioned reference images on plain backgrounds), or use Flow's avatar route for people who record their own likeness; keep the references and consent records per character.
- Child characters are the highest-friction area on Google's stack (blocked unless person-generation settings/allowlist permit, with regional variation); plan stories accordingly or expect rejections.
- Dubbing or re-voicing an uploaded real video is blocked in Flow; generate the speaking shot from a prompt instead, or use a consented performance with Runway Act-Two.
- On Runway, repeated blocked attempts carry an account risk, so do not iterate against the filter.

### Gaps
- Runway's Usage Policy text itself was not found at the URL tried; help-center trust-and-safety pages are behind the challenge wall.
- No source read on how Flow's person/minor rules apply specifically in Brazil.
- No source read on commercial-use and ownership terms for Flow or Runway outputs.
- Act-Two consent requirements for driving performer and character image not read.
