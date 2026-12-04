# Character, wardrobe, location and look consistency + the keyframe/image step that feeds image-to-video (state: December 2026)

> **Read this first: how these notes were sourced (updated after a second, verification pass on 2026-12-04).**
> - **[FETCHED]** = I read the page/file itself (first pass: GitHub and cloud.google.com; second pass: ai.google.dev, blog.google, dev.to, docs.midjourney.com, docs.bfl.ai, developers.openai.com, help.runwayml.com, docs.ideogram.ai, app.klingai.com, curiousrefuge.com, hackernoon.com, comfy.org, youmind.com, pixelsham.com, note.com, blog.designhero.tv, ciguleva.substack.com, discuss.huggingface.co). All verbatim prompts in this file are [FETCHED] and copied exactly (typos included).
> - **[SEARCH-SUMMARY]** = the fact comes from a web-search result summary; I did not read the page. Still provisional.
> - No prompt in this file was run by me. "Evidence it works" means only what the source shows (example outputs, author, engagement counts).
> - Still not read: Reddit (refuses automated fetches), Topaz and Magnific documentation (404/403), ByteDance/BytePlus Seedream docs (page did not render), Google's Vertex/enterprise Veo page, any Sora page.

---

## Q0.## Q0. Which model versions are current in December 2026?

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

## Q1.## Q1. Best-practice pipeline for keeping a character identical across 50+ shots. What do professionals actually do?

### Takeaway
The consistent pattern across sources is "separate identity from motion": lock each asset (character, wardrobe, location, look) as still reference images first, generate every shot's keyframe from those references in an image model, and only then animate with image-to-video. Evidence that any one method (sheet vs. LoRA vs. video-side references) wins over 50+ shots is weak; sources explicitly say long-form continuity still needs manual curation.

