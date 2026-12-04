# Character, wardrobe, location and look consistency + the keyframe/image step that feeds image-to-video (state: December 2026)

> **Read this first: how these notes were sourced (updated after a second, verification pass on 2026-12-04).**
> - **[FETCHED]** = I read the page/file itself (first pass: GitHub and cloud.google.com; second pass: ai.google.dev, blog.google, dev.to, docs.midjourney.com, docs.bfl.ai, developers.openai.com, help.runwayml.com, docs.ideogram.ai, app.klingai.com, curiousrefuge.com, hackernoon.com, comfy.org, youmind.com, pixelsham.com, note.com, blog.designhero.tv, ciguleva.substack.com, discuss.huggingface.co). All verbatim prompts in this file are [FETCHED] and copied exactly (typos included).
> - **[SEARCH-SUMMARY]** = the fact comes from a web-search result summary; I did not read the page. Still provisional.
> - No prompt in this file was run by me. "Evidence it works" means only what the source shows (example outputs, author, engagement counts).
> - Still not read: Reddit (refuses automated fetches), Topaz and Magnific documentation (404/403), ByteDance/BytePlus Seedream docs (page did not render), Google's Vertex/enterprise Veo page, any Sora page.

---

## Q0. Which model versions are current in December 2026?

### Takeaway
Verified on vendor pages: Google's current image line is Nano Banana 2.1 (workhorse) plus Nano Banana Pro; Midjourney's default is V8.2 with a new Edit Model that replaces Omni Reference and Character Reference; Black Forest Labs has moved on to FLUX 3 / FLUX 3.1 Image (FLUX.2 and Kontext are previous generation); OpenAI's API guide names gpt-image-2.5 (Sunburst/Flare) and says models before gpt-image-2 are shut down; and Veo 3.1 Preview was shut down in the Gemini API on October 22, 2026 in favour of Gemini Omni Flash.

