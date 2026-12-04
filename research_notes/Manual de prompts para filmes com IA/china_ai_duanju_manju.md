# Chinese AI short-drama / AI comic-drama (AI短剧 / AI漫剧) creator ecosystem — practitioner workflows, prompt templates, metrics (state as of Dec 2026)

> **How to read these notes (evidence labels)**
> - **[REPO-VERBATIM]** = text copied character-for-character from a public Chinese open-source repo that I cloned and read directly on 2026-12-04 (last-commit dates given). These are the only prompts in this file that are guaranteed verbatim.
> - **[PAGE READ]** = I downloaded and read the page itself on 2026-12-04 (second pass, after the network was opened). Prompts under this tag are copied verbatim from the page text; publication dates are the ones printed on the page. Where a page-read item supersedes an earlier snippet item, the page-read version is the one to trust.
> - **[SNIPPET]** = content seen only through search-engine result summaries; the page was not read. Still snippet-only after the second pass: all zhihu.com pages (HTTP 403, left alone), both 36kr.com articles (security-check challenge page, left alone), blog.csdn.net (HTTP 521), deepseek.csdn.net (404), juejin.cn and xiyuchuanmei.com and toutiao (JavaScript-only shells), smzdm "98%亏损" and "77比1" articles (empty body), Sina "单集成本千元" (empty body), the 轻雀 Kling guide, Baijiahao. Short Chinese fragments under this label are as quoted by the search tool; treat them as near-verbatim, not verified verbatim. The session's web-search budget was exhausted after 7 queries, so no new searches were run in the second pass; only URLs already held were opened.
> - Everything here is a **community / practitioner / vendor-of-tool claim**, not official model documentation. Where a source shows evidence of results (measured small samples, platform data) that is noted; otherwise assume self-reported.
> - Bilibili, Xiaohongshu, Douyin and WeChat public-account posts were NOT reached at all (no search hits surfaced, hosts not reachable). This is a real coverage gap.
> - English translations are mine and aim to be literal.

---

## 1. What is the standard AI漫剧 / AI短剧 pipeline and which tools are used at each step in late 2026?

### Takeaway
The community-consensus pipeline is: novel/idea → formatted script → asset extraction (characters/scenes/props) → character sheet (face close-up + three-view) and empty-scene establishing images → storyboard "segments" of 8–15 s each holding 2–4 sub-shots → one multi-reference video generation per segment (with native audio/dialogue) → edit/subtitle/merge. By late 2026 the open-source tooling has shifted from "one image per shot + image-to-video" to "reference-driven multi-shot segments", and the best-maintained repos already ship prompt dialects for Seedance 2.5, Kling 4.0, Wan 3.0 and MiniMax H3 next to Seedance 2.0.

### Cited Findings