### Cited Findings
- [SEARCH-SUMMARY] Curious Refuge's pro-film guide: build a character sheet with front, side and back views plus a close-up for emotional beats; use the character sheet **and** the storyboard frame as references when turning storyboards into cinematic images; "Generate multiple variations every single time." — [Curious Refuge: How to Create a Professional AI Film](https://curiousrefuge.com/blog/how-to-create-an-ai-film)
- [SEARCH-SUMMARY] Curious Refuge's Nano Banana 2 tests: consistency "is not perfect yet", especially in multi-character scenes; wide shots suffer "crowd soup" (small faces distort); their review says the model supports up to five consistent characters in one image. — [Curious Refuge: 11 tests](https://curiousrefuge.com/blog/11-nano-banana-2-tests), [Curious Refuge review](https://curiousrefuge.com/blog/nano-banana-2-ai-image-generator-review)
- [SEARCH-SUMMARY] "The key breakthrough is separating identity creation from motion creation"; no single model is best for every scene. — [dev.to/genra_ai](https://dev.to/genra_ai/ai-video-character-consistency-keep-the-same-face-across-every-scene-5fb7)
- [SEARCH-SUMMARY] Leonardo's guide: "the most reliable way to achieve consistency with Nano Banana is to build a 360-degree character sheet." — [Leonardo.ai](https://www.leonardo.ai/news/nano-banana-prompt-guide)
- [SEARCH-SUMMARY] Higgsfield help: start with 1 to 2 references; "If something is off, change the prompt or the reference, not both at once." — [Higgsfield help center](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-nano-banana-pro)
- [SEARCH-SUMMARY] invideo (vendor claims): multi-angle sheets attached to every generation; "four-options" asset locking (generate four variants per asset, lock the best); claims ~5 generations and about $9.78 to lock one character. Vendor marketing, unverified. — [invideo blog](https://invideo.io/blog/ai-character-consistency/), [invideo FAQ](https://invideo.io/faq/what-is-the-four-options-asset-locking-workflow-and-how/)
- [SEARCH-SUMMARY] CapCut: early 2026 improved recurring-character consistency in short controlled shots, but long-form continuity still requires careful reference assets and editing. — [CapCut](https://www.capcut.com/create/ai-character-consistency-long-form-video-early-2026)
- [SEARCH-SUMMARY] An open Hugging Face forum thread asks whether to lock the character in the first frame and let the video model carry it, or regenerate keyframes per shot, LoRA vs. references vs. both; it is a proposed comparison, not a tested result. — [HF forum](https://discuss.huggingface.co/t/keeping-a-character-consistent-across-a-multi-episode-series-once-images-go-to-video-lora-reference-images-or-both/191085)
- [FETCHED] OpenAI's cookbook formalises the same idea as a two-step "character anchor" workflow: (1) generate an anchor image that locks appearance, proportions, outfit and tone on a plain background; (2) feed the anchor back through the edit endpoint with a "Character Consistency" block and "Do not redesign the character". It also says to "repeat the preserve list on each iteration to reduce drift". — [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] A community "product reference sheet" prompt uses the phrase "The entire sheet must function as a visual continuity bible for AI image/video production", showing the same asset-lock approach applied to props/products. — [GitHub: YouMind-OpenLab/awesome-nano-banana-pro-prompts, No. 31](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts)
- [SEARCH-SUMMARY] LoRA option: BFL's FLUX.2 [klein] training docs give 20-40 images as the optimal dataset range (style example) and "Character LoRAs (10-15 images): 800-1200 steps" (the latter line from a secondary copy); use 1024px+ images, mix close-ups and full scenes. — [BFL docs](https://docs.bfl.ai/flux_2/flux2_klein_training), [BFL example](https://docs.bfl.ai/flux_2/flux2_klein_training_example)
- [SEARCH-SUMMARY] Ostris AI Toolkit guide: FLUX.2 "already does multi-reference character editing without LoRA, so you usually train a LoRA when you want to avoid uploading references repeatedly." — [RunComfy AI Toolkit guide](https://www.runcomfy.com/trainer/ai-toolkit/flux-2-dev-lora-training)
- [SEARCH-SUMMARY] A Floyo workflow uses Qwen Image Edit 2511 to generate a 60-image character dataset from one image/sheet (i.e. the sheet becomes LoRA training data); training on video clips takes "many hours or even days" versus 1-2 hours for images. — [floyo.ai](https://floyo.ai/de/use-cases/lora-training/wan)

### Inferences
- Synthesised pipeline for 50+ shots (my assembly of the sources above, not one source's published workflow):
  1. Write a text "bible" per character (fixed descriptors: age, face, hair, wardrobe with materials, signature prop) and reuse it verbatim in every prompt.
  2. Generate one hero portrait, then a turnaround sheet (front / 3/4 / side / back), a face close-up set and an expression sheet from it. Treat the front view as master.
  3. Do the same for wardrobe changes, key props and each location (empty "plate" plus reverse angle).
  4. Lock a look reference (one graded still, or a style code) and a fixed style sentence (camera, lens, stock, grade).
  5. For each shot, generate the keyframe in an image model from: character ref(s) + location plate + look ref + shot description. Generate several variants, pick one.
  6. Animate the chosen keyframe with image-to-video (first frame, or first+last frame); add video-side references (Veo ingredients, Kling Elements, etc.) only as reinforcement.
  7. Upscale/finish last.
- Always re-reference the original master sheet, not the previous shot's output, to avoid compounding drift. This is implied by OpenAI's "re-specify critical details if they start to drift" and Higgsfield's "change one thing at a time", but no source I read states it as a tested rule.
- A LoRA is worth it mainly for open-weight pipelines (FLUX.2, Wan, Qwen) or when the same character must appear in hundreds of images without attaching references; for closed models the reference-sheet route is the default.

### Gaps
- No first-hand, named professional case study (e.g. a specific studio's 50+ shot workflow with failure rates) was reachable. The Curious Refuge items are search summaries of their blog.
- No independent benchmark comparing sheet-only vs. LoRA vs. video-side references over a long sequence was found; the HF thread shows the question is still open.
- Reddit (r/aivideo, r/midjourney, r/StableDiffusion) could not be searched/fetched in this session.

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

- [SEARCH-SUMMARY] A second, simpler variant ("3×3 cinematic storyboard contact sheet from one input image", YouMind prompt id 724) structures the grid by rows: row 1 establishing/extreme long shot with the subject small in a vast environment, middle rows medium and close-up framings, bottom row macro details / low angle / high angle; requires the same person/object, clothing and lighting in all 9 panels and bans text, symbols, signage, watermarks and numbers. I could not fetch the exact text. — [youmind.com prompt 724](https://youmind.com/prompts/33-cinematic-storyboard-contact-sheet-from-one-input-image-724)
- [SEARCH-SUMMARY] Extracting a frame: ComfyUI's official "3x3 Contact Sheet" workflow lets you pick a frame from the grid and "recreate it as a standalone high-quality image while maintaining character and outfit consistency" (a Select Image group targets one cell for re-generation). — [comfy.org workflow](https://comfy.org/workflows/6c3fa01b5d73-6c3fa01b5d73/)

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

- [SEARCH-SUMMARY] Other turnaround prompt collections exist that I could not open: pixelsham (full-body turnaround front / 3/4 / side / back + expression sheet, dated April 18, 2026), note.com/ai_manga2077 (short "front, side, back views, standing pose, white background" prompts for Nano Banana Pro), designhero ("8 Ultimate Character Sheet Prompts"). — [pixelsham](https://www.pixelsham.com/2026/04/18/creating-a-character-sheet-for-ai-videos-using-nano-banana/), [note.com](https://note.com/ai_manga2077/n/n304f6e260f0c?hl=en), [designhero](https://blog.designhero.tv/character-sheet/)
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
- [FETCHED] Community wardrobe swap prompt (original Nano Banana; person = input image, garment = reference image): — [GitHub: PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images)

```
Replace the person's clothing in the input image with the target clothing shown in the reference image. Keep the person's pose, facial expression, background, and overall realism unchanged.
```
  (The source line continues after "unchanged." with further realism instructions that I did not capture in full; treat the above as the opening two sentences only.)
- [FETCHED] Google: for conversational edits "Be explicit about what to keep the same"; use positive framing ("empty street" rather than "no cars"). — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [SEARCH-SUMMARY] FLUX.2 / Kontext preserve phrasing: "Same character from reference images" followed by a "maintaining exact facial features" clause for locked traits (Together AI examples); BFL recommends describing the character in detail and repeating those details in every panel prompt. — [Together AI](https://www.together.ai/blog/flux-2-multi-reference-image-generation-now-available-on-together-ai), [BFL FLUX.2 prompting guide](https://docs.bfl.ml/guides/prompting_guide_flux2)

### Inferences
- The grid technique works as a consistency device because all panels are generated in one pass and therefore share identity, wardrobe, light and grade; the cost is low per-panel resolution, which is why every workflow adds a "regenerate / upscale the chosen cell" step.
- A practical frame-extraction step (not found verbatim in any source I could read): crop the cell, attach it together with the master character sheet, and prompt for the same shot at full resolution using the per-keyframe text breakdown the underwoodxie prompt produces. This is my reconstruction from step 5.5 of that prompt and the ComfyUI workflow description.
- The Gertywood four-image prompt generalises into a per-shot template: `[shot type + framing] of the [character] in image 1 ... [second character] from image 2 ... The setting is [same / a different angle of / the reverse angle of] image 3. Use image 4 as the influence for the color grade, lighting, style, and film stock type.`
- For location consistency, sources only show the "a different angle of image N" pattern; a dedicated empty-plate + reverse-angle workflow is a logical extension but I found no verbatim tested prompt for it.

### Gaps
- No fetched verbatim prompt for: a photoreal human turnaround sheet; an explicit "extract panel N from this grid and upscale it" instruction; location "plate" / establishing / reverse-angle sets; changing camera angle of an existing frame. Collections that likely contain them (youmind.com prompt 724, pixelsham, note.com, Google's blog.google tips post, dev.to Nano Banana Pro guide) were unreachable.
- "Evidence they work" is limited to sample images next to each prompt in the repos and star counts (YouMind NB Pro repo 13.9k, ZeroLu 10.4k per GitHub search). No source reports success rates.
- Google's own dev.to "Nano Banana Pro prompting guide" (identity locking, "up to 14 reference images (6 with high fidelity)") is known only via search summary. — [dev.to/googleai](https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n)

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
- [SEARCH-SUMMARY] Midjourney `--sref` "captures the look of an image, such as colors, medium, textures and lighting, and does not copy objects or people"; it is supported on V8.2 (with `--sw`). — [reapi.ai](https://reapi.ai/blog/midjourney-v8-2-features), [ud.hk](https://www.ud.hk/en/blogs/insight/article/midjourney-consistent-look-2026-08-07)

### Inferences
- A "style bible" in practice = (a) one fixed sentence appended to every prompt (format, lens family, stock/grain, grade, light quality) and/or (b) one graded still attached as the look reference in every keyframe generation, or an `--sref` code in Midjourney.
- Notice a tension between the two official sources: OpenAI's identity-insert example says "Avoid cinematic lighting, dramatic color grading" to keep likeness believable, while cinematic work wants a grade. Reasonable reading: generate identity-faithful, fairly neutral keyframes and impose the grade through a look reference or in post, rather than through heavy style adjectives.
- Camera *body* names (ARRI, RED) are widely used by creators, but neither official guide I read lists them; Google's guide only demonstrates consumer hardware (GoPro, Fujifilm, disposable). Lens, aperture, stock/grain, light direction and material specificity are the terms with official backing.

### Gaps
- No controlled test was found showing which specific tokens (camera body vs. lens vs. film stock) change output most on the current models.
- Midjourney-specific realism parameters for V8.2 (`--raw`, `--style`, stylize ranges) could not be verified; the docs and the one detailed guide were unreachable.

---

## Q4. How many references does each tool accept? Failure modes and fixes

### Takeaway
Limits differ by model, variant and hosting surface, and sources frequently conflict; the table below gives the best-supported figure with its source. The main Midjourney change is that Omni Reference (`--oref`) and `--cref` are not native to V8.x; subject references there go through the Edit Model (up to 4 images) while `--sref` still works.

### Cited Findings

| Tool (as of late 2026) | Reference capacity | Status | Source |
|---|---|---|---|
| Nano Banana 2 / Nano Banana Pro | "up to 14 reference object images in a single prompt" | [FETCHED] | [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) |
| Nano Banana Pro (Gemini app etc.) | "6 to 14 (input number varies by surface)"; "up to 14 (6 with high fidelity)"; up to 5 consistent characters per image | [SEARCH-SUMMARY] | [blog.google](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/), [dev.to/googleai](https://dev.to/googleai/nano-banana-pro-prompting-guide-strategies-1h9n), [Curious Refuge](https://curiousrefuge.com/blog/nano-banana-2-ai-image-generator-review) |
| Midjourney V7 Omni Reference | 1 image only; `--ow` 0-1000, default 100; higher (e.g. `--ow 400`) to preserve a face or clothing; not compatible with Vary Region, Pan, Zoom Out | [SEARCH-SUMMARY] | [Midjourney docs](https://docs.midjourney.com/hc/en-us/articles/36285124473997), [Midjourney updates](https://updates.midjourney.com/omni-reference-oref/) |
| Midjourney V8.1 / V8.2 | `--oref` not native (older chart: "Uses V7", i.e. the job runs in V7; newer report: "unsupported"); `--cref` unsupported; Edit Model takes up to 4 reference images; `--sref`/`--sw` supported | [SEARCH-SUMMARY], sources conflict on wording | [reapi.ai](https://reapi.ai/blog/midjourney-v8-2-features), [clipdance.ai](https://clipdance.ai/blog/midjourney-v8-character-consistency), [Midjourney Edit Model docs](https://docs.midjourney.com/docs/character-reference) |
| FLUX.2 | [pro]: 8, [flex]: 10, [dev]: ~6; at 1MP output up to 8 refs, at 2MP up to 7 | [SEARCH-SUMMARY] of BFL guide | [BFL prompting guide](https://docs.bfl.ml/guides/prompting_guide_flux2) |
| FLUX.1 Kontext (older) | single reference image | [SEARCH-SUMMARY] | [promptus.ai](https://www.promptus.ai/blog/flux-context-guide-multi-image-ai-generation) |
| Seedream 5.0 Pro | up to 10 | [SEARCH-SUMMARY] | [Runway help](https://help.runwayml.com/hc/en-us/articles/53253654113299-Creating-with-Seedream-5-0-Pro), [Scenario](https://www.scenario.com/blog/seedream-5-pro-ai-image-generator-text-design-scenario) |
| Seedream 5.0 Lite | up to 14; on WaveSpeed refs + outputs must total 15 or fewer | [SEARCH-SUMMARY] | [Novita](https://blogs.novita.ai/seedream-5-0-lite-on-novita-ai-character-consistency-for-production/), [WaveSpeed docs](https://wavespeed.ai/docs/docs-api/bytedance/bytedance-seedream-v5.0-lite-edit-sequential) |
| GPT Image (1.5 guide) | multiple input images via edit endpoint, indexed in the prompt; `input_fidelity="high"` for likeness. No numeric cap stated in the guide | [FETCHED] | [OpenAI Cookbook](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb) |
| Veo 3.1 Ingredients to Video | up to 3 reference images (Gemini API docs as cited); one source claims 4 after a January 2026 update | [SEARCH-SUMMARY], conflict | [vibit.ai](https://www.vibit.ai/blog/veo-image-to-video-reference-images), [superprompt.com](https://superprompt.com/blog/google-veo-3-1-update-4k-vertical-video-ingredients) |
| Runway | Gen-4 image References: up to 3 images; Gen-4.5 video: text/image-to-video with 0-1 reference; a later Runway image model said to take up to 10 | [SEARCH-SUMMARY], conflict | [oakgen.ai](https://oakgen.ai/blog/runway-gen-4-review), [cinevva](https://app.cinevva.com/guides/long-reference-video-models) |
| Kling 3.0 Elements | up to 3 Elements per clip (another source: 4), each built from 2-4 images or a video; Kling O3 on Runway API: 0-7 reference images | [SEARCH-SUMMARY], conflict | [cinevva](https://app.cinevva.com/guides/long-reference-video-models), [designerbox.ai](https://designerbox.ai/blog/ai-character-reference-image/) |
| Sora 2 characters/cameos | reusable characters are non-human subjects, up to 2 per video; human-likeness uploads blocked by default; API reportedly removed Sept 24, 2026 | [SEARCH-SUMMARY], single secondary source | [kursvideoai.pl](https://kursvideoai.pl/en/blog/sora-vs-veo-vs-runway-vs-kling/) |
| Ideogram Character | not researched | no data | n/a |

Failure modes and fixes:
- [FETCHED] Drift over repeated edits: "repeat the preserve list on each iteration to reduce drift"; "re-specify critical details if they start to drift"; make "small, single-change follow-ups". — [OpenAI Cookbook §2](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Likeness loss in big scene changes: use higher input fidelity (`input_fidelity="high"`) and "lock what must not change about the subject". — [OpenAI Cookbook §5.8](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)
- [FETCHED] Wardrobe/prop/environment changes between shots: state as a hard rule "same subjects, same wardrobe/appearance, same environment, same time-of-day and lighting style. Only action, expression, blocking, framing, angle, and camera movement may change", and list 3-6 "Visual Anchors" (palette, signature prop, key light source, weather, grain). — [ZeroLu repo §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro)
- [SEARCH-SUMMARY] Too many or overlapping references: Veo ingredients work best when "complementary rather than redundant"; overlapping references (two character images) "can confuse the model". Higgsfield: start with 1-2 and change either the prompt or the reference, never both. — [atlascloud.ai](https://www.atlascloud.ai/blog/tips/how-to-use-veo-3-1-ingredients-to-video-transforming-static-photos-into-cinematic-ai-clips), [Higgsfield help](https://higgsfield.ai/creator-hub/help-center/ai-models/how-do-i-use-nano-banana-pro)
- [SEARCH-SUMMARY] Small faces in wide shots distort ("crowd soup"); multi-character scenes are the weakest case. — [Curious Refuge](https://curiousrefuge.com/blog/11-nano-banana-2-tests)
- [SEARCH-SUMMARY] Sheet views disagree (belt on front, missing on side): treat the front view as master. — [nanoprompts.org](https://nanoprompts.org/lab/2025/game-character-sheet-design)
- [SEARCH-SUMMARY] Reference order (community tip, FLUX.2): primary character reference as image 1, others in descending priority. — [selfielabstudio.com](https://selfielabstudio.com/blog/flux-2-multi-ref-character-consistency-guide-20260329)
- [SEARCH-SUMMARY] Seedream: avoid reference images with heavy filters, which confuse style interpretation. — [CapCut](https://www.capcut.com/resource/seedream-reference-images-for-consistent-characters)
- [SEARCH-SUMMARY] Plastic/waxy skin originates in over-smooth generation; an upscaler "can't invent pore-level texture that was never generated". — [invideo FAQ](https://invideo.io/faq/how-do-you-fix-plasticky-or-waxy-looking-skin-in-ai/)
- [FETCHED] Prompt-side fix for plastic skin: ask for "real skin texture, worn materials, and everyday detail. No glamorization, no heavy retouching." — [OpenAI Cookbook §4.3](https://github.com/openai/openai-cookbook/blob/main/examples/multimodal/image-gen-1.5-prompting_guide.ipynb)

### Inferences
- Because the per-surface limits conflict so often, the manual should tell readers to confirm the cap inside the tool they use and to budget references by role (identity / wardrobe / location / look) rather than filling every slot.
- For Midjourney users in December 2026 the practical split is: look via `--sref` in V8.2; subject via Edit Model references (up to 4) in V8.x, or drop to V7 for `--oref`. This needs confirmation on Midjourney's compatibility chart.
- With Veo limited to about 3 ingredients and Kling to about 3 Elements, video-side references cannot carry character + wardrobe + location + look for multi-character scenes; that is why the image keyframe step does the heavy lifting.

### Gaps
- No vendor documentation page for Midjourney, BFL, ByteDance, Runway, Kling, Veo or Sora could be opened; every limit except Google's "14" and OpenAI's parameters is second-hand.
- Ideogram Character and GPT Image 2.x reference limits were not found.
- Current status of Sora (app characters/cameos vs. API removal) rests on one secondary source.

---

## Q5. Upscaling / restoring frames and video in the pipeline

### Takeaway
Sources agree on the tools (Topaz for video, Magnific for stills and now video, plus regenerating the selected frame at 4K in the image model itself) but disagree on order and on which Topaz model suits AI footage. Nearly all reachable material is vendor content; no independent comparison was found.

### Cited Findings
- [FETCHED] Native resolution first: Nano Banana 2 outputs up to 4K (0.5K/1K/2K/4K) and Nano Banana Pro 1K/2K/4K, so a chosen grid cell can be regenerated at 4K in-model instead of using an external upscaler. — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [FETCHED] The contact-sheet prompt builds this in: it outputs a text breakdown per keyframe "so the user can regenerate any single frame at higher quality". — [ZeroLu repo §2.16](https://github.com/ZeroLu/awesome-nanobanana-pro)
- [SEARCH-SUMMARY] ComfyUI's 3x3 Contact Sheet workflow re-creates the selected frame as a standalone high-quality image while keeping character and outfit. — [comfy.org](https://comfy.org/workflows/6c3fa01b5d73-6c3fa01b5d73/)
- [SEARCH-SUMMARY] Order conflict: invideo's FAQs say upscale first, before grade or grain; a HackerNoon guide says upscaling first is "the most common mistake" because it enlarges every flaw, so clean the clip first. — [invideo FAQ](https://invideo.io/faq/what-is-the-correct-post-production-order-for-ai/); contradicted by [HackerNoon](https://hackernoon.com/how-to-upscale-ai-generated-video-without-making-the-artifacts-worse)
- [SEARCH-SUMMARY] Topaz model choice conflicts: one page recommends Astra (Starlight 2.5 as default sub-model) for modern AI video, another Proteus for full-body AI shots; several warn that Iris over-sharpens synthetic skin and that high denoise produces waxy skin. — [invideo FAQ: Astra](https://invideo.io/faq/topaz-astra-vs-other-ai-upscalers-for-ai-generated-video/), [invideo FAQ: models](https://invideo.io/faq/which-topaz-video-ai-model-works-best-for-upscaling-ai/)
- [SEARCH-SUMMARY] Finishing pass: light blur, then fine grain, then grade; "if you blur after graining, you smear the grain and end up back at plastic." — [invideo FAQ](https://invideo.io/faq/how-do-you-fix-plasticky-or-waxy-looking-skin-in-ai/)
- [SEARCH-SUMMARY] Magnific: has an image "AI Skin Enhancer" guide for plastic skin and a video upscaler (720p to 2K per a third-party blog); a claim that Magnific skin reads more organic than Topaz has no independent test. Freepik is reported as rebranded to Magnific ("Freepik is now Magnific" page title). — [Magnific blog](https://www.magnific.com/blog/how-to-fix-plastic-skin-ai-skin-enhancer/), [mindstudio.ai](https://www.mindstudio.ai/blog/magnific-video-upscaler-720p-to-2k), [magnific.com/seedream-5](https://www.magnific.com/seedream-5)
- [SEARCH-SUMMARY] A 2026 roundup: "no single AI video upscaler wins every job in 2026"; generic upscalers are where plastic-skin artifacts come from. — [invideo blog](https://invideo.io/blog/ai-video-upscalers/)

### Inferences
- Lowest-risk order for stills: pick frame, regenerate at native 2K/4K in the image model with the character sheet attached, and only use Magnific-type "creative" upscalers at low strength, because they re-imagine detail and can change the face. (The identity-drift risk of creative upscalers is my inference; no fetched source states it.)
- For video, test both orders (clean then upscale vs. upscale then finish) on one shot before committing a series to either, since sources disagree.
- Film grain added in the finishing pass also helps hide shot-to-shot texture differences, which supports look consistency.

### Gaps
- Could not reach Topaz or Magnific documentation; current product names/versions (Topaz Astra, Starlight 2.5, Magnific video upscaler) are unverified.
- No independent benchmark of Topaz vs. Magnific vs. others on AI-generated footage was found; invideo's pages are one vendor's FAQ.
- No verbatim upscaler settings (e.g. Magnific creativity/HDR/resemblance values) were found in readable sources.