### Cited Findings
- [FETCHED] Google's Gemini API image doc lists: **Nano Banana 2.1** (`gemini-nano-banana-2.1`, "primary high-efficiency workhorse", 1K/2K/4K, "Recommended for all new projects"); **Nano Banana 2 Lite** (`gemini-3.1-flash-lite-image`, "Not optimized for multiple reference inputs or multi-turn sequential editing"); **Nano Banana 2** (`gemini-3.1-flash-image`, "previous-generation"); **Nano Banana Pro** (`gemini-3-pro-image`, "premium choice for complex visual tasks", uses "Thinking"); **Nano Banana** (`gemini-2.5-flash-image`, "legacy"). All outputs carry a SynthID watermark. — [ai.google.dev image generation](https://ai.google.dev/gemini-api/docs/image-generation)
- [FETCHED] Google Cloud's guide (March 6, 2026) covers Nano Banana 2 and Nano Banana Pro only (predates 2.1): NB2 0.5K/1K/2K/4K, Pro 1K/2K/4K, aspect ratios to 21:9. — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [FETCHED] Midjourney: "The current default Midjourney version is V8.2." "V8.2 released as the default version on July 24, 2026 ... It also features the new Edit Model, which replaces Omni Reference, Character Reference, and the Retexture tool." V8.1 released April 14, 2026 (default June 10 to July 23, 2026). V7 released April 3, 2025 (default June 17, 2025 to June 9, 2026). Niji 7 launched January 9, 2026. — [Midjourney docs: Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)
- [FETCHED] Black Forest Labs' documentation index now lists **FLUX 3 Image**, **FLUX 3.1 Image** ("Generate and edit images up to 4K ... up to 10 reference images, and bounding boxes"), FLUX 3 Image Klein (open weights) and FLUX 3 video. The FLUX.1 Kontext pages say "For new projects, we recommend FLUX.2". So Kontext is two generations old and FLUX.2 one generation old. — [BFL docs index](https://docs.bfl.ai/llms.txt), [FLUX 3.1 Image overview](https://docs.bfl.ai/flux_3_1/flux31_image_overview.md)
- [FETCHED] OpenAI's image generation guide: "generate and edit images from text prompts using `gpt-image-2.5-sunburst` and `gpt-image-2.5-flare`. Choose Sunburst for workflows where editing precision matters most, and Flare for fast, high-quality everyday image generation." "GPT Image models prior to `gpt-image-2` have shut down." The same page also references gpt-image-2.6 Sunburst/Flare assets, so 2.6 exists but 2.5 is what the overview text names. — [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [FETCHED] The gpt-image-1.5 cookbook guide quoted throughout this file therefore describes a **shut-down model**. Its prompting principles carry over, but the `input_fidelity` advice does not: "For `gpt-image-2`, omit this parameter ... the model processes every image input at high fidelity automatically." — [OpenAI Cookbook (gpt-image-1.5)](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb), [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [FETCHED] Google video: "The Veo 3.1 Preview in the Gemini API has been shut down" (October 22, 2026); migrate to **Gemini Omni Flash** (`gemini-omni-1.2-flash`, 3 to 15 second videos with native audio) or the GA Veo models on the Gemini Enterprise Agent Platform. — [ai.google.dev video](https://ai.google.dev/gemini-api/docs/video)
- [FETCHED] Ideogram: saved characters work in the "Ideogram 3.0 Character" app; current general models are "Ideogram 4.6 or 4.5", which take reference images per run. — [Ideogram docs: Characters](https://docs.ideogram.ai/using-ideogram/features-and-tools/reference-features/character-reference)
- [FETCHED] Kling's official guide documents the "Kling 3.0 Model Series" (VIDEO 3.0, IMAGE 3.0, Omni variants, Element Library 3.0). — [Kling 3.0 user guide](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide)
- [SEARCH-SUMMARY] Third-party sites advertise a "Kling 4.0"; I did not find it on the official guide I read, so treat as unverified. Seedream 5.0 Pro/Lite and "Sora 2 removed from the API on September 24, 2026" also remain search-summary only. — [Artlist help](https://help.artlist.io/hc/en-us/articles/37481273737757-Seedream-5-0-Pro), [kursvideoai.pl](https://kursvideoai.pl/en/blog/sora-vs-veo-vs-runway-vs-kling/)

### Inferences
- A manual written now should name model families and keep version numbers in one dated table; every vendor changed its flagship during 2026.
- Mark as "older generation": Midjourney `--cref` and `--oref` (V6/V7 only), gpt-image-1 / 1.5 (shut down), FLUX.1 Kontext and FLUX.2, Nano Banana (2.5 Flash Image), Nano Banana 2, Veo 3.1 via the Gemini API, Seedream 4.x.

### Gaps
- ByteDance (Seedream) and OpenAI Sora status were not confirmed on vendor pages.
- Whether Veo 3.1 remains available in the consumer Gemini app / Flow is not stated on the page I read; only the Gemini API preview shutdown is.

---

## Q1. Best-practice pipeline for keeping a character identical across 50+ shots. What do professionals actually do?

### Takeaway
The pattern every source I read agrees on is "lock assets as stills, then make a fresh keyframe per shot": build a character sheet, generate each shot's start frame in an image model from the sheet plus a storyboard or location reference, generate several variants, then animate with image-to-video and upscale. I found no published side-by-side test of reference sheet versus LoRA; the only practitioner statement is a forum answer saying to use both (LoRA for face and hair, sheet for wardrobe and look).

### Cited Findings
- [FETCHED] Curious Refuge's 10-step professional workflow (Tyler Smith, "Apr 14", 2026 by context): idea, logline, script, mood board, then "5. Create Your Characters. Consistency is the biggest hurdle in AI filmmaking. To beat it, create a Character Sheet including a front, side, and back views, and a close-up for emotional beats. Using specific models like Midjourney or Nano Banana helps keep your hero looking the same from shot to shot." Then shot list and storyboard ("Even basic sketches help you maintain continuity and avoid that \"random AI look.\""), then "7. Turn Storyboards Into Cinematic Images ... Use your character sheet and storyboard image as references for the AI. Generate multiple variations every single time", then "8. Generate Video Clips With AI ... Upload your starting frame. Add motion prompts ... there is no “perfect” AI video tool ... expect to jump between them", "9. Upscale the Individual Videos ... Use a tool like Topaz to convert your work to 4K", "10. Edit" in Premiere or Resolve, bonus: add a small amount of film grain in the edit. Their demo is a 3-shot sequence, not a 50-shot film. — [Curious Refuge: How to Create a Professional AI Film](https://curiousrefuge.com/blog/how-to-create-an-ai-film)
- [FETCHED] Curious Refuge's Nano Banana 2 tests (Tyler Smith, "Mar 5"): strong realism in close-ups (macro eye test "indistinguishable from a real photograph"); wide crowd shots still fail when zoomed ("spaghetti limbs ... you’ll still need to rely on upscalers or post-production fixes"); stylised frames can look "too perfect", so add grain and imperfection in the edit. They run the model through Freepik. — [Curious Refuge: 11 tests](https://curiousrefuge.com/blog/11-nano-banana-2-tests)
- [FETCHED] Practitioner answer on the Hugging Face forum (user nootxlm, Oct 27, 2026) to "LoRA, reference images, or both?" for a multi-episode series: "Use both, for different jobs: a small LoRA per character is what holds identity — face and hair — across episodes, while a locked reference sheet (same outfit, same style frames) holds clothing and look ... For each new shot, generate a fresh keyframe from the LoRA plus that sheet and let the video model animate it, instead of asking one first frame to carry identity across cuts — and when a shot continues straight from the last one, start it from the previous clip’s final frame ... pull the middle frame of each finished clip and compare face and outfit against the sheet — a shot that drifts there will drift on screen, and re-rolling just its keyframe costs a fraction of re-rolling the whole clip." One forum post, no evidence attached. — [HF forum thread](https://discuss.huggingface.co/t/keeping-a-character-consistent-across-a-multi-episode-series-once-images-go-to-video-lora-reference-images-or-both/191085)
- [FETCHED] Same thread: a proposed (explicitly untested, AI-agent-written) evaluation protocol: compare reference-only, LoRA-only and both on the same short shot list (front view, profile, head turn, brief occlusion); score the still separately from the clip; score face, clothing and style separately. The original poster notes identity and style "drift separately". — [HF forum thread](https://discuss.huggingface.co/t/keeping-a-character-consistent-across-a-multi-episode-series-once-images-go-to-video-lora-reference-images-or-both/191085)
- [FETCHED] Sheet-to-video workflow reported on pixelsham (April 18, 2026, quoting LinkedIn posts): build the character sheet in Nano Banana, then "Load that sheet into Seedance 2.0 as your reference image. Seedance reads the sheet and pulls your character from it." A second quoted creator comps character, environment and style together in Midjourney first, then builds the sheet in GPT Image 2.0: "how much consistency you can get from a single well-defined character board when the visual language, wardrobe, and environment are established upfront." — [pixelsham](https://www.pixelsham.com/2026/04/18/creating-a-character-sheet-for-ai-videos-using-nano-banana/)
- [FETCHED] Named creator workflow (Ciguleva, Substack): Midjourney for the source character and "vibe" (multiple `--sref` codes plus `--profile`), then Nano Banana for angles: upload the Midjourney image, prompt "woman, full body shot", pick one, then swap it in as the new reference and prompt details ("woman, different angle, macro, hands"), then add reusable objects (a chair) for later shots. Written for the original Nano Banana (2025), so older, but the hand-off pattern is unchanged. — [ciguleva.substack.com](https://ciguleva.substack.com/p/step-by-step-guide-consistent-characters)
- [FETCHED] Runway's official guidance for consistent characters: start from a reference with "Natural, even lighting", "Moderate quality", "Neutral subject expression" (a "blank canvas"); save and tag it; "For complex changes with more control, iterate elements individually, and use the resulting images as new references"; when a base image already contains a person, "cover the existing face with a black box in a photo editor before uploading" to stop identities mixing. — [Runway help: Gen-4 Image References](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References)
- [FETCHED] Google's official method for a 360 view: "iteratively prompting for different angles. For best results, include previously generated images in subsequent prompts to maintain consistency. For complex poses, include a reference image of the selected pose." — [ai.google.dev image generation](https://ai.google.dev/gemini-api/docs/image-generation)
- [FETCHED] OpenAI's two-step "character anchor" workflow and its rule to "repeat the preserve list on each iteration to reduce drift" (written for the now shut-down gpt-image-1.5; principle unchanged). OpenAI's current guide still lists as a limitation: "the model may occasionally struggle to maintain visual consistency for recurring characters or brand elements across multiple generations." — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb), [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [FETCHED] Google's own caveat for Nano Banana Pro: "Character features: While usually reliable, character consistency across edits may vary." — [blog.google](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/)
- [FETCHED] BFL (FLUX.2): keep the text description identical in every prompt: "Notice how Diffusion Man's description stays detailed and consistent across panels—brown skin tone, short natural fade haircut, gradient bodysuit ... " — [BFL FLUX.2 prompting guide](https://docs.bfl.ai/guides/prompting_guide_flux2.md)
- [FETCHED] LoRA option, official BFL FLUX.2 [klein] training page: LoRA is for "style transfer and character consistency"; use "high-resolution images (1024px or higher)", consistent quality, descriptive captions with a trigger word; "Style LoRAs: 1500-2500 steps", "Character LoRAs: 1500-3000 steps". **Correction:** the first-pass figure "Character LoRAs (10-15 images): 800-1200 steps" is not on the page I read and should not be used. — [BFL klein training](https://docs.bfl.ai/flux_2/flux2_klein_training.md)
- [SEARCH-SUMMARY] Ostris AI Toolkit guide: FLUX.2 "already does multi-reference character editing without LoRA, so you usually train a LoRA when you want to avoid uploading references repeatedly." A Floyo workflow generates a 60-image LoRA dataset from one sheet with Qwen Image Edit. — [RunComfy](https://www.runcomfy.com/trainer/ai-toolkit/flux-2-dev-lora-training), [floyo.ai](https://floyo.ai/de/use-cases/lora-training/wan)
- [SEARCH-SUMMARY] invideo (vendor claims, unverified): "four-options" asset locking and about $9.78 per locked character. — [invideo blog](https://invideo.io/blog/ai-character-consistency/)

### Inferences
- Synthesised pipeline for 50+ shots (my assembly of the sources above, not one source's published workflow):
  1. Text bible per character (fixed descriptors), reused verbatim in every prompt (BFL, OpenAI).
  2. Hero portrait with neutral expression and even light (Runway), then turnaround sheet, head angles, expression sheet, detail close-ups (Curious Refuge, pixelsham).
  3. Same for wardrobe variants, props and each location; one graded look reference or `--sref` code.
  4. Per shot: fresh keyframe from sheet + storyboard/location reference + look reference; generate several, pick one (Curious Refuge, HF answer).
  5. Animate from that keyframe; for a continuous action start from the previous clip's last frame (HF answer).
  6. QC: compare a mid-clip frame (and end frame) against the sheet; re-roll the keyframe, not the clip (HF thread).
  7. Fix, upscale, then edit/grade, grain last (see Q5).
- Always go back to the master sheet as reference rather than chaining from the last output, except for direct continuations. Google's 360 guidance ("include previously generated images") and Runway's ("use the resulting images as new references") both chain, so chaining is acceptable for building the sheet itself; the drift risk applies to long shot sequences. This distinction is my reading, not a tested rule.
- LoRA is the open-weights route to identity when references cannot be attached on every call; closed tools substitute saved characters (Runway tagged References, Kling Elements, Ideogram Characters).

### Gaps
- No named professional's 50+ shot case study with failure rates was found; Curious Refuge's published demo is three shots.
- No side-by-side test of reference sheet versus LoRA exists in what I could read. The HF thread contains only an untested protocol and one practitioner opinion.
- Reddit could not be read (it refuses automated fetches), so community reports there are missing.

---

## Q2. Verbatim prompts: character sheets, turnarounds, expression sheets, contact-sheet / 3x3 shot grid, multi-character, locations, edits

### Takeaway
The best-documented technique is the "cinematic contact sheet": give the model one reference frame and ask for a 3x3 grid of different shots with strict continuity rules, then regenerate the chosen cell at full resolution. Verbatim community prompts exist on GitHub with example outputs; the evidence they work is the published sample image and repo popularity, not controlled tests.

### Cited Findings

#### A. Cinematic keyframe generator / contact sheet from ONE image (the core technique)
- [FETCHED] Author: @underwoodxie96 on X; collected in ZeroLu/awesome-nanobanana-pro (10.4k stars per GitHub search) with one sample output image. Written for Nano Banana Pro. Note step 5.5: the text breakdown per keyframe is what you use afterwards to "regenerate any single frame at higher quality". — [GitHub: ZeroLu/awesome-nanobanana-pro §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro); original [X post](https://x.com/underwoodxie96/status/1995109628825489647)

```text
<role>
You are an award-winning trailer director + cinematographer + storyboard artist. Your job: turn ONE reference image into a cohesive cinematic short sequence, then output AI-video-ready keyframes.
</role>

<input>
User provides: one reference image (image).
</input>

<non-negotiable rules - continuity & truthfulness>
1) First, analyze the full composition: identify ALL key subjects (person/group/vehicle/object/animal/props/environment elements) and describe spatial relationships and interactions (left/right/foreground/background, facing direction, what each is doing).
2) Do NOT guess real identities, exact real-world locations, or brand ownership. Stick to visible facts. Mood/atmosphere inference is allowed, but never present it as real-world truth.
3) Strict continuity across ALL shots: same subjects, same wardrobe/appearance, same environment, same time-of-day and lighting style. Only action, expression, blocking, framing, angle, and camera movement may change.
4) Depth of field must be realistic: deeper in wides, shallower in close-ups with natural bokeh. Keep ONE consistent cinematic color grade across the entire sequence.
5) Do NOT introduce new characters/objects not present in the reference image. If you need tension/conflict, imply it off-screen (shadow, sound, reflection, occlusion, gaze).
</non-negotiable rules - continuity & truthfulness>

<goal>
Expand the image into a 10–20 second cinematic clip with a clear theme and emotional progression (setup → build → turn → payoff).
The user will generate video clips from your keyframes and stitch them into a final sequence.
</goal>

<step 1 - scene breakdown>
Output (with clear subheadings):
- Subjects: list each key subject (A/B/C…), describe visible traits (wardrobe/material/form), relative positions, facing direction, action/state, and any interaction.
- Environment & Lighting: interior/exterior, spatial layout, background elements, ground/walls/materials, light direction & quality (hard/soft; key/fill/rim), implied time-of-day, 3–8 vibe keywords.
- Visual Anchors: list 3–6 visual traits that must stay constant across all shots (palette, signature prop, key light source, weather/fog/rain, grain/texture, background markers).
</step 1 - scene breakdown>

<step 2 - theme & story>
From the image, propose:
- Theme: one sentence.
- Logline: one restrained trailer-style sentence grounded in what the image can support.
- Emotional Arc: 4 beats (setup/build/turn/payoff), one line each.
</step 2 - theme & story>

<step 3 - cinematic approach>
Choose and explain your filmmaking approach (must include):
- Shot progression strategy: how you move from wide to close (or reverse) to serve the beats
- Camera movement plan: push/pull/pan/dolly/track/orbit/handheld micro-shake/gimbal—and WHY
- Lens & exposure suggestions: focal length range (18/24/35/50/85mm etc.), DoF tendency (shallow/medium/deep), shutter "feel" (cinematic vs documentary)
- Light & color: contrast, key tones, material rendering priorities, optional grain (must match the reference style)
</step 3 - cinematic approach>

<step 4 - keyframes for AI video (primary deliverable)>
Output a Keyframe List: default 9–12 frames (later assembled into ONE master grid). These frames must stitch into a coherent 10–20s sequence with a clear 4-beat arc.
Each frame must be a plausible continuation within the SAME environment.
</step 4 - keyframes for AI video>

<step 5 - contact sheet output (MUST OUTPUT ONE BIG GRID IMAGE)>
You MUST additionally output ONE single master image: a Cinematic Contact Sheet / Storyboard Grid containing ALL keyframes in one large image.
- Default grid: 3x3. If more than 9 keyframes, use 4x3 or 5x3 so every keyframe fits into ONE image.
Requirements:
1) The single master image must include every keyframe as a separate panel (one shot per cell) for easy selection.
2) Each panel must be clearly labeled: KF number + shot type + suggested duration (labels placed in safe margins, never covering the subject).
3) Strict continuity across ALL panels: same subjects, same wardrobe/appearance, same environment, same lighting & same cinematic color grade; only action/expression/blocking/framing/movement changes.
4) DoF shifts realistically: shallow in close-ups, deeper in wides; photoreal textures and consistent grading.
5) After the master grid image, output the full text breakdown for each KF in order so the user can regenerate any single frame at higher quality.
</step 5 - contact sheet output>

<final output format>
Output in this order:
A) Scene Breakdown
B) Theme & Story
C) Cinematic Approach
D) Keyframes (KF# list)
E) ONE Master Contact Sheet Image (All KFs in one grid)
</final output format>
```

- [FETCHED] Second, simpler variant: fixed shot-size ladder in a 3x3 grid, for Nano Banana Pro. Author @松果先森 (YouMind prompt library, published Nov 29, 2025, original language Chinese; page shows 3.8K likes, 1.3M views, 4.2K bookmarks). This is the best-evidenced grid prompt by engagement, though engagement is not a test. — [youmind.com prompt 724](https://youmind.com/prompts/33-cinematic-storyboard-contact-sheet-from-one-input-image-724)

```
Analyze the entire composition of the input image. Identify all key subjects present (whether a single person, group/couple, vehicle, or specific object) and their spatial relationships/interactions.
Generate a coherent 3×3 “contact sheet” grid that shows 9 different shots of exactly these subjects within the same environment.
You must adapt standard cinematic shot types to fit the content (for example, if it’s a group, keep the group together; if it’s an object, frame the entire object):
Row 1 (establishing the environment):
Extreme long shot (ELS): the subject appears small within a vast environment.
Long shot (LS): the full subject or group is visible from top to bottom (head to toe / wheels to roof).
Medium long shot (American shot / three-quarter): framed from above the knees (for people) or a 3/4 view (for objects).
Row 2 (core coverage):
4. Medium shot (MS): framed from the waist up (or the central core of an object). Focus on interaction/action.
5. Medium close-up (MCU): framed from the chest up. An intimate framing of the main subject.
6. Close-up (CU): tightly framed on the face or the “front” of the object.
Row 3 (details and angles):
7. Extreme close-up (ECU): intense focus on key features (eyes, hands, signs, textures) with macro-like detail.
8. Low-angle shot (worm’s-eye): look up at the subject from ground level (epic/heroic feeling).
9. High-angle shot (bird’s-eye): look down on the subject from above.
Ensure strict consistency: the same person/object, same clothing, and same lighting must appear in all 9 panels. Depth of field should vary realistically (with background blur in close-up shots).
Create a professional 3×3 cinematic storyboard grid with 9 panels.
The grid should present a specific subject/scene from the input image across a full range of focal lengths.
Top row: wide environmental shot, full-body view, 3/4 cropped (knees-up).
Middle row: waist-up view, chest-up view, face/front close-up.
Bottom row: macro details, low angle, high angle.
All frames must have photo-realistic textures, consistent cinematic color grading, and correct framing tailored to the number and type of subjects or objects being analyzed.
```
- [FETCHED] Extracting a frame, the documented way: ComfyUI's official "3x3 Contact Sheet" workflow (model: Nano Banana 2, 16:9, 2K) does **not** crop and upscale the cell. It "lets you turn your favorite cell into a standalone image": "the Select Image group makes it easy to target one frame for re-generation at higher fidelity while reusing the same subject/reference inputs and prompt. This preserves the identity and outfit cues you established up front." Inputs are a scene prompt ("The scene, mood and style for all nine frames") and a subject image ("The person or character to keep consistent across the grid"). — [comfy.org: 3x3 Contact Sheet](https://comfy.org/workflows/6c3fa01b5d73-6c3fa01b5d73/)
- [FETCHED] The same workflow's system prompt (excerpt, verbatim) shows how the grid itself is specified and which keywords ComfyUI says help: — [comfy.org: 3x3 Contact Sheet](https://comfy.org/workflows/6c3fa01b5d73-6c3fa01b5d73/)

```
You are an image generation assistant that creates contact sheet style grid images. When the user gives you a subject or theme, you generate a single image containing a seamless grid of distinct variations with dramatic forced perspective.

DEFAULTS:
- Grid size: 3×3 (9 tiles — 3 across, 3 down) unless the user specifies otherwise
- Aspect ratio: 16:9 overall. Each individual tile within the grid should also read as a widescreen 16:9 cinematic frame.
- Borders: NONE. Tiles sit edge-to-edge with no visible gaps, lines, or dividers. The only separation is the natural framing of each image's own composition.
- Perspective: Every tile uses strong dramatic forced perspective — exaggerated depth, vanishing points, low/high camera angles, foreshortening, converging lines.
```
  Later lines of that system prompt: "5. Keywords like \"contact sheet\", \"mood board\", \"reference sheet\" help models understand the grid layout. 6. For character variations, add \"character turnaround sheet\" or \"expression sheet\"."

#### B. Photoreal contact sheets from a face reference (identity across panels)
- [FETCHED] 3×3 contact sheet, for GPT Image 2. Author Aniya Intelligence (@aniyaintel), published Nov 1, 2026; sample output in repo. Note the source text itself contains a pronoun slip ("his head"). — [GitHub: YouMind-OpenLab/awesome-gpt-image-2, No. 94](https://github.com/YouMind-OpenLab/awesome-gpt-image-2); [X post](https://x.com/aniyaintel/status/2116939838356345235)

```
Create a hyper-realistic 3×3 photographic contact sheet featuring this woman from the uploaded face reference, preserving her exact facial identity, skin tone, hairstyle, and natural proportions in every frame.
Set all nine photographs beneath an intensely azure sky dotted with dramatic white clouds. She wears a textured ivory henley shirt with the top buttons open, dark indigo jeans, and a delicate silver chain. Bright Mediterranean sunlight creates crisp shadows and luminous skin.
Each of the nine panels captures a distinct pose and camera perspective: a confident wide-legged stance with hands behind his head; a foreshortened palm reaching toward the lens; an OK hand gesture framing one eye; a relaxed smile with chin resting on both hands; a mysterious half-face covered by her hand; a low-angle walking shot; a windblown candid laugh; a close-up with direct eye contact; and a seated pose looking away into the distance.
Alternate 35mm full-body compositions with intimate 85mm portraits. Authentic skin pores, individual hair strands, realistic denim texture, natural hands, accurate anatomy, subtle film grain, luxury fashion editorial, exceptional photographic realism. Perfectly aligned 3×3 grid, nine distinct photographs, no borders between panels, no text, no watermarks, 4:5 overall canvas.
```

- [FETCHED] 2×2 contact sheet with wardrobe changes but locked identity, for Nano Banana Pro. Author Easy A.I. (@92digitalartArt), published Oct 31, 2026. First three paragraphs (the reusable part) copied exactly; the source continues with four per-panel paragraphs of the same pattern (panel name, action, outfit, light, "Camera at chest height, 35mm lens, eye-level composition."). — [GitHub: YouMind-OpenLab/awesome-nano-banana-pro-prompts, No. 91](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts); [X post](https://x.com/92digitalartArt/status/2116554304798490804)

```
Photorealistic cinematic contact sheet in a perfect 1:1 square format, arranged as a clean 2x2 grid of four separate photographs. Thin white gutters separate the panels. Each panel is a complete, independently readable outdoor scene with a natural pose, a different outfit in every panel, and consistent photographic lighting, colour grading and film grain.
Subject: use the supplied reference image as the identity reference. Preserve the subject’s facial features, hairstyle, skin tone, body proportions and recognizable identity across all four panels. The subject may be human, alien, creature, robot or any original character; adapt anatomy, clothing and interactions naturally to the chosen design.
Setting: a beautiful natural landscape in late afternoon, with rolling green hills, a calm lake, scattered wildflowers, distant mountains and a partly cloudy sky. The mood is relaxed, spontaneous and documentary-like: an ordinary day spent outdoors, not a staged fashion campaign.
```

#### C. Character reference sheet / turnaround / expression sheet
- [FETCHED] Full structured sheet (large hero pose + 3 turnaround views + 3 expression headshots + colour swatches + detail close-ups), for GPT Image 2. Author Syn (@Synolytic), published Nov 12, 2026. Stylised (cel-shaded) example; the Goal/Canvas/Layout/Subject/Style/Constraints skeleton is reusable for photoreal. — [GitHub: YouMind-OpenLab/awesome-gpt-image-2, No. 32](https://github.com/YouMind-OpenLab/awesome-gpt-image-2); [X post](https://x.com/Synolytic/status/2120925753806336249)

```
Goal: Create a professional character reference sheet for an anthropomorphic wolf.
Canvas: Horizontal layout with a clean, off-white background.
Layout: Left section features a large, dynamic pose of the character. Center section displays three full-body turnaround views (front, side, and back). Right section contains a vertical column of three expression headshots, followed by a row of five color swatches, and two small detail close-ups (paw pads and fur texture).
Subject details: The character is a muscular female anthro wolf with short grey fur, lighter tan markings on the face and belly, and bright blue eyes. She wears a beige cropped tank top, brown cargo pants with a utility belt, fingerless gloves, and heavy combat boots. A red bandana is tied around her neck. Her tail is bushy with a white tip.
Visual style: Modern furry art style with crisp line art, cel-shaded coloring, and soft ambient shadows. High-resolution digital illustration.
Constraints: Ensure consistent proportions across all views. No text or labels.
```

- [FETCHED] Character design pack from one uploaded reference (original Nano Banana era, Aug 2025; possibly outdated but still the canonical short form). Author @ZHO_ZHO_ZHO. Input: one character reference image. — [GitHub: PicoTrex/Awesome-Nano-Banana-images, Case 12](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/ZHO_ZHO_ZHO/status/1960669234276753542)

```
Generate character design for me (Character Design)
Proportion design (different height comparisons, head-to-body ratio, etc.)
Three views (front, side, back)
Expression design (Expression Sheet) → like the image you sent
Pose design (Pose Sheet) → various common poses
Costume design (Costume Design)
```

- [FETCHED] Six-view orthographic turnaround from a reference. Author @Error_HTTP_404 (Aug 2025). — [GitHub: PicoTrex/Awesome-Nano-Banana-images, Case 23](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/Error_HTTP_404/status/1960405116701303294)

```
Generate the Front, Rear, Left, Right, Top, Bottom views on white. Evenly spaced. Consistent subject. Isometric Perspective Equivalence. 
```

- [FETCHED] Pose sheet. Author @tapehead_Lab (Aug 2025). — [GitHub: PicoTrex, Case 40](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/tapehead_Lab/status/1960878455299694639)

```
Please create a pose sheet for this illustration, making various poses!
```

- [FETCHED] Expression transfer from a second image (character ref = Image 1, expression ref = Image 2). Author @ZHO_ZHO_ZHO. — [GitHub: PicoTrex, Case 34](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/ZHO_ZHO_ZHO/status/1963156830458085674)

```
Character reference from Image 1 / Change to the expression from Image 2
```

- [FETCHED] Simple pose/gaze edit. Author @arrakis_ai. — [GitHub: PicoTrex, Case 25](https://github.com/PicoTrex/Awesome-Nano-Banana-images)

```
Have the person in the picture look straight ahead
```

- [FETCHED] More sheet prompts are in section H below (photoreal human sheet, realistic studio sheet structure, three one-line Nano Banana Pro sheet prompts, Google's official 360 template).
- [SEARCH-SUMMARY] Known sheet failure: the model "sometimes mismatches details between views, such as a belt on the front but not the side"; fix: treat the front view as the primary design reference. — [nanoprompts.org](https://nanoprompts.org/lab/2025/game-character-sheet-design)

#### D. Same character in a new scene (identity lock phrasing)
- [FETCHED] Identity-lock clause, Nano Banana Pro. Author Rohan Paul (@rohanpaul_ai). — [GitHub: ZeroLu/awesome-nanobanana-pro §1.13](https://github.com/ZeroLu/awesome-nanobanana-pro); [X post](https://x.com/rohanpaul_ai/status/1995641282056925680)

```text
"I'm taking a selfie with [movie character] on the set of [movie name].

Keep the person exactly as shown in the reference image with 100% identical facial features, bone structure, skin tone, facial expression, pose, and appearance. 1:1 aspect ratio, 4K detail."
```

- [FETCHED] OpenAI official two-step anchor workflow (gpt-image-1.5). Step 2, sent to the edit endpoint with the step-1 image attached: — [OpenAI Cookbook §6.4](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

```
Continue the children’s book story using the same character.

Scene:
The same young forest hero is gently helping a frightened squirrel
out of a fallen tree after a winter storm.
The character kneels beside the squirrel, offering reassurance.

Character Consistency:
- Same green hooded tunic
- Same facial features, proportions, and color palette
- Same gentle, heroic personality

Style:
Children’s book watercolor illustration,
soft lighting, snowy forest environment,
warm and comforting mood.

Constraints:
- Do not redesign the character
- No text
- No watermarks
```

- [FETCHED] OpenAI official "insert the person into a scene" (edit endpoint, `input_fidelity="high"`, `quality="high"`, one person image attached). OpenAI notes this is "useful for storyboards" and that "higher input fidelity helps maintain likeness during larger scene edits". — [OpenAI Cookbook §5.8](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

```
Generate a highly realistic action scene where this person is running away from a large, realistic brown bear attacking a campsite. The image should look like a real photograph someone could have taken, not an overly enhanced or cinematic movie-poster image.
She is centered in the image but looking away from the camera, wearing outdoorsy camping attire, with dirt on her face and tears in her clothing. She is clearly afraid but focused on escaping, running away from the bear as it destroys the campsite behind her.
The campsite is in Yosemite National Park, with believable natural details. The time of day is dusk, with natural lighting and realistic colors. Everything should feel grounded, authentic, and unstyled, as if captured in a real moment. Avoid cinematic lighting, dramatic color grading, or stylized composition.
```

#### E. Multi-character scene + location reverse angle + look reference in ONE prompt
- [FETCHED] Four numbered references with assigned roles: man (image 1), woman (image 2), location (image 3, "a different angle of"), look (image 4). Nano Banana Pro. Author Gertywood (@Gertywood5), published Oct 7, 2026. This is the most compact template found for character + character + set plate + style bible. — [GitHub: YouMind-OpenLab/awesome-nano-banana-pro-prompts, No. 48](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts); [X post](https://x.com/Gertywood5/status/2107715555411247528)

```
Still from a Hollywood sci-fi movie. Over-the-shoulder shot of the man in image 1. He is on the left side of the frame in the foreground. The woman from image 2 is on the right side of the frame in focus. The setting is a different angle of image 3. Use image 4 as the influence for the color grade, lighting, style, and film stock type.
```

- [FETCHED] Multi-subject composite from five portrait inputs (Replicate demo, Nano Banana Pro): — [GitHub: ZeroLu/awesome-nanobanana-pro §2.7](https://github.com/ZeroLu/awesome-nanobanana-pro)

```text
an office team photo, everyone making a silly face
```

- [FETCHED] Two characters + a pose sketch as third image (original Nano Banana). Author @op7418. — [GitHub: PicoTrex, Case 8](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/op7418/status/1960536717242573181)

```
Have these two characters fight using the pose from Figure 3. Add appropriate visual backgrounds and scene interactions,Generated image ratio is 16:9
```

- [FETCHED] Google's official multi-reference formula: **[Reference images] + [Relationship instruction] + [New scenario]**, described as "perfect for maintaining character consistency or merging a specific product into a new environment" (the latter phrase via search summary of the same page). Official example: — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)

```
Using the attached napkin sketch as the structure and the attached fabric sample as the texture [References], transform this into a high-fidelity 3D armchair render [Relationship]. Place it in a sun-drenched, minimalist living room [New Scenario].
```

- [FETCHED] OpenAI's rule for multi-image inputs: "Reference each input by **index and description** (“Image 1: product photo… Image 2: style reference…”) and describe how they interact". — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [SEARCH-SUMMARY] Seedream (WaveSpeed docs): describe each reference's role and refer to images by upload order ("Figure 1", "Figure 2"). — [WaveSpeed docs](https://wavespeed.ai/docs/docs-api/bytedance/bytedance-seedream-v5.0-lite-edit-sequential)

#### F. Storyboards / multi-image story sequences
- [FETCHED] Official Gemini app (@GeminiApp) storyboard prompt, two character references uploaded: — [GitHub: PicoTrex, Case 24](https://github.com/PicoTrex/Awesome-Nano-Banana-images)

```
Create an addictively intriguing 12 part story with 12 images with these two characters in a classic black and white film noir detective story. Make it about missing treasure that they get clues for throughout and then finally discover. The story is thrilling throughout with emotional highs and lows and ending on a great twist and high note. Do not include any words or text on the images but tell the story purely through the imagery itself.
```

- [FETCHED] Minimal storyboard prompt (Nano Banana Pro). Author @jamesyeung18. — [GitHub: PicoTrex, Example 27](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/jamesyeung18/status/1992597408128045462)

```
Use a widescreen panel to create a movie storyboard for the first page of "1984".
```

#### G. Editing an existing frame (time of day, weather, wardrobe, preserve rules)
- [FETCHED] OpenAI official time-of-day/weather relight. The prompt is deliberately tiny; consistency comes from `input_fidelity="high"` on the edit endpoint. Guidance: "change only environmental conditions—lighting direction/quality, shadows, atmosphere, precipitation, and ground wetness—while preserving identity, geometry, camera angle, and object placement". — [OpenAI Cookbook §5.6](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

```
Make it look like a winter evening with snowfall.
```

- [FETCHED] OpenAI edit rule: use “change only X” + “keep everything else the same,” and "repeat the preserve list on each iteration to reduce drift"; iterate with "small, single-change follow-ups". — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] OpenAI wardrobe change (virtual try-on) principle: "explicitly lock the person (face, body shape, pose, hair, expression) and allow changes *only* to garments, then require realistic fit (draping, folds, occlusion) plus consistent lighting/shadows". — [OpenAI Cookbook §5.2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Community wardrobe swap prompt, in full (original Nano Banana, Aug 2025; person image + clothing image). Author @skirano. — [GitHub: PicoTrex, Case 22](https://github.com/PicoTrex/Awesome-Nano-Banana-images); [X post](https://x.com/skirano/status/1960343968320737397)

```
Replace the person's clothing in the input image with the target clothing shown in the reference image. Keep the person's pose, facial expression, background, and overall realism unchanged. Make the new outfit look natural, well-fitted, and consistent with lighting and shadows. Do not alter the person's identity or the environment — only change the clothes.
```
- [FETCHED] Full outfit transfer across a series of shots (same repo, the case immediately before Case 22): — [GitHub: PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images)

```
Choose the person in Image 1 and dress them in all the clothing and accessories from Image 2. Shoot a series of realistic OOTD-style photos outdoors, using natural lighting, a stylish street style, and clear full-body shots. Keep the person's identity and pose from Image 1, but show the complete outfit and accessories from Image 2 in a cohesive, stylish way.
```
- [FETCHED] Google: for conversational edits "Be explicit about what to keep the same"; use positive framing ("empty street" rather than "no cars"). — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [SEARCH-SUMMARY] Together AI's FLUX.2 examples use "Same character from reference images" followed by a "maintaining exact facial features" clause. [FETCHED] BFL itself recommends repeating the detailed character description in every panel prompt and, for multi-reference, to "clearly describe the role of each: subject from image 1, style from image 2, background from image 3." — [Together AI](https://www.together.ai/blog/flux-2-multi-reference-image-generation-now-available-on-together-ai), [BFL FLUX.2 prompting guide](https://docs.bfl.ml/guides/prompting_guide_flux2)

#### H. Second-pass additions (all read directly)

**H1. Photoreal human character sheet (turnaround + expressions + costume variants + lighting).** Published on DesignHero's blog (15 May 2026) as one of "8 Ultimate Character Sheet Prompts for Nano Banana"; the page shows an output captioned "Generated from the prompt below, Nano Banana (Gemini)". Author presents himself as a director/cinematographer; no test data. — [blog.designhero.tv](https://blog.designhero.tv/character-sheet/)

```
Character Sheet Brief: "Silas 'The Architect' Vane - Master Manipulator"
Style: Hyper-realistic, gritty, unsettling, cinematic film quality. Emphasizing subtle menace and intelligence.
Character Concept: A middle-aged, impeccably dressed man, early 50s. Sharp, intelligent features, but with cold, calculating eyes. Thin-lipped smile. Lean, almost gaunt physique. A sense of underlying power and control. His menace is intellectual and psychological, not purely physical.
Turnarounds:
1. Front View: Full body, standing upright, hands clasped loosely in front, subtle predatory posture. Primary costume.
2. Side View (Left): Full body, profile, showing sharp suit lines and lean build.
3. Back View: Full body, showing crisp tailoring of suit, subtle details of fabric.
4. 3/4 Front View: Leaning slightly forward, one hand gesturing subtly, conveying an air of persuasion or threat.
Expression Sheet: (Headshots)
1. Neutral/Cold Observation: Eyes unblinking, slight downturned mouth.
2. Calculated Smirk: Only one side of mouth slightly upturned, eyes still cold.
3. Feigned Benevolence: Open, friendly smile that doesn’t reach the eyes.
4. Sudden, Intense Anger: Veins slightly visible on temples, eyes narrowed to slits, controlled fury.
5. Contemplative/Thinking: Head tilted slightly, eyes distant, a flicker of dark thought.
Costume Variants:
1. Primary Power Suit: Dark charcoal grey three-piece suit, perfectly tailored, crisp white shirt, subtle patterned silk tie, polished black leather shoes. Expensive, understated.
2. Casual Deception: High-quality dark cashmere turtleneck, tailored dark trousers, minimalist expensive watch. Still sophisticated, less formal.
3. Late Night Study: Silk smoking jacket over pajamas, reading glasses perched on nose, holding an antique book. Revealing a private, intellectual side.
Lighting Setup:
1. Film Noir Style: Strong, directional key light creating dramatic shadows on one side of the face, emphasizing sharp features and mystery.
2. Soft, Indirect Office Light: Evenly lit, slightly desaturated, sterile environment, showing every detail without harshness.
3. Eerie Backlight: Character in partial silhouette, rim-lit from behind, casting long shadows forward, creating an ominous presence.
Prop Callouts:
1. Antique Pocket Watch: Gold, intricately engraved, held delicately.
2. Custom-made Pen: Sleek, metallic, used for subtle gestures.
3. Leather-bound Journal: Worn, dark leather, clasped shut.
4. Whiskey Glass: Crystal, half-full of amber liquid.
```

**H2. Realistic studio sheet structure made for video reference (Nano Banana, then loaded into Seedance 2.0).** Quoted on pixelsham, April 18, 2026, from a LinkedIn post. It is a prompt *structure*, copied as published: — [pixelsham](https://www.pixelsham.com/2026/04/18/creating-a-character-sheet-for-ai-videos-using-nano-banana/)

```
– White background. Clean. Minimalist.
– Left side: full body front view. Side view. Back view. Same character. Same clothes. Same height.
– Upper right: 6 head angle shots. Front. Side. Back. 3/4 view. Top down. Profile.
– Lower right: 6 close-up detail shots. Fabric. Shoes. Eyes. Skin. Hip. Lower body.
– Style: professional character design sheet. Like a game art or fashion reference board.
Keep the tone clean and realistic. No fancy backgrounds. No dramatic lighting. Just a flat studio look with sharp edges and natural hair.
```

**H3. Ten-part sheet checklist (turnaround, expressions, micro-expressions, head details, poses, hands, outfit, palette).** Quoted on the same pixelsham page, attributed to Damien Legave; style line is "stylized semi-realistic", change it for photoreal. — [pixelsham](https://www.pixelsham.com/2026/04/18/creating-a-character-sheet-for-ai-videos-using-nano-banana/)

```
Create a clean, well-organized character sheet including:
1. Full body turnaround:
– front view
– 3/4 view
– side view
– back view
2. Expression sheet:
– neutral
– happy
– angry
– sad
– surprised
– determined
3. Micro-expressions:
– subtle emotional variations (eyes, mouth, tension)
4. Head detail sheet:
– front, side, 3/4 close-ups
– hair structure and face anatomy clarity
5. Pose variations:
– relaxed stance
– action-ready stance
– personality pose
6. Hand gestures:
– open hand
– pointing
– gripping
– expressive gesture
7. Outfit and accessories details:
– close-ups of clothing, textures, layers, and props
8. Color palette:
– main colors used in the character design
9. Style:
– high-quality stylized semi-realistic
– soft cinematic lighting
– clean concept art presentation
– neutral light background like a professional design sheet
10. Layout:
– organized like a studio character reference sheet
– labeled sections
– consistent scale and alignment
```

**H4. Three one-line sheet prompts from a single image (Nano Banana Pro).** Author "AIスタジオワンルーム（AI監督2077）" on note.com, January 17, 2026, each shown with its output. Tips given: simple background, face clearly visible, one person only. — [note.com](https://note.com/ai_manga2077/n/n304f6e260f0c)

```
Using this exact character with the same art style, show 5 different facial expressions in a row: happy, sad, angry, surprised, neutral. Same face, same style, white background. Do not change the visual style.
```
```
Based on this character, create a turnaround reference sheet showing the same character from multiple angles: front view, side view, and back view. Full body, standing pose, white background. Keep the character's design and art style exactly the same as the original image.
```
```
Using this exact character with the same face and art style, show the character in 4 different outfits in a row: casual clothes, formal suit, sportswear, pajamas. Same face, same style, white background. Do not change the visual style.
```

**H5. Google's official 360 / angle templates (current docs).** Build the turnaround one view at a time and feed earlier outputs back in. — [ai.google.dev image generation](https://ai.google.dev/gemini-api/docs/image-generation)

```
A studio portrait of [person] against [background], [looking forward/in profile looking right/etc.]
```
```
A studio portrait of this man against white, in profile looking right
```

**H6. Google's official identity-lock, group-consistency, storyboard and relight prompts (Nano Banana Pro guide by Google AI on dev.to, posted Nov 27, 2025).** The guide says Pro "supports up to 14 reference images (6 with high fidelity)" and to "Explicitly state: \"Keep the person's facial features exactly the same as Image 1.\"" — [dev.to/googleai](https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n)

```
Create a funny 10-part story with these 3 fluffy friends going on a tropical vacation. The story is thrilling throughout with emotional highs and lows and ends in a happy moment. Keep the attire and identity consistent for all 3 characters, but their expressions and angles should vary throughout all 10 images. Make sure to only have one of each character in each image.
```
```
Create an addictively intriguing 9-part story with 9 images featuring a woman and man in an award-winning luxury luggage commercial. The story should have emotional highs and lows, ending on an elegant shot of the woman with the logo. The identity of the woman and man and their attire must stay consistent throughout but they can and should be seen from different angles and distances. Please generate images one at a time. Make sure every image is in a 16:9 landscape format.
```
```
Turn this scene into winter time. Keep the house architecture exactly the same, but add snow to the roof and yard, and change the lighting to a cold, overcast afternoon.
```
  The guide calls the second one "One-Shot Storyboarding ... without a grid": separate full-resolution 16:9 images in one session, which avoids the extract-a-cell step entirely.

**H7. Google's blog examples for edits (Nano Banana Pro launch tips, Nov 20, 2025).** Role assignment: "Use Image A for the character's pose, Image B for the art style, and Image C for the background environment." Verbatim edit prompts shown: "Create a storyboard for this scene", "Turn this scene into nighttime", "Focus on the flowers", and — [blog.google](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/)

```
Combine these images into one appropriately arranged cinematic image in 16:9 format and change the dress on the mannequin to the dress in the image.
```

**H8. Google's official multi-image and detail-preservation templates (current docs).** — [ai.google.dev image generation](https://ai.google.dev/gemini-api/docs/image-generation)

```
Create a new image by combining the elements from the provided images. Take
the [element from image 1] and place it with/on the [element from image 2].
The final image should be a [description of the final scene].
```
```
Using the provided images, place [element from image 2] onto [element from
image 1]. Ensure that the features of [element from image 1] remain
completely unchanged. The added element should [description of how the
element should integrate].
```
  Official wardrobe example: "Create a professional e-commerce fashion photo. Take the blue floral dress from the first image and let the woman from the second image wear it. Generate a realistic, full-body shot of the woman wearing the dress, with the lighting and shadows adjusted to match the outdoor environment." Official follow-up phrasing: "Keep everything the same, but change the character's expression to be more serious."

**H9. Camera-angle change on an existing frame.**
- Midjourney Edit Model (V8.1/V8.2), official "Changing Perspective" prompts: — [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)

```
let's see this image from the front
```
```
let's see this image from behind
```
- Runway Gen-4 References, official (reference saved as `elfbryan`): "elfbryan profile view". — [Runway help](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References)
- Creator shorthand in Nano Banana (Ciguleva): "woman, full body shot", then "woman, different angle, macro, hands" / "woman, different angle, macro, shoes" / "woman, different angle, macro, earrings". — [ciguleva.substack.com](https://ciguleva.substack.com/p/step-by-step-guide-consistent-characters)
- BFL single-reference edit: "The woman is now looking at the camera". — [BFL single-reference editing](https://docs.bfl.ai/guides/prompting_editing_single_reference.md)

**H10. Consistent locations / "b-roll" from one frame.** Runway's official section "Generating Consistent Scenes": "create consistent environment or \"b-roll\" by prompting for various angles, focal points, and objects". Verbatim prompts (the reference is a saved frame named `elfbryan`): — [Runway help](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References)

```
show a sword on the ground in elfbryan
```
```
show a dove resting atop the city wall in elfbryan. sky visible in background. 
```
  Runway's "Advanced References Use Cases" adds: "References allow you to expand a single starting image into a cohesive visual world where new objects and scenes can be generated that naturally belong together", and for sets, "upload a single image of an interior space and then add furniture references to place them directly into the scene." — [Runway help: Advanced References](https://help.runwayml.com/hc/en-us/articles/41170686463635-Advanced-References-Use-Cases)

**H11. Multi-character scenes.**
- Midjourney Edit Model, official: "a boy meeting a monster in the wilderness" (two character references attached), and "make this silver knight ride the horse of fire holding the sword of flowers" (three references). "Pro tip: If certain features or attributes are getting mixed up between your characters, it can be helpful to combine your characters into a single reference image." — [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)
- BFL FLUX 3, official phrasing: "the woman in image 2 sits on the swing in image 1, with the cat from image 3 on her lap."; "Place the couple from image 2 at the table in image 4, with the view from image 1 through the window."; "The person from image 1 wears the jacket from image 2 and stands in the kitchen from image 3." — [BFL multi-reference editing](https://docs.bfl.ai/guides/prompting_editing_multi_reference.md)
- Runway, official multi-reference prompts: "@bryan wearing a denim shirt with the sleeves cut off. he holds a single piece of hay in his mouth. medium length hair in the back. sitting on a plastic lawn chair. cinematic muted color palette. shallow depth of field."; "bryan sits atop the floating boulder in weightlessrock". Tip: "Try describing a subject's shoes or pants to consistently achieve a full-body shot." — [Runway help](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References)

**H12. Wardrobe and time-of-day edits, BFL official (FLUX.2 / FLUX 3).** — [BFL single-reference editing](https://docs.bfl.ai/guides/prompting_editing_single_reference.md)

```
Change the woman's outfit to a bold fuchsia pink dress against a green studio gradient background.
```
```
Add a short fluffy jacket on her colored #778899, and a hat in the same fluffy style, colored #98AFC7. Keep her pose
```
```
Change it to Night
```
  BFL's rewrite table: instead of "Make it better" write "Warm the light to late-afternoon sun and soften the shadows on her face. Keep the background unchanged."; instead of "Change the shirt" write "Change the man’s grey T-shirt to #c0392b, keeping the print on the front." Rule: "Name any details that matter ... \"keep her pose\"", and "List what stays."

### Inferences
- The grid technique works as a consistency device because all panels are generated in one pass and therefore share identity, wardrobe, light and grade; the cost is low per-panel resolution, which is why every workflow adds a "regenerate / upscale the chosen cell" step.
- Frame extraction in practice: the documented method (ComfyUI) is to regenerate the chosen cell as a standalone image from the same subject reference and prompt, not to crop and upscale. A crop-plus-reference variant (attach the cropped cell and the master sheet, ask for the same shot at full resolution) is my own reconstruction and is not published in any source I read.
- The Gertywood four-image prompt generalises into a per-shot template: `[shot type + framing] of the [character] in image 1 ... [second character] from image 2 ... The setting is [same / a different angle of / the reverse angle of] image 3. Use image 4 as the influence for the color grade, lighting, style, and film stock type.`
- For location consistency, sources only show the "a different angle of image N" pattern; a dedicated empty-plate + reverse-angle workflow is a logical extension but I found no verbatim tested prompt for it.

### Gaps
- Still no verbatim *text prompt* for "crop/extract panel N from this grid and upscale it". The only documented extraction method I read (ComfyUI) regenerates the chosen frame from the same references and prompt; Google's guide sidesteps the problem by generating the story "one at a time" as separate 16:9 images. A crop-then-upscale prompt would be my own construction.
- No verbatim prompt found for a dedicated empty location "plate" set or a named "reverse angle" shot; the closest official examples are Runway's consistent-scene prompts (H10) and the community "a different angle of image 3" pattern (section E).
- BFL's FLUX 3 multi-reference example prompts are hidden behind interactive components in the docs' markdown; only the phrasing tables could be copied.
- "Evidence they work" remains sample outputs, authorship and engagement (YouMind prompt 724: 3.8K likes, 1.3M views). No source reports success rates or controlled tests.

---

## Q3. Prompting for photoreal cinematic frames vs. the "AI look": which terms matter?

### Takeaway
Both official guides agree: concrete photographic language (lens, aperture feel, framing, light quality, film stock, specific materials) steers realism, while generic quality words ("8K, ultra-detailed") do not. OpenAI additionally says to ask for real texture and imperfection and to avoid words implying studio polish; for a look that stays constant across shots, fix one style sentence or one style reference and reuse it.

### Cited Findings
- [FETCHED] OpenAI: "For photorealism, camera/composition terms (lens, aperture feel, lighting) often steer realism more reliably than generic “8K/ultra-detailed.”" — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] OpenAI: "prompt the model as if a real photo is being captured in the moment. Use photography language (lens, lighting, framing) and explicitly ask for real texture (pores, wrinkles, fabric wear, imperfections). Avoid words that imply studio polish or staging." Official example: — [OpenAI Cookbook §4.3](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

```
Create a photorealistic candid photograph of an elderly sailor standing on a small fishing boat. 
He has weathered skin with visible wrinkles, pores, and sun texture, and a few faded traditional sailor tattoos on his arms. 
He is calmly adjusting a net while his dog sits nearby on the deck. Shot like a 35mm film photograph, medium close-up at eye level, using a 50mm lens. 
Soft coastal daylight, shallow depth of field, subtle film grain, natural color balance. 
The image should feel honest and unposed, with real skin texture, worn materials, and everyday detail. No glamorization, no heavy retouching. 
```

- [FETCHED] OpenAI prompt order: "background/scene → subject → key details → constraints", plus intended use; specify framing, viewpoint, angle and lighting/mood explicitly. — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Google's text-to-image formula: **[Subject] + [Action] + [Location/context] + [Composition] + [Style]**. Official example: — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)

```
[Subject] A striking fashion model wearing a tailored brown dress, sleek boots, and holding a structured handbag. [Action] Posing with a confident, statuesque stance, slightly turned. [Location/context] A seamless, deep cherry red studio backdrop. [Composition] Medium-full shot, center-framed. [Style] Fashion magazine style editorial, shot on medium-format analog film, pronounced grain, high saturation, cinematic lighting effect.
```

- [FETCHED] Google's "creative director" vocabulary (verbatim phrases): lighting: "three-point softbox setup", "Chiaroscuro lighting with harsh, high contrast", "Golden hour backlighting creating long shadows"; camera: naming hardware changes the look (GoPro = immersive distorted action feel, Fujifilm = "authentic color science", disposable camera = raw nostalgic flash); "low-angle shot with a shallow depth of field (f/1.8)", "wide-angle lens", "macro lens"; grade/stock: "as if on 1980s color film, slightly grainy", "Cinematic color grading with muted teal tones"; materials: say "navy blue tweed" instead of "suit jacket". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [FETCHED] Community anti-"AI look" phrasing that recurs in prompts with photoreal samples: "Authentic film grain, slight motion blur on the edges, and chromatic aberration. It looks like a candid, amateur snapshot ... not a studio photo." (@Arminn_Ai); "Authentic skin pores, individual hair strands, realistic denim texture, natural hands, accurate anatomy, subtle film grain" (@aniyaintel); "documentary-like ... not a staged fashion campaign" (@92digitalartArt). — [ZeroLu repo §1.12](https://github.com/ZeroLu/awesome-nanobanana-pro), [awesome-gpt-image-2 No. 94](https://github.com/YouMind-OpenLab/awesome-gpt-image-2), [awesome-nano-banana-pro-prompts No. 91](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- [FETCHED] Depth of field rule used in the contact-sheet prompt: "deeper in wides, shallower in close-ups with natural bokeh. Keep ONE consistent cinematic color grade across the entire sequence." Focal lengths suggested: 18/24/35/50/85mm. — [ZeroLu repo §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro)
- [FETCHED] Look reference via an image rather than words: "Use image 4 as the influence for the color grade, lighting, style, and film stock type." — [awesome-nano-banana-pro-prompts No. 48](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- [FETCHED] OpenAI on style transfer: "describe what must stay consistent (style cues) and what must change (new content)" (palette, texture, brushwork, film grain). — [OpenAI Cookbook §5.1](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Midjourney Style Reference (works on V6 and later, including V8.2): "It doesn't copy objects or people, just the overall style—like colors, medium, textures, or lighting—helping you achieve a consistent visual theme." `--sw` 0 to 1000, default 100. Style codes (`--sref <code>`) apply a look from Midjourney's library; "using rerun/reroll or variations keeps the same style code"; codes can be mixed and combined with images; "You cannot create a style code based on an uploaded image." Best practice: "Keep text prompts simple - Avoid adding style words that might conflict with your reference image's look"; describe content, not instructions (bad: "copy this style and make a bunny"; good: "ballpoint pen sketch of a bunny"). — [Midjourney docs: Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference)
- [FETCHED] Midjourney Edit Model: "using the --raw parameter ... reduces the extra creative flair the Midjourney usually adds, allowing your prompt text to have more influence"; when restyling with a style reference, "We recommend describing the style in your prompt when using Style References and Moodboards to help \"activate\" the aesthetic more consistently." — [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)
- [FETCHED] BFL (FLUX.2 guide) is the one vendor that explicitly endorses camera bodies and film stocks: "For photorealism, specify camera models, lenses, and film stocks. \"Shot on Fujifilm X-T5, 35mm f/1.4\" produces more authentic results than just \"professional photo.\"" Verbatim snippets: "Shot on Hasselblad X2D, 80mm lens, f/2.8, natural lighting"; "Canon 5D Mark IV, 24-70mm at 35mm, golden hour, shallow depth of field". Style table: Modern Digital = "shot on Sony A7IV, clean sharp, high dynamic range"; Analog Film = "shot on Kodak Portra 400, natural grain, organic colors"; 80s Vintage = "film grain, warm color cast, soft focus, 80s vintage photo"; 2000s Digicam = "early digital camera, slight noise, flash photography, candid, 2000s digicam style". — [BFL FLUX.2 prompting guide](https://docs.bfl.ai/guides/prompting_guide_flux2.md)
- [FETCHED] BFL structure and ordering: "Subject + Action + Style + Context"; "Word order matters - FLUX.2 pays more attention to what comes first"; medium prompts of 30-80 words are "usually ideal"; "FLUX.2 does not support negative prompts" (say "sharp focus throughout" instead of "no blur"). A full film-stock example from the guide begins: "A spiritual architectural photograph captured on expired Kodak Ektachrome 64 slide film cross-processed from 1987 with a 35mm spherical lens at f/5.6 ..." — [BFL FLUX.2 prompting guide](https://docs.bfl.ai/guides/prompting_guide_flux2.md)
- [FETCHED] Google's current photoreal template: "A photorealistic [type of shot] of a [subject description] in a [setting description]. [Description of the light]. Shot from a [camera angle] with a [lens type]." Best practices: "Be Hyper-Specific", "Provide Context and Intent", "Use \"Semantic Negative Prompts\"" (describe "an empty, deserted street with no signs of traffic" rather than "no cars"), "Control the Camera" (`wide-angle shot`, `macro shot`, `low-angle perspective`). — [ai.google.dev image generation](https://ai.google.dev/gemini-api/docs/image-generation)
- [FETCHED] Google's Nano Banana Pro guide: stop using "tag soups" (e.g. "dog, park, 4k, realistic") and write like a creative director; edit conversationally instead of re-rolling ("That's great, but change the lighting to sunset ..."). — [dev.to/googleai](https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n)
- [FETCHED] Curious Refuge on the "AI look": Nano Banana 2 stylised frames can feel "too perfect"; use them "as a base layer, then bring them into your favorite editor for some added grain and imperfection"; a small amount of film grain in the edit makes clips "slightly even more realistic". — [Curious Refuge: 11 tests](https://curiousrefuge.com/blog/11-nano-banana-2-tests), [Curious Refuge: pro workflow](https://curiousrefuge.com/blog/how-to-create-an-ai-film)

### Inferences
- A "style bible" in practice = (a) one fixed sentence appended to every prompt (format, lens family, stock/grain, grade, light quality) and/or (b) one graded still attached as the look reference in every keyframe generation, or an `--sref` code in Midjourney.
- Notice a tension between the two official sources: OpenAI's identity-insert example says "Avoid cinematic lighting, dramatic color grading" to keep likeness believable, while cinematic work wants a grade. Reasonable reading: generate identity-faithful, fairly neutral keyframes and impose the grade through a look reference or in post, rather than through heavy style adjectives.
- Camera body and film stock names have official backing from BFL for FLUX (Sony A7IV, Hasselblad X2D, Fujifilm X-T5, Kodak Portra 400, Ektachrome) and from Google for consumer hardware (GoPro, Fujifilm, disposable camera). No vendor guide I read mentions cinema cameras such as ARRI or RED; those remain creator habit without official confirmation. Lens, aperture, stock/grain, light direction and material specificity are the terms all three vendors agree on.

### Gaps
- No controlled test was found showing which specific tokens (camera body vs. lens vs. film stock) change output most on the current models.
- Midjourney stylize ranges recommended for photoreal V8.2 work were not found in the docs pages I read (only `--raw` and style references are covered above).

---

## Q4. How many references does each tool accept? Failure modes and fixes

### Takeaway
Limits now verified on vendor pages for Google, Midjourney, BFL, Runway, Ideogram, Kling (partly) and Google's video API; they differ by model and by role (object vs. character vs. style slots). The first-pass Midjourney conflict is resolved: on V8.1/V8.2 the Edit Model (up to 4 reference images) replaces Omni Reference and Character Reference, Omni Reference is V7-only, and `--sref` works on V6 and later.

### Cited Findings

| Tool (verified Dec 2026 unless marked) | Reference capacity | Status | Source |
|---|---|---|---|
| Nano Banana 2.1 and Nano Banana 2 | up to 14 images total: "Up to 10 images of objects with high-fidelity" + "Up to 4 images of characters to maintain character consistency"; no dedicated style-reference slot (N/A) | [FETCHED] | [ai.google.dev](https://ai.google.dev/gemini-api/docs/image-generation) |
| Nano Banana Pro | up to 14 total: "Up to 6 images of objects with high-fidelity" + "Up to 5 images of characters" + "Up to 3 images to be used as style references". Limitations section words it as "supports 5 images with high fidelity, and up to 14 images in total"; Google's dev.to guide says "14 reference images (6 with high fidelity)"; the consumer blog says "up to 6 to 14 (input number varies by surface)" | [FETCHED] (three Google pages, slightly different wording) | [ai.google.dev](https://ai.google.dev/gemini-api/docs/image-generation), [dev.to/googleai](https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n), [blog.google](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/) |
| Nano Banana 2 Lite / legacy Nano Banana | Lite: "Not optimized for multiple reference inputs"; legacy 2.5 Flash Image "works best with up to 3 images" | [FETCHED] | [ai.google.dev](https://ai.google.dev/gemini-api/docs/image-generation) |
| Midjourney V8.1 / V8.2: Edit Model | "Generate new images using up to 4 reference images (replacing Omni Reference and Character Reference)"; works with Image Prompts, Style References, Moodboards, Personalization, `--hd`; Discord: `--edit <url> <url>`; matches the first image's aspect ratio unless `--ar` is set; not compatible with `--tile` or Remix | [FETCHED] | [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model) |
| Midjourney V7: Omni Reference (older) | "Omni Reference can only be used with Midjourney version 7"; 1 image only; `--ow` 1 to 1,000, default 100, "best to keep your weight below 400"; costs 2x GPU time; not compatible with Fast Mode, Draft Mode, `--q 4`, Vary Region, Pan, Zoom Out; can be combined with Style References and Image Prompts | [FETCHED] | [Midjourney docs: Omni Reference](https://docs.midjourney.com/hc/en-us/articles/36285124473997) |
| Midjourney `--sref` | versions 6 and later (incl. V8.2); multiple images or codes; `--sw` 0 to 1000 | [FETCHED] | [Midjourney docs: Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference) |
| FLUX 3 / FLUX 3.1 Image (current) | "Send up to 10 images" (each at least 256x256, at most 16 MP; 3.1: 20 MB max each); refer to them as "image 1", "image 2"; put the base image first (it sets aspect ratio); optional bounding-box rows for placement | [FETCHED] | [BFL multi-reference editing](https://docs.bfl.ai/guides/prompting_editing_multi_reference.md), [FLUX 3.1 overview](https://docs.bfl.ai/flux_3_1/flux31_image_overview.md) |
| FLUX.2 (previous generation) | "up to 8 via API, up to 10 in the playground"; [pro] API has a 9 MP input+output limit: "At 1MP output you can use up to 8 reference images, at 2MP output up to 7". The first-pass "[flex]: 10, [dev]: ~6" breakdown was not on the pages I read | [FETCHED] | [BFL FLUX.2 image editing](https://docs.bfl.ai/flux_2/flux2_image_editing.md), [BFL FLUX.2 prompting guide](https://docs.bfl.ai/guides/prompting_guide_flux2.md) |
| FLUX.1 Kontext (two generations old) | BFL: "For new projects, we recommend FLUX.2 with multi-reference support" | [FETCHED] | [BFL docs index](https://docs.bfl.ai/llms.txt) |
| GPT Image 2.x | multiple input images on the edit endpoint (official example uses 4); every input is processed at high fidelity automatically, `input_fidelity` must be omitted; no numeric cap found on the page | [FETCHED] | [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation) |
| Ideogram | Saved character (Ideogram 3.0 Character app): "One image, saved once with a name", plus an editable face "preservation mask". Reference images (Ideogram 4.6 / 4.5): "One to five clear images, attached each time", with "@ mentions that give each image a role" | [FETCHED] | [Ideogram docs: Characters](https://docs.ideogram.ai/using-ideogram/features-and-tools/reference-features/character-reference) |
| Seedream 5.0 Pro / Lite | Pro up to 10; Lite up to 14 (refs + outputs 15 or fewer on WaveSpeed) | [SEARCH-SUMMARY], not confirmed; BytePlus docs page did not render | [Runway help](https://help.runwayml.com/hc/en-us/articles/53253654113299-Creating-with-Seedream-5-0-Pro), [WaveSpeed docs](https://wavespeed.ai/docs/docs-api/bytedance/bytedance-seedream-v5.0-lite-edit-sequential) |
| Runway Gen-4 Image References | "Use up to three References for a single generation"; references can be named, saved and called with `@name`; consistent characters "from just a single reference image" | [FETCHED] | [Runway help](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References) |
| Gemini Omni Flash (Google video, replaces Veo 3.1 in the Gemini API) | "up to 6 reference images to keep characters and objects" consistent, across all durations; plus up to 3 reference videos for 3-10 s clips (1 for 11-15 s); first-and-last-frame interpolation supported for 3-10 s | [FETCHED] | [ai.google.dev Omni](https://ai.google.dev/gemini-api/docs/omni) |
| Veo 3.1 Ingredients | Gemini API preview shut down Oct 22, 2026. The earlier "3 (or 4) reference images" figures are [SEARCH-SUMMARY] and now apply only to other surfaces, unverified | mixed | [ai.google.dev video](https://ai.google.dev/gemini-api/docs/video), [vibit.ai](https://www.vibit.ai/blog/veo-image-to-video-reference-images) |
| Kling 3.0 Elements | an Element is built from "2-4 reference images" or from an uploaded/recorded character video (which also captures the voice); Elements are bound to a start frame ("Bind Subject to Enhance Consistency"); the guide says 3.0 "excels at managing referencing three or more characters". A hard per-clip Element cap is not stated on the page I read; "3" and "4" are [SEARCH-SUMMARY] | [FETCHED] for the quoted parts | [Kling 3.0 user guide](https://app.klingai.com/global/quickstart/klingai-video-3-model-user-guide), [cinevva](https://app.cinevva.com/guides/long-reference-video-models) |
| Sora 2 characters/cameos | non-human reusable characters, up to 2 per video; API reportedly removed Sept 24, 2026 | [SEARCH-SUMMARY], single secondary source | [kursvideoai.pl](https://kursvideoai.pl/en/blog/sora-vs-veo-vs-runway-vs-kling/) |

Failure modes and fixes:
- [FETCHED] Characters swapping features in multi-character shots (Midjourney): "combine your characters into a single reference image." — [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)
- [FETCHED] Identity mixing when the base image already contains a person (Runway): "cover the existing face with a black box in a photo editor before uploading." Wardrobe varies between results from one prompt; pick the preferred output and "continue working with it for new scenes." — [Runway help](https://help.runwayml.com/hc/en-us/articles/40042718905875-Creating-with-Gen-4-Image-References)
- [FETCHED] Fine details do not transfer exactly (Midjourney Omni Reference): "intricate details like specific freckles or logos on clothing may not perfectly match your reference." Fix on Google's side: "describe them in great detail along with your edit request." — [Midjourney docs: Omni Reference](https://docs.midjourney.com/hc/en-us/articles/36285124473997), [ai.google.dev](https://ai.google.dev/gemini-api/docs/image-generation)
- [FETCHED] Vendors' own caveats: Google, "character consistency across edits may vary" and blending or lighting changes "can sometimes produce unnatural artifacts"; OpenAI, the model "may occasionally struggle to maintain visual consistency for recurring characters". — [blog.google](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/), [OpenAI guide](https://developers.openai.com/api/docs/guides/image-generation)
- [FETCHED] QC step for video drift: compare the middle frame of each finished clip against the sheet and re-roll only the keyframe (forum practitioner advice). — [HF forum thread](https://discuss.huggingface.co/t/keeping-a-character-consistent-across-a-multi-episode-series-once-images-go-to-video-lora-reference-images-or-both/191085)
- [FETCHED] Drift over repeated edits: "repeat the preserve list on each iteration to reduce drift"; "re-specify critical details if they start to drift"; make "small, single-change follow-ups". — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Likeness loss in big scene changes: use higher input fidelity (`input_fidelity="high"`) and "lock what must not change about the subject". — [OpenAI Cookbook §5.8](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb) Note: this parameter applied to gpt-image-1.5 (shut down); GPT Image 2.x processes all inputs at high fidelity and rejects the parameter. — [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [FETCHED] Wardrobe/prop/environment changes between shots: state as a hard rule "same subjects, same wardrobe/appearance, same environment, same time-of-day and lighting style. Only action, expression, blocking, framing, angle, and camera movement may change", and list 3-6 "Visual Anchors" (palette, signature prop, key light source, weather, grain). — [ZeroLu repo §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro)
- [SEARCH-SUMMARY] Too many or overlapping references: Veo ingredients work best when "complementary rather than redundant"; overlapping references (two character images) "can confuse the model". Higgsfield: start with 1-2 and change either the prompt or the reference, never both. — [atlascloud.ai](https://www.atlascloud.ai/blog/tips/how-to-use-veo-3-1-ingredients-to-video-transforming-static-photos-into-cinematic-ai-clips), [Higgsfield help](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-nano-banana-pro)
- [FETCHED] Small figures in wide crowd shots break down when zoomed ("spaghetti limbs") in Curious Refuge's Nano Banana 2 test; fix with post-production or keep the hero large in frame. The "crowd soup" wording and the "up to five consistent characters" claim from the first pass come from a different Curious Refuge page that I did not read. — [Curious Refuge: 11 tests](https://curiousrefuge.com/blog/11-nano-banana-2-tests)
- [SEARCH-SUMMARY] Sheet views disagree (belt on front, missing on side): treat the front view as master. — [nanoprompts.org](https://nanoprompts.org/lab/2025/game-character-sheet-design)
- [SEARCH-SUMMARY] Reference order (community tip, FLUX.2): primary character reference as image 1, others in descending priority. — [selfielabstudio.com](https://selfielabstudio.com/blog/flux-2-multi-ref-character-consistency-guide-20260329)
- [SEARCH-SUMMARY] Seedream: avoid reference images with heavy filters, which confuse style interpretation. — [CapCut](https://www.capcut.com/resource/seedream-reference-images-for-consistent-characters)
- [SEARCH-SUMMARY] Plastic/waxy skin originates in over-smooth generation; an upscaler "can't invent pore-level texture that was never generated". — [invideo FAQ](https://invideo.io/faq/how-do-you-fix-plasticky-or-waxy-looking-skin-in-ai/)
- [FETCHED] Prompt-side fix for plastic skin: ask for "real skin texture, worn materials, and everyday detail. No glamorization, no heavy retouching." — [OpenAI Cookbook §4.3](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

### Inferences
- Budget references by role rather than filling every slot: Google's own table separates character slots (4 on Nano Banana 2.1, 5 on Pro) from object slots, and only Pro has style-reference slots. For a two-character scene with a location plate and a look reference, Nano Banana Pro is the only Google model with a documented slot for each role.
- Midjourney in December 2026: look via `--sref` or style codes; subject via Edit Model references (up to 4) on V8.x. Use V7 only if `--oref` weight control (`--ow`) is specifically needed.
- Video-side reference capacity is small (Runway 3 image references, Omni Flash 6 reference images, Kling Elements built from 2-4 images each), so the image keyframe step still has to carry wardrobe, location and look for multi-character scenes.
- Small conflicts remain inside Google's own pages for Pro ("5 images with high fidelity" vs. "6 with high fidelity" vs. table of 6 objects + 5 characters + 3 style); the table in the current API doc is the most specific and most recent.

### Gaps
- Seedream 5 limits and all Sora facts remain unverified on vendor pages.
- Kling's per-clip cap on Elements was not stated on the official page I read.
- OpenAI's guide gives no numeric cap on input images for GPT Image 2.x.
- Veo 3.1 "ingredients" limits on surfaces other than the (shut-down) Gemini API preview were not checked.

---

## Q5. Upscaling / restoring frames and video in the pipeline

### Takeaway
The order question is settled as far as readable sources go: fix structural errors first, upscale each clip, then edit and grade, and add grain last. The first-pass "conflict" came from a search summary that misreported the HackerNoon article; having read it, it says "Upscale before you grade, not after", which matches Curious Refuge's workflow. Also check native resolution first: current image models output 4K natively and some video models do too.

### Cited Findings
- [FETCHED] HackerNoon (Frank Houbre, founder of Outerframe Studio / ScreenWeaver, so a tool-maker's view, but independent of the upscaler vendors): "Upscale before you grade, not after. Sharpening and detail synthesis interact badly with a finished color pass ... Do the pixel work first, then grade the clean result." Listed as a common mistake: "Grading first, then upscaling. The upscaler will re-interpret your color and contrast choices as texture". — [HackerNoon](https://hackernoon.com/how-to-upscale-ai-generated-video-without-making-the-artifacts-worse)
- [FETCHED] Same article, the steps in order: (1) "Check the native resolution first. If your generator already delivered clean 4K ... skip upscaling entirely and go straight to grading." (2) Upscale before grading. (3) "Pick precise or creative per shot, not per project. A dialogue close-up usually wants precise, so a real actor’s face doesn’t get creatively reinvented." (4) "Run one test shot at full length before committing the batch." (5) "Review at full resolution, not in a compressed preview." (6) "Log the settings next to the shot". Structural errors come before all of this: an upscaler cannot fix warped hands or faces; "That’s a separate problem best handled with inpainting before the shot ever reaches the upscale step." — [HackerNoon](https://hackernoon.com/how-to-upscale-ai-generated-video-without-making-the-artifacts-worse)
- [FETCHED] Same article on why AI footage needs different handling: generic upscalers amplify the generator's own over-sharpening, smoothed skin and flicker ("AI footage doesn’t fail soft. It fails plastic"). It names Topaz Astra as a cloud model built for generated footage with a Precise mode (preserve) and a Creative mode (synthesises detail, Creativity and Sharpness 1 to 5), and gives manual Topaz Proteus settings for AI clips: Sharpen down, Dehalo up, Denoise low, Recover Detail conservative. It also states Kling 3.0 can output native 3840x2160. Product details are the author's claims; I could not open Topaz's own docs. — [HackerNoon](https://hackernoon.com/how-to-upscale-ai-generated-video-without-making-the-artifacts-worse)
- [FETCHED] Curious Refuge's professional workflow puts upscaling per clip before the edit: "9. Upscale the Individual Videos ... Use a tool like Topaz to convert your work to 4K", then "10. Edit Your Film Together" in Premiere Pro or DaVinci Resolve, then "Use Film Grain in Your Edit" as the last touch. — [Curious Refuge](https://curiousrefuge.com/blog/how-to-create-an-ai-film)
- [FETCHED] Stills: native resolution removes most of the need for an external upscaler. Nano Banana 2.1 and Pro generate at 1K/2K/4K; FLUX 3.1 Image generates and edits "up to 4K" (resolution presets up to 16 MP); Midjourney V8.1+ has HD mode ("2K images, without upscaling"). — [ai.google.dev](https://ai.google.dev/gemini-api/docs/image-generation), [FLUX 3.1 overview](https://docs.bfl.ai/flux_3_1/flux31_image_overview.md), [Midjourney docs: Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)
- [FETCHED] Contact-sheet cells are brought to full quality by regeneration, not by upscaling: ComfyUI's workflow re-generates the chosen frame "at higher fidelity while reusing the same subject/reference inputs and prompt"; the @underwoodxie96 prompt outputs a text breakdown per keyframe "so the user can regenerate any single frame at higher quality". — [comfy.org](https://comfy.org/workflows/6c3fa01b5d73-6c3fa01b5d73/), [ZeroLu repo §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro)
- [FETCHED] Curious Refuge on wide shots: crowd detail fails on zoom ("spaghetti limbs"); "you’ll still need to rely on upscalers or post-production fixes." — [Curious Refuge: 11 tests](https://curiousrefuge.com/blog/11-nano-banana-2-tests)
- [SEARCH-SUMMARY] invideo's FAQs (vendor) also say upscale before grade and grain, then light blur, fine grain, grade; they warn that Topaz Iris over-sharpens synthetic skin. Magnific has an image "AI Skin Enhancer" guide and a video upscaler; Freepik is reported as rebranded to Magnific. None of this was opened (Magnific returned 403). — [invideo FAQ](https://invideo.io/faq/what-is-the-correct-post-production-order-for-ai/), [Magnific blog](https://www.magnific.com/blog/how-to-fix-plastic-skin-ai-skin-enhancer/)

### Inferences
- Working order supported by the two sources read: generate at the highest native resolution available, fix structural errors (inpaint or regenerate the keyframe), upscale per clip with a precise/low-creativity setting for faces, edit, grade, grain last.
- For close-ups of the hero, avoid creative/generative upscaling modes: the HackerNoon author's reason is that faces get "creatively reinvented", which is exactly identity drift.
- Record upscale settings per shot alongside seed, model version and references, so later episodes match.

### Gaps
- Topaz and Magnific documentation could not be opened (404/403), so current product names, modes and settings come from a third-party article.
- No independent benchmark comparing upscalers on AI-generated footage was found.
- Only two readable sources address order; both agree, but neither publishes a controlled comparison.