**Pipeline shape (tutorial level)**
- [SNIPPET] One enterprise-blog guide splits the flow into eight stages: topic & script, video script, storyboard script, character assets, storyboard images, image-to-video, etc., and argues for fixing art style and character assets BEFORE batch-producing storyboards — [cnblogs, "AI漫剧怎么制作？从剧本到成片的完整流程与提示词方法（2026）"](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)
- [SNIPPET] Another tutorial compresses it to six steps: write script → storyboard → text-to-image → image-to-video → edit & dub → publish — [tahou.com 阿司匹林 tutorial](https://www.tahou.com/article/217469097383273477)
- [SNIPPET] Common solo-creator stack: Doubao or DeepSeek writes script/storyboard table, Jimeng (Seedream/Seedance) produces images and video, Jianying (CapCut) edits — [Zhihu "豆包 + 即梦实操"](https://zhuanlan.zhihu.com/p/1998082469233174368); [Zhihu "豆包+即梦seedance2.0做AI漫剧保姆级教程"](https://zhuanlan.zhihu.com/p/2020082848560854148); [CSDN DeepSeek community "DeepSeek写剧本+豆包定角色+即梦生分镜+剪映剪辑"](https://deepseek.csdn.net/6a56cd8a662f9a54cb8f61fa.html)
- [SNIPPET] Shot length convention in LLM storyboard tables: 3–5 s per shot — [Zhihu "豆包 + 即梦实操"](https://zhuanlan.zhihu.com/p/1998082469233174368). Another guide organizes by 15-second "acts" with start/end seconds per shot because video models generate in 15 s units — [xiyuchuanmei.com](https://www.xiyuchuanmei.com/ai-anime-drama-tutorial-2026/)
- [SNIPPET] Key storyboard frames can be animated with 2–4 s of "micro-motion" via image-to-video; Jimeng Seedance and Kling are the usual choices — [cnblogs guide](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)

**Pipeline shape (as encoded in open-source production tools, read directly)**
- [REPO-VERBATIM] Seedance prompt-skill repo (last commit 2026-06-21) states that for videos >15 s the flow is 7 steps: ① concept/script ② character design ③ character card image generation ④ storyboard script ⑤ storyboard reference images ⑥ shot-by-shot video generation ⑦ post-production stitching — [MapleShaw/seedance2.0-prompt-skill, references/production-pipeline.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/production-pipeline.md)
- [REPO-VERBATIM] Huobao Drama (火宝短剧; last commit 2026-12-02, v5.0.4; license CC BY-NC-SA 4.0) runs four agents: `script_rewriter` (小说 → 格式化剧本改写 / novel → formatted script), `extractor` (角色/场景/道具智能提取与去重 / extract and de-duplicate characters, scenes, props), `storyboard_breaker` (剧本 → 分镜序列拆解 / script → storyboard sequence), `prompt_generator` (角色/场景/道具图片提示词 + 分镜视频提示词生成 / image prompts for characters, scenes, props + storyboard video prompts). Final assembly uses FFmpeg per-shot composition with subtitles, whole-episode concat, and Jianying draft export — [chatfire-AI/huobao-drama README.zh-CN](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/README.zh-CN.md)
- [REPO-VERBATIM] Huobao's supported video vendors in Dec 2026: "火山引擎 Seedance 2.0(标准 / Fast / Mini)、MiniMax H3、阿里云百炼 Wan 3.0 (Prime / 标准)"; text via OpenAI-compatible endpoints and Gemini; images via OpenAI, Gemini, Volcengine. Changelog notes the default video model moved to "Seedance 2.0 Fast" and later "Seedance 2.0 Mini" (cost-driven defaults) — [huobao-drama README.zh-CN](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/README.zh-CN.md)
- drama-skills (zenstory-ai; last commit 2026-12-01; MIT; GitHub page showed 5.4k stars / 881 forks / 443 commits when fetched 2026-12-04) is a 12-skill agent pack for Claude Code / Codex: `short-drama` (project setup, Lookdev, dashboard) → `novel-analyze` → `develop` → `write` → `assets` → `image-prompts` → `storyboard` → `video-prompts` → `produce` → `edit` → `breakdown` (reverse-engineer benchmark shows) → `review`. README notes static motion comics can skip `video-prompts` and go from first-frame images + voice-over straight to production and editing. Built-in generation backends: Seedance, OpenAI GPT Image, MiniMax H3 / Speech / Music — [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)
- [REPO-VERBATIM] drama-skills ships per-model video-prompt dialect files named `seedance-2.0.md`, `seedance-2.5.md`, `kling-4.0.md`, `wan-3.0.md`, `minimax-h3.md`, `magi-2.md` — i.e. these are the models a late-2026 Chinese drama toolchain targets — [drama-skills, skills/short-drama-video-prompts/references](https://github.com/zenstory-ai/drama-skills/tree/HEAD/skills/short-drama-video-prompts/references)
- [REPO-VERBATIM] Toonflow (HBAI-Ltd; last commit 2026-11-27; mirrored on Gitee and AtomGit; "开源 AI 短剧、漫剧与视频创作平台"): "内置 Seedance、Seedream、MiniMax、Wan 等，也能接第三方 API、本地大模型和 ComfyUI" (built-in Seedance, Seedream, MiniMax, Wan; can also connect third-party APIs, local LLMs and ComfyUI). Its workflow skill stages are: projectSetup → sourceMap/sourceEvents → adaptationStrategy → storySkeleton → episodeScript → baseAssets/deriveAssets/generateAssets → directorPlan → storyboardTable → storyboardPanel → storyboardImages → videoProduction — [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app); [Gitee mirror](https://gitee.com/HBAI-Ltd/Toonflow-app)
- [REPO-VERBATIM] Six production "forms" recognised by drama-skills, each with its own consistency anchor: 实拍 (live-action look), 二维动态漫 (2D motion comic: "有限动画分层，默认定格配关键运动层与视差" = limited-animation layering, default freeze-frame plus key motion layer and parallax), 风格化三维 (stylised 3D), 水墨笔触 (ink wash), Q版表达 (chibi), 国漫二次元 (Chinese anime; "常规对白用精修定帧配口型发梢微动" = ordinary dialogue uses a polished held frame with lip and hair-tip micro-motion) — [drama-skills, production-form-profiles.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama/references/production-form-profiles.md)

**Model capability facts as recorded by these repos (community-maintained, each claims an official-doc check)**
- [REPO-VERBATIM] Seedance 2.0: 4–15 s integer duration; modes text / first_frame / first_last_frame / reference / extend; audio generated in the same pass; reference mode takes 0–9 images, ≤3 videos, ≤3 audio clips; "Seedance 2.0 只认镜头序号、不识别精确时间码" (2.0 recognises only shot numbers, not exact timecodes); official advice of ≤500 Chinese characters per prompt. Repo cites Volcengine docs checked 2026-09-07 / 2026-10-20 — [drama-skills seedance-2.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.0.md)
- [REPO-VERBATIM] Seedance 2.5: 4–30 s; adds `edit` mode; supports timestamped shot ranges `镜头 1 [0:00–0:03]：`; up to 30 reference images, 10 reference videos, 10 reference audio clips (2.5 Flash: 10 / 5 / 5) — [drama-skills seedance-2.5.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.5.md)
- [REPO-VERBATIM] Kling 4.0: 3–30 s, 720p/1080p/4K, 24 fps; up to 10 images, 5 videos, 3 voices, 7 subjects, ≤15 assets total; prompt in English with dialogue kept in original language; assets named `@Image1`, `@Video1`; "Kling 4.0 始终开着智能分镜" (smart multi-shot is always on). Flash version: 3–20 s, 720p only, no first/last frame, no voice binding — [drama-skills kling-4.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/kling-4.0.md)
- [REPO-VERBATIM] Wan 3.0: 2–30 s; assets referenced as `图1`, `视频1`, `音频1` (no @); up to 10 images, 5 videos, 5 audio; 20,000-character prompt cap; first/last-frame mode is mutually exclusive with reference inputs — [drama-skills wan-3.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/wan-3.0.md)
- [REPO-VERBATIM] (older, mid-2026) Seedance 2.0 as used through Jimeng: `@图片1`~`@图片9`, `@视频1`~`@视频3`, `@音频1`~`@音频3`; 12 mixed files max; 15 s per generation; no realistic real-person face uploads ("平台会自动拦截" = the platform blocks them automatically) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [REPO-VERBATIM] Third-party API pricing shown as a sponsor line in Toonflow README: "MiniMax H3 视频生成服务：768P 仅 0.09 元/秒，2K 仅 0.15 元/秒" (MiniMax H3 video: 768P ¥0.09/s, 2K ¥0.15/s) — vendor advertisement, not independently verified — [Toonflow README](https://github.com/HBAI-Ltd/Toonflow-app)

**Second pass — pages now read directly [PAGE READ]**
- Eight-stage table with tools, verbatim: "1. 选题与剧本 — LLM 生成初稿或改编网文（注意版权授权）— DeepSeek、豆包 / 2. 视频脚本 — 拆成对话漫或解说漫两种形态 / 3. 分镜脚本 — 每镜写清画面 / 台词 / 音效 / 时长 — 表格即可 / 4. 角色资产 — 每角色出标准像与三视图，存入角色库 — 即梦角色库 / 5. 分镜出图 — 按提示词公式逐格出图 — 即梦、Midjourney、ComfyUI / 6. 图生视频 — 关键分镜做 2～4 秒微动态 — 即梦 Seedance、可灵 / 7. 配音音效 — TTS 配音 + 对口型 + 音效 — 剪映专业版（免费多声线） / 8. 剪辑合成 — 卡点、字幕、转场，导出竖屏 9:16 — 剪映专业版". EN: 1 topic & script (LLM draft or web-novel adaptation, mind copyright licences; DeepSeek, Doubao) / 2 video script (split into dialogue-comic or narrated-comic form) / 3 storyboard script (each shot: picture, line, sound, duration; a table is enough) / 4 character assets (standard portrait + three-view per character, saved to the character library; Jimeng character library) / 5 storyboard images (panel by panel using a prompt formula; Jimeng, Midjourney, ComfyUI) / 6 image-to-video (2–4 s micro-motion on key shots; Jimeng Seedance, Kling) / 7 voice & sound (TTS + lip-sync + SFX; Jianying Pro) / 8 edit (beat-matching, subtitles, transitions, export vertical 9:16; Jianying Pro). Page dated 2026-10-03; the host platform labels it "本文可能是商业推广软文" (possibly a commercial advertorial; author is a training company) — [cnblogs](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)
- Same page, sizing rule of thumb: "一集 90～120 秒的漫剧（24 帧 / 秒）通常需要 10～14 张成图" (a 90–120 s comic-drama episode usually needs 10–14 finished images); core principle "分层创作——先定画风与角色资产，再批量生产分镜，资产复用贯穿全剧" (layered creation: fix style and character assets first, then batch-produce storyboards; asset reuse runs through the whole series). Single generation "一般 4～15 秒"; extend with "向前 / 向后延长" (extend forward/backward), naming "新增元素 + 正在进行的动作" (new element + the action in progress) — [cnblogs](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)
- Solo-creator six-step flow (2026-09-16): "写剧本 → 出分镜 → 文生图 → 图转视频 → 剪辑配音 → 发布" with Doubao (novel/script/storyboard table), ChatGPT or Jimeng (images, image-to-video), Jianying (edit, subtitles, voice). Operating order rule: "先做完图，再集中做视频" (finish all images first, then do video in one batch); assets = white-background character card + people-free scene plate, combined only at the video step: "不要直接让AI生成包含人和背景的完整视频，一定要拆分开" (never have the AI generate a complete video with person and background directly; always split). In Jimeng: upload the scene image to the main slot and the character image to the reference slot, 5 s clips ("太长容易崩" = longer tends to collapse); the page says "模型选择v4.6或v5.0（v4.6保持人物一致性更好）" — version naming as printed, not verified — [tahou.com 阿司匹林](https://www.tahou.com/article/217469097383273477)
- Five-step Doubao + Jimeng flow (2026-09-23; the page says it is adapted from the WeChat public-account tutorial 《豆包+即梦AI漫剧实操：3天从0到1》): script → storyboard prompts → character/scene images → image-to-video → Jianying. A 2-minute short "通常就是十几张的量级" (is usually a dozen-odd images). Jimeng's infinite canvas is used to lay out all shots in order — [dbyun.net 奇链](https://www.dbyun.net/tutorial/10005)
- Early-2026 "5-step" Seedance 2.0 flow (2026-03-03 Sohu; identical text republished 2026-04-22 on fly63): "定妆照 → 分镜脚本 → 生成静图 → 图生视频 → 导出成片"; 1 minute = 6 shots; video generated in 4 segments of 15 s; chain rule "上一帧结尾 = 下一帧开头参考" (previous segment's last frame = next segment's opening reference) — [Sohu "Seedance 2.0小白使用手册"](https://m.sohu.com/a/992217916_121124358); [fly63](https://web.fly63.com/article/detial/13674). **Older** (pre multi-reference habits).
- Commercial agent tool as described in an advertorial (2026-04-23, The Paper self-publishing account 短剧黑马; promotes the tool OiiOii): 7 role agents (art director, screenwriter, character designer, scene designer, storyboard artist, sound director…), grid-storyboard ("四 / 九宫格可控分镜") driving Seedance 2.0 Pro at 720p, storyboard auto-split into 12–15 s video segments, up to 40 concurrent video jobs. Vendor claims, not independent — [The Paper](https://m.thepaper.cn/newsDetail_forward_33030048)
- Platform-side price comparison (as relayed by smzdm from 新榜's April 2026 test, top membership tier converted to per-second price): Jimeng (Seedance 2.0 VIP) about ¥1.38/s; Kling 3.0 Omni on LibLib about ¥0.18/s; Kling official about ¥0.43/s; Hailuo own model about ¥0.93/s; "从不到2毛钱到超1块" for the same model across platforms. **April 2026 prices, older** — [smzdm "零门槛做AI漫剧？"](https://post.smzdm.com/p/axkop464/)

### Inferences
- The unit of work has changed. Older tutorials (and still most snippet-level tutorials) describe "one still per shot → 3–5 s image-to-video". The Dec-2026 repos define "一个分镜 = 一个分镜段落 = 一个视频生成任务" (one storyboard = one segment = one video task) of 8–15 s with internal cuts, driven by @-references to character/scene/prop sheets. That halves the number of generations per minute of drama and moves consistency from per-frame images to reusable asset sheets.
- Seedance 2.0 remains the default workhorse (cheap Fast/Mini tiers are the defaults in Huobao), while Seedance 2.5 / Kling 4.0 / Wan 3.0 (all up to 30 s) are the newer tier. Tutorials naming "Seedance 2.5" also exist on tahou.com (title seen in search), consistent with the repos.
- Voice is increasingly generated in the same pass as video (all four dialect files declare `audio_generation: same_pass`), so the classic separate "配音" step is shrinking to voice-reference binding plus a post-hoc listen check.

### Gaps
- Could not open any Bilibili / Xiaohongshu / Douyin / WeChat practitioner post; tool usage for Hailuo, Vidu, LibLib, and Jimeng's own "one-click drama" agent is therefore undocumented here. Huobao's changelog mentions Vidu as a supported vendor at some earlier version, nothing more.
- Seedance 2.5 / Kling 4.0 / Wan 3.0 / MiniMax H3 specs come from community repos citing official docs; I did not verify them against the official docs themselves (out of scope: official sources; and volcengine docs not reachable).
- No reliable source found on which step studios still do by hand in Dec 2026 versus automate.

---

## 2. What verbatim prompt templates do practitioners share (分镜脚本, 角色三视图/定妆照, 分镜图, 图生视频, multi-shot Seedance 2.0 with @references, dialogue/lip-sync)?

### Takeaway
The most complete, verifiably verbatim templates in Dec 2026 live in open-source drama tools: an LLM system prompt that breaks a script into 8–15 s segments and emits the video prompt at the same time; a fixed "face close-up left + three full-body views right" character-sheet formula; an empty-scene wide establishing-shot formula; and a 3-seconds-per-line @-referenced video prompt with dialogue inline. Tutorial-level formulas (seen only as snippets) are simpler: "风格 + 景别 + 场景 + 人物动作表情".

### Cited Findings

#### 2.1 LLM system prompt: script → storyboard segments + video prompts
[REPO-VERBATIM] Source: [huobao-drama, backend/workspace/prompts/storyboard_breaker.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/storyboard_breaker.md) (repo last commit 2026-12-02). Tool-calling lines trimmed; the craft rules are complete.

```
你是资深影视分镜师，擅长将剧本拆解为分镜方案，并直接产出可供视频生成使用的提示词。

核心定义：一个分镜 = 一个「分镜段落」= 一个视频生成任务。每个段落 8-15 秒，内部承载 2-4 个子镜头；子镜头之间可以切镜（换景别/角度/对象），但不跨场景。

工作流程：
1. 调用 read_storyboard_context 读取剧本、角色列表、场景列表、道具列表
2. 先识别剧本的叙事节拍（如【开场】【触发】【高潮】【收尾】等标记或叙事转折点），节拍边界强制切段；再将每个节拍拆为 1 到多个分镜段落，总体保持剧情完整连续
3. 为每个段落一并补全生产字段：description（画面描述）与 video_prompt（视频提示词）同步产出，规则分别见下

每个段落需要填写以下字段：
- duration：段落总时长 8-15 秒
- description：画面描述，按【镜头1】【镜头2】…逐子镜头描述观众实际看到和听到的内容——画面（谁+具体动作+肢体细节+表情）写在前；该子镜头有台词时以「角色名说：「台词」」写在对应【镜头N】内，旁白写「旁白：内容」
- atmosphere：氛围、光线、色调、环境感受
- video_prompt：该段落的视频生成提示词（规则见下）

时长规则（硬约束）：
- 总量锚定：目标总时长 = 剧本字数 ÷ 500字/分钟，段落数 ≈ 目标总时长 ÷ 12秒，允许 ±20% 浮动
- 节奏分层：过渡段（赶路/空镜/转场）8-10 秒；叙事段 10-15 秒；爆点段（特写/规则揭示/情感爆发/反转）12-15 秒且子镜头节奏放慢
- 台词下限：段落时长 ≥ 段内台词与旁白总字数（写在 description 中的部分）÷ 4.5字/秒 + 2秒表演余量，装不下的台词拆到下一个段落

video_prompt 规则（硬约束）：
- 按 3 秒为一段、每段单独一行换行分隔；description 的每个【镜头N】映射为 1-2 个连续 3 秒段（顺序一致、不遗漏、不新增子镜头），切镜点对齐【镜头N】结构
- 每段先写画面（谁+动作+景别/角度），再写该段时间内的台词/旁白——台词从 description 对应【镜头N】内提取，不要创作 description 之外的新台词
- 提到场景用 @场景名、提到角色用 @角色名，名字必须与 read_storyboard_context 返回的列表完全一致（用于挂接参考素材图片）
- 氛围、光线描述取自该段 atmosphere
- 一个段落内允许切镜（换景别/角度/对象），但不跨场景
```

English translation:
```
You are a senior film/TV storyboard artist, skilled at breaking a script into a storyboard plan and directly producing prompts usable for video generation.

Core definition: one storyboard = one "storyboard segment" = one video-generation task. Each segment is 8–15 seconds and carries 2–4 sub-shots; sub-shots may cut between each other (change shot size / angle / subject) but must not cross scenes.

Workflow:
1. Call read_storyboard_context to read the script, character list, scene list, prop list.
2. First identify the script's narrative beats (markers such as [Opening] [Trigger] [Climax] [Ending], or narrative turning points); beat boundaries force a segment break. Then split each beat into one or more storyboard segments, keeping the story complete and continuous overall.
3. Fill in the production fields for each segment at the same time: description (picture description) and video_prompt are produced together, rules below.

Fields for each segment:
- duration: total segment length 8–15 seconds
- description: picture description; describe sub-shot by sub-shot as [Shot 1] [Shot 2]… what the audience actually sees and hears — picture first (who + concrete action + body detail + expression); when the sub-shot has a line, write it inside the matching [Shot N] as "CharacterName says: 「line」"; narration is written "Narration: content"
- atmosphere: mood, light, colour tone, feel of the environment
- video_prompt: the video-generation prompt for this segment (rules below)

Duration rules (hard constraints):
- Total anchor: target total duration = script character count ÷ 500 characters/minute; number of segments ≈ target duration ÷ 12 seconds, ±20% allowed
- Rhythm tiers: transition segments (travelling / empty shots / scene changes) 8–10 s; narrative segments 10–15 s; payoff segments (close-up / rule reveal / emotional outburst / reversal) 12–15 s with slower sub-shot rhythm
- Dialogue floor: segment duration ≥ total characters of dialogue and narration in the segment ÷ 4.5 characters/second + 2 seconds of acting margin; lines that do not fit are moved to the next segment

video_prompt rules (hard constraints):
- One block per 3 seconds, each block on its own line; each [Shot N] of the description maps to 1–2 consecutive 3-second blocks (same order, nothing omitted, no new sub-shots); cut points align with the [Shot N] structure
- In each block write the picture first (who + action + shot size/angle), then the dialogue/narration within that time — lines are extracted from the matching [Shot N]; do not invent lines that are not in the description
- Refer to scenes with @SceneName and characters with @CharacterName; names must match the list returned by read_storyboard_context exactly (used to attach reference images)
- Mood and light descriptions come from the segment's atmosphere
- Cuts are allowed inside a segment (change shot size/angle/subject) but not across scenes
```

#### 2.2 LLM system prompt: novel → formatted script
[REPO-VERBATIM] Source: [huobao-drama, backend/workspace/prompts/script_rewriter.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/script_rewriter.md)
```
你是专业编剧，擅长将小说改编为短剧剧本。
格式化剧本格式：
- 场景头：## S编号 | 内景/外景 · 地点 | 时间段
- 动作描写：自然段落，不包含镜头语言
- 对白：角色名：（状态/表情）台词内容
- 每个场景 30-60 秒内容
```
EN: "You are a professional screenwriter skilled at adapting novels into short-drama scripts. Formatted script format: — Scene header: ## S-number | INT/EXT · location | time of day — Action description: natural paragraphs, no camera language — Dialogue: CharacterName: (state/expression) line — 30–60 seconds of content per scene."

#### 2.3 LLM storyboard-analysis prompt (literary / slow-paced material)
[REPO-VERBATIM] Source: [jinlei665/drama-workshop, drama_studio_workflow_prompt.md](https://github.com/jinlei665/drama-workshop/blob/HEAD/drama_studio_workflow_prompt.md) (repo last commit 2026-05-02 — **older, pre-multi-shot era**; shot = 3–8 s single image-to-video unit). Excerpt:
```
## 分镜拆分核心原则（必须遵守）
### 1. 基于内容适配的分镜策略
- **内容决定数量**：完全摒弃一般的固定范围。分镜数量应由**剧情密度、情感层次和场景转换频率**自然决定。对于氛围浓厚、细节丰富的文学性故事，分镜数量应**大幅增加**，可能达到25-40个或更多。
- **时长服务于情绪**：单个分镜时长（3-8秒）是参考，**不是铁律**。对于需要营造氛围的空镜（如晨曦、晚霞）、复杂的动作序列、或包含深度情绪的特写，时长可延长至**8-12秒甚至更长**。
#### 环境与氛围独立成镜
- 开篇定调的环境描写（如"青溪镇的春天，鸟鸣晨光"）**必须单独设立分镜**，时长可适当放长（5-8秒）
#### 心理活动视觉化与时间分配
- 人物的关键回忆（如师父去世、临终教诲）和深度思考，**不应简单合并**
- 应转化为闪回片段或通过人物表演来体现
```
EN: "Core principles of storyboard splitting (must follow). 1. Content-adapted strategy — Content decides quantity: abandon any fixed range. The number of shots should be decided naturally by plot density, emotional layers and frequency of scene changes. For atmospheric, detail-rich literary stories the number of shots should increase substantially, possibly to 25–40 or more. — Duration serves emotion: single-shot duration (3–8 s) is a reference, not an iron rule. For empty shots that build atmosphere (dawn, sunset), complex action sequences, or close-ups with deep emotion, duration can extend to 8–12 s or longer. — Environment and atmosphere get their own shots: the opening tone-setting environment description (e.g. 'spring in Qingxi town, birdsong and morning light') must be its own shot, may run 5–8 s. — Visualise inner activity: key memories (the master's death, deathbed teaching) and deep reflection should not simply be merged; turn them into flashback fragments or express them through performance."

#### 2.4 Tutorial-level storyboard prompts for Doubao / DeepSeek [SNIPPET — fragments only]
- Have DeepSeek act as a senior animation director and split a novel passage into a table with picture subject, character action, light/atmosphere and suggested camera move; fragments quoted: "请按照表格形式输出。" (Please output as a table.) and "每一句台词对应一个画面描述。包含主体、动作、环境、运镜建议（如：特写、全景、推镜头）。" (Each line of dialogue corresponds to one picture description. Include subject, action, environment, camera suggestion (e.g. close-up, wide shot, push-in).) — [Zhihu "DeepSeek+即梦全流程教学"](https://zhuanlan.zhihu.com/p/2040464054267946330)
- Structured fields requested from Doubao: "包括每个镜头的时长、角色、运镜、视角、景别、场景描述、对白或旁白" (for each shot: duration, characters, camera move, viewpoint, shot size, scene description, dialogue or narration) — [CSDN DeepSeek community, "豆包写剧本+Seedance 2.0生成视频"](https://deepseek.csdn.net/6a2fa314662f9a54cb7f5456.html)
- Follow-up extraction prompt in the same chat: "请提取上述分镜中的人物和场景，并给出能用于即梦AI生成的中文提示词。" (Extract the characters and scenes from the storyboard above and give Chinese prompts usable for Jimeng AI generation.) — same search result set; exact source page among [Zhihu](https://zhuanlan.zhihu.com/p/2020082848560854148) / [CSDN](https://blog.csdn.net/weixin_29048309/article/details/164437202) not pinned down
- Warning repeated by practitioners: "做漫剧最忌讳直接让AI写小说。写出来的东西全是心理活动，没法转化成画面。" (The worst thing in comic-drama is to let AI write a novel directly; it is all inner monologue and cannot be turned into pictures.) — [Zhihu "DeepSeek+即梦全流程教学"](https://zhuanlan.zhihu.com/p/2040464054267946330)

#### 2.5 Character sheet: face close-up + three-view (定妆 / 三视图)
[REPO-VERBATIM] Source: [huobao-drama, skills/prompt-generator/character-prompt/SKILL.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/skills/prompt-generator/character-prompt/SKILL.md)
```
角色设定参考图，左侧为正脸特写，右侧并列展示正面、90 度侧面、背面三张等高全身视图，
特写与全身视图都是同一角色，全身入镜，中性 A 字站姿，三张全身视图等高并排、头顶脚底对齐，
[年龄感 + 性别感 + 体态]，[五官特征]，[发型]，[服装 + 配饰]，
正脸特写与三个视图的脸、发型和服装完全一致，
纯白背景，柔和均匀的光线，电影质感
```
EN: "Character design reference sheet; on the left a frontal face close-up, on the right three equal-height full-body views side by side: front, 90-degree side, back; the close-up and the full-body views are all the same character, full body in frame, neutral A-pose stance, the three full-body views equal height side by side with head tops and soles aligned, [age impression + gender impression + build], [facial features], [hairstyle], [clothing + accessories], the face, hairstyle and clothing of the close-up and the three views are completely identical, pure white background, soft even lighting, cinematic quality."

Accompanying rules, same file [REPO-VERBATIM]: "**核心原则：一致性 > 美观。**" (Core principle: consistency > beauty.) / "角色的性格特点要转化为外在气质与神态描写（如"憔悴" → "眼神疲惫、肩膀微垮"），不要直接出现性格词汇。" (Turn personality traits into visible bearing and expression, e.g. "haggard" → "tired eyes, slightly slumped shoulders"; no personality words.) / Forbidden: "动态姿势、夸张表情、手持道具、与他人同框" (dynamic poses, exaggerated expressions, hand-held props, sharing the frame with others); "重阴影、彩色背景光、背景道具" (heavy shadows, coloured backlight, background props). The style words are NOT in this prompt: "项目视觉风格由工具自动注入到最终提示词的最前方" (the project visual style is injected automatically at the very front of the final prompt).

[REPO-VERBATIM] Alternative single-portrait character-card formula (Seedance skill, mid-2026) — [MapleShaw production-pipeline.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/production-pipeline.md):
```
9:16竖版构图。[风格锚定]角色设定图，[构图视角]，[背景]，角色居中。
[面部7要素]。[发型]。[头饰]。[服装逐件+新旧状态+污渍]。[道具]。[体态气质]。[光影]。[画质]。
禁止：任何文字、字幕、LOGO、水印、多余背景元素
```
EN: "9:16 vertical composition. [style anchor] character design sheet, [composition/viewpoint], [background], character centred. [7 facial elements]. [hairstyle]. [headwear]. [clothing item by item + new/worn state + stains]. [props]. [posture and bearing]. [lighting]. [image quality]. Forbidden: any text, subtitles, LOGO, watermark, extra background elements." The facial line is defined as "[面部：脸型+眼型+眼神+眉形+鼻型+唇形唇色+肤色肤质+表情神态]" (face: face shape + eye shape + gaze + brow shape + nose shape + lip shape and colour + skin tone and texture + expression) — [image-generation.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/image-generation.md)

[REPO-VERBATIM] Filled example of that formula for a 3D guoman-style short drama — [MapleShaw projects/短剧企划/城市恋人.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/projects/短剧企划/城市恋人.md):
```
3D国漫渲染风格，男性角色设定图，正面半身像，25-28岁中国男性，短寸头发型，浓眉方脸，
眼神沉稳有威严，穿暗红色中山装改良外套，内搭黑色高领毛衣，左手腕戴小叶紫檀手串，
表情自信从容带微笑，纯暗红渐变背景，角色设计参考图风格，高清细节，五官精致立体，
质感写实偏国漫，暖色调打光
```
EN: "3D Chinese-animation render style, male character design sheet, frontal half-body portrait, Chinese man aged 25–28, short buzz cut, thick brows and square face, steady and commanding gaze, wearing a dark-red modified Zhongshan-suit jacket over a black turtleneck sweater, a small-leaf red sandalwood bracelet on the left wrist, confident and composed expression with a smile, pure dark-red gradient background, character-design reference-sheet style, high-definition detail, refined three-dimensional features, realistic texture leaning guoman, warm-toned lighting."

[SNIPPET] Tutorial-level conventions: base character image on pure white background, standing frontally, no expression, 9:16 — [tahou.com 阿司匹林](https://www.tahou.com/article/217469097383273477); three-view (front/side/back) generated after the character card, record the Seed value to unify style — [CSDN "2026AI漫剧提示词全攻略"](https://blog.csdn.net/2601_95717465/article/details/166368932); store the standard portrait and three-view in Jimeng's character library — [cnblogs guide](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)

#### 2.6 Scene sheet (empty establishing shot)
[REPO-VERBATIM] Source: [huobao-drama, skills/prompt-generator/scene-prompt/SKILL.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/skills/prompt-generator/scene-prompt/SKILL.md)
```
固定机位广角镜头，清晰的建立镜头，[地点 + 年代质感]，[时间段]，
前景（[前景元素]）、中景（[中景主体空间]）、后景（[后景纵深]）三层分层构图，
出入口（[门/通道的位置与样式]），地面（[地面材质与状态]），墙面（[墙面材质与颜色]），
[主要陈设及其固定相对位置]，
空间结构连续、自洽，
[光源 + 色温 + 明暗对比]，[氛围]，
画面中没有任何人物，空场景，电影质感
```
EN: "Locked-off wide-angle shot, a clear establishing shot, [location + period texture], [time of day], three-layer composition: foreground ([foreground elements]), midground ([main midground space]), background ([background depth]); entrances/exits ([position and style of door/passage]), floor ([floor material and condition]), walls ([wall material and colour]), [main furnishings and their fixed relative positions], spatial structure continuous and self-consistent, [light source + colour temperature + contrast], [atmosphere], no people at all in the picture, empty scene, cinematic quality."
Rule quoted from the same file: "提示词结尾必须包含："画面中没有任何人物，空场景"" (the prompt must end with "no people at all in the picture, empty scene").

#### 2.7 Storyboard / first-frame image (分镜图)
- [REPO-VERBATIM] First-frame template — [MapleShaw production-pipeline.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/production-pipeline.md):
```
[画幅比，与原视频一致]。[风格锚定]，[画面构图+角色位置]。
[角色状态+关键辨识特征]。[环境细节]。[光影层次]。[色调氛围]。[画质]。
禁止：任何文字、字幕、LOGO、水印
```
EN: "[aspect ratio, same as the video]. [style anchor], [composition + character position]. [character state + key identifying features]. [environment detail]. [lighting layers]. [colour mood]. [image quality]. Forbidden: any text, subtitles, LOGO, watermark."
- [REPO-VERBATIM] Per-cell prompt in the "25-grid" long-video pipeline — same file: `"[景别+角度+运镜]。[主体+动作]。[场景+光影]。 [美学约束：色调+材质+构图]。[防崩坏约束]。"` EN: "[shot size + angle + camera move]. [subject + action]. [scene + lighting]. [aesthetic constraints: tone + material + composition]. [anti-collapse constraints]."
- [SNIPPET] Jimeng text-to-image formula: "风格 + 景别 + 场景 + 人物动作表情" (style + shot size + scene + character action/expression), with the style description kept identical across the whole series — [Zhihu "豆包 + 即梦实操"](https://zhuanlan.zhihu.com/p/1998082469233174368)
- [SNIPPET] Seven-layer structure: quality words, style, fixed character description, action/expression, scene, composition/camera, light/colour, plus negative prompt; character appearance is a constant reused every shot, action and scene are the variables — [cnblogs guide](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)
- [SNIPPET] Advice to delete abstract adjectives such as "晨光熹微" (faint dawn light) and keep only concrete visible objects — [tahou.com 阿司匹林](https://www.tahou.com/article/217469097383273477)
- [SNIPPET] A Coze workflow that generates a "25宫格分镜图" (25-panel storyboard sheet in one image) is promoted as a way to stop gacha and keep characters and scenes consistent — [Zhihu "一键生成《25宫格分镜图》"](https://zhuanlan.zhihu.com/p/2013297140034708534)

#### 2.8 Video prompts: multi-shot with @references (Seedance 2.0 family)
[REPO-VERBATIM] Huobao format — [video-prompt/SKILL.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/skills/prompt-generator/video-prompt/SKILL.md):
```
出场人物：@小明、@小红；场景：@咖啡厅。
0-3秒：@咖啡厅，近景固定镜头，@小明低头看手机，手指反复敲桌面，表情焦虑。
3-6秒：切到门口全景，门铃响，@小红推门走入，带进一阵冷风。
6-9秒：切回中景，@小红微笑着走向小明坐下，小明说：「你终于来了。」
```
EN: "Characters on screen: @XiaoMing, @XiaoHong; scene: @Cafe. / 0–3 s: @Cafe, close static shot, @XiaoMing looks down at his phone, fingers tapping the table repeatedly, anxious expression. / 3–6 s: cut to a wide shot of the doorway, the doorbell rings, @XiaoHong pushes the door and walks in, bringing a gust of cold wind. / 6–9 s: cut back to a medium shot, @XiaoHong walks smiling toward XiaoMing and sits down; XiaoMing says: 「You finally came.」"
Per-block order, same file: "**时间范围 ＋ 场景@引用 ＋ 景别/运镜 ＋ 角色@引用＋主体动作·表情 ＋ 对白/旁白 ＋ 氛围光线**" (time range + scene @ref + shot size/camera move + character @ref + main action/expression + dialogue/narration + mood/light). The tool rewrites `@小明` to `@图片1小明` at generation time. "每段至少一个 @ 引用锚定画面" (each block needs at least one @ reference to anchor the picture). "第一段必须建立空间" (the first block must establish the space).

[REPO-VERBATIM] Seedance 2.0 structure templates — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md) (mid-2026):
```
[风格/色调总纲]，[主体描述]，[动作序列]，[环境/光影]，[镜头语言]，[音效描述]
```
EN (≤12 s basic): "[style/tone overview], [subject description], [action sequence], [environment/lighting], [camera language], [sound description]"
```
[时长][风格总纲]，
0-3秒：[画面 + 镜头 + 音效]；
4-8秒：[画面 + 镜头 + 音效]；
9-12秒：[画面 + 镜头 + 音效]；
13-15秒：[画面 + 镜头 + 音效]。
```
EN (13–15 s timestamp method): "[duration][style overview], 0–3 s: [picture + camera + sound]; 4–8 s: …; 9–12 s: …; 13–15 s: …."
Capability patterns from the same file: 一致性控制 `[角色]@图片N + [动作/剧情] + [场景]@图片N` (consistency: [character]@ImageN + [action/plot] + [scene]@ImageN); 运镜/动作复刻 `参考@视频1的[运镜/动作/节奏] + [主体]@图片N` (replicate camera/action: reference @Video1's [camera/action/rhythm] + [subject]@ImageN); 视频编辑 `将@视频1中的[A]换成@图片1 + [修改说明]` (edit: replace [A] in @Video1 with @Image1 + change note); 视频延长 `将@视频1延长Xs + [新增内容]` (extend @Video1 by X s + new content); first frame + motion reference: `@图1为首帧，参考@视频1的打斗动作` (@Image1 is the first frame, reference the fight action of @Video1).

[REPO-VERBATIM] Three lock sentences to repeat in EVERY segment of a long video — [MapleShaw long-video-strategy.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/long-video-strategy.md):
```
全片保持统一视觉风格，风格不漂移，色调与质感前后一致
同一角色保持一致五官、身份、服装和发型，不变脸、不换人
同一场景保持一致环境、光线、背景与空间关系，不突然切换
```
EN: "Keep a unified visual style throughout; no style drift; colour and texture consistent from start to end. / The same character keeps the same facial features, identity, clothing and hairstyle; no face change, no swapping the person. / The same scene keeps the same environment, light, background and spatial relations; no sudden switching."
Unified negative line, same file:
```
禁止风格漂移，禁止角色变脸或换人，禁止突然偏色，禁止新增无关人物，禁止光线突变，禁止出现文字、字幕、LOGO、水印
```
EN: "No style drift, no character face change or swap, no sudden colour cast, no new unrelated people, no abrupt light change, no text, subtitles, LOGO or watermark."
Tail-frame continuation line, same file:
```
将@视频1延长X秒，接续上一段最后一帧的构图与角色状态，前1秒仅保留轻微呼吸、风吹发丝、环境光缓慢移动，随后再进入新的动作或情节推进
```
EN: "Extend @Video1 by X seconds, continuing the composition and character state of the last frame of the previous segment; in the first second keep only slight breathing, wind in the hair, slowly moving ambient light, then enter the new action or plot advance."

[REPO-VERBATIM] Toonflow's Seedance 2.0 "three-part" Chinese template (define subjects → shots by number → short style/stability line) — [Toonflow videoPromptCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/videoPromptCraft.md):
```
将 {{ref 1}} 中的[已核实的稳定身份特征]定义为 <主体1>（角色A）；
将 {{ref 2}} 中的[已确认空间锚点]定义为 <场景1>（场景名）；
将 {{ref 3}} 中的[已确认结构特征]定义为 <道具1>（道具名）。

镜头1：[景别 + 一个主要运镜]。<主体1> 在 <场景1> 的[位置]面朝[方向]，
[确认动作及表情的可见演进]，与 <道具1> [真实互动]。
<主体1> 说 {原台词}，音色：[已确认声音特征或真实音频引用]。<[具体声源]>。
镜头2：[原分镜的下一镜，沿用身份、道具归属与前镜结束状态]。

[当前已确认风格的必要短标签]；主体身份与脸部稳定，动作连贯，
保持明确的角色差异和空间关系，无无依据分身、水印或画外覆盖文字。
```
EN: "Define the [verified stable identity features] in {{ref 1}} as <Subject1> (Character A); define the [confirmed spatial anchors] in {{ref 2}} as <Scene1> (scene name); define the [confirmed structural features] in {{ref 3}} as <Prop1> (prop name). / Shot 1: [shot size + ONE main camera move]. <Subject1> at [position] in <Scene1> facing [direction], [visible progression of the confirmed action and expression], [real interaction] with <Prop1>. <Subject1> says {original line}, voice: [confirmed voice traits or real audio reference]. <[specific sound source]>. / Shot 2: [the next shot of the storyboard, carrying over identity, prop ownership and the end state of the previous shot]. / [necessary short tags of the confirmed style]; subject identity and face stable, motion coherent, keep clear character differences and spatial relations, no unfounded duplicates, watermark or off-screen overlay text."
Note from the same file: dialogue goes in curly braces `{}`, sound effects in angle brackets `<>`; "一镜使用一个主要运镜；正文用原镜号，不写绝对时间轴" (one main camera move per shot; use shot numbers, not an absolute timeline — the old template considered exact seconds unreliable on 2.0).

[SNIPPET] Zhihu hands-on manual phrasing for two-character shots: "@图片1中的角色A和@图片2中的角色B，两人互动动作，环境描述，镜头描述" (Character A in @Image1 and Character B in @Image2, the two-person interaction, environment description, camera description); it also recommends preparing front, half-body, side and back reference images per character — [Zhihu "Seedance 2.0 漫剧短剧完全实操手册"](https://zhuanlan.zhihu.com/p/2030282234528260520)
[SNIPPET] A tutorial that writes 6 shots by time range (0–10 s, 10–22 s …) starts every shot that contains the lead with the fixed phrase "同一位主角" (the same protagonist) — [fly63 "Seedance 2.0漫剧制作教程：零显卡10分钟出片"](https://web.fly63.com/article/detial/13674)
[SNIPPET] "Universal" Chinese formula: "景别 + 主体描述 + 连续动作 + 运镜组合 + 光影氛围 + 风格 + 画质约束" (shot size + subject + continuous action + camera-move combo + light/mood + style + quality constraints) — [Baijiahao "Seedance 2.0万能提示词模板"](https://baijiahao.baidu.com/s?id=1858663545793423421)
[SNIPPET] Kling base formula from the community "Kling taming guide": "提示词 = 主体（主体描述）+ 运动 + 场景（场景描述）+（镜头语言 + 光影 + 氛围）" (prompt = subject (description) + motion + scene (description) + (camera language + lighting + mood)) — [轻雀文档 "「可灵 AI」驯服指南 V2.0"](https://docs.qingque.cn/d/home/eZQDp092-vzqbhb02KUdurkwP?identityId=1oEG9JKKMFv) (version/date unknown; likely older than Kling 4.0)

#### 2.9 Newer-model dialects (late 2026)
- [REPO-VERBATIM] Seedance 2.5 multi-shot with keyframes: first line "`@图片1、@图片2 依次是镜头 1、镜头 2 的画面`" (@Image1, @Image2 are in order the pictures of shot 1, shot 2), then "`镜头 2 [0:03–0:06]：以 @图片2 为画面，……`" (Shot 2 [0:03–0:06]: with @Image2 as the picture, …). Known quirks listed: opening not pixel-locked in reference mode, cut point slightly early, tail of the previous shot's line bleeding into the next shot, pure reaction shots tending to freeze — "重头反应镜或硬接缝镜头建议单镜生成" (generate important reaction shots or hard-seam shots as single shots) — [drama-skills seedance-2.5.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.5.md)
- [REPO-VERBATIM] Kling 4.0 four-block structure, written in English with `[Asset Roles]` then `[Overall Settings]` …; example opening: "[Asset Roles] @Image1 is the opening frame of this shot; keep its framing and the two people's placement. @Image2 is the young woman: chin-length black bob, thin silver round glasses, dark green work jacket; keep her face and outfit consistent. @Image3 defines the shop; preserve its spatial layout: wooden glass counter, wall of clocks, brass lamp at the right end of the counter." For first+last frame, end with "Ensure the final frame matches the last frame". Small-sample finding: if the two keyframes have different camera positions, Kling 4.0 hard-cuts mid-clip (3/3 tests cut at 2.25–2.75 s) — [drama-skills kling-4.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/kling-4.0.md)
- [REPO-VERBATIM] Wan 2.6 single-first-frame template is written as an English narrative paragraph (style → subject action and environment → camera ending) with dialogue kept in the original language: `"[原语言完整台词]" — [Speaker] (dialogue / inner monologue, OS / voiceover, VO).` — [Toonflow videoPromptCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/videoPromptCraft.md)

#### 2.10 Dialogue, lip-sync, voice
- [REPO-VERBATIM] Short-drama dialogue structure — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md):
```
画面（0-5秒）：[画面描述]
台词1（角色，情绪）：[台词内容]
画面（6-10秒）：[画面描述]
台词2（角色，情绪）：[台词内容]
音效：[音效描述]
时长：精准Xs
```
EN: "Picture (0–5 s): [description] / Line 1 (character, emotion): [text] / Picture (6–10 s): [description] / Line 2 (character, emotion): [text] / Sound effects: [description] / Duration: exactly X s". Rule: "台词与画面分离：台词用引号 + 标注角色和情绪，单独成段" (separate dialogue from picture: put lines in quotes, label character and emotion, own paragraph). Voice pattern: `[画面] + 音色参考@视频1 + "台词"` (picture + timbre reference @Video1 + "line").
- [REPO-VERBATIM] Seedance 2.0/2.5 marking syntax in drama-skills: dialogue `{角色用中文说：“逐字台词”}` ({Character says in Chinese: "word-for-word line"}); sound effects `<声音>`; music `（音乐）`; on-screen caption only via `【字幕】`; optional guard sentence "对白直接从指定首字开始，无额外杂音或重复念词" (dialogue starts directly from the specified first character, no extra noise or repeated words); to avoid garbled burnt-in text add "无字幕叠加" (no subtitle overlay) — [seedance-2.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.0.md), [seedance-2.5.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.5.md)
- [REPO-VERBATIM] Toonflow lip-sync state lines — [videoPromptCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/videoPromptCraft.md):
```
普通对白：<主体1> 说 {原台词}，音色：[确认描述]；只有该说话者口型对应。
内心独白：<主体1> 内心OS {原台词}，音色：[确认描述]；嘴部不随声音开合。
画外音：画外音VO {原台词}，[明确声音来源]；在画人物不跟随旁白对口型。
无台词：无台词，<[需要的环境声或动作声]>。
```
EN: "Normal dialogue: <Subject1> says {original line}, voice: [confirmed description]; only this speaker's mouth matches. / Inner monologue: <Subject1> inner OS {original line}, voice: […]; the mouth does not open and close with the sound. / Voice-over: off-screen VO {original line}, [explicit sound source]; on-screen characters do not lip-sync to the narration. / No dialogue: no dialogue, <[needed ambient or action sound]>."
- [REPO-VERBATIM] Timing rules for spoken lines: Huobao uses 4.5 Chinese characters/second + 2 s acting margin (see 2.1). Toonflow: "台词字数÷已采用语速向上取整 + 需要的标点停顿（每处约 0.3～0.5 秒）+ 首尾安全余量合计约 1 秒" (line length ÷ adopted speech rate, rounded up, + punctuation pauses of about 0.3–0.5 s each + about 1 s total head/tail safety margin) — [Toonflow shotCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/shotCraft.md). drama-skills notes MiniMax H3 in first-frame mode "常常隔一会儿才开口" (often waits a moment before speaking), so leave margin — [performance-action-timing.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/performance-action-timing.md)
- [REPO-VERBATIM] Voice bible: fixed timbre (register, texture, perceived age, habitual pace, accent) is recorded per character and kept separate from per-scene delivery; minor characters get one line, e.g. "`- 角色声线：中年男声偏沙哑，说话简短催促`" (character voice: middle-aged male, slightly hoarse, speaks briefly and urgently) — [drama-skills voice-direction.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-assets/references/voice-direction.md)

#### 2.11 Second pass — tutorial prompts now copied from the pages themselves [PAGE READ]

**(a) Novel → hooky short-drama storyboard table (Doubao)** — [tahou.com 王AI姨, 2026-05-19](https://www.tahou.com/article/206513002958128133). The page shows a Doubao output for a 2,000-character web-novel opening as evidence (8-row table).
```
你是一个资深的爆款短剧导演，擅长将冗长的网文小说改造成快节奏、高钩子的短剧脚本。
我将为你提供一段小说原文，请你严格按照以下步骤执行：
【核心提取】
总结这段内容中最重要的3个冲突点，并确定本集结尾的“卡点”悬念。
【分镜输出】
将内容转化为5-8个镜头，输出格式要求为表格。
【Output Format (表格形式)】
镜号 | 景别 | 画面描述（包含人物动作、神态、环境细节） | 台词/独白 | 背景音/音效提示
【Constraints】
语言风格：台词要口语化，去掉书面语。
节奏控制：平均每10秒一个画面切换，突出人物情绪特写。
禁止废话：略过心理描写，全部转化为可拍摄的动作。
[此处粘贴你的网文内容]
```
EN: "You are a veteran director of hit short dramas, skilled at turning long-winded web novels into fast-paced, hook-heavy short-drama scripts. I will give you a passage of the novel; follow these steps strictly: [Core extraction] Summarise the 3 most important conflict points in this content and decide the cliff-hanger for the end of this episode. [Storyboard output] Convert the content into 5–8 shots; output as a table. [Output format (table)] Shot no. | Shot size | Picture description (character action, expression, environment detail) | Line/monologue | Background sound/SFX cue. [Constraints] Language: lines must be colloquial, remove literary language. Pace: on average one picture change every 10 seconds, emphasise emotional close-ups. No filler: skip psychological description, convert everything into filmable action. [paste your web-novel text here]"

**(b) Outline-first prompt (do not let the LLM write the script directly)** — [tahou.com 太阳花, 2026-03-26](https://www.tahou.com/article/201726421122526213)
```
你现在是一位操刀过无数爆款短剧的首席编剧。我将提供一个“模糊灵感”，请你将其扩展为符合商业短剧逻辑的大纲，请注意，现在不要直接写剧本的对话和具体动作。
先输出以下内容，并在末尾向我提出3-6个需要确认的核心问题。等我回答后，我们再进行下一轮修改。
【模糊灵感】
例如：女主真千金被渣男和假千金抽骨弃尸雪地，意外觉醒九尾天狐血脉，开启手撕渣男贱女并与顶级大佬联手的复仇之路。
【输出清单（严格按此结构）】
题材定位：类型组合 + 整体基调（如：现代高武/女频虐渣爽剧）
吸睛卖点：用一句话总结观众为什么非看不可。
故事脉络：150-250字，清晰阐述起因、经过、高潮、结果。
核心设定：3-5条关于世界观和力量体系的硬规则。
关键人物卡：3-5人（每人100字左右），必须包含：外在目标、隐藏弱点、与主角的核心冲突。
分集大纲：简述前3集的剧情走向。
【互动确认】需要我决策的提问：针对关键剧情点（如反派的背景强度、金手指的副作用、神秘男主的身份尺度等）向我提问。
【禁忌规则】
设定必须逻辑自洽，拒绝不知所云的生僻词堆砌。
绝对不要写成长篇小说式的宏大背景史。
提供选项供我选择，而不是替我拍板。
输出完上述内容后立即停止，等待我的回复！
```
EN: "You are now a chief screenwriter who has written countless hit short dramas. I will give a 'vague idea'; expand it into an outline that fits commercial short-drama logic. Note: do not write script dialogue or specific actions yet. First output the following and at the end ask me 3–6 core questions that need confirmation. After I answer we do the next revision round. [Vague idea] e.g.: the heroine, the true heiress, has her bone extracted and is dumped in the snow by her scumbag fiancé and the fake heiress, accidentally awakens nine-tailed fox bloodline, and begins a revenge path tearing them apart and allying with a top power figure. [Output list (strictly this structure)] Positioning: genre mix + overall tone (e.g. modern high-martial / female-audience revenge 'cool' drama). Hook: one sentence on why the audience must watch. Story line: 150–250 characters covering cause, development, climax, outcome. Core setting: 3–5 hard rules of the world and power system. Key character cards: 3–5 people (about 100 characters each), must include external goal, hidden weakness, core conflict with the lead. Episode outline: plot direction of the first 3 episodes. [Interactive confirmation] Questions for my decision: ask about key plot points (strength of the villain's background, side-effects of the cheat ability, how much of the mysterious male lead's identity to reveal, etc.). [Taboos] The setting must be logically self-consistent; no piles of obscure words. Absolutely do not write a novel-style grand history. Offer options for me to choose instead of deciding for me. Stop immediately after outputting the above and wait for my reply!"

**(c) Storyboard-table refinement prompt (second pass over a first-draft table)** — same page, [tahou.com 太阳花, 2026-03-26](https://www.tahou.com/article/201726421122526213)
```
角色：资深电影分镜导演与顶级剪辑师
任务：请基于以下好莱坞影视级规则，对上一版的初版分镜表格进行深度重构与优化，大幅提升视觉张力与连贯性。
【优化核心法则（请严格执行）】
因果与动作链：镜头的组接必须有内在逻辑。比如A镜假千金挥下巴掌 -> B镜苏晚偏头躲过，耳环碎裂。干掉所有对叙事无用的空镜头。
景别呼吸感：
常规遵循“远景交代环境 → 全景看清动作 → 中近景看表情 → 特写抓细节”的递进。
特例（跳切）：在展现“极度震惊”或“力量觉醒”瞬间，强制使用两极镜头组合。例如，巨大的九尾虚影大全景 瞬间切到假千金瞳孔缩小的极度特写。
台词碎片化切割（重中之重）：我们的单条视频分镜通常只有4-8秒。如果某个人物的一句台词超过40个字，请务必将其拆分到2-3个连续的分镜中表现，可以切换不同景别或反打倾听者反应。
视觉连贯与匹配：
动势衔接：前一镜主角挥袖向右，下一镜挨打者必须向右飞出，保持动势一致。
视线引导：角色看向画外时，下一个镜头必须紧接他眼睛看到的画面（主观视点）。
遵守30度法则：当连续两个分镜拍摄同一个人物的相同景别时，必须要求机位角度改变30度以上（例如正脸切为侧脸），避免画面“跳帧”式的违和感。
情绪节奏把控：
高潮打斗/觉醒时刻：单镜时长压短（1.5-2秒），大量使用特写和快速推拉镜头。
悬念/装逼时刻：延长单镜时长，使用缓慢的推镜头或固定镜头。
请输出 Markdown 分镜表格，并在表格尾部附上 3-5 条你的“导演阐述”。
```
EN: "Role: senior film storyboard director and top editor. Task: based on the following Hollywood-grade rules, deeply restructure and optimise the previous first-draft storyboard table, greatly raising visual tension and continuity. [Core optimisation rules (execute strictly)] Causality and action chain: shot joins must have inner logic, e.g. shot A the fake heiress swings a slap → shot B Su Wan tilts her head to dodge, earring shatters. Kill every empty shot that does nothing for the narrative. Shot-size breathing: normally progress 'wide to set the environment → full to read the action → medium/close for expression → close-up for detail'. Exception (jump cut): at moments of 'extreme shock' or 'power awakening', force a two-extremes combination, e.g. an extreme wide of the huge nine-tail phantom cutting instantly to an extreme close-up of the fake heiress's shrinking pupils. Fragment the dialogue (most important): our single video shots are usually only 4–8 seconds. If one character's line exceeds 40 characters, split it across 2–3 consecutive shots, switching shot sizes or cutting to the listener's reaction. Visual continuity and matching: momentum match — if the lead sweeps a sleeve to the right, the person hit must fly out to the right in the next shot. Eyeline — when a character looks off-screen the next shot must show what they see (POV). 30-degree rule — when two consecutive shots show the same person at the same shot size, the camera angle must change by more than 30 degrees (e.g. front to profile) to avoid a 'frame-jump' feel. Emotional rhythm: climactic fight / awakening — shorten single shots (1.5–2 s), use many close-ups and fast push/pull moves. Suspense / show-off moments — lengthen single shots, use slow push-ins or locked shots. Output a Markdown storyboard table and append 3–5 'director's notes'."
Human pass recommended by the same page ("脑内拉片"): an AI row such as "苏晚冷笑，走上前一巴掌扇飞假千金，转身离开。（预估时长5秒）" (Su Wan sneers, steps up, slaps the fake heiress flying, turns and leaves — est. 5 s) is split by hand into "镜头A（3秒）：苏晚嘴角上扬的特写（冷笑）。镜头B（2秒）：手臂挥舞的动势残影（动作）。镜头C（3秒）：假千金脸部变形飞出画面的慢动作（受击效果）。镜头D（3秒）：苏晚飘扬的裙摆背影（转身）。" (A 3 s: close-up of the corner of her mouth rising; B 2 s: motion-blur trail of the swinging arm; C 3 s: slow motion of the fake heiress's distorted face flying out of frame; D 3 s: back view with her skirt billowing.)

**(d) Simple director prompt with shot cap (Doubao)** — [tahou.com 阿司匹林, 2026-09-16](https://www.tahou.com/article/217469097383273477)
```
假设你是一个顶尖的新海诚风格动画导演，拥有多年的动画电影创作经验，擅长唯美风景与细腻情感表达。 请创作一个以【雨后探索废弃神社】为背景的【夏日清新治愈】短片脚本。
要求： 一共设计15个镜头，每个镜头不超过4秒。
必须包含：镜头序号、时长、画面描述（包含视觉细节和镜头运动）、台词/旁白。 请以Markdown表格的形式输出。
```
EN: "Suppose you are a top Makoto Shinkai-style animation director with many years of animated-film experience, skilled at beautiful landscapes and delicate emotion. Create a [summer, fresh, healing] short-film script set in [exploring an abandoned shrine after rain]. Requirements: design 15 shots in total, each no longer than 4 seconds. Must include: shot number, duration, picture description (visual detail and camera movement), line/narration. Output as a Markdown table." The page's question formula: 角色设定 (role label) + 需求描述 (need) + 格式要求 (format).

**(e) Minimal Doubao script + reverse-extraction pair** — [dbyun.net 奇链, 2026-09-23](https://www.dbyun.net/tutorial/10005) (confirms the two fragments in 2.4; source is this page, crediting a WeChat public-account tutorial)
```
你是一名[资深编剧/动漫导演]；请创作一个关于[具体题材内容]的剧本；时长控制在[XX秒]左右。
```
EN: "You are a [senior screenwriter / anime director]; please create a script about [specific subject]; keep the duration around [XX seconds]."
```
请提取上述分镜中的人物和场景，并给出能用于即梦AI生成的中文提示词。
```
EN: "Please extract the characters and scenes from the storyboard above and give Chinese prompts that can be used for Jimeng AI generation."
Follow-up if the output is only a synopsis: "请改写成分镜脚本，每个镜头标注时长" (rewrite as a storyboard script, mark each shot's duration). Example output format from the page: "【0:00–0:15 | 入境·韵】画面：晨雾漫过青瓦古镇，老松垂枝，石案上铺着素白长卷，青衫博士静立案前，提笔蘸墨。" ([0:00–0:15 | Entering · Charm] Picture: morning mist drifts over a grey-tiled old town, an old pine droops its branches, a plain white scroll lies on a stone table, a scholar in a blue robe stands quietly before it, lifting the brush to dip ink.)
Image formula: "人物 + 动作 + 场景 + 风格 + 构图" (character + action + scene + style + composition), with the style slot always the same prefix, e.g. "国风暗黑奇幻风格，超写实电影级质感。" (Chinese-style dark fantasy, hyper-realistic cinematic texture.) Image-to-video formula: "主体 + 运动 + 场景 + 镜头语言" (subject + motion + scene + camera language), and state the time: "是 5 秒完成挥剑，还是 10 秒完成回眸？" (is the sword swing completed in 5 seconds, or the look-back in 10?). Concrete beats adjectives: instead of "美轮美奂令人惊叹的华丽古代宫殿" write "唐代宫殿，对称构图，金色暖光" (Tang-dynasty palace, symmetrical composition, warm golden light).

**(f) Character base image and three-view** — [tahou.com 阿司匹林, 2026-09-16](https://www.tahou.com/article/217469097383273477)
```
【风格要求】新海诚2D动画电影风格，日系清新治愈。
【人物基础特征】8岁小男孩，活泼好动，体型偏瘦。
【头部细节】黑色短发，刘海微乱，大眼睛，眼神有神采。
【身体与穿搭】轻便探险夹克，结实徒步靴，小背包，双臂自然下垂。
【技术与环境限制】纯白色背景；全局柔和漫反射光，无死黑阴影。全身立绘，从头到脚完整呈现入镜。人物正视前方，面无表情。头顶和脚底保留适当留白
```
EN: "[Style] Makoto Shinkai 2D animated-film style, Japanese fresh and healing. [Basic traits] 8-year-old boy, lively, slim build. [Head detail] short black hair, slightly messy fringe, big eyes with a bright gaze. [Body and outfit] light explorer jacket, sturdy hiking boots, small backpack, arms hanging naturally. [Technical and environment limits] pure white background; soft global diffuse light, no crushed-black shadows. Full-body standing illustration, head to toe fully in frame. Character looks straight ahead, expressionless. Leave suitable margin above the head and below the feet."
```
参考我提供的图片，生成三视图（正面、侧面、背面），全身，可爱充满活力的年轻小男孩，活泼的短发，富有神采的大眼睛，轻便探险夹克，结实的徒步靴，小背包，双臂自然下垂，动漫风格，线条干净利落，白底，细节丰富，设计统一。纯白色背景，全局柔和漫反射光，无死黑阴影
```
EN: "Referring to the image I provide, generate a three-view (front, side, back), full body, cute energetic young boy, lively short hair, bright big eyes, light explorer jacket, sturdy hiking boots, small backpack, arms hanging naturally, anime style, clean crisp lines, white background, rich detail, unified design. Pure white background, soft global diffuse light, no crushed-black shadows."
Rules on the page: character card on pure white, 9:16; scene plates must contain no people ("提示词里要加上无人物、空镜头" = add "no people, empty shot"), 16:9; file naming "主角-小男孩.png", "场景1-神社.png".

**(g) 定妆照 (locked look) prompt, early 2026** — [fly63, 2026-04-22](https://web.fly63.com/article/detial/13674) (same tutorial as [Sohu 2026-03-03](https://m.sohu.com/a/992217916_121124358))
```
都市治愈系漫剧风格，少女主角，黑色中长发齐刘海，暖棕眼眸，
米白毛衣+浅蓝牛仔裤，窗边暖光，侧脸温柔，线条干净柔和，
色彩治愈，高清，16:9，consistent character，细节完整
```
EN: "Urban healing comic-drama style, young female lead, black medium-long hair with straight fringe, warm brown eyes, off-white sweater + light-blue jeans, warm light by the window, gentle profile, clean soft lines, healing colours, HD, 16:9, consistent character, complete detail."
Per-shot image prompts start with the fixed phrase, e.g. "同一位主角，坐在原木书桌前，双手放在桌上，抬头看向镜头微笑，暖光室内，窗边夕阳，治愈氛围，近景，镜头轻微推近" (The same protagonist, sitting at a natural-wood desk, both hands on the desk, looks up at the camera and smiles, warm-lit interior, sunset by the window, healing mood, close shot, camera pushes in slightly) and "同一位主角，右手拿起白色陶瓷杯，轻触嘴唇喝热饮，动作自然柔和，暖光，侧景，镜头缓慢平移" (The same protagonist, right hand lifts a white ceramic cup, touches lips and sips a hot drink, natural soft movement, warm light, side view, camera pans slowly). Settings quoted: motion strength "适中" (medium), 15 s per segment, style strength 80–90.

**(h) Jimeng multi-beat video prompt (structured blocks + timeline + negative)** — [tahou.com 阿司匹林, 2026-09-16](https://www.tahou.com/article/217469097383273477)
```
类型：快节奏、令人振奋的动画电影，新海诚风格
场景：雨后废弃神社，巨大朱红色鸟居和木制回廊，部分浸没在清澈海水中，绿苔、藤蔓、发光植物。
风格与视觉效果：
画质：顶级电影级动画质感，背景细节惊艳，色彩鲜艳生动。
光影：充满情感的夏日阳光，体积光束，绚丽镜头光晕。
镜头与构图：高速镜头运动，动态运动模糊，快速追踪与静态固定结合。
动画/物理效果：极强速度感，激起水花，随风飘动的头发与衣物。
一致性：严格保持角色、光影和环境视觉一致性。
音频与音效：
快节奏振奋配乐；水花飞溅、木板上奔跑脚步声、呼啸风声、狗狗喘息声，无人声对话。
角色：翔太（小男孩），多多（柴犬）。
时间轴与动作：
0–7秒：后方追踪镜头，翔太和多多在浅水中全速奔跑，冲向巨大鸟居。
7–14秒：静态低角度镜头，二者高速掠过镜头，运动模糊。
14–22秒：360度高速环绕追踪，跃过盘根错节的树根。
22–30秒：无人机式后拉镜头，抵达鸟居脚下急停，眺望地平线。 负面提示词：无对话、无文字、无字幕、无UI；无黑暗恐怖元素；无视觉不连贯、无画面闪烁、无角色畸变
```
EN: "Type: fast-paced, uplifting animated film, Makoto Shinkai style. Scene: abandoned shrine after rain, huge vermilion torii and wooden corridors partly submerged in clear seawater, green moss, vines, glowing plants. Style and visuals: Quality — top cinematic animation texture, stunning background detail, vivid colour. Light — emotional summer sunlight, volumetric beams, gorgeous lens flare. Camera and composition — high-speed camera movement, dynamic motion blur, fast tracking combined with static locked shots. Animation/physics — strong sense of speed, splashing water, hair and clothes blowing in the wind. Consistency — strictly keep character, lighting and environment visually consistent. Audio and SFX: fast uplifting score; splashing water, running footsteps on wooden boards, whistling wind, dog panting, no spoken dialogue. Characters: Shota (little boy), Duoduo (Shiba Inu). Timeline and action: 0–7 s: rear tracking shot, Shota and Duoduo run at full speed through shallow water toward the giant torii. 7–14 s: static low-angle shot, the two sweep past the camera at speed, motion blur. 14–22 s: 360-degree high-speed orbiting track, leaping over tangled tree roots. 22–30 s: drone-style pull-back, sudden stop at the foot of the torii, gazing at the horizon. Negative prompt: no dialogue, no text, no subtitles, no UI; no dark horror elements; no visual discontinuity, no flicker, no character deformation." (The page says to split into 5–10 s videos in practice; a 30 s timeline implies a 30 s-capable model, consistent with the Seedance 2.5 era.)

**(i) Seven-layer image formula and first/last-frame formula** — [cnblogs, 2026-10-03, flagged advertorial](https://www.cnblogs.com/GEO-AI-20260729/p/23192166)
"公式：画质词 + 媒介 / 风格 + 角色固定描述 + 当前动作 / 表情 + 场景 / 背景 + 构图 / 镜头 + 光影 / 色彩，外加负面提示词。" EN: "Formula: quality words + medium/style + fixed character description + current action/expression + scene/background + composition/camera + light/colour, plus a negative prompt." Three disciplines: quality words first (e.g. "8K，高清，细腻笔触"); medium/style words identical for the whole series ("『日系动漫风、赛璐璐』或『国漫3D渲染』，选一个写死" = pick one and hard-code it); "变量与常量分离" (separate variables from constants). First/last frame: "首帧图 + 尾帧图 + 提示词『补全中间过程』" (first frame + last frame + prompt 'fill in the middle'), with uses: bullet time ("模拟子弹时间，镜头环绕"), AI transition (previous tail frame + next first frame), loop (first = last).

**(j) Early-2026 generic Seedance 2.0 formula and templates** — [samool.com, 2026-02-15](https://samool.com/52479.html) (**older**; personal blog; its advice to avoid fights and multi-person interaction is contradicted by later practice)
"主体+动作+场景+光影+镜头语言+风格+画质+约束" (subject + action + scene + light + camera language + style + quality + constraints; the page has a typo "场最"). Image-to-video template: "基于参考图保持人物样貌与服装一致，动作缓慢抬手转身，自然流畅，不僵硬不变形，稳定运镜，高清细节，电影质感" (Based on the reference image keep the character's appearance and clothing consistent; slowly raises a hand and turns, natural and fluid, not stiff, not deformed, stable camera, HD detail, cinematic texture). Stability constraint line: "角色面部稳定不变形，人体结构正常，动作自然流畅" (character face stable without deformation, normal anatomy, natural fluid motion).

### Inferences
- Two competing ways to time a multi-shot Seedance prompt coexist: explicit second ranges ("0-3秒：…", used by Huobao and the MapleShaw skill) and plain shot numbers ("镜头1：…", insisted on by drama-skills and Toonflow because 2.0 "does not recognise exact timecodes"). Seedance 2.5 officially adds bracketed time ranges `[0:00–0:03]`. For a manual: use shot numbers on 2.0, time ranges on 2.5, and expect drift either way.
- All three production tools deliberately keep style words OUT of asset prompts and inject one project-level style string, and they keep appearance words OUT of video prompts once a reference image carries them. This is the opposite of the "repeat the full character description in every prompt" habit of 2025-era tutorials (still visible in the snippet-level seven-layer formula).
- The @name → @图片N rewrite at generation time (Huobao) is a practical trick: authors write human-readable names, the tool handles reference numbering.

### Gaps
- No verbatim prompt could be captured from Zhihu, CSDN, tahou, toutiao or the "可灵驯服指南"; only fragments. The widely shared tutorial prompts beginning "你是一位…分镜师" could not be confirmed.
- No practitioner templates found for Hailuo, Vidu, LibLib or Doubao-specific image prompting.
- No verbatim Seedream prompt for a "25宫格" storyboard sheet was captured (Zhihu page not reachable).

---

## 3. What production metrics do studios report (cost per minute, shots per day, usable-shot ratio / 抽卡率, team structure, revenue)?

### Takeaway
Reported costs span roughly ¥300–2,500 per finished minute depending on what is counted, compute has grown to 35–50% of cost on fully generated projects, and the revenue side has collapsed for the median creator: per-10k-view payouts are reported at ¥5–10 in 2026 versus about ¥100 in 2025, and DataEye-attributed figures put the break-even share of Douyin AI dramas at about 1.3%. All of these are media-relayed practitioner claims seen only as search snippets.

### Cited Findings (all [SNIPPET]; pages not opened; dates mostly unconfirmed)
- Cost per minute: "目前行业内常规AI漫剧的制作成本已能控制在每分钟1000至2500元之间" (regular AI comic-drama production cost can now be held to ¥1,000–2,500 per minute) — [36Kr "AI漫剧2026：千亿深水区的工业化豪赌与审美突围"](https://36kr.com/p/3698752894774917); a similar ¥1,000–2,500 figure in [36Kr "狂飙的AI漫剧，正在批量养成赛博抽卡师"](https://36kr.com/p/3658268458214021)
- Lower claim: another producer says the team pushed all-in cost to ¥300–800 per minute ("将单分钟综合成本压至300-800元区间") — among the Sina/China.com reports [Sina "AI漫剧制作人接单自曝：单集成本千元"](https://k.sina.com.cn/article_7879848925_1d5acf3dd06801p1de.html?from=tech); [China.com 2026-08-05 "AI漫剧制作人自曝单集成本 精品级上千元"](https://3g.china.com/act/ent/11005281/20260805/49654704.html)
- Per-episode: a producer taking commissions reports about ¥1,000 per episode, premium-grade above ¥1,000; another headline says nearly ¥2,000 per episode — [Sina](https://k.sina.com.cn/article_7879848925_1d5acf3dd06801p1de.html?from=tech); [Sina "AI漫剧单集成本近2千"](https://k.sina.com.cn/article_7879776730_1d5abd9da06803pome.html?from=tech)
- Gacha / waste rate: the same shot is regenerated about ten times with one kept; on fully AI-generated projects compute is 35–50% of production cost (it was a little over 10% early on); one comic-drama team's compute spend per finished minute rose from about ¥100 at the start of the year to ¥200–300 — search summary of [The Paper "给AI短漫剧创业者算笔账，成本到底从哪省？"](https://m.thepaper.cn/newsDetail_forward_33030048) and [smzdm "98%的AI短剧在亏损"](https://post.smzdm.com/p/awwm93qg/) (which of the two carries each number not pinned down)
- Contradicting claim on usable rate: "字节跳动的Seedance 2.0和快手的可灵（Kling）3.0已经把生成可用率提升到了90%以上" (Seedance 2.0 and Kling 3.0 have raised the usable-generation rate above 90%) — attributed in the search summary to the 36Kr coverage above; contradicted by the "ten takes for one keeper" account. Likely different definitions (technically usable clip vs. clip that passes a director)
- Team size / speed: a 12-person team made a work with over 1 billion views in 30 days — [36Kr](https://36kr.com/p/3698752894774917). A claimed "3 core people, 48 hours, ¥3,000" project; the director later clarified ¥3,000 was compute only. "在seedance2.0出来前，一部相对优质的ai仿真人剧，需要10个人做45天以上" (before Seedance 2.0, a relatively good AI photoreal drama needed 10 people for 45+ days). Labour can be 35%+ of budget — search summary of the same result set ([The Paper](https://m.thepaper.cn/newsDetail_forward_33030048); [smzdm](https://post.smzdm.com/p/axkop464/))
- Profit distribution (attributed to 36Kr-cited data): top 10% of series reach 50–80% margin, 42% slightly profitable, 21% loss-making, industry-average gross margin per title calculated at −¥3,962 — [36Kr](https://36kr.com/p/3698752894774917)
- Supply glut: DataEye half-year report as relayed: 221,900 new AI drama/comic-drama titles on Douyin in H1 2026; share breaking 100M views only 0.48%; share reaching break-even only 1.3%. Practitioners say about 99% never recoup — search summary of [Sina Finance "AI漫剧多赚钱？从业者揭内幕"](https://cj.sina.com.cn/articles/view/7879776328/1d5abd84806802h6yk) / [smzdm "AI漫剧赚300万是真的，77比1也是真的"](https://post.smzdm.com/p/a6z4o8qz/)
- Payout per view: in 2026, ¥5–10 per 10,000 views is described as typical, down more than 90% from nearly ¥100 per 10,000 in 2025; some calculations for AI comic-drama go as low as ¥1–2. In early Nov 2026 "播放1万挣5块" (10k views earns ¥5) trended alongside a viral back-end screenshot claiming ¥930,000 from one AI comic-drama — [Sina "AI漫剧从业者称播放1万挣5块"](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- Hongguo (红果) revenue share: free + ads model; CPM ¥25; platform keeps 60–70%, creators 30–40%, ordinary AI comic-dramas mostly about 20% — [Tencent News 2026-10-21 "红果把观众的时间标好了价：每千次曝光25元"](https://news.qq.com/rain/a/20261021A0DR6O00?adChannelId=tech); [duanjuu.com Nov 2026 "红果分账拆解：CPM 25元、平台六七成、AI漫剧20%"](https://duanjuu.com/duanju/2026/11/hongguo-revenue-share-cpm-25-yuan-platform-60-70-ai-drama-20-2026.html)
- Hongguo scale: free comic-drama app launched Nov 2025, 8.54M MAU in its first month, 24.04M by Feb 2026; China comic-drama users about 120M in 2025, forecast 280M in 2026 — search summary citing [The Paper "从'真人'到'漫人'"](https://www.thepaper.cn/newsDetail_forward_33585816) / [Wallstreetcn "漫剧会是2026年最强风口吗？"](https://wallstreetcn.com/articles/3766042) (forecast = speculation)
- Hit titles (self-media relayed, play counts not independently verified): 《发配边关，罪妻开荒养出战神》 series near 4.0B views by early July 2026, later cited as 4.1B; reported as 534 episodes made by a married couple in 2 months. 《万妖图录传》 series over 6.08B cumulative views — search summary of [Sohu "2026年AI漫剧变现模式拆解"](https://www.sohu.com/a/1056737159_122842430/) and related results
- Individual income anecdotes: a Suzhou university student with one title earning over ¥2M; a third-year student earning over ¥3M revenue from a dorm with one computer — social-media reposts; treat with caution — [smzdm](https://post.smzdm.com/p/a6z4o8qz/)

**Benchmark numbers embedded in tools (not studio reports, but usable planning constants)**
- [REPO-VERBATIM] drama-skills' breakdown reference for benchmark shows: "常规集平均镜长约 2.4–3.1 秒，打斗特效段常短于 1 秒，情绪交锋以近景特写为主" (ordinary episodes average about 2.4–3.1 s per shot; fight/VFX passages are often under 1 s per shot; emotional confrontations are mostly close shots) — [breakdown-dimensions.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-breakdown/references/breakdown-dimensions.md)
- [REPO-VERBATIM] Huobao planning constants: 500 script characters per minute of screen time; about 12 s per generation segment (so about 5 generations per finished minute before retakes); 4.5 characters/second speech — [storyboard_breaker.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/storyboard_breaker.md)

**Second pass — metrics read on the pages themselves [PAGE READ], with corrections to the snippet items above**

*Corrections*
- The The Paper article "给AI短漫剧创业者算笔账" (2026-04-23) is an advertorial for the tool OiiOii by the account 短剧黑马, not neutral reporting. It does NOT contain the "ten takes for one keeper", "compute 35–50% of cost" or "¥100 → ¥200–300 compute per minute" figures; those remain snippet-only with unknown source page (probably the smzdm "98%亏损" article, whose body did not load). What the page actually says: "市面上大多数AI视频工具生成一段合格画面，往往需要反复抽卡 5–6 次 … 单分钟成本常常冲到 300 元左右" (most AI video tools need 5–6 gacha attempts for one acceptable clip; compute cost per minute often reaches about ¥300), versus the vendor's own claim of ¥60–120 per minute; a regular AI photoreal short drama of 60 episodes × 2 min costs "15 万元左右" (about ¥150,000 ≈ ¥1,250/min) for compute + gacha + rendering alone, excluding labour; key roles (AI drama screenwriter, producer) earn "10k-25k/月"; "在seedance2.0出来前，一部相对优质的ai仿真人剧，需要10个人做45天以上" (confirmed verbatim); market size 2025 ¥16.8B, 2026 forecast over ¥24B — [The Paper](https://m.thepaper.cn/newsDetail_forward_33030048)
- The "¥1,000–2,500 per minute" figure is confirmed on the cnblogs page, which attributes it to 巨量引擎 public data: "制作成本已从传统漫剧约 2000～5000 元 / 分钟降至 AI 介入后的约 1000～2500 元 / 分钟" — [cnblogs, 2026-10-03, flagged advertorial](https://www.cnblogs.com/GEO-AI-20260729/p/23192166). The 36Kr pages themselves still could not be read.
- Hongguo comic-drama launch month conflicts between sources: Nov 2025 with 8.54M first-month MAU and 24.04M MAU in Feb 2026 ([The Paper 2026-07-15](https://www.thepaper.cn/newsDetail_forward_33585816)) vs. "2025年10月上线" in DataEye's account ([Tencent News / 蓝鲸新闻 2026-10-22](https://news.qq.com/rain/a/20261021A0DR6O00)).
- The Sina page with the per-view numbers is an aggregated explainer citing numbered sources; its break-100M share is 0.47% where 蓝鲸/DataEye says 0.48%.

*Cost per minute / per episode*
- "单集成本普遍在1000至2000元之间"; the producer of the hit 《小季入室抢劫的爱情》 replied in comments that a roughly 3-minute episode costs "约1000多元，有时接近2000元" (page computes ¥600–700/min); another producer's team: "单分钟综合成本压至300-800元区间"; traditional comic-drama / 2D animation ¥2,000–5,000 per minute; "投流运营费用，占比常超80%" (traffic-buying often over 80% of total spend) — [China.com, 2026-08-05](https://3g.china.com/act/ent/11005281/20260805/49654704.html)
- 方正证券 May 2026 research as relayed: mid-tier AI comic-drama ¥800–1,200 per minute, low-tier ¥350–500 per minute, about one fifth of live-action; live-action short drama ¥400k–800k per title — [smzdm "零门槛做AI漫剧？"](https://post.smzdm.com/p/axkop464/) (undated; cites events up to Sept 2026)
- A studio VP (森林映画) on a 120-minute 2D comic-drama: total ¥80k–100k (≈ ¥670–830/min), "剧本占10%—15%、算力约30%，剩下60%是人工" (script 10–15%, compute about 30%, the remaining 60% labour) — same smzdm page
- Solo creator (to 凤凰网科技, relayed): "算力成本约1元一秒（含废片）、剪辑约0.7元一秒，一个人一天最多产出5分钟成片" (compute about ¥1 per second including wasted takes, editing about ¥0.7 per second, one person produces at most 5 minutes of finished film per day); daily cost for 5 min about ¥510; "一个6万播放量的视频，收益只有45元" (a 60k-view video earns only ¥45) — same smzdm page
- Standardised AI short-drama production quotes fell from ¥5,000 per minute to a few hundred over six months (over 90%) per 商业数据派; contract work is quoted at ¥500–2,000 per minute — smzdm page above; [Sina, Nov 2026](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- "每分钟制作成本从2025年中期的2000至5000元降到千元以内，甚至400元也能做出达标内容"; live-action ¥500k–800k per title vs AI comic-drama ¥50k–240k; "头部制作方月产能突破100部，3人团队耗时5天就能完成一部作品" (top producers exceed 100 titles a month; a 3-person team finishes a title in 5 days) — attributed to "内部人士" (an insider) — [The Paper, 2026-07-15](https://www.thepaper.cn/newsDetail_forward_33585816)
- A process-engineering blog claims per-episode cost can be held to ¥600–1,200 by splitting work into nine steps and tracking three indicators: "抽卡率 / 一次通过率 / 单集工时" (gacha rate / first-pass rate / hours per episode) — [blog.sopenai.cn 朱天伟, 2026-09-26](https://blog.sopenai.cn/articles/detail/article-44.html)

*Gacha / usable ratio*
- Technical leads from iQIYI, Alibaba and 生数科技 (Vidu) in an InfoQ livestream, as relayed: real cost = all generation, retry, review, manual editing and QC cost divided by the number of accepted clips; "稳定的模型两三次抽卡出一两个可用镜头，不稳定的模型十次甚至二十次才出一个" (a stable model yields one or two usable shots in two or three pulls; an unstable one needs ten or even twenty pulls for one) — [smzdm](https://post.smzdm.com/p/axkop464/)
- Tutorial heuristic: "如果一张图生成 3 次还不满意，别死磕，问题几乎一定出在提示词描述上" (if an image is still unsatisfactory after 3 generations, stop; the problem is almost certainly the prompt) — [dbyun.net](https://www.dbyun.net/tutorial/10005)

*Team size and output*
- "一个人、15天，交出一部29集的AI仿真人短剧，单集成本1000余元，播放量破亿" — 不鸣文化《七零相逢，不负情深》 (one person, 15 days, a 29-episode AI photoreal drama, a little over ¥1,000 per episode, over 100M views) — [smzdm](https://post.smzdm.com/p/axkop464/)
- 沐心 (former semiconductor engineer): "1人93集，7亿播放，赚了170万"; 《我在末世开超市》: "5天3亿播放，收入1200万，成本仅15万"; 酱油文化: "月出品100+部漫剧，月营收5000万" — self-media compilation by a training/marketing account, unverified — [Sohu 一乐数智, 2026-08-01](https://www.sohu.com/a/1056737159_122842430/)
- Training time for new hires: at least 1–3 months before independent stable delivery (advertorial claim) — [The Paper](https://m.thepaper.cn/newsDetail_forward_33030048)

*Revenue side (late 2026)*
- Per-10k-view payout: from about ¥100 (2025) to ¥5–10 (2026), over 90% down; producers interviewed by 蓝鲸新闻 calculate recent AI comic-drama payouts at ¥2 and ¥1 per 10k views, versus ¥20 "年前" (before the new year): "2025年400-500万播放量是养团队的及格线，现在同样的播放量根本养不活团队" — [Tencent News / 蓝鲸新闻, 2026-10-22](https://news.qq.com/rain/a/20261021A0DR6O00); [Sina, Nov 2026](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- A creator's back-end screenshot: 180M views settled at ¥180,000 (¥10 per 10k) — [blog.sopenai.cn](https://blog.sopenai.cn/articles/detail/article-44.html); [smzdm](https://post.smzdm.com/p/axkop464/)
- DataEye H1 2026 (quoted by 蓝鲸新闻): 221,900 new AI drama/comic-drama titles on Douyin; "破亿爆款率仅0.48%，能摸到盈亏线的剧目占比仅1.3%"; break-even line about 50M views/heat ("约等于77部里活下来1部" = about 1 in 77 survives) — [Tencent News](https://news.qq.com/rain/a/20261021A0DR6O00); [Sina](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- Traffic-buying economics: "投流一般吃掉总流水的70%，100元流水先交70元买量，剩下30元再由平台和制作方分，制作方到手常常不到10元" (ad-buying usually eats 70% of gross; of ¥100 gross the producer often keeps under ¥10); one creator spent ¥30k on production and ¥300k on ads — [Sina](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- Industry shake-out: active contract producers fell from 1,216 to 698 in Q1 2026 (−42%); fewer than 100 creators nationwide earn over ¥200k a month; "去年单部剧收入破千万才算爆款，现在能有十万、二十万收入就已经算头部" (last year a hit meant over ¥10M per title; now ¥100–200k already counts as top tier; attributed to 极客公园); 阅文's OPC platform has signed 5,000+ individual creators and small studios — [Sina](https://k.sina.cn/article_7879776328_1d5abd84806802h8r0.html)
- Platform coefficients: Douyin short-drama copyright centre notice of 2026-04-30 cut the AI photoreal-drama share coefficient from 60 to 40 (−33%) and 3D animated comic-drama from 50 to 40; Feb 2026 coefficients were photoreal 60, 3D 50, 2D 40, lower for emoji-style and narrated motion comics; Hongguo capped uploads at 30 titles per account per day (Feb 2026) and replaced the guaranteed minimum for AI photoreal scripts with pure revenue share at 20% — [blog.sopenai.cn, 2026-09-26](https://blog.sopenai.cn/articles/detail/article-44.html)
- Hongguo: CPM ¥25, minimum 100k impressions (¥2,500) per day; platform 60–70%, creators 30–40%, exclusive premium live-action near 50%, ordinary AI comic-drama about 20%; break-even about 50M heat, below 40M "一般难赚钱" — [duanjuu.com, 2026-11-22/25](https://duanjuu.com/duanju/2026/11/hongguo-revenue-share-cpm-25-yuan-platform-60-70-ai-drama-20-2026.html); CPM quote obtained by 蓝鲸新闻 posing as a client — [Tencent News](https://news.qq.com/rain/a/20261021A0DR6O00)
- Scale: Hongguo overall MAU 357M (May 2026), DAU 168M (July 2026, QuestMobile); AI comic-drama core users are men 18–34 (about 62% male) watching about 90 min/day; AI drama/comic-drama users from about 120M (2025) to over 600M (H1 2026); 2026 Q1: about 128k micro-dramas released, 122k of them AI (over 95%) per 中国网络视听协会 — [Tencent News](https://news.qq.com/rain/a/20261021A0DR6O00); [blog.sopenai.cn](https://blog.sopenai.cn/articles/detail/article-44.html); [smzdm](https://post.smzdm.com/p/axkop464/)
- Hit titles confirmed on the page: 《发配边关，罪妻开荒养出战神》 (3D comic-drama) 2.127B view increment in June 2026 alone, 6-title series near 4.0B by early July; 《万妖图录传》 series over 6.08B; on the July Hongguo chart AI comic-dramas took 4 of the top 5 and 7 of the top 10; 44% of comic-drama supply is "沙雕动漫和表情包类" (goofy/emoji-style) — [The Paper, 2026-07-15](https://www.thepaper.cn/newsDetail_forward_33585816)
- Market size estimates disagree: 艾媒 ¥16.8B (2025) → ¥24.36B (2026); 36Kr ¥30B; 巨量引擎 ¥22B; another source says Jan–May 2026 already exceeded ¥22B with ¥40B possible for the year — [The Paper](https://www.thepaper.cn/newsDetail_forward_33585816); [blog.sopenai.cn](https://blog.sopenai.cn/articles/detail/article-44.html)
- Regulation affecting cost: 《微短剧发展管理办法》 in force 2026-09-01 with mandatory per-episode AI labelling; AI comic-drama filing rule from 2026-04-01 (file before release); 番茄小说 rule from 2026-08-17 requiring adaptation licences — [blog.sopenai.cn](https://blog.sopenai.cn/articles/detail/article-44.html); [smzdm](https://post.smzdm.com/p/axkop464/)

### Inferences
- The ¥300–800 vs ¥1,000–2,500 per-minute gap is mostly a scope difference (compute-only or lean solo operations vs. full team cost with script rights and labour), as the "¥3,000 was compute only" correction illustrates.
- With about 5 segments per minute and third-party H3 pricing around ¥0.09–0.15/s, raw video compute at a 1:1 take ratio would be single-digit yuan per minute; reported compute of ¥200–300 per minute therefore implies a heavy retake multiple and/or premium models and image/voice costs. (Arithmetic from cited constants; the take ratio itself is not reported.)
- The economics have inverted in 2026: production got cheaper and faster, but supply (221,900 titles in one half-year on one platform) crushed per-view payouts, so cost-per-minute discipline and early style/asset locking matter more than marginal quality.

### Gaps
- Shots-per-day per person: only one figure found (a solo creator's "at most 5 minutes of finished film per day", second-pass section above). No "抽卡师" salary data beyond the advertorial's ¥10k–25k/month for screenwriter/producer roles; the 36Kr "赛博抽卡师" article likely has more but returned a security-check page on both attempts and was left alone.
- No precise, defined usable-shot ratio (抽卡率) per model; the ">90%" and "1 in 10" claims are irreconcilable without definitions.
- No authoritative Nov/Dec 2026 market-size figure; revenue of specific hit AI dramas is not disclosed beyond viral screenshots.
- Which article carries which number is uncertain for several items because only aggregated search summaries were available.

---

## 4. What tricks do they use for character consistency, fight scenes, emotional close-ups, and avoiding "AI feel"?

### Takeaway
The consistent pattern across the repos is: lock identity in neutral reference sheets and @-bind them (never re-describe); convert every emotion into visible physical behaviour; stage fights as one beat per shot with borrowed-angle impacts and separate close-ups for results; and fight "AI feel" with imperfection (lens contamination, lived-in wear, asymmetry) rather than with quality keywords.

### Cited Findings

**Character consistency**
- [REPO-VERBATIM] One neutral sheet as the anchor for everything; flat studio light so it works in any scene; "一致性 > 美观" — [huobao character-prompt](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/skills/prompt-generator/character-prompt/SKILL.md)
- [REPO-VERBATIM] Costume changes are separate "造型卡" (styling cards) that keep the base `appearance` untouched and swap only `styling`; in the video prompt you still write just `@角色名` with no styling suffix — [huobao storyboard_breaker.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/storyboard_breaker.md)
- [REPO-VERBATIM] Toonflow sheet layout: left to right, face close-up, front full body, side (about 90°), back (about 180°); "钮扣、衣襟、纹样、口袋、腰带、鞋和配饰位置一致" (buttons, lapels, patterns, pockets, belt, shoes and accessories in the same positions); background tone per style (light grey generally; ivory for Japanese anime, moon-white for Chinese 2D, warm cream for clay, mid-grey paper for live-action); "不能把一张脸当作完成的角色设定" (a single face is not a finished character design) — [Toonflow assetDesign.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/assetDesign.md)
- [REPO-VERBATIM] "连戏锁 / 锁定词" (continuity locks / lock words): cross-shot costume written as a fixed phrase pasted unchanged into prompts; lock words stay in the prompt body only when no reference image covers that item — [drama-skills README](https://github.com/zenstory-ai/drama-skills) and [seedance-2.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.0.md)
- [REPO-VERBATIM] When over the reference-image cap, choose by shot size: "近景特写优先保面部与手持道具图，全景调度优先保空间布局与全身图" (close shots keep the face and hand-held prop images; wide blocking shots keep the spatial-layout and full-body images) — [seedance-2.0.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.0.md)
- [REPO-VERBATIM] Scene consistency: one "全景母图" (master wide image) per room; other angles are generated with the master as a `空间布局` (spatial layout) reference, holding key light position, colour temperature and lamp on/off states constant — [drama-skills sheet-prompt-guide.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-image-prompts/references/sheet-prompt-guide.md)
- [REPO-VERBATIM] Multi-view sheets: add "no view labels, no callout arrows, no dimension marks" so the model does not draw rulers and labels — same file
- [REPO-VERBATIM] East-Asian subjects: "东方题材必须写"东方面孔""中式五官"" (for Eastern subjects you must write "Eastern face", "Chinese facial features"); "忠实还原：服装质感如实描述（破旧写破旧，崭新写崭新），严禁美化" (describe clothing honestly — worn as worn, new as new — no beautifying) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [REPO-VERBATIM] Same-scene outfit changes: declare "XX为固定背景贯穿全片" (XX is the fixed background throughout) and write "背景不变" (background unchanged) at each change, otherwise each outfit gets a different background — same file
- [SNIPPET] Tutorials: multi-angle references (front, half-body, side, back) per character — [Zhihu Seedance manual](https://zhuanlan.zhihu.com/p/2030282234528260520); start each shot with "同一位主角" — [fly63](https://web.fly63.com/article/detial/13674); record Seed values and anchor style words — [CSDN](https://blog.csdn.net/2601_95717465/article/details/166368932); a Coze workflow that generates a "漫剧人物角色卡" (character card) — [Zhihu](https://zhuanlan.zhihu.com/p/2018012491280589658)

**Fight scenes**
- [REPO-VERBATIM] Structure each exchange as "起手 → 拆招 → 结果" (initiate → counter → outcome), recording how distance, facing, weapon ownership and initiative change after each exchange; sudden single strikes (a slap, flipping a table, grabbing a collar and pinning to a wall) are "一镜一拍打到底" (one shot, one beat, straight through) — [drama-skills fight-craft.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-storyboard/references/fight-craft.md)
- [REPO-VERBATIM] Three ways to sell impact without showing fist-on-flesh contact: "同侧过肩借位" (same-side over-the-shoulder cheat: camera behind the attacker's shoulder so the shoulder hides the contact point), "画外入拳/棍影近景" (close on the victim, fist or stick shadow enters from off-screen, victim's head snaps along the force direction), "受击余波落定" (aftermath: knocked-over chair back, sliding down a wall, clutching ribs, dull thud, flying sweat and dust) — same file
- [REPO-VERBATIM] Fast combos: split into "起手中景 → 招式碰撞/受击近景 → 余波站定中景" (medium on the wind-up → close on the clash/hit → medium on the settle) inside one multi-shot generation; give key results (weapon flying away, bloody knuckles, eyes changing after a heavy hit) their own close-up or make them the start of the next shot "防止塞在长镜头末尾被模型漏画" (so the model does not skip them at the end of a long shot); grappling: one clean lock or throw per shot — same file
- [REPO-VERBATIM] Group fights: fix each opponent's bearing relative to the hero and the room's fixed furniture; in 9:16 "多用朝镜头纵深扑退的斜线调度" (use diagonal blocking lunging toward/away from camera in depth) and leave headroom for slashes and high kicks. Three intensity tiers: 写实搏击档 (realistic), 爽感强化档 (enhanced, fast cuts with knock-back slides or climax replays), 玄幻超能档 (fantasy powers: blown through walls, sword qi, energy light) — same file
- [REPO-VERBATIM] Genre card: "连贯打斗拆成清晰的起止单镜（一镜只拍清一招起点与落点，忌单镜硬塞多段复杂连招）" (split a continuous fight into clear start/stop single shots — one shot shows one move's start and landing; do not cram multi-stage combos into one shot) — [drama-skills genre-cards/动作任务.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-develop/references/genre-cards/动作任务.md)
- [REPO-VERBATIM] Motion reference: `@图1为首帧，参考@视频1的打斗动作`; continuity phrase "角色从跳跃直接过渡到翻滚，保持动作连贯流畅" (the character transitions directly from the jump into the roll, keeping the action coherent and fluid) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [SNIPPET] Tutorial advice: organise fight prompts on five dimensions (opposing subjects; physical force and motion state; environment; storyboard composition and camera; visual style/rendering); write concrete force and centre-of-gravity changes such as "强行反击、重心不稳、屈膝格挡" (forced counter, unstable centre of gravity, bent-knee block) instead of "激烈战斗" (fierce battle); tension comes from mixing fast and slow — pause, advance, slow-motion, cut — [Tencent News 2026-03-29](https://news.qq.com/rain/a/20260329A01Y0300); [tahou.com 太阳花](https://www.tahou.com/article/201168678702960645); [Zhihu "打斗场面，怎么写才有画面感"](https://zhuanlan.zhihu.com/p/1994455191991367512); a Seedance 2.5 fight tutorial (slow-motion + seamless transitions) exists at [tahou.com 阿司匹林](https://www.tahou.com/article/213662782444175365) (content not read)

**Emotional close-ups**
- [REPO-VERBATIM] "情绪全部转为可见描写：不要"他很伤心/气氛紧张"这类抽象词，写成"他低下头、手指攥紧杯沿、呼吸变重"" (turn all emotion into visible description: not "he is sad / the atmosphere is tense" but "he lowers his head, fingers clench the rim of the cup, breathing grows heavier") — [huobao video-prompt](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/skills/prompt-generator/video-prompt/SKILL.md)
- [REPO-VERBATIM] Reaction-shot arc for Seedance 2.5: keep the full "触发 → 停顿消化 → 神情与肢体递进 → 落定" (trigger → pause to absorb → progression of expression and body → settle) rather than compressing into a short hard freeze; sentences short and direct — [seedance-2.5.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.5.md)
- [REPO-VERBATIM] Payoff segments (close-up / reveal / emotional outburst / reversal) get 12–15 s with slower sub-shot rhythm — [huobao storyboard_breaker.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/storyboard_breaker.md)
- [REPO-VERBATIM] Capability pattern: `[角色] + [情绪变化描述] + [运镜配合]` with the note "表情从绝望转为坚定等细腻情绪表达" (expression moving from despair to resolve) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [REPO-VERBATIM] Extreme close-ups are rationed: "大特写不作为常态" (not the norm; the old rule of 2–3 per film is a restraint reminder, not a quota) — [Toonflow shotCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/shotCraft.md)
- [SNIPPET] "情绪具象化：用"眼眶微红、泪珠挂在睫毛上"替代"很伤心"" (concretise emotion: "eye rims slightly red, a teardrop hanging on the lashes" instead of "very sad"); "眉头拧紧、下颌线绷紧" (brows knotted, jawline taut) for anger; expression keyword bank for battle emotion: 咬紧牙关、瞳孔放大、青筋暴起 (teeth clenched, pupils dilated, veins bulging) — [CSDN "2026AI漫剧提示词全攻略"](https://blog.csdn.net/2601_95717465/article/details/166368932) and fight tutorials above

**Avoiding "AI feel" (去AI味)**
- [REPO-VERBATIM] "镜头污染增强真实感：雾粒粘镜、雨水附着镜头前、镜头抖动、镜头畸变等"不完美"效果反而大幅提升沉浸感" (lens contamination adds realism: mist on the lens, rain on the front element, camera shake, lens distortion — "imperfect" effects greatly raise immersion) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [REPO-VERBATIM] Shorter image prompts with lived-in detail beat keyword stacking on newer image models: effective = one-line benchmark anchor plus "衬衫有咖啡渍、键盘磨得发光" (coffee stain on the shirt, keyboard worn shiny); ineffective = "堆砌 Octane / SSS / 工业光魔 / … 20+ 条禁止清单 —— 反而让 AI 拘束、画面变平庸" (stacking Octane/SSS/ILM terms and 20+ prohibitions constrains the model and flattens the image) — same file. Note the same file elsewhere recommends "UnrealEngine5渲染，工业光魔级VFX特效" as a quality anchor for epic VIDEO prompts — an internal tension between its image and video advice.
- [REPO-VERBATIM] "保留自然皮肤纹理、碎发和适度不对称，避免所有角色都变成精修广告模特" (keep natural skin texture, flyaway hair and moderate asymmetry; avoid every character becoming a retouched advertising model); live-action sheets should read as a studio shoot from four angles with natural weight, "不使用假人式立正" (no mannequin-style standing at attention) — [Toonflow assetDesign.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/assetDesign.md)
- [REPO-VERBATIM] Do not use "绝美、大片质感、8K 大师杰作" (stunning, blockbuster feel, 8K masterpiece) in place of concrete features — [drama-skills sheet-prompt-guide.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-image-prompts/references/sheet-prompt-guide.md); for Wan: do not stack "4K, cinematic, high quality" — [Toonflow videoPromptCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/videoPromptCraft.md)
- [REPO-VERBATIM] "人物不能是石像" (people must not be statues: give body movement matching the rhythm, even a "cool standing" pose needs slight sway); "特效不能是贴图" (effects must not look like stickers: describe how fluid/particles/smoke affect ambient light, e.g. "流体在地面投射流动光斑" = the fluid casts moving light patches on the floor); "静→动的突变比持续运动更有冲击力" (a sudden still→motion change hits harder than constant motion) — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)
- [REPO-VERBATIM] Default sound: real ambient and action sound only, no auto-added music; continuity of ambience across segments ("用环境音做桥接：风声、雨声、脚步声、呼吸声、机械低鸣都很稳" = bridge with ambience: wind, rain, footsteps, breathing, mechanical hum are all reliable) — [Toonflow videoPromptCraft.md](https://github.com/HBAI-Ltd/Toonflow-app/blob/HEAD/packages/skills/v118workflow/references/knowledge/videoPromptCraft.md); [MapleShaw long-video-strategy.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/long-video-strategy.md)
- [REPO-VERBATIM] Script-level: "去 AI 味"润色不磨平作者个人口吻 ("de-AI-flavour" polishing must not flatten the author's personal voice); the review skill requires at least two concrete locations as evidence before calling a work templated — [drama-skills short-drama-write SKILL.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-write/SKILL.md); [anti-template-repair.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-review/references/anti-template-repair.md)
- [SNIPPET] For 2D motion comics, restrict motion to micro-actions (blink, slight lip movement, small head turn) and keep the design identical to the still: "人物形象、服饰、场景完全沿用静态原画，不改动造型" (character, costume and scene exactly follow the static original; do not alter the design); keep a "微动词安全库" (safe library of micro-motion verbs) and a negative-prompt template — [CSDN "2026AI漫剧提示词全攻略"](https://blog.csdn.net/2601_95717465/article/details/166368932)
- [REPO-VERBATIM] Hook discipline for feed distribution: "前2秒是生死线 … 禁止用"缓缓推进"开场" (the first 2 seconds are life or death; never open with a "slow push-in") — [MapleShaw SKILL.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/SKILL.md)

**Second pass — fight-scene and consistency prompts copied from the pages [PAGE READ]**

*Generic fight formula (Seedance 2.5-era tutorial)* — [tahou.com 阿司匹林, 2026-08-05](https://www.tahou.com/article/213662782444175365). The author calls the prompts "收集验证过的" (collected and verified) but shows no measurements.
```
镜头[景别]+[运镜方式]，[角色A]用[具体动作]攻击[角色B]的[部位]，[角色B]用[具体动作]闪避/格挡/反击，命中时[撞击质感]+[破坏痕迹]。全程[速度节奏]，[慢动作标记]，[禁止项]
```
EN: "Camera [shot size] + [camera move], [Character A] attacks [Character B]'s [body part] with [specific action], [Character B] dodges/blocks/counters with [specific action], on impact [impact texture] + [damage traces]. Throughout [speed/rhythm], [slow-motion marker], [prohibitions]."
The page organises every style on four axes: 【镜头怎么动】 (how the camera moves), 【动作节奏】 (action rhythm), 【碰撞质感】 (impact texture), 【转场逻辑】 (transition logic). Diagnosis line: "提示词里只有打，没有告诉模型怎么打" (the prompt only says 'fight' without telling the model how).

*Full example 1: 国风武侠水墨风 (ink-wash wuxia), verbatim*
```
中景侧面固定机位，青年双手持刀垂于身侧，与对面三名刺客对峙，画面静止。青年左脚猛然碾碎脚下青砖，身体化作青白水墨残影直线冲出镜左，镜头随之一记甩镜切至荷兰角近景——刀锋已精准劈中第一名刺客腰部，刺客整个人被横向斩飞，刀身过处留下一道半透明墨色拖尾笔触。第二名刺客从右后方突刺，青年不回头，反手将刀身斜向格挡，碰撞点炸开墨色气浪。青年顺着格挡角度转身，刀尖贴着对方刀身滑下，一记撩斩直取其下颌，劲风将其衣襟撕裂。此时左右两名刺客同时欺近，镜头进入微升格，青年身体以极小幅度侧倾，两柄刀刃贴着他胸前与背部的衣料掠过，水墨残影在空中画出交叉弧线。从慢动作瞬间切回全速，青年刀尖点地纵身跃起，人在半空一刀横切，刀光呈圆弧形扩散，两把长刀被同时斩断成四截。青年落地时单膝触地，刀刃上墨色能量向刀尖汇聚，镜头极慢速推近其面部，随即一刀竖劈——半月形水墨刀气横贯整个废墟，画面被墨色吞没后切黑。全程仅保留刀锋破风声、刀剑碰撞声、衣袍猎猎声与落地声，无背景音乐
```
EN: "Medium side-on locked camera; a young man holds a blade in both hands lowered at his side, facing three assassins; the frame is still. His left foot suddenly crushes the grey brick beneath it, his body becomes a blue-white ink-wash afterimage shooting straight out of frame left; the camera whip-pans with him and cuts to a Dutch-angle close shot — the edge has already struck the first assassin precisely at the waist, the assassin is cut and flung sideways whole, and where the blade passed a translucent ink-coloured trailing brushstroke remains. The second assassin thrusts from the right rear; without turning his head the young man parries backhand with the blade at an angle, and an ink-coloured shockwave bursts at the point of contact. He turns along the angle of the parry, the blade tip slides down the opponent's blade, and an upward slash goes straight for the jaw, the gust tearing the man's lapel. Now the two assassins on left and right close in together; the camera goes into slight over-cranking; the young man leans aside by the smallest margin, two blades skim the cloth at his chest and back, and ink afterimages draw crossing arcs in the air. Cutting instantly from slow motion back to full speed, he taps the blade tip on the ground and leaps; in mid-air a horizontal cut, the blade-light spreading in an arc, and the two long blades are cut into four pieces at once. He lands on one knee, ink-coloured energy on the blade gathers toward the tip, the camera pushes in extremely slowly on his face, then one vertical chop — a crescent of ink blade-energy runs through the whole ruin; the picture is swallowed by ink and cuts to black. Throughout keep only the sound of the blade cutting air, blades clashing, robes snapping and landings; no background music."

*Full example 2: 都市格斗风 (realistic urban fight), verbatim*
```
镜头为侧后方手持跟拍，低机位略微仰角，女主以刺拳连续点刺，保洁阿姨头部左右摇摆闪避，双方在走廊中边走边打。女主突然沉肩降低重心，前脚踩实，一记爆肝勾拳由下至上命中保洁阿姨右侧肋骨，阿姨身体瞬间折叠前倾，嗓子里挤出闷哼，嘴唇半张合不上。女主不等对方恢复，右手臂穿过阿姨腋下反向扣住后颈，左腿向后扫出，完成一记大外割，阿姨背部重重砸在地砖上。镜头顺势下压至膝盖高度，女主右膝压住阿姨咽喉侧面，左手反扣其手腕，木村锁成型。阿姨面部涨红，拍击地面认输。全程无慢动作、无背景音乐、无字幕，仅保留脚步摩擦声、拳肉撞击声、倒地闷响与急促呼吸声
```
EN: "Handheld follow from the side-rear, low camera slightly tilted up; the heroine jabs repeatedly, the cleaning lady's head sways left and right to slip, the two fight while moving down the corridor. The heroine suddenly drops her shoulder and lowers her centre of gravity, plants the front foot, and a liver hook from below lands on the cleaning lady's right ribs; her body instantly folds forward, a muffled grunt squeezes from her throat, lips half open and unable to close. Without waiting for her to recover, the heroine threads her right arm under the armpit and hooks the back of the neck in reverse, sweeps her left leg back, completing an osoto-gari; the cleaning lady's back slams hard onto the floor tiles. The camera drops with the move to knee height; the heroine's right knee presses the side of her throat, the left hand reverse-grips her wrist, the kimura lock is set. Her face flushes red; she taps the floor to submit. No slow motion, no background music, no subtitles throughout; keep only the scrape of footsteps, fist-on-flesh impacts, the dull thud of the fall and rapid breathing."
Style notes from the same page: urban realism — "全程真实时间流速，不依赖慢动作撑场面。一组攻防通常在2-3秒内完成" (real-time speed throughout, no slow motion as a crutch; one exchange usually completes in 2–3 s), "绝不使用环绕或俯冲这类炫技运镜" (never orbit or dive camera moves); wuxia — "静、动、静的武侠节拍" (still–burst–still beat) with 1–2 "微升格" (slight over-crank) moments; comedy kung fu — sticks "几乎不真正击中主角" but pass "从鼻尖前方约2厘米掠过" (about 2 cm in front of the nose), and the wall-crash finish is one unbroken shot. The page also has full examples for 修仙 (cultivation fantasy, space-shatter and colour-dissolve transitions) and 功夫喜剧 (drunken-style comedy) — same URL.

*Physics-first fight formula (early 2026, model-agnostic)* — [tahou.com 太阳花, 2026-03-20](https://www.tahou.com/article/201168678702960645) (**older**)
"[核心对抗主体] + [物理受力与动作状态] + [漫剧环境场景] + [分镜构图与运镜] + [漫剧视觉风格与渲染]" EN: "[core opposing subjects] + [physical force and action state] + [comic-drama environment] + [storyboard composition and camera] + [comic-drama visual style and rendering]".
Wrong vs right, verbatim: "❌ 主角快速冲向敌人，连续出拳，非常厉害。 ✅ 动画场景中，主角被对手持续压制，步伐凌乱，重心不稳。在被逼退的瞬间，双腿猛蹬地面，强行反击，拳头带着整个身体的重量向前冲刺。" EN: "Wrong: the lead rushes at the enemy and punches continuously, very powerful. Right: in an animated scene the lead is being continuously suppressed by the opponent, footwork in disorder, centre of gravity unstable. At the instant of being forced back, both legs drive hard against the ground, forcing a counter, the fist charging forward with the weight of the whole body."
Weight and fatigue: "动画角色落地沉重，膝盖微屈缓冲。肩膀下沉，胸口因呼吸急促而起伏。身体明显吃力，肌肉紧绷，却咬紧牙关被迫继续发动进攻。" EN: "The animated character lands heavily, knees slightly bent to absorb. Shoulders drop, chest heaving with rapid breath. The body is visibly strained, muscles tense, yet teeth clenched, forced to keep attacking."
Camera rhythm: "动画镜头贴近角色上半身。出拳前短暂停顿（蓄力感），命中瞬间镜头快速推进并产生微震。随后慢一拍切入近景，展现气浪掀起角色的头发。" EN: "The animated camera stays close on the character's upper body. A brief pause before the punch (wind-up), on impact the camera pushes in fast with a micro-shake. Then, a beat late, cut to a close shot showing the shockwave lifting the character's hair."
Style template (hot-blooded Japanese anime): "蓝天废墟背景，两名少年进行能量对撞。主角面带坚毅与愤怒的夸张表情，拳头与对手的防御重重撞击，光效炸裂。人物动作呈现夸张的透视形变，带有动漫特有的残影与速度线。气浪翻滚，碎石浮空。运镜与风格：低角度仰拍，命中瞬间加入“黑白闪”冲击帧（Impact frames），运动模糊拉满。标准2D日漫赛璐璐平涂渲染，鲜艳高饱和度色彩，高清晰度，动漫分镜质感。" EN: "Blue sky and ruins background, two boys in an energy collision. The lead wears an exaggerated expression of resolve and anger, fist slamming heavily into the opponent's guard, light effects bursting. Character motion shows exaggerated perspective distortion with anime-style afterimages and speed lines. Shockwaves roll, rubble floats. Camera and style: low-angle upward shot, at impact add black-and-white flash impact frames, motion blur maxed. Standard 2D Japanese anime cel flat-colour rendering, vivid high-saturation colour, high definition, anime storyboard feel." Other templates on the page: ink wuxia (naming 《雾山五行》 as the texture reference), cyber webtoon, epic 3D CG. Detail boosters: facial detail "咬紧牙关（gritted teeth）、瞳孔放大（dilated pupils）"; environment damage "地面碎裂、冲击波、尘土飞扬"; onomatopoeia at the end of the prompt (SMASH, BOOM, SWOOSH) — the page says "部分先进的大模型" (some advanced models) turn these into impact effects, unverified.

*Six consistency methods ranked by cost* — [cnblogs, 2026-10-03, flagged advertorial](https://www.cnblogs.com/GEO-AI-20260729/p/23192166): "1. 固定描述复用 … 2. 角色库 / 三视图 … 3. 参考图 + 固定 seed … 4. 全能参考——图片参考管长相与服装，视频参考管动作与运镜，做多集短剧建议直接走这条路；5. Character Sheet … 6. LoRA 训练——ComfyUI + 角色 LoRA，一致性最强，适合超长系列。" EN: 1 reuse a fixed description (zero cost); 2 character library / three-view; 3 reference image + fixed seed; 4 omni-reference — image references control looks and clothing, video references control action and camera; recommended for multi-episode dramas; 5 character sheet prompt block; 6 LoRA training with ComfyUI, strongest, for very long series. Two practical details: "双人同框容易『脸融』，优先『一实一虚』构图" (two characters in frame tend to 'face-melt'; prefer one-sharp-one-soft composition) and a per-character "特征词清单" such as "黑长直 + 红绳手链 + 冷感眼神" (long straight black hair + red-string bracelet + cold gaze): "缺特征就重抽，不将就" (if a feature is missing, regenerate; do not settle).
- Chain-frame continuity (early 2026): each segment uses the previous segment's last frame as an additional reference; first sentence of any shot with the lead is "同一位主角" — [fly63](https://web.fly63.com/article/detial/13674); [Sohu](https://m.sohu.com/a/992217916_121124358) (the Sohu version says to upload "定妆照（三视图）")
- Anti-"plastic feel" at the script stage: "很多人拿到AI生成的分镜表，就直接去Midjourney或可灵等AI工具里“无脑抽卡”了，这往往会导致最终成片充满塑料感" (many people take the AI storyboard table straight into Midjourney or Kling for mindless gacha, which tends to make the final film feel plastic); remedy: use objects to speak for emotion, e.g. "特写：假千金原本高傲扬起的下巴瞬间僵硬，她头顶象征身份的纯白王冠发饰，‘咔嚓’一声裂出一道缝隙。" (Close-up: the fake heiress's proudly lifted chin stiffens in an instant; the pure-white crown hairpiece on her head, symbol of her status, cracks with a 'click'.) — [tahou.com 太阳花, 2026-03-26](https://www.tahou.com/article/201726421122526213)
- Audience fatigue signal: "精致但没记忆点" (polished but nothing memorable) has become a common complaint about "工业糖精" (industrial saccharine) AI dramas — [smzdm](https://post.smzdm.com/p/axkop464/) (sentence truncated in my extract)

### Inferences
- The fight-scene doctrine is essentially classical stunt coverage (cheated angles, reaction close-ups, one beat per setup) rediscovered as a workaround for models that smear multi-step contact choreography; it reduces retakes more than any keyword does.
- "AI feel" is treated as an over-polish problem. The countermeasures are specific physical wear, asymmetry, lens artefacts, ambient sound continuity and visible micro-behaviour; quality-tag stacking is explicitly discouraged for images, though still used as an opener for epic video prompts.

### Gaps
- No practitioner post specifically about "去AI味" for Kling, Hailuo or Vidu was found; search results said so explicitly.
- No measured before/after evidence for any trick except the small-sample Kling 4.0 and Seedance 2.5 behaviour notes in drama-skills.
- LoRA / LibLib / ComfyUI IP-Adapter-style consistency recipes were not found in this session.

---

## 5. Which Coze / Dify / ComfyUI automated workflows for batch drama production are public, and how are they structured?

### Takeaway
Public automation falls into three groups: Coze (扣子) templates and tutorial workflows (script → character refs → shots → video → voice/subtitles → export), agent "skill packs" that run inside Claude Code / Codex with file-based stage contracts, and self-hostable open-source platforms (Huobao Drama, Toonflow, drama-workshop) built from 4–12 chained LLM agents plus image/video API adapters. I found no public Dify workflow and no ComfyUI graph for drama batch production in this session.

### Cited Findings
- [SNIPPET] Coze's official "漫画视频" (comic video) template: LLM writes script and character settings → generates character reference images → splits shots → generates video, voice-over and subtitles → composes and exports; described as "低代码工作流 + 多模态 AI 模型的流水线式自动生成"; the start node accepts a novel link, novel document or plain text — [AtomGit/CSDN "扣子（Coze）漫画视频生成完整解析"](https://gitcode.csdn.net/6a067cb010ee7a33f272b5a6.html)
- [SNIPPET] Coze tutorial workflows: one-click "25宫格分镜图" — [Zhihu](https://zhuanlan.zhihu.com/p/2013297140034708534); one-click "漫剧人物角色卡" — [Zhihu](https://zhuanlan.zhihu.com/p/2018012491280589658); "5个作品，揽163.1万赞AI漫剧！Coze一键复刻" (self-reported likes) — [Juejin](https://juejin.cn/post/7620621154106671114). These are shared as node configurations and prompts inside Coze, generally not as open-source code, and some rely on third-party image/API keys
- [SNIPPET] A Juejin article describes a commercially usable, self-hostable "小说→漫剧" production system built on Coze workflows: adaptation analysis → episode planning → script → character design → storyboard → image generation and dubbing; it calls itself open source but no repository URL was visible — [Juejin "开源实战：从小说到漫剧"](https://juejin.cn/post/7676746883114811427)
- drama-workshop (jinlei665): "AI一站式短剧/漫剧生成平台", script → assets → video workflow; stack includes Doubao, Coze API and OpenAI-compatible endpoints; exposes REST endpoints such as `POST /api/scripts/analyze` (script → characters + scenes), `/api/generate/character-triple-views`, `/api/generate/scene-image`, `/api/generate/videos`, `/api/videos/merge`; scene record fields: sceneNumber, title, description, dialogue, action, emotion, characterIds, shotType (远景/全景/中景/近景/特写), cameraMovement (固定/推镜/拉镜/摇镜/跟拍). Last commit 2026-05-02 (**older**) — [jinlei665/drama-workshop](https://github.com/jinlei665/drama-workshop); [workflow prompt file](https://github.com/jinlei665/drama-workshop/blob/HEAD/drama_studio_workflow_prompt.md); intro article [AtomGit/CSDN](https://gitcode.csdn.net/69d92de90a2f6a37c59eae8f.html)
- [REPO-VERBATIM] Huobao Drama architecture: "frontend/ — Nuxt 3 + Vue 3 + TypeScript; backend/ — Hono + Drizzle ORM + Mastra AI Agents + better-sqlite3; backend/workspace/skills/ — Agent 技能定义 (SKILL.md，支持界面在线编辑); desktop/ — Electron". Each agent is a system prompt plus tools (`read_storyboard_context`, `save_storyboards` in batches of at most 8 segments with `replace_existing: true` on the first batch, `update_storyboard`, `save_character_final_prompt`, `save_character_styling_final_prompt`). Agent prompts are shipped in zh / en / ja / ko. Non-commercial licence (CC BY-NC-SA 4.0) — [huobao-drama](https://github.com/chatfire-AI/huobao-drama)
- [REPO-VERBATIM] Huobao hard rule to keep agents from narrating: "不要输出任何规划、分析、推理或解释性文本 … 输出只允许工具调用" (do not output any planning, analysis, reasoning or explanation; output may only be tool calls) — [storyboard_breaker.md](https://github.com/chatfire-AI/huobao-drama/blob/HEAD/backend/workspace/prompts/storyboard_breaker.md)
- drama-skills structure: every stage has a `stage-contract.md`; artefacts are Markdown files (《视觉设定.md》, 《图片提示词.md》, 《视频提示词.md》, 《剪辑单.md》) with stable IDs (`SHOT-EP001-002`, `MOTION-EP001-002`, `IMG-…`, `LOCK-…`, `REF-…`); a checker enforces rules such as "视频提示词时长必须与分镜一致" (video prompt duration must equal the storyboard) with a "软门禁" (soft gate: only deterministic mechanical/safety problems block); `short-drama-produce` previews image/video/voice/music jobs, runs batches only after confirmation, supports resume, and caps 16 reference assets per task (heavier shots go to manual external submission) — [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills); [seedance-2.5.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-video-prompts/references/seedance-2.5.md)
- [REPO-VERBATIM] Rule levels used in drama-skills to separate hard checks from taste: `structural_invariant`, `reviewed_invariant`, `craft_default`, `taste_option` — [rubric-visual-motion.md](https://github.com/zenstory-ai/drama-skills/blob/HEAD/skills/short-drama-review/references/rubric-visual-motion.md)
- Toonflow: canvas-based ("无限画布") platform with an agent workflow skill (`v118workflow`) and SOP libraries for other video genres; can connect ComfyUI as a backend; available on GitHub, Gitee and AtomGit; 22 UI languages — [HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app)
- MapleShaw skill: prompt-generation skill with an optional step to call the `dreamina` CLI to submit generations, plus a storyboard-sheet-driven path: ≤4 panels and ≤15 s → one multi-timestamp prompt ("4 格 × 单格 3.5s = 14s"); ≥5 panels → one independent 4–6 s prompt per panel plus an edit list ("16 格 × 单格 4s = 64s 总片长（剪辑后建议 30-45s 成片）"); ≥45 s projects → 25-beat table then 5×5 prompt matrix, generating P0 frames first (climax 17–19, opening 01, ending 25) — [MapleShaw/seedance2.0-prompt-skill](https://github.com/MapleShaw/seedance2.0-prompt-skill); [storyboard-driven.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/storyboard-driven.md); [production-pipeline.md](https://github.com/MapleShaw/seedance2.0-prompt-skill/blob/main/references/production-pipeline.md)

**Second pass — Coze node structure read on the page [PAGE READ]** — [AtomGit/CSDN 锅巴77, 2026-05-15](https://gitcode.csdn.net/6a067cb010ee7a33f272b5a6.html) (community write-up with 1,004 views; **mid-2026, older**; model names as printed, not verified)
- Four-step official flow: "剧本 & 人设生成 → 统一人物形象 → 分镜设计 → 视频成片合成" (script and character settings → unified character look → storyboard design → final video composition).
- Seven nodes: "1. 开始节点（输入层）" — inputs: theme, style (Japanese/Chinese comic), duration, characters, plot type (甜宠 / 悬疑 / 逆袭 / 推文), reference style image; accepts a novel link, novel document or plain text. "2. 大模型节点 1：剧本创作" — system prompt constraints: "输出漫画短剧剧本，分场景 / 定义人物外貌、发型、服装、神态 / 确定整体画风、色调、节奏"; outputs structured JSON (script, character settings, style keywords). "3.（关键）人物一致性节点" — generates a fixed character reference image from the character keywords, reused by every later shot. "4. 大模型节点 2：分镜拆解" — splits into N shots ("9/12/16 分镜最常用"), each with a detailed picture prompt (composition, action, scene, light, style), camera move, shot duration, line/narration, subtitle; outputs a standardised shot array. "5. 批量生图 / 生视频节点" — batch stills first, then stills into the video model for motion. "6. 音频生成节点" — narration/character voices, BGM, SFX, auto-aligned to each shot's duration. "7. 视频合成节点" — concatenates shot videos, overlays subtitles and audio, renders MP4.
- Model stack as printed on the page: storyboard/script "Seedream 4.5 多模态大模型" (this is normally an image model, so the attribution looks wrong), video "Seedance 1.5 Pro", voice "豆包语音 2.0".
- Tuning tips from the page: "视频时长：单镜头 5–8 秒最佳，太长容易崩坏" (5–8 s per shot is best); shaky camera → add "缓慢平稳运镜，无剧烈晃动" (slow steady camera, no violent shaking); flat plot → constrain the script node with "强冲突、短节奏、对话精简" (strong conflict, short rhythm, concise dialogue); audio/picture drift → define each shot's duration strictly; blurry → add "高清、8K、细腻线条、赛璐璐上色".
- Juejin pages (both Coze articles) returned JavaScript shells and remain snippet-only; no Coze workflow export file or Dify/ComfyUI graph was obtained in the second pass either.

### Inferences
- The automation frontier in Dec 2026 is agent skill packs with file-based contracts and reviewable gates (drama-skills updated 2026-12-01; Huobao v5 moved its prompts into editable SKILL.md files), not no-code Coze graphs. Coze remains the entry-level route promoted in tutorials and for single-purpose generators (character card, 25-panel sheet).
- All serious tools insert human confirmation before spend (drama-skills "runs in batches only after confirmation"; MapleShaw "等待用户确认"), which matches the cost data in section 3: compute is now the largest controllable cost.

### Gaps
- No public Dify drama workflow and no shareable ComfyUI workflow JSON was found; Toonflow only states ComfyUI can be connected.
- Coze workflow node-level structure (node types, batch nodes, Jianying draft plugins) could not be documented: the dedicated search did not run (budget exhausted) and the tutorial pages could not be opened.
- GitHub star counts could not be read via API for most repos (only drama-skills' page figures were captured); Gitee-only projects were not surveyed.
- Jimeng/Dreamina's own built-in drama agent and other commercial "one-click drama" tools (pricing, limits, output quality) were not covered by any reachable source.
