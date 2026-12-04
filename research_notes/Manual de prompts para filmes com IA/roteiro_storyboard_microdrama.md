# LLMs for writing and pre-production of AI films, novelas and vertical microdramas (state as of December 2026)

> **Read this first: how these notes were sourced.**
> This session's network only allowed `raw.githubusercontent.com` and `cloud.google.com`. Every other host (Filmustage, StudioBinder, Kapwing, Meio & Mensagem, Senal News, Reddit, OpenAI cookbook, Anthropic docs, Intercom papers, etc.) was blocked.
> - **[OPENED]** = I downloaded and read the primary file; quoted text is verbatim.
> - **[SNIPPET]** = the claim comes from a web-search result summary only; the page itself could not be opened. Treat wording and numbers as unverified against the original and re-check before publishing.
> - Verbatim prompt templates below therefore come almost only from GitHub repositories and Google's Veo guide. Blog-published ChatGPT prompt packs (qwe.edu.pl, wavespeed.ai, genra.ai, invideo.io) and Reddit/custom-GPT prompts could **not** be copied.
> - Search results were dated up to 30 Nov 2026, so market data reflects late 2026.

---

## 1. Format rules of vertical microdramas in 2026, and market size (global, Brazil, AI-generated)

### Takeaway
The working format is 60–120 second vertical (9:16) episodes, 30–100 episodes per series, a hook in the first 1–5 seconds, a cliffhanger at the end of every episode, a micro-arc every 3–5 episodes and a paywall somewhere between episode 5 and 10. Market estimates for 2026 range from $7.8bn to $20bn depending on scope; Brazil is the largest Latin American market, and AI now produces the large majority of new titles (90%+ in China, roughly two-thirds to three-quarters of new titles outside China), although very few of them reach an audience.

### Cited Findings

**Format rules (episode length, count, pacing)**
- [OPENED] Open-source skill `short-drama-factory` v6.0 (Chinese, Douyin/Hongguo-oriented, dated 2026-12) defines three formats: standard 90–120 s per episode, at most 2 locations, 30–60 episodes ("精品主推", quality tier) or 60/80/100; long format 150–195 s, at most 3 locations, 30/40/50 episodes, with a mandatory mid-episode mini-hook at about 90 s; manju (AI comic drama) 60–90 s, 60/80/100 episodes. Standard-format script body is 480–850 Chinese characters per episode. Community tool, not a platform rule. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)
- [OPENED] Same skill: each episode advances in a "15-second gear change, four beats" pattern (单集15秒换挡四拍推进); the first 3 seconds and the cliffhanger may not use monologue or voice-over; one emotional conflict must close within 30 episodes (10–15 in long format); the first three episodes follow a fixed "five-step fast entry" beat card; the outline step plans "paywall / retention checkpoints" (付费墙/留存卡点). — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)
- [OPENED] `Hao0321/ai-short-drama` explicitly warns against treating 60–100 episodes as a universal default ("不把 60–100 集當全域預設") and says episode length and count depend on platform and business model. It gives two beat maps (copied verbatim in section 3) for 30–60 s social-discovery episodes and 60–120 s app episodes, and says "每 3–5 集完成一個 micro-arc" (one micro-arc every 3–5 episodes). — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md), [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
- [OPENED] `nolanx-ai` hook skill: "The first 1-3 seconds must deliver conflict, danger, accusation, reversal, desire, shock, or unstable emotion." and "Prefer a visible framing or action change roughly every 2 seconds unless a longer take increases pressure." — [short-drama-hook-engineering SKILL.md](https://raw.githubusercontent.com/nolanx-ai/nolanx.ai/HEAD/skills/short-drama-hook-engineering/SKILL.md)
- [SNIPPET] Filmustage: timing skeleton for a 90-second episode with a hook in the first 3 seconds, a mid-climax, a reveal and a closing cliffhanger; "episodes 1–10 are free; the paywall typically triggers at episode 10 (some apps gate at 5–8)"; major reveals should land 1–2 episodes after thresholds, not at them. — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [SNIPPET] Bookishelf guide: paywall cliffhanger around episode 10 ("half a reveal, no answer"), and keep a smaller cliffhanger after the paywall because paying viewers can still leave. — [Bookishelf](https://www.bookishelf.com/?p=39303)
- [SNIPPET] StudioBinder: use standard screenplay format with clear episode labels; "if the cliffhangers don't escalate, the season won't either". — [StudioBinder](https://www.studiobinder.com/blog/micro-drama-script/)
- [SNIPPET] WaveSpeed guide: the cold open is the first 3 seconds and must land one of three things: a face reacting, a shock line of dialogue, or a reveal already in motion. — [WaveSpeed](https://wavespeed.ai/blog/ai-guides/write-a-vertical-ai-short-drama-script-that-ends-on-a-cliffhanger/)
- [SNIPPET] Episode length 1–3 minutes (Film Threat), 60-second parts (NPR, March 2025, older), seasons of 20 to 100+ episodes (InkTip), 50–100 episodes per series (vendor blog); published examples include an 85-part and a 76-episode series. — [Film Threat](https://filmthreat.com/features/what-are-the-characteristics-of-vertical-micro-dramas-key-insights-on-length-and-format/), [NPR](https://www.npr.org/2025/03/19/nx-s1-5330470/micro-drama-soap-opera-app), [InkTip](https://www.inktip.com/article_single.php?a_id=259)
- [SNIPPET] No official ReelShort or DramaBox writer guidelines were found on the open web; the "freeze-frame between seconds 55–58" retention claim and an "85% creator revenue share" figure circulate on blogs without sources. — [dev.to ReelShort creator guide](https://dev.to/cartney/reelshort-creator-guide-2026-the-algorithm-playbook-most-creators-miss-1jf9)

**Tropes that perform**
- [SNIPPET] Commonly listed top tropes: CEO/billionaire romance, revenge, second-chance love, werewolf/fated mates, enemies-to-lovers. Most-cited hit: "The Double Life of My Billionaire Husband" (reported 500M+ views on ReelShort, 2023, secondary sources). — [StudioBinder](https://www.studiobinder.com/blog/micro-drama-script/), [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [SNIPPET] Sixth Tone: a writer's account that executives want "feel-good" wish-fulfilment on familiar tropes (single testimony, not a platform rule). — [Sixth Tone](https://www.sixthtone.com/news/1017576/script-change%3A-the-writers-trading-movie-dreams-for-bite-size-dramas)
- [OPENED] `ai-short-drama` genre engines (Chinese-market, community): fake-weakling-true-master (假廢物真強者／扮豬吃虎), war-god/king returns (戰神／王者歸來), rebirth, system, hidden identity, real-vs-fake heiress (真假千金), apocalypse, cultivation, rule-horror. Its "seven asymmetries" (what the audience knows and characters do not): identity, information, rules, resources, ability, morality, time. Formula quoted verbatim: "爆款候選 = 熟悉情緒承諾 × 權力／資訊差 × 升級跑道 × 具體新鮮機制 × AI 可視化優勢 × 可連載生產性". — [genre-engines.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/genre-engines.md)
- [OPENED] `short-drama-factory` marks dragon-king, tycoon, rebirth and flash-marriage tracks (龙王/神豪/重生/闪婚) as "overseas keep / restricted in China" after a 1 Dec 2026 Chinese regulator campaign against homogeneous titles, wealth-flaunting tropes and content harmful to minors. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)
- [SNIPPET] Owl & Co / Holywater "State of Microdrama 2026" (23 Jul 2026; My Drama data plus a 2,737-user survey): genres are expanding beyond romance; horror and thriller are identified as underserved; male share of My Drama MAU rose from 1.1% to 30.3% in seven quarters; weekly peak is Sunday 8–10 pm local; the average fan keeps 3.1 microdrama apps. — [Advanced Television](https://www.advanced-television.com/2026/08/13/forecast-vertical-video-to-hit-150bn-in-revenue-in-2026/), [Holywater](https://www.holywater.tech/blog/holywater-tech-and-owl-co-publish-first-industry-report-on-the-vertical-series-audience)
- [SNIPPET] Omdia (Oct 2026): men are 54% of UK microdrama users and 47% across surveyed markets. — [Omdia](https://omdia.tech.informa.com/pr/2026/oct/men-account-for-54percent-of-uk-microdrama-users-challenging-industry-assumptions)

**Market size (figures differ by scope; do not add or compare directly)**
- [SNIPPET] Media Partners Asia (26 Nov 2026): global microdrama revenue about $20bn in 2026, up 24% year on year, China about 76%; outside China $2.7bn in 2025 and $3.6bn in 2026; profits "remain elusive outside China". — [Senal News](https://senalnews.com/en/data/microdrama-market-to-reach-us20-billion-in-2026-mpa-reports), [Screen Daily](https://www.screendaily.com/news/microdrama-revenues-hit-20bn-in-2026-but-profits-remain-elusive-outside-china/5222807.article)
- [SNIPPET] Omdia: $11bn in 2025 and $14bn in 2026, about 21.5% from outside China; Deloitte: $7.8bn (in-app spending only). — [Seu Dinheiro](https://www.seudinheiro.com/2026/lifestyle/novelas-verticais-o-que-e-a-febre-dos-microdramas-que-ja-movimenta-11-bilhoes-sama/), [Marketing-Interactive](https://www.marketing-interactive.com/microdrama-market-set-to-hit-us-32b-by-2031)
- [SNIPPET] Owl & Co: the whole "vertical video economy" outside China is put at $150bn in 2026 (+41%), of which dedicated microdrama apps are $4bn. — [TheWrap](https://www.thewrap.com/industry-news/industry-trends/microseries-economy-report-2026-ai-verticals/)
- [SNIPPET] International app share (MPA): ReelShort about 29%, DramaBox 21%, DramaWave 13%, NetShort 10%. — [Indian Television](https://indiantelevision.com/iworld/reelshort-set-to-cross-1-bn-as-micro-drama-market-gathers-pace/)
- [SNIPPET] Thin profits: DramaBox 3.2% net margin in 2025; ReelShort lost $12m in 2025 and reportedly made about $8m in Q1 2026. Sensor Tower puts Q1 2026 category in-app revenue near $750m, with ReelShort and DramaBox near $140m each. Apptopia reports DramaBox in-app revenue fell about 40% over H1 2026. — [Net Influencer](https://www.netinfluencer.com/microdrama-market-projected-at-20b-usd-in-2026-as-profits-lag-outside-china/), [Imagine.art](https://www.imagine.art/insights/microdrama-market), [Apptopia](https://apptopia.com/en/?p=26052)

**AI-generated dramas**
- [SNIPPET] China: over 95% of 128,000 new micro-dramas in Q1 2026 were AI-made (Caixin, 1 Jun 2026); 490,000 AI micro-dramas released in nine months (Business Today, 29 Nov 2026); only about 0.5% achieved commercial success or wide reach; Xataka: 470 AI series a day, 99.9% reach nobody. — [Caixin](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html), [Business Today](https://www.businesstoday.com.my/2026/11/29/china-releases-490000-ai-micro-drama-in-nine-months-serving-850-million-cumulative-viewers/), [Xataka](https://www.xataka.com/streaming/china-se-producen-470-series-hechas-ia-al-dia-99-9-ellas-no-llega-a-nadie)
- [SNIPPET] Outside China: MPA counts 440,000 new titles listed on apps in 2026, 75% AI-generated; Owl & Co says two-thirds of the top 20 microdramas released outside China were AI-generated (narrower sample). — [Senal News](https://senalnews.com/en/data/microdrama-market-to-reach-us20-billion-in-2026-mpa-reports), [MediaPost](https://www.mediapost.com/publications/article/419582/)

**Brazil**
- [SNIPPET] Brazil is the largest Latin American microdrama market with 24 million monthly active users in 2025 (Omdia with Sensor Tower data). Latin America had the fastest install growth in Q1 2026, +913% year on year (Adjust with Sensor Tower), and 355 million downloads in H1 2026 (eMarketer/Sensor Tower). — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/apps-de-microdramas-crescem-913-na-america-latina), [Adjust](https://www.adjust.com/blog/short-drama-apps-report/), [Senal News](https://senalnews.com/es/data/brasil-y-mexico-lideran-el-boom-latino-del-microdrama-en-america-latina-)
- [SNIPPET] Globo's first vertical novela, "Tudo por uma Segunda Chance": 50 chapters of 2–3 minutes (max 3 min), released in weekly blocks of 10 on TikTok, Instagram, Facebook, X and YouTube, on Globoplay from 12 Dec 2025, sponsored by Santander (one outlier source says 60 episodes). Globo says its "novelinhas" reached 25% of Globoplay's subscriber base and announced five more titles; Natura sponsored the second one. — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/a-estrategia-da-globo-com-as-novelas-verticais), [A Tarde](https://atarde.com.br/televisao/capitulos-de-3-minutos-veja-como-funciona-a-novela-vertical-da-globo-1369793), [Meio & Mensagem (novelinhas)](https://www.meioemensagem.com.br/midia/novelinhas-movimentam-area-comercial-dos-veiculos)
- [SNIPPET] Kwai's TeleKwai: episodes of up to 2 minutes, vertical; special miniseries of 10 episodes (2024 note, older); over 100 billion cumulative views since 2022 and about 5 million views per miniseries; since Sep 2026 brands can license episodes for three months. Kwai says the format takes about 20% of all investment in vertical formats in Brazil. — [ABC da Comunicação](https://www.abcdacomunicacao.com.br/?p=265786), [Senal News](https://senalnews.com/es/data/kwai-definio-cuatro-tendencias-que-impulsaran-el-ecosistema-de-videos-cortos-en-2026), [Meio & Mensagem](https://www.meioemensagem.com.br/midia/marcas-poderao-licenciar-mininovelas-do-kwai)
- [SNIPPET] Other Brazilian moves in 2026: TikTok launched the PineDrama app in Brazil and the US; Tele Tele is described as the first national vertical-drama platform; Endemol Shine Brasil partnered with Fábrica (including two vertical novelas for Globoplay); Globo is studying a short-video app, "Globopop"; SBT also has "novelinhas". — [Fast Company Brasil](https://fastcompanybrasil.com/tech/gosta-de-acompanhar-novelas-nas-redes-sociais-confira-novidade-do-tiktok/), [Meio & Mensagem](https://www.meioemensagem.com.br/midia/endemol-e-fabrica-criam-projeto-de-novelas-verticais), [Tecmundo](https://www.tecmundo.com.br/mercado/410049-globo-planeja-lancar-app-para-celular-de-videos-curtos-na-vertical.htm)
- [SNIPPET] AI in Brazil: Kling was reported as planned for Brazil to help TeleKwai creators with costumes, props and sets (a plan, not confirmed production). — [Mobile Time](https://www.mobiletime.com.br/?p=845466)

### Inferences
- A safe default brief for an LLM in December 2026: 9:16, 60–120 s per episode, 30–60 episodes, hook within 3 s, one dominant turn per episode, cliffhanger every episode, micro-arc every 3–5 episodes, paywall cliffhanger at episode 8–10 with the reveal paid off 1–2 episodes later. Then override per platform.
- Brazilian broadcaster output (Globo 2–3 min × 50 chapters; TeleKwai up to 2 min) runs longer per episode and shorter per season than the ReelShort-style 60–90 s × 60–100, and it is funded by sponsors and brand licensing rather than per-episode paywalls. A Brazilian AI novela aimed at social feeds therefore needs sponsor-friendly cliffhangers, not coin-paywall placement.
- Because AI supply is flooding the market and almost none of it finds viewers, the differentiator the sources point to is premise freshness and serial craft, not production volume.

### Gaps
- No official ReelShort/DramaBox/Kwai writer guideline document could be found or opened.
- No sourced data on completion rate, episode-1 retention, or revenue share by trope.
- No sourced figure for Brazil's microdrama revenue in 2026 (one older Convergência Digital projection of "$1.5bn / half of non-China revenue" is unconfirmed and looks inconsistent with MPA's $3.6bn total; do not use). No confirmed Brazilian AI-generated novela case with numbers.
- Variety, Deadline and Hollywood Reporter pages could not be opened.

---

## 2. Telenovela structures (ganchos, núcleos, escaleta, sinopse) and how to turn them into LLM prompts

### Takeaway
Brazilian novela writing is organised around a sinopse that already names the núcleos, an escaleta where the real scene planning happens, chapters built as a "fishbone" in which every scene points to the final gancho, and a known long-run curve (seduce in the first 20 chapters, first big turn near chapter 50, sag near chapter 80). These map directly onto a chained set of LLM prompts, but I found no published Portuguese prompt templates for novela writing, so the templates below are my own proposals.

### Cited Findings
- [SNIPPET] Gancho: an Intercom paper ("Importância e função dramática do gancho na telenovela") states the gancho sets the rhythm and movement of the script and that end-of-chapter ganchos are the strongest; the scene is cut at a point of tension and resumed the next day. — [Intercom/Portcom](http://www.portcom.intercom.org.br/pdfs/7ead5fcafc9912c1f3202cd9603a6f9d.PDF)
- [SNIPPET] Ganchos have a weekly hierarchy: weekday ganchos and a stronger one for the last chapter of the week (Saturday); many chapter-to-chapter ganchos stretch the story. — [Humanidades & Inovação (Unitins)](https://revista.unitins.br/index.php/humanidadeseinovacao/article/view/4658/2148)
- [SNIPPET] Sinopse and núcleos: the sinopse carries the main story and the parallel ones and already indicates the dramatic núcleos that support the structure (UFRJ study); novela courses teach a "mapa dos núcleos" showing who knows whom and each character profile. — [UFRJ (Rodrigues)](https://pantheon.ufrj.br/bitstream/11422/23702/1/DGabriela%20Rodrigues.pdf), [Roteiros e Narrativas](https://roteirosenarrativas.com.br/curso-roteiro-para-novela/)
- [SNIPPET] Why núcleos exist: different núcleos make daily production of long chapters possible, and the novela replays the repercussion of events across núcleos so the occasional viewer can follow. — [Meio & Mensagem (Rosane Svartman)](https://www.meioemensagem.com.br/midia/rosane-svartman-sociedade-foi-o-agente-transformador-das-novelas)
- [SNIPPET] Chapter structure: courses teach the "espinha de peixe" (fishbone), where everything in the chapter moves toward the gancho, plus balancing the chapter with comic relief. — [ABC Cursos de Cinema](https://abcinecursos.org.br/roteiro-novela/), [Roteiros e Narrativas](https://roteirosenarrativas.com.br/curso-roteiro-para-novela/)
- [SNIPPET] Escaleta: the intermediate document between sinopse and final text; a UFRGS study says the creative scripting happens in the escaleta; courses distinguish open and closed escaleta and "balizadores" of production (checking loose ends and continuity errors). Spanish-language sources define escaleta as a longer summary than the sinopse that already indicates the blocks. — [UFRGS (Severo)](https://lume.ufrgs.br/bitstream/handle/10183/169827/001046919.pdf?sequence=1&isAllowed=y), [CEU repositorio](https://repositorioinstitucional.ceu.es/bitstream/10637/16128/3/Figuero_Guion_CEUEd_2013.pdf)
- [SNIPPET] Scale and long-run curve: a chapter averages 34 scenes (citing Lopes 2003, older); writing happens in blocks of chapters; the author must seduce the audience in the first 20 chapters; from chapter 30 the team discusses where the story goes; around chapter 50 comes the first big turn; around chapter 80 the "barriga" (sag) usually begins. — [UEG anais](https://www.anais.ueg.br/index.php/sau/article/view/2670/1676), [PUC-Rio](https://www.maxwell.vrac.puc-rio.br/11172/11172_5.PDF)
- [SNIPPET] Authorship: a lead author with collaborators producing one chapter a day on short deadlines (course material, not academic). — [Roteiros e Narrativas](https://roteirosenarrativas.com.br/curso-introducao-ao-roteiro-de-novela/)
- [SNIPPET] Forbes Brasil (Dec 2025, older): algorithm logic from TikTok and doramas became a model for Brazilian dramaturgy. — [Forbes Brasil](https://forbes.com.br/forbes-mkt/2025/12/do-tiktok-ao-dorama-como-a-logica-dos-algoritmos-virou-modelo-para-a-dramaturgia-brasileira/)
- [OPENED] Microdrama equivalents of novela tools exist in the open-source skills and can be borrowed: Premise Contract, Reveal Ladder, Antagonist Ladder, Payoff Debt Ledger, Foreshadow Ledger, per-episode State Delta (all quoted in section 3). — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

### Inferences
- Mapping novela to microdrama: capítulo = episode; gancho de capítulo = episode cliffhanger; gancho de sábado = paywall or block-end cliffhanger (Globo releases in blocks of 10, so chapters 10/20/30/40 are natural "Saturday" ganchos); núcleos shrink from 4–6 in a TV novela to 2–3 in a 50-chapter vertical novela, because a 2–3 minute chapter cannot rotate more; "repercussão" scenes become the 0–5 s re-entry beat.
- The novela curve (20 / 30 / 50 / 80 of roughly 150+ chapters) can be scaled proportionally: in a 50-chapter vertical novela, hook the audience by chapter 6–7, first big turn near chapter 16–17, and plan a second engine near chapter 26–27 to avoid the barriga.

**Proposed prompt chain in Portuguese (my own synthesis; NOT published by any source; untested)**

```text
[1 — SINOPSE E NÚCLEOS]
Você é autor-titular de novela brasileira escrevendo para o formato vertical (9:16).
Formato: {N} capítulos de {duração} cada, liberados em blocos de {10}.
Premissa: {logline}.
Entregue:
1. Sinopse em até 400 palavras com trama central e no máximo 2 tramas paralelas.
2. Mapa dos núcleos (máx. 3): nome do núcleo, cenário fixo, personagens, função dramática
   (central / cômico / romântico), e quem sabe o quê sobre quem.
3. Para cada personagem: desejo, medo, segredo, e a frase que só ele diria.
4. Escada de revelações: qual segredo cai em qual bloco de capítulos.
5. Gancho de fim de bloco (o "gancho de sábado") para cada bloco de 10 capítulos.
Não escreva diálogos ainda.
```

```text
[2 — ESCALETA DO BLOCO]
Com base na sinopse e no mapa de núcleos aprovados, escreva a escaleta fechada dos capítulos {X} a {Y}.
Para cada capítulo: (a) cena de reentrada que retoma o gancho anterior em até 5 segundos;
(b) 3 a 5 cenas numeradas, cada uma com: núcleo, cenário, personagens, o que muda
(quem manda, quem sabe, quem confia, quem tem a prova); (c) o gancho final e seu tipo
(revelação, decisão, prazo, colisão de identidades, virada).
Estrutura espinha de peixe: toda cena do capítulo precisa empurrar para o gancho.
No máximo 2 cenários e 3 personagens com fala por capítulo. Marque as pontas soltas abertas e fechadas.
```

```text
[3 — CAPÍTULO]
Escreva o capítulo {N} a partir da escaleta. Duração-alvo {90} segundos:
no máximo {180} palavras de fala no total, falas de até 12 palavras, uma ação por cena.
Abra no conflito já em andamento (sem apresentação). Termine cortando no ponto de maior tensão.
Ao final, liste: estado antes → evento → estado depois, e a dívida dramática aberta ou paga.
```
- The word caps in template 3 derive from the 2.5 words/second planning rate in section 5 (English figure; Portuguese speech rate was not sourced and should be tested).

### Gaps
- None of the academic papers or course pages could be opened; details (types of gancho taxonomy, escaleta layout, pages per chapter, collaborator roles) are unverified beyond snippets.
- No Portuguese or Spanish LLM prompt templates specific to telenovela writing were found.
- No Save the Cat material was retrieved; its beat sheet is not covered here.
- No source for Portuguese words-per-second speech rate in AI lip-sync.

---

## 3. Verbatim prompt templates and system prompts (script generation, scene to shot list, shot-by-shot video prompts, JSON schemas); who published them; evidence

### Takeaway
The best-documented open templates in late 2026 are packaged as agent "skills" (SKILL.md files for Claude Code/Codex) rather than custom GPTs: `ai-short-drama` and `short-drama-factory` for the writing stage, and `DirectorSKILL` for script-to-shots-to-prompts. The only comparative evidence found is one community blind evaluation (Oct 2026) in which four screenwriting skills beat a no-skill baseline, with notable caveats.

### Cited Findings

**3.1 Evidence of results (community benchmark)**
- [OPENED] `awesome-short-drama-skills` lists "121 skill projects + 16 related open-source platforms · metadata updated 2026-11-30". Round 1 (2026-10-18): 10 screenwriting skills plus a no-skill control each wrote the same brief 3 times, judged blind by two AI reviewers (Opus and GPT). Four beat the control in all 3 runs: `zenstory-ai/drama-skills`, `Shanyin-ai/shanyin-screenwriting-master`, `jtydhr88/screenwriting-skills`, `adoria111/emma-screenwriting-skills`. All four are flagged for weak or "understated" episode-ending hooks. Stated limits: reviewers disagreed on hooks ("Opus often preferred the control and GPT did the opposite"), only one model was tested (claude-opus-5-5), judges were AIs not audiences, and "Every skill's drafts carry numbering and checklists that must be deleted before AI production." — [awesome-short-drama-skills README.en.md](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)
- [OPENED] Round 2 (2026-10-20), premises for a revenge-fantasy story: top three were `Tomsawyerhu/Chinese-WebNovel-Skill`, `lingfengQAQ/webnovel-writer`, `Hao0321/ai-short-drama`; the no-skill control placed 9th of 12, with 3 skills below it; reviewers disagreed on 63 of 198 pairs. — [same README](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)
- Note: the list's maintainer also runs a paid script site, disclosed in the README. — [same README](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)

**3.2 Concept / premise template (verbatim; original language: field names English, document Traditional Chinese)** — publisher: Hao0321, [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

```text
Audience:
Surface / format:
Public identity:
Hidden truth or advantage:
Core injustice / pressure:
Immediate desire:
Irreversible season goal:
Audience promise:
Fresh mechanism:
AI-native visual promise:
Why the hero cannot reveal everything now:
Season question:
End transformation:
```

- [OPENED] Greenlight score, 8 dimensions scored 0–5: Instant legibility, Emotional voltage, Escalation runway, Reveal runway, Freshness, AI-native spectacle, Production repeatability, Compliance / IP. Suggested threshold: total ≥30/40 before a pilot; if Freshness, Escalation runway or Production repeatability is below 3, fix the concept first. The author labels this an internal heuristic, not a platform algorithm. — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

**3.3 Series bible and character bible structure (verbatim list, Traditional Chinese with English labels)** — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

```text
- Premise Contract：公開身份、隱藏真相、核心不公、觀眾承諾、季問題、新鮮變量
- Character Bible：欲望、恐懼、錯誤信念、能力／資源、關係、表演與聲線錨
- World／System Rules：能做什麼、不能做什麼、成本、升級條件、漏洞
- Reveal Ladder：技能 → 資源 → 人脈 → 身份 → 世界真相
- Antagonist Ladder：身邊羞辱者 → 地方守門人 → 組織權力 → 幕後鏡像敵人
- Payoff Debt Ledger：每次羞辱／承諾何時償還
- Entity Registry：角色、場景、道具、服裝、傷勢、聲音的固定 ID
```
(Translation: Premise Contract = public identity, hidden truth, core injustice, audience promise, season question, fresh variable. Character Bible = desire, fear, false belief, ability/resources, relationships, performance and voice anchors. World/System Rules = what it can and cannot do, cost, upgrade conditions, loopholes. Reveal Ladder = skill → resources → connections → identity → world truth. Antagonist Ladder = nearby humiliator → local gatekeeper → organisational power → hidden mirror enemy. Payoff Debt Ledger = when each humiliation/promise is repaid. Entity Registry = fixed IDs for characters, locations, props, costumes, injuries, voices.)

- [OPENED] Antagonist ladder verbatim: "E1 近身羞辱者：能立刻傷害日常 / E2 守門人：掌握機會、名譽或資源 / E3 組織權力：能改規則 / E4 幕後對手：理解主角能力並主動反制 / E5 鏡像敵人：與主角相似，但做出相反道德選擇". — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
- [OPENED] Payoff Debt template verbatim (English): — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

```text
Debt ID:
Opened episode:
Injustice / promise:
Audience expected payoff:
Due window:
Escalation beats:
Paid episode:
Payoff changes what:
```
Rules attached: at least one small debt opened in E1 is repaid in E2–E3; the same kind of humiliation may repeat at most once.

**3.4 Season outline (verbatim, Traditional Chinese)** — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

Micro-arc (every 3–5 episodes): `Setup debt → attempts → local payoff → consequence → higher-order question`

30-episode reference skeleton (verbatim table rows):
```text
1–3    Premise proof；第一個小爽點
4–6    局部勢力與第一盟友；R1
7–10   第一公開勝利；E1 結束、E2 登場
11–15  主角主動布局；代價首次傷及關係；R2
16–20  中點錯勝／身份逼近暴露；E3
21–24  反派學習並反制；主角失去原優勢
25–27  R3／R4 重解前情；終局選擇形成
28–30  償還主要爽債、解 season question、保留下一季新問題
```
(Translation: 1–3 premise proof and first small payoff; 4–6 local power and first ally; 7–10 first public victory, first enemy ends and second appears; 11–15 hero plots actively, cost first hurts a relationship; 16–20 midpoint false victory / identity nearly exposed; 21–24 villain learns and counters, hero loses the advantage; 25–27 reveals reinterpret earlier events, final choice forms; 28–30 repay main debts, answer the season question, leave a new one.) The source adds that 60 episodes is not each row doubled: add a second character arc, a second institutional layer or a mid-season world turn.

- [OPENED] Pilot-first rule: write a 3–5 episode pilot first (E1 proves the premise and the secret gap, E2 delivers the first small payoff but raises risk, E3 completes the first public reversal); "不可一次生成整季台詞後直接投產" (do not generate a whole season of dialogue and send it straight to production). — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

**3.5 Episode beat sheets (verbatim)** — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md), [SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

Social-discovery version, 30–60 s:
```text
0–3s   Cold open：視覺不公、異常結果或危機已發生
3–12s  Context under pressure：只補理解當下選擇所需資訊
12–35s Escalation：對手加碼，主角不能退
35–50s Turn + payoff/progress：權力／資訊／關係不可逆改變
最後 3–7s Cliffhanger + end image
```
App / serial version, 60–120 s:
```text
0–5s    重接上一集 + 新刺激，不完整重播
5–25s   新壓力與本集目標
25–65s  行動、阻礙、選擇
65–95s  Turn 與局部回收
最後 5–10s 新資訊／新危機／揭露門檻
```
Per-episode structure:
```text
Cold open：衝突已發生，不從起床／自我介紹開始
Pressure：對手加碼，主角必須選
Turn：資訊、權力或關係發生不可逆變化
Payoff / Progress：償還一筆爽債，或明確逼近償還
Cliffhanger：切在新資訊／新危機／即將揭露前，不是假裝卡住
State Delta：本集結束後，世界有哪些事永久改變
```
The source states the second counts are a drafting heuristic: if dialogue is heavy, physics complex or emotion needs a pause, cut events rather than speed up speech.

- [OPENED] Eight cliffhanger types (verbatim labels): Recognition, Evidence, Decision, Reversal, Deadline, Identity collision, Rule exception, Emotional truth. "Fake cliffhangers" to avoid: cutting a normal line in half; the next episode's first second proves there was no consequence; every episode ends with "the big shot just reached the door"; characters could resolve it in one sentence but collectively stay silent; recap eats most of the next episode. — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
- [OPENED] Scene check: each scene must change at least one of: who holds power, who knows what, who trusts whom, who owns the object/evidence, goal or cost, space and safety. — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

**3.6 Hook system prompt (verbatim, English, complete body)** — publisher: nolanx-ai, [SKILL.md](https://raw.githubusercontent.com/nolanx-ai/nolanx.ai/HEAD/skills/short-drama-hook-engineering/SKILL.md)

```text
# Short Drama Hook Engineering

Use this skill when the piece must win attention immediately.

## Hook Rules
- The first 1-3 seconds must deliver conflict, danger, accusation, reversal, desire, shock, or unstable emotion.
- Start as late as possible in the action. Skip warm-up exposition.
- Open on the strongest playable behavior, not neutral atmosphere.

## Editorial Rhythm
- Every clip needs a clear shape: hook, escalation, exit bridge.
- If the beat relaxes, add a reaction turn, interruption, reveal, or power shift.
- Prefer a visible framing or action change roughly every 2 seconds unless a longer take increases pressure.

## Writing Heuristics
- Use verbs that can be performed on camera.
- Put pressure on the protagonist quickly.
- Make the last beat pull the viewer into the next clip.

## Avoid
- long setup before conflict
- generic beauty shots at the opening
- dialogue that explains instead of colliding
```

**3.7 Script-doctor / dialogue polish modes** — `short-drama-factory` exposes slash commands: `/立项大纲` (greenlight outline), `/全剧大纲` (full-season rhythm with paywall checkpoints), `/分集规划 1-10` (episode planning), `/写剧本 第N集` (write episode), `/剧本医生` `/精修` (script doctor: "问题卡诊断 + 台词七维重构 + 去括号常态套话", i.e. problem cards, seven-dimension dialogue rebuild, removal of stock phrases), `/连写` (batch writing limited to 5 episodes per batch with a rolling state checkpoint every 5–10 episodes), `/终检` (final QC). Rule quoted: "优化（模式8） ≠ 改编（仿写）" (optimising is not adapting: keep the title, protagonist names and shell of the user's draft). The detailed dialogue rules live in reference files I did not open. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)

**3.8 Script to shot list to prompts: DirectorSKILL (MIT, v2.1.0, "Claude Code / Claude Agent skill")** — [README](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/README.md), [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)

- [OPENED] Self-description: "turns a script, a paragraph of prose, or a single keyframe into a complete production plan — beats, director's book, blocking, shot list with coverage, keyframe prompts, image-to-video motion prompts, a sound plan, an edit timeline, a continuity bible, and a coded QC repair loop." Rationale: "Most "cinematic" AI prompts are adjective soup — *cinematic, dramatic, masterpiece, 8K*. They don't tell a model where the camera is, what the body is doing, where the action ends, or which anchors must not drift."
- [OPENED] Shot-list row fields (verbatim): "Each shot: number, duration, scene/location, story function, shot size, lens, angle, camera movement, blocking as start → motion → end, light direction and atmosphere, continuity anchors, transition, risk, AI generation note."
- [OPENED] Intake block (verbatim excerpt, YAML):

```yaml
project:
  title: optional
  format: short film | trailer | social vertical | scene | commercial | music video | documentary | unknown
  target_duration: seconds
  aspect_ratio: 16:9 | 9:16 | 2.39:1 | 1.85:1 | 4:3 | 1:1 | unknown
  target_tool: Runway | Veo | Kling | Luma | Sora-class | Hailuo | Pika | Vidu | Jimeng/Dreamina/Seedance | Wanxiang | other | unknown
source:
  text: script | prose | brief | logline
  core_conflict: inferred
  emotional_arc: inferred
constraints:
  era: e.g. Republican-era China, modern Toronto
  must_keep: identity, costume, lighting, setting, props, palette
  must_avoid: named instances only — no plastic, no printed logos, no rubber soles, no wristwatch,
              no text, no watermark, no extra people, no face change
```

- [OPENED] The four video prompt shapes (verbatim):

```text
S1 — motion-only (image-to-video)
[Camera behavior]. [Subject starts in visible state], then [one primary action with pace and direction].
[Environment reacts subtly]. End with [clear final pose/composition].
Maintain [identity / costume / location / light direction]. Avoid [failure modes matching this shot's risk].
```
```text
S2 — full description (text-to-video)
[Format/style]. [Subject with concrete visual identity]. [Location + era + time + atmosphere].
[Primary action]. [Shot size + lens + angle + camera movement]. [Light source + direction + quality].
[Composition]. [Audio if supported]. [Constraints].
```
```text
S3 — keyframe pair (first frame + last frame)
Start from the first image and end on the second. Between them, [one continuous transformation].
Camera [path, or explicitly locked]. Motion [eases in / holds a constant rate / accelerates once].
Nothing else changes: [identity / costume / set / light direction] are identical in both frames.
Avoid [failure modes matching this shot's risk].
```
```text
S4 — multi-shot timestamped
Overall: [theme, tone, character and setting continuity rules]
[00:00-00:03] Shot 1: [size/angle]. [action]. Camera [move]. [light or sound cue]
[00:03-00:06] Shot 2: [size/angle]. [action]. Camera [move]. [light or sound cue]
```
S4 rule quoted: "Identity, wardrobe, palette and lighting facts live in the `Overall:` block and are never restated in a segment — one re-description and the model recasts the character."

- [OPENED] Keyframe strategy: single first frame for simple action; first + last frame for a definite endpoint; per-shot keyframes "whenever identity, costume, location, or blocking must hold". — [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)
- No usage metrics or outcome evidence for DirectorSKILL was found; quality is unverified.

**3.9 Per-shot production timeline fields (ai-short-drama "Studio Plan", translated from Chinese)**: shot timeline = time, shot size, camera move, angle, location, emotion, transition, action, dialogue, sound; each shot in the production pack carries "observable action, frame intent, audio, end state"; each episode outputs `state_before → event → state_after`. The repo ships a JSON schema (`scripts/production_pack.schema.json`) and linters, which I did not open. — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

**3.10 JSON prompt schema (verbatim excerpt, shortened to one fragment)** — publisher: neopen, `story-shot-agent` (LangGraph pipeline; README output example; note it still names `runway_gen2`, an old model) — [README](https://raw.githubusercontent.com/neopen/story-shot-agent/HEAD/README.md)

```json
{
  "fragments": [
    {
      "fragment_id": "frag_002",
      "prompt": "medium shot, cinematic lighting, heavy rain outside window, Lin Ran wrapped in gray worn wool blanket, curled up on sofa, phone screen lights up showing 'Unknown Number', staring at screen for three seconds, finger hovering over answer button, throat moving slightly, finally pressing answer button, bringing phone to ear, tense atmosphere, Fujifilm ETERNA grading, natural overcast, 35mm lens",
      "negative_prompt": "blurry screen, wrong blanket color, smiling, bright lighting, cartoon style",
      "main_character": "",
      "duration": 2,
      "model": "runway_gen2",
      "style": "cinematic realism, Fujifilm ETERNA",
      "requires_special_attention": false,
      "audio": { "audio_id": "...", "prompt": "...", "voice_type": "narration", "emotion": "...", "duration_seconds": 2 }
    }
  ]
}
```
(The original prompt string also contains a Chinese mirror of the English text, and the audio object has more fields: negative_prompt, model_type, voice_description, speed, pitch_shift, stability, sound_attributes, format, sample_rate, seed, scene_context, previous_audio_id. The `"..."` values above are my abbreviations.) Observation: this example packs five actions into a 2-second clip, which contradicts the one-action rule in section 5.

**3.11 Official Google Veo 3.1 templates (verbatim)** — [Google Cloud blog, "Ultimate prompting guide for Veo 3.1"](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) [OPENED]

- Formula: `[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]`
- Audio syntax: "Dialogue: Use quotation marks for specific speech (e.g., A woman says, "We have to leave now.")"; "Sound effects (SFX): Describe sounds with clarity (e.g., SFX: thunder cracks in the distance)"; "Ambient noise: Define the background soundscape (e.g., Ambient noise: the quiet hum of a starship bridge)".
- Dialogue scene with "ingredients to video" (one prompt per speaker):
```text
Using the provided images for the detective, the woman, and the office setting, create a medium shot of the detective behind his desk. He looks up at the woman and says in a weary voice, "Of all the offices in this town, you had to walk into mine."
```
```text
Using the provided images for the detective, the woman, and the office setting, create a shot focusing on the woman. A slight, mysterious smile plays on her lips as she replies, "You were highly recommended."
```
- Timestamp prompting (multi-shot in one 8 s generation):
```text
[00:00-00:02] Medium shot from behind a young female explorer with a leather satchel and messy brown hair in a ponytail, as she pushes aside a large jungle vine to reveal a hidden path.
[00:02-00:04] Reverse shot of the explorer's freckled face, her expression filled with awe as she gazes upon ancient, moss-covered ruins in the background. SFX: The rustle of dense leaves, distant exotic bird calls.
[00:04-00:06] Tracking shot following the explorer as she steps into the clearing and runs her hand over the intricate carvings on a crumbling stone wall. Emotion: Wonder and reverence.
[00:06-00:08] Wide, high-angle crane shot, revealing the lone explorer standing small in the center of the vast, forgotten temple complex, half-swallowed by the jungle. SFX: A swelling, gentle orchestral score begins to play.
```
- The guide also recommends using Gemini to "analyze and enrich a simple prompt with more descriptive and cinematic language", and a first/last-frame workflow with Gemini 2.5 Flash Image. This guide predates December 2026; newer Veo versions may differ.

**3.12 Other leads not opened**
- [SNIPPET] `TokenRhythm/opensquilla` "ai-video-script" skill emits a strict machine-parseable shot list (3 shots by default) with image prompt + video prompt + voiceover + on-screen text per shot; the Tessl registry flags it with a security warning to review before use. — [Tessl](https://tessl.io/registry/skills/github/TokenRhythm/opensquilla/ai-video-script)
- [SNIPPET] A routing skill suggests Seedance for multi-shot narrative or fast montage drama and Veo for dialogue, commercial polish and synchronised sound, and treats JSON prompts as Veo-only. — [skillselion](https://skillselion.com/skills/smixs/visual-skills/video)
- [SNIPPET] Atlas Cloud (vendor) publishes a "Seedance 2.5 JSON prompts with Claude, GPT & Kimi" workflow; marketing, unverified. — [Atlas Cloud](https://www.atlascloud.ai/blog/guides/seedance-2-5-json-prompts-workflow)
- [SNIPPET] `vangongwanxiaowan/screen-creative-skills` "Drama Creator" (about 315 stars) generates vertical short-drama scripts with suspense hooks. — [skillselion](https://skillselion.com/skills/vangongwanxiaowan/screen-creative-skills/drama-creator)

### Inferences
- The practical pattern across sources is a gated chain, not one mega-prompt: premise contract → greenlight score → bible with ladders and ledgers → 3-episode pilot → season skeleton → episode (with state delta) → shot timeline → per-shot prompts → QC. Each step's approved output is treated as read-only input for the next.
- LLM-written scripts carry scaffolding (numbering, checklists) that must be stripped before feeding video models; plan a "clean export" step.
- Skills help most on bible/outline and dialogue; even the best ones produce soft episode-ending hooks, so cliffhangers deserve a separate dedicated pass (for example, forcing a choice among the eight cliffhanger types).
- JSON is useful as the hand-off format between the LLM and an automation pipeline (shot id, duration, prompt, negative, audio), but the cited sources give no evidence that JSON-formatted prompts make the video model itself perform better.

### Gaps
- Custom GPT system prompts, Curious Refuge course material, Reddit r/aivideo and r/Screenwriting threads and YouTube creators' written workflows could not be accessed; none are represented here.
- OpenAI (Sora) and Anthropic prompting docs were blocked; no verbatim material from them.
- English/Portuguese ChatGPT prompt packs for vertical dramas (qwe.edu.pl, wavespeed.ai, genra.ai, invideo.io, jenova.ai) exist but could not be copied.
- No audience or revenue evidence links any of these templates to a commercially successful drama. The only evidence is the AI-judged blind benchmark above.
- I did not open the asset templates of DirectorSKILL (`assets/shot-plan-template.md`, `assets/keyframe-prompt-template.md`, `assets/video-prompt-template.md`) or the Hao0321 `templates.md` and JSON schema; they are at the same raw GitHub base paths and are the next thing to fetch.

---

## 4. How AI filmmakers structure shot prompts so edits cut together; most useful cinematography vocabulary

### Takeaway
A video model is stateless, so continuity has to be written into every keyframe and prompt as visible facts: screen side, gaze direction, travel direction, start state and end state. The most complete open reference found is DirectorSKILL's `cinematic-language.md`; all quotes below are from it unless stated.

### Cited Findings
(All [OPENED]; source: [cinematic-language.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/cinematic-language.md) unless another link is given. Community-authored; no external validation.)

**Vocabulary: shot sizes (six-rung ladder)**

| Size | Frame content | Reads as |
|---|---|---|
| EWS / extreme wide | Figure ≤ 1/8 frame height | Geography, fate, human smallness |
| WS / wide | Full body plus environment | Body-to-space relationship, blocking |
| MS / medium | Waist up | Readable action and dialogue |
| MCU / medium close | Chest up | Performance with situational context |
| CU / close-up | Head and shoulders | Thought, judgment, fear, decision |
| ECU / extreme close | Eyes, mouth, hands, object | Obsession, clue, bodily pressure |

- "AI note: current image and video models are most reliable in the MS–CU band. EWS invites mangled distant faces and invented extra people; ECU invites melted teeth, eyes, and finger counts."

**Vocabulary: angles** — Eye level (realism, neutrality); Low angle (threat, authority, myth); High angle (weakness, vulnerability, judgment); Overhead / top-down (system, fate, surveillance); Dutch / canted (instability; "Used more than twice in a sequence — it stops meaning anything"); Over-the-shoulder (confrontation, social pressure); Profile (withholding, a person mid-decision).

**Vocabulary: camera movement** — Locked / static (control, dread); Slow push-in (pressure, realization); Slow pull-back (abandonment, aftermath); Pan (reveal, link two ideas); Tilt (vertical scale); Tracking / follow (journey, pursuit); Handheld (panic, documentary immediacy); Orbit / arc (transformation, seduction); Crane / boom (scale, release); Whip pan (violent link); Dolly zoom (perceptual rupture). Rule: "**one dominant camera move per generated clip**, unless the tool exposes an explicit camera-control UI for combined moves."
- Google's own Veo list is shorter: camera movement "Dolly shot, tracking shot, crane shot, aerial view, slow pan, POV shot"; composition "Wide shot, close-up, extreme close-up, low angle, two-shot"; lens and focus "Shallow depth of field, wide-angle lens, soft focus, macro lens, deep focus". — [Google Cloud Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

**180-degree rule**
- "Draw a line through the two people (or along the direction of travel). Keep the camera on one side of it for the whole sequence. Then A stays screen-left looking right, B stays screen-right looking left, and the audience never has to rebuild the room."
- How to encode it: put the axis in the continuity bible as a per-scene field, e.g. "axis: corridor runs camera-left to camera-right; ANNA always screen-left facing right; MARCO always screen-right facing left". "Every keyframe prompt should name screen position and gaze direction explicitly: "Anna occupies the left third of frame, in three-quarter profile, looking off-screen to the right." Never let a model decide which way a character faces."
- With three or more people the axis belongs to the currently dominant pair; name it in each shot-list row (`axis: ANNA–MARCO`).

**30-degree rule / cut geometry**
- "Consecutive shots of the same subject must differ by at least 30 degrees of camera angle around that subject, or by roughly two size steps, or the cut reads as a stutter." A punch-in from MS to MCU on the same axis "looks like a glitch".
- Encoding: "the model cannot compute an angle it never saw. Specify the new angle as visible content — "now from her other side, the window is behind her left shoulder instead of her right" — and change the shot size in the same instruction."

**Screen direction, entrances and exits**
- "Always write it: "she walks from frame-left toward frame-right, exiting right". Do not write "she walks away" — the model will pick."
- "If a character exits frame-right, they enter the next frame from frame-left". "A body wiping past camera is the most forgiving seam an AI sequence has."

**Eyeline and shot-reverse-shot**
- "to shoot B, put the camera behind A's shoulder, roughly 20–35 degrees off the eyeline, and mirror that position exactly to shoot A. Keep the same lens and the same distance-to-subject on both sides unless you intend a power imbalance, and keep the same headroom."
- "A's shoulder sits in the lower-left of every shot of B, B's shoulder in the lower-right of every shot of A. If the shoulder jumps corners between setups, you have crossed the line."
- "Name the off-screen target's screen side and height in the prompt — "he looks slightly up and off-screen to the left"". "If the pair fights you, generate a two-shot and crop two singles from it; the geometry is then guaranteed."
- Dialogue assembly from four assets (A-speaking, A-listening, B-speaking, B-listening, mirrored eyelines): "once the four assets exist, a six-line exchange costs zero further generations"; generate listening clips at the longest duration available because they carry no lip-sync risk. — [sound-and-dialogue.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/sound-and-dialogue.md)
- Google's official example also handles a dialogue as one prompt per speaker with shared reference images (section 3.11). — [Google Cloud Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

**Coverage**
- "Rule of thumb for AI coverage: for a two-person dialogue beat, plan one wide, two singles, one two-shot, and two inserts — six **setups** — and expect to cut with four."
- Master + singles: "Generate the master, then generate each single from the **same keyframe world state** (same wardrobe, light, props, position), not from a re-description."
- Over-shoulder pair: "Generate the pair from one two-shot keyframe so the shoulder, wardrobe, and light match."
- Insert cluster (hands, objects, clues): "The highest-yield AI shots: short, small, no faces, no gait. Generate 3–5 per scene as insurance."
- Walk-and-talk: "Worst case for AI: sustained gait plus lip movement produces leg-swapping and gait morph. Shorten to 3–4 s".

**Vertical 9:16 specifics**
- "Vertical is not 16:9 turned sideways." Lateral blocking fails; "Stage in depth instead: one person near camera occupying the lower half of the frame, the second further back and therefore higher in frame."
- "Whatever size you would have chosen at 16:9, go one step tighter: a wide becomes a medium, a medium becomes an MCU."
- "Put the eyes at roughly one-third from the top".
- Safe zones (the source itself hedges): platform UI covers "roughly the top 10–12% and the bottom 18–25% of a 9:16 frame"; "Keep faces and any burned-in text inside the middle ~60% of frame height".
- Weak versus strong vertical prompt (verbatim): Weak: "wide shot of a woman standing in a city street, vertical format". Strong: "9:16. Low angle, 35mm. She stands centered at mid-frame, head and shoulders in the upper third, eyes about one-third down from the top; a wet railing crosses the bottom quarter of frame in soft foreground; a lit tower recedes behind her filling the top of the frame. Nothing important in the outer 20% at top or bottom."

**Prompt element order** — camera behaviour → subject start state → one primary action → environment → end state → invariants and constraints (S1 template, section 3.8). Sound as glue: "one continuous ambience bed under a sequence hides an enormous amount of visual drift." — [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)

### Inferences
- A per-shot prompt record for a microdrama should carry at least: shot id, duration, size, angle, lens, one camera move, character screen side and gaze direction, start state → single action → end state, light direction, the scene axis, the fixed character anchor string, and the dialogue line with speaker label (or "no speech").
- For dialogue-heavy novela scenes, the cheapest reliable design is the four-asset shot-reverse-shot kit per scene plus inserts, with long lines played off-screen over the listener.
- In 9:16, default to MCU/CU singles staged in depth, which matches both the vertical guidance and the models' reliable MS–CU band.

### Gaps
- Lens focal-length table, lighting vocabulary and the EN↔Chinese prompt lexicon exist in the same repo (`cinematic-language.md` lens section, `lighting-and-color.md`, `prompt-lexicon.md`) but I did not extract them.
- No independent test showing that prompts written with this geometry cut together better; these are one author's rules.
- No Portuguese cinematography glossary source was found.

---

## 5. Common mistakes when LLMs write for AI video, and rules of thumb

### Takeaway
LLMs overpack clips: several actions, several camera moves, two speakers and long lines in one generation, plus actions that are mental states with no visible mechanics and no stated end pose. The working rules are one primary action and one camera move per clip, one speaker per clip, about 2.5 English words per second as a ceiling, and a much lower reliability limit of 6 words for an on-camera lip-synced line.

### Cited Findings
(All [OPENED] from DirectorSKILL unless marked; community-authored rules.)

**Dialogue budget** — [sound-and-dialogue.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/sound-and-dialogue.md)
- Speaking rates: weighted delivery 1.6–2.0 English words/s; neutral film delivery 2.3–2.7; brisk argument or comedy 3.0–3.5. "Working rule of thumb: **2.5 English words per second, 4.5 Chinese characters per second**".
- Formula (verbatim):
```text
clip_length = 0.6 s pre-roll + (words / 2.5) + 0.8 s hold after the last word
generate    = clip_length + 2.5 s of handle
```
- Words that physically fit by cut length: 5 s → 9 words; 6 s → 11; 8 s → 16; 10 s → 21.
- Reliability ceiling: "An **on-camera lip-synced line: 6 words or fewer, MCU or tighter, and keep the generated clip short, around 4 s**". Any spoken line laid over picture in the edit (off-screen, VO, over a listening shot): "**one sentence, 12 words or fewer per clip**".
- "So a 10 s clip has room for 21 words, must not carry more than 12, and must not carry more than 6 if the speaker's mouth is visible and in sync."
- Lines that sync well: bilabials and open vowels, stressed first syllables, short declaratives ("Stop. I said stop." beats "Well, actually, I did ask you to stop."). Avoid: consonant clusters, lines hinging on one unstressed word ("I can't" versus "I can"), whisper and shout, overlaps and interruptions, numbers and proper nouns.
- Ladder for deciding: 1) can the line be a look instead? cut it; 2) 6 words or fewer: on-screen, one speaker, MCU, about 4 s; 3) longer: off-screen line over a listening shot; 4) exposition: voice-over over inserts; 5) emotional peak (crying, shouting): reaction only.
- "**The overlap is created in the edit, not in the generation.**" (J-cut of about 10 frames).
- [SNIPPET] Third-party Veo guides agree on the direction but give no number: keep dialogue short enough to finish within the clip or it will rush, truncate or drift; one primary speaker per shot; generate each line as a separate shot when attribution or lip-sync fails. — [Magic Hour](https://magichour.ai/blog/how-to-prompt-for-speaking-in-veo-3)

**Speaker labelling** — weak: `Two people argue in a kitchen. The man says "You promised."` Strong (verbatim):
```text
MARA — woman, 34, short black hair, grey wool coat — stands camera-left, facing camera-right, and speaks one line: "You promised." She is the only person in frame. No other character, no other voice, no off-screen speech.
```
Rule: "a label is NAME plus three fixed physical anchors plus a screen position; reuse the identical anchor string in every prompt for that character". — [sound-and-dialogue.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/sound-and-dialogue.md)

**Action and duration** — [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md), [failure-modes.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/failure-modes.md)
- Clip length defaults: "3–5s for character performance, 3–4s for fine hand work, 8–12s for environmental or product motion with no legible face."
- Mental-state verbs fail: ""Realizes", "remembers", "decides", "feels betrayed" have no pixels." Fix: "Ask "what would a camera see?"" and "delete every verb but one."
```text
BEFORE  He realizes he has been betrayed and reacts emotionally.
AFTER   He stops chewing. He sets the glass down on the table without letting go of it. His jaw tightens. End with his hand still on the glass, eyes down.
```
- Missing end state: "Without a specified last frame the model spends the whole duration on the middle of the action and the clip expires mid-gesture." Action timings: "A head turn is 1.5–2 s, three deliberate steps to a stop are about 3 s, a sit-down is 2.5 s; a held final pose is another 0.5–1 s."
```text
BEFORE  She walks toward the door. 8 seconds.
AFTER   She takes three steps to the door and stops with her palm flat against it, not turning the handle. End on her palm on the wood, shoulders still, breath visible. 4 seconds: about 3 for the walk and the stop, the last second held.
```
- Lip-sync failure fix: hide the mouth and play the line as voice-over:
```text
BEFORE  He says "you were never really here, and we both know it" angrily.
AFTER   Medium close-up, he is turned three-quarters away, mouth not visible. His jaw tightens and he exhales once through the nose. Line delivered as voice-over in the edit; on-screen mouth movement is not required.
```
- Diagnosis order when a clip fails: asset mismatch → prompt overload (too many actions or camera moves) → weak action (a pose, not motion) → missing endpoint → bad camera logic → continuity gap between shots. The repo catalogues 19 failure codes (F1 identity drift, F2 slideshow look, F4 wrong or absent action, F5 no end state, F6 camera chaos, F7 continuity break, F9 extra people, F10 anatomy, F15 lip-sync mismatch, F19 object permanence, among others).
- No emotion adjectives in timed segments: "an emotion adjective here is the fastest way to get a generic performance in every segment at once." (Note: Google's own timestamp example uses "Emotion: Wonder and reverence", so sources differ on this.) — [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md); contrast [Google Cloud Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [SNIPPET] Third-party Veo guides: a pan, orbit and zoom in one short clip conflict with a chase, wardrobe change and dialogue; avoid stacking multiple actions in one sentence; whole-prompt length of about 100–150 words (another says 100–200); overly long prompts make the model try to do too much. — [DreamHost](https://www.dreamhost.com/blog/veo-3-1-prompt-guide/), [VEED](https://www.veed.io/learn/veo-3-1-prompts)
- Negative phrasing (official): describe what you want excluded as a positive scene, e.g. "a desolate landscape with no buildings or roads" instead of "no man-made structures". — [Google Cloud Veo 3.1 guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

**Writing-stage mistakes (microdrama)** — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)
- Do not generate a long narrative from one prompt: script first, then character visual anchors, then per-scene image-to-video, then assembly.
- Fixed IDs for characters, locations, props, costumes and voices; "禁止同義詞漂移" (no synonym drift). Lock stills before video; a wrong face is fixed at the still stage, only wrong action is regenerated as video.
- Do not fake drama with zooms on stills, alternating mouth movement or reading the text aloud; each scene needs real behaviour or a spatial change.
- Generate one representative scene as a style and cost probe before batch generation.
- Story rules: the hero's weakness is a mask, limit or cost, not the writer making him stupid; every humiliation opens a payoff debt; reveal one layer at a time; villains must learn; powers need costs and blind spots.
- Review the story cut before adding music, subtitles and effects: "漂亮不能補救事件不清楚" (pretty cannot rescue unclear events).
- `short-drama-factory` adds automated checks for "pseudo-actions" and filmability (rule codes E37–E40), a monologue/VO quota, and a batch limit of 5 episodes with rolling state packs to stop long-context collapse. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)

### Inferences
- Practical constraint to give the scriptwriting LLM for a 90-second episode cut from roughly 4-second clips: about 20–25 shots, on-camera lines of 6 words or fewer, any longer line marked "OFF" over a listener or insert, total spoken words well under 90 × 2.5 = 225 (the physical ceiling), and one filmable verb per shot with an explicit end pose.
- The 8-second-clip question: 16 words physically fit, but the community reliability limit is 6 words on camera or 12 off camera. An 8 s native-audio clip with a visible speaker should still carry one short line, or be split via timestamps into shorter shots.
- A useful validation pass is a second LLM prompt that scans the shot list for: more than one verb per shot, mental-state verbs, more than one camera move, more than one speaker, lines over the word cap, missing end state, missing screen side or gaze, and synonym drift in character descriptions.

### Gaps
- The word-per-second and 6-word limits come from a single community repository; no model vendor publishes an official words-per-clip figure, and no figure for Portuguese was found.
- Model capabilities move quickly: multi-speaker lip-sync may be supported in specific late-2026 models, and the source itself says to check the tool's capability matrix (`ai-video-tool-adapters.md`, not extracted here) before applying the one-speaker rule.
- Reddit and creator-forum evidence on failure rates could not be accessed.
