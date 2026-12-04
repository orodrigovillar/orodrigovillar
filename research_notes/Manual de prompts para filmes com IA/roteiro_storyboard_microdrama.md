# LLMs for writing and pre-production of AI films, novelas and vertical microdramas (state as of December 2026)

> **Read this first: how these notes were sourced (updated after a second, verification pass on 4 Dec 2026).**
> - **[PAGE READ]** = I downloaded the page or file and read the passage myself; quoted text is verbatim. Web pages are third-party content and were read as data only.
> - **[SNIPPET]** = the claim still comes only from a first-pass search-result summary; the page could not be opened (blocked, 403/404/405/410) or the specific sentence was not found on it. Treat as unverified.
> - First pass: only GitHub raw files and Google Cloud could be opened. Second pass: most cited pages opened. Still not opened: Screen Daily (405), MediaPost (403), Advanced Television (403), dev.to ReelShort guide (404, gone), Tessl skill page (410, gone), qwe.edu.pl (403), UFRGS thesis, Unitins and UEG papers (blocked/timeout), Reddit (403, not pursued), Variety/Deadline/Hollywood Reporter (no URL held).
> - No new web searches were run in the second pass (search budget exhausted). New material comes from pages already cited, GitHub, the OpenAI Sora 2 guide and links on those pages. Custom-GPT instruction leaks, Reddit threads and Curious Refuge material were therefore **not** found and remain a gap.
> - Corrections made in the second pass are marked **(corrected)**.

---

## 1. Format rules of vertical microdramas in 2026, and market size (global, Brazil, AI-generated)

### Takeaway
The working format is 60–120 second vertical (9:16) episodes, 60–100 episodes per series on ReelShort-style apps (30–60 in China's quality tier and about 50 for Brazilian broadcasters), a hook inside the first 3 seconds, a cliffhanger at the end of every episode and a paywall around episode 10 (after episode 7 on Globoplay, from episode 11 on one Brazilian app title). Market estimates for 2026 run from $7.8bn (in-app only) through $14bn to $20bn; dedicated apps outside China earn about $4.9bn and are barely profitable. AI now produces about 75% of new listings outside China and about 90% in China, but live action still dominates the top charts and AI titles are only about 20% of Chinese revenue.

### Cited Findings

**Format rules (episode length, count, pacing)**
- [PAGE READ] Filmustage (2026): "Every episode is 60–120 seconds"; "Plan 60–100 episodes upfront"; "ReelShort and DramaBox consistently favor titles in the 60–100 episode range"; series "under 40 episodes" tend to underperform; a series "typically runs 90 to 150 minutes total". It names a four-part "Beat Engine": "Hook (0–15 seconds)", "Friction (15–60 seconds)", "Spike (60–90 seconds)", "Button (last 5–10 seconds) — cut on the question, not the answer. Two seconds earlier than feels safe." Test for the hook: "Freeze-frame at three seconds: if a stranger needs backstory to understand what they're seeing, you're not there yet". Technique: "draft the episode as a timestamp skeleton before writing a single line of dialogue. 0:00, ignition. 0:32, first jolt. 1:18, spike. 1:50, button." — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] **(corrected)** Filmustage on the paywall says: "Most platforms place their paywall around episode 10 ... Major revelations should land 1–2 episodes after paywall thresholds — the cliffhanger at the threshold poses the question, the episode after it answers it." The first-pass wording "some apps gate at 5–8" is **not** on the page and is withdrawn. Filmustage also claims "More than 50% of users pay to unlock episodes past the free threshold" (no source given on the page; MPA says roughly one in 12 users pays in a typical month, see below). — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] Filmustage season arc for 70–90 episodes: episodes 1–10 premise establishment with two or three emotional peaks; 11–40 escalation and complication; 41–70 "the dark middle"; 71–end resolution, secondary arcs first. Format traps listed: adapting a horizontal script, ensemble casts ("More than two or three central characters creates tracking problems"), long setups, action sequences, resolved endings. — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] Filmustage repeats, without a source, that "Engineering teams at ReelShort have found that retention spikes when the freeze-frame lands between seconds 55–58 of a 60-second episode". Treat as an unsourced vendor-blog claim (the dev.to page that also carried it now returns 404). — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] StudioBinder: episodes "usually run between one and two screenplay pages, which usually translates to around 60 to 120 seconds"; "Many vertical dramas run between 60 and 100 episodes"; "often the paywall comes at around episode 10"; "Use standard screenplay format but make the episode structure impossible to miss"; method: "Start with the endings ... write down the ending of every episode." **(corrected quote)** the page says "If the major turns are not escalating, the episodes won't either" and "Good cliffhangers ... create new problems rather than postponing existing ones." It also notes "Most AI-generated drafts still benefit from substantial human revision and restructuring." — [StudioBinder](https://www.studiobinder.com/blog/micro-drama-script/)
- [PAGE READ] The Bookish Elf (1 Dec 2026): places "The paywall cliffhanger" at "Around episode 10: half a reveal, no answer", but labels its chart an "Illustrative craft model ... not industry data" and adds "TheWrap reports the first 8 to 10 episodes are usually free." It advises keeping a smaller cliffhanger after the paywall, one to one and a half pages per 60–90 s episode, and asking the producer where the paywall falls before outlining. It found "no reliable published per-script rate". — [Bookish Elf](https://www.bookishelf.com/?p=39303)
- [PAGE READ] WaveSpeed (vendor guide): one-minute episode shape: Cold open 0–5 s; Problem 5–20 s; Escalation 20–45 s; Turn 45–55 s; Cliffhanger "last 3-8 s". "You need one want, one obstacle and one turn." Hold the cliffhanger shot "Four to six seconds" and "End on a face or an object, not on action." — [WaveSpeed](https://wavespeed.ai/blog/ai-guides/write-a-vertical-ai-short-drama-script-that-ends-on-a-cliffhanger/)
- [PAGE READ] invideo (15 Jul 2026, vendor): "A cold open in micro-drama is the first 3 seconds of the episode, and it must land one of three things: a face reacting, a shock line of dialogue, or a reveal already in motion." "One reversal is a ceiling ... Two reversals in 60 seconds means neither lands". (First pass attributed the three-things line to WaveSpeed; it is invideo's.) — [invideo](https://invideo.io/blog/ai-micro-drama-hooks-cliffhangers/)
- [PAGE READ] Genra (vendor): "Short drama episodes are typically 60-90 seconds"; 60-second structure: 0–5 recap hook, 5–15 escalate or pivot, 15–45 confrontation, 45–55 peak, 55–60 cliffhanger cut. — [Genra](https://genra.ai/blog/ai-short-drama-script-formula-hooks-cliffhangers)
- [PAGE READ] Other length statements: InkTip "episodes are only 2–3 minutes long", seasons "from 20 to 100+ episodes", "The first five seconds matter most"; Final Draft (24 Aug 2026) one to three minutes, seasons of "40, 50, 60, or 100 episodes"; Kapwing "Most micro-drama episodes are around 2 minutes"; MIT Technology Review "one or two minutes"; Emmy magazine: a 76-episode ReelShort series was filmed in nine days. — [InkTip](https://www.inktip.com/article_single.php?a_id=259), [Final Draft](https://www.finaldraft.com/blog/how-to-use-the-final-draft-micro-drama-and-verticals-templates), [Kapwing](https://www.kapwing.com/resources/how-to-create-a-high-quality-micro-drama/), [MIT Technology Review](https://www.technologyreview.com/2026/05/15/1137326/chinese-short-dramas-ai/amp/), [Television Academy](https://www.televisionacademy.com/features/emmy-magazine/articles/micro-dramas-noah-fearnley-yaxing-lin)
- [PAGE READ] Jenova (vendor page promoting its own tool): "roughly 500 words per 90-second episode"; "opening hooks in the first 3, 7, and 21 seconds"; five blocks for a 100-episode season (1–10 free tier, 11–30, 31–50, 51–70, 71–100); platforms "typically want a series bible plus a full outline and the first 10–15 episodes scripted" (unsourced). — [Jenova](https://www.jenova.ai/en/resources/ai-microdrama-screenwriter-guide)
- [PAGE READ] Open-source skill `short-drama-factory` v6.0 (Chinese, Douyin/Hongguo, dated 2026-12): standard 90–120 s, at most 2 locations, 30–60 episodes (quality tier) or 60/80/100; long format 150–195 s with a mandatory mid-episode mini-hook at about 90 s, 30/40/50 episodes; manju 60–90 s. "15-second gear change, four beats" per episode; no monologue or voice-over in the first 3 seconds or at the cliffhanger. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)
- [PAGE READ] `Hao0321/ai-short-drama` warns against treating 60–100 episodes as a universal default and prescribes one micro-arc every 3–5 episodes. — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)
- [PAGE READ] `nolanx-ai` hook skill: "The first 1-3 seconds must deliver conflict, danger, accusation, reversal, desire, shock, or unstable emotion." — [SKILL.md](https://raw.githubusercontent.com/nolanx-ai/nolanx.ai/HEAD/skills/short-drama-hook-engineering/SKILL.md)
- No official ReelShort, DramaBox or Kwai writer guideline document was found (no URL held; none linked from the pages read).

**Tropes that perform**
- [PAGE READ] Filmustage premises that "arrive pre-loaded": enemies-to-lovers, forbidden proximity, power imbalance (CEO/assistant), arranged or forced circumstance. Cited hits (figures as stated by Filmustage, not independently checked): "The Double Life of My Billionaire Husband" 500 million views on ReelShort (2023); "Bound by Honor" 373 million views across 93 episodes (2025, arranged mafia marriage); "How to Tame a Silver Fox" 356 million views across 71 episodes (April 2025); "Miss You After Goodbye" #1 on ReelShort and DramaBox in 2025, built on dramatic irony. — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] StudioBinder "familiar engines": "Secret marriages, hidden heirs, revenge plots, enemies to lovers". Example of sharpening a premise: "A woman meets a billionaire is not enough on its own. A woman discovers the billionaire buying her company is her childhood love gives the script something to play from the first episode." — [StudioBinder](https://www.studiobinder.com/blog/micro-drama-script/)
- [PAGE READ] Genra season templates: revenge (1–5 establish the injustice; 6–10 transformation; 11–40 systematic revenge, one enemy at a time; 41–60 mastermind revealed; 61–80 final confrontation), hidden-identity romance (1–5 meet-cute with power imbalance; 6–20 connection while hiding truth; 21–40 near-discoveries; 41–60 truth revealed; 61–80 proving love transcends status), rebirth. — [Genra](https://genra.ai/blog/ai-short-drama-script-formula-hooks-cliffhangers)
- [PAGE READ] Sixth Tone (a writer's first-person account): "Platform executives want "feel-good" stories or "wish fulfilment" built on familiar tropes: the female lead must be pushed to the brink by everyone around her, only to be saved by a male lead who "fixes" everything"; "high-society fantasy" (limitless black card, convoy of Rolls-Royces) "resonate[s] universally". — [Sixth Tone](https://www.sixthtone.com/news/1017576/script-change%3A-the-writers-trading-movie-dreams-for-bite-size-dramas)
- [PAGE READ] Holywater / Owl & Co report (My Drama data plus 2,737-user survey), via TheWrap and Holywater: "74% of viewers watch romance microseries"; male share of My Drama monthly users rose from 1.1% to 30.3% in seven quarters; male viewers watch 1.4 times more sci-fi and fantasy; 70% watch in bed before sleep; heavy viewers average 13.1 hours a week. "The category started with romance. Other genres can make it much bigger" (Holywater co-CEO). The "horror and thriller underserved" and "Sunday 8–10 pm peak" details from the first pass were not on the two pages I read and stay [SNIPPET]. — [TheWrap](https://www.thewrap.com/industry-news/industry-trends/microseries-economy-report-2026-ai-verticals/), [Holywater](https://www.holywater.tech/blog/holywater-tech-and-owl-co-publish-first-industry-report-on-the-vertical-series-audience)
- [PAGE READ] Omdia (13 Oct 2026; consumer research April 2026): men are 54% of UK microdrama users, 47% across surveyed markets, 50% in the US, 47% in Spain, "compared with just 29% in Brazil". — [Omdia](https://omdia.tech.informa.com/pr/2026/oct/men-account-for-54percent-of-uk-microdrama-users-challenging-industry-assumptions)
- [PAGE READ] `ai-short-drama` genre engines (Chinese market): fake-weakling-true-master, war-god returns, rebirth, system, hidden identity, real-vs-fake heiress; "seven asymmetries": identity, information, rules, resources, ability, morality, time. — [genre-engines.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/genre-engines.md)
- [PAGE READ] `short-drama-factory` marks dragon-king, tycoon, rebirth and flash-marriage tracks as "overseas keep / restricted in China" after a 1 Dec 2026 Chinese regulator campaign. — [short-drama-factory SKILL.md](https://raw.githubusercontent.com/lixiaoxiao9888-create/short-drama-factory/HEAD/SKILL.md)

**Market size (figures differ by scope; do not add or compare directly)**
- [PAGE READ] Media Partners Asia, "The Micro-Drama Economy 2026" (Nov 2026): global revenue $20 billion in 2026, up 24%; $32 billion by 2031; China $15.2 billion (76%). **(corrected)** Dedicated apps outside China: **$4.87 billion** in 2026, "a third more than last year"; US $1.71 billion (down 2%); Asia-Pacific ex-China $1.44 billion. MPA "measures spending by viewers, advertisers, and brands before app stores and payment processors take their share". Outside China, "56 cents goes to marketing and 18 cents to app stores and payment processors"; "roughly one in 12 users pays anything" in a typical month; four groups (ReelShort, DramaBox–GoodShort, Kunlun, NetShort) take 65% of non-China revenue; DramaBox and GoodShort announced a merger on 31 Oct 2026. — [Net Influencer](https://www.netinfluencer.com/microdrama-market-projected-at-20b-usd-in-2026-as-profits-lag-outside-china/), [Señal News](https://senalnews.com/en/data/microdrama-market-to-reach-us20-billion-in-2026-mpa-reports)
- [PAGE READ] An earlier 2026 MPA report on ReelShort gave a lower non-China figure ($2.7 billion in 2025, $3.6 billion in 2026) and shares of ReelShort 29%, DramaBox 21%, DramaWave 13%, NetShort 10%, GoodShort 6%; ReelShort revenue $785 million in 2025, forecast $1.05 billion in 2026; Latin America and Asia-Pacific are about 60% of ReelShort's 70 million monthly users but 19% of revenue. The $3.6bn and $4.87bn figures are from two different MPA reports; use the later one. — [Indian Television](https://indiantelevision.com/iworld/reelshort-set-to-cross-1-bn-as-micro-drama-market-gathers-pace/)
- [PAGE READ] Profitability: "DramaBox posted a 3.2% net margin in fiscal 2025. ReelShort lost $12 million in 2025 before posting a profit of roughly $8 million in the January-March quarter of 2026." — [Net Influencer](https://www.netinfluencer.com/microdrama-market-projected-at-20b-usd-in-2026-as-profits-lag-outside-china/)
- [PAGE READ] Omdia (Feb 2026): $11 billion in 2025, $14 billion by end of 2026, of which $3 billion outside China. Deloitte TMT Predictions 2026: in-app revenue only, $3.8 billion in 2025 and $7.8 billion in 2026. Sensor Tower: category in-app revenue about $750 million in Q1 2026 (+20%), ReelShort and DramaBox close to $140 million each; over 850 million downloads in Q1 2026; $2.98 billion in-app purchases across 2025 (+115%, per Filmustage citing Sensor Tower). — [Imagine.art](https://www.imagine.art/insights/microdrama-market), [Convergência Digital](https://convergenciadigital.com.br/internet/microdramas-derrotam-netflix-e-se-tornam-principal-conteudo-de-video-no-celular/), [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)
- [PAGE READ] Engagement: ReelShort US users average 35.7 minutes a day on mobile versus Netflix 24.8, Prime Video 26.9, Disney+ 23 (Sensor Tower Q4 2025 via Omdia). — [Convergência Digital](https://convergenciadigital.com.br/internet/microdramas-derrotam-netflix-e-se-tornam-principal-conteudo-de-video-no-celular/)
- [PAGE READ] Owl & Co: the whole "vertical video economy" outside China is $150 billion in 2026 (+41%), "of which dedicated microdrama apps account for $4 billion". — [Holywater](https://www.holywater.tech/blog/holywater-tech-and-owl-co-publish-first-industry-report-on-the-vertical-series-audience)
- [SNIPPET] Apptopia: DramaBox in-app revenue fell about 40% over H1 2026 (page not opened in second pass). — [Apptopia](https://apptopia.com/en/?p=26052)

**AI-generated dramas**
- [PAGE READ] MPA via Net Influencer: new titles listed on apps outside China rose "from around 100,000 in 2025 to 440,000 this year, with the AI-generated share climbing from 15% to 75%"; each listing is one title in one language on one app, so the count is inflated. "Producing a title with AI costs roughly 10% of a Los Angeles shoot." "Live-action titles hold most of the top 50 spots on five of the six non-China platforms MPA tracks. In China, about nine in 10 titles released in 2026 are AI-made, but they account for just 20% of the year's revenue." — [Net Influencer](https://www.netinfluencer.com/microdrama-market-projected-at-20b-usd-in-2026-as-profits-lag-outside-china/)
- [PAGE READ] China: "approximately 490,000 titles released online in the first nine months of 2026, although only 0.5% achieved commercial success or widespread popularity"; "more than 90% of the new productions were created using AI" (Beijing International Audiovisual Conference report). Caixin: "In Q1 2026, over 95% of 128,000 new micro-dramas were AI-made"; a 100-minute AI short drama can be made every 3–7 days for under 20,000 yuan. Xataka: of 127,800 AI series in circulation in February 2026, 0.117% passed 100 million views. MIT Technology Review: an average of 470 AI short dramas a day in January 2026. — [Business Today](https://www.businesstoday.com.my/2026/11/29/china-releases-490000-ai-micro-drama-in-nine-months-serving-850-million-cumulative-viewers/), [Caixin](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html), [Xataka](https://www.xataka.com/streaming/china-se-producen-470-series-hechas-ia-al-dia-99-9-ellas-no-llega-a-nadie), [MIT Technology Review](https://www.technologyreview.com/2026/05/15/1137326/chinese-short-dramas-ai/amp/)
- [PAGE READ] AI and paying audiences: Holywater's AI-series app My Muse converts users to paying subscribers at 23.6% versus 23.9% for live-action My Drama; 89% of surveyed My Muse users want more AI-generated stories (company's own data). — [TheWrap](https://www.thewrap.com/industry-news/industry-trends/microseries-economy-report-2026-ai-verticals/), [Holywater](https://www.holywater.tech/blog/holywater-tech-and-owl-co-publish-first-industry-report-on-the-vertical-series-audience)
- [PAGE READ] invideo cites "One documented production [that] shipped a 10-episode series with a 3-person crew in 3 days at $1000 per episode" (vendor claim, production not named). — [invideo](https://invideo.io/blog/ai-micro-drama-hooks-cliffhangers/)
- [SNIPPET] Owl & Co via MediaPost: two-thirds of the top 20 microdramas released outside China were AI-generated (MediaPost returned 403). — [MediaPost](https://www.mediapost.com/publications/article/419582/)

**Brazil**
- [PAGE READ] Omdia (Maria Rua Aguete, presented in Latin America): Brazil is the top Latin American market with 24 million monthly active users in 2025, Mexico 20 million. — [Señal News](https://senalnews.com/es/data/brasil-y-mexico-lideran-el-boom-latino-del-microdrama-en-america-latina-)
- [PAGE READ] Adjust "Short Drama Apps Report 2026" (with Sensor Tower): Latin America installs +913% year on year in Q1 2026; global installs +238%; 2.3 billion downloads worldwide; average daily viewing 37.7 minutes among active users; episodes described as "60 a 90 segundos estruturados com ganchos narrativos". — [Meio & Mensagem, 27 Jul 2026](https://www.meioemensagem.com.br/midia/apps-de-microdramas-crescem-913-na-america-latina)
- [PAGE READ] Globo: "Tudo por uma Segunda Chance" premiered 25 Nov 2025, sponsored by Santander, on TV Globo's TikTok, Instagram, Facebook, X and YouTube profiles "em blocos semanais de 10 episódios, totalizando 50 capítulos de dois a três minutos", written by Rodrigo Lassance, integrated with the 7 pm novela Dona de Mim. Second title, "Cinderela e o Segredo do Pobre Milionário" (Globoplay original, 12 Dec 2025): "50 episódios, de até dois minutos cada. Os sete primeiros ficarão disponíveis gratuitamente ...; os demais serão exclusivos para assinantes". So Globoplay's paywall sits after episode 7. — [Meio & Mensagem, 25 Nov 2025](https://www.meioemensagem.com.br/midia/a-estrategia-da-globo-com-as-novelas-verticais), [A Tarde](https://atarde.com.br/televisao/capitulos-de-3-minutos-veja-como-funciona-a-novela-vertical-da-globo-1369793)
- [PAGE READ] A sponsorship quota in a Globo microdrama is listed at R$ 2.3 million in Globo's media kit; SBT also invests, citing advertiser demand. — [Meio & Mensagem, 28 Jul 2026](https://www.meioemensagem.com.br/midia/novelinhas-movimentam-area-comercial-dos-veiculos)
- [PAGE READ] NeoFeed (8 Aug 2026) describes a Brazilian novelinha, "Só mais uma vez": 90 episodes, each ending "no momento de maior tensão, perigo ou revelação"; "A partir do 11º, no entanto, é preciso pagar para continuar assistindo"; the first ten chapters run 13 minutes 24 seconds in total (about 80 s each); the article's caption says the title, launched in March, reached 35 million views in four days. Chapters are "de até dois minutos". — [NeoFeed](https://neofeed.com.br/finde/novelas-em-ritmo-do-tiktok-microdramas-microtransacoes-e-um-possivel-macroproblema/)
- [PAGE READ] Seu Dinheiro (6 Aug 2026): Grupo Abril launched the app Pop! Pop! Pop! in March 2026; its executive says "o público brasileiro é o maior consumidor mundial do ReelShort" (executive's claim); in the first half of 2026 Globo, TikTok, Abril and independents launched platforms or announced investments. — [Seu Dinheiro](https://www.seudinheiro.com/2026/lifestyle/novelas-verticais-o-que-e-a-febre-dos-microdramas-que-ja-movimenta-11-bilhoes-sama/)
- [PAGE READ] Producers (30 Jan 2026): Brazilian production companies (Play9/PlayAction, Zohar, Barry Company) opened vertical-novela hubs; content must engage "em cerca de 60 ou 90 segundos" with a hook; character núcleos and sets are smaller than in TV novelas; many viewers already watch at double speed; "excesso de subtramas" suffers in the format. — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/do-amador-ao-estudio-produtoras-criam-hubs-de-microdramas)
- [PAGE READ] **(corrected)** Kwai: TeleKwai mininovelas are "de até dois minutos na vertical" (2023 release, older). Kwai has 60 million monthly users in Brazil; TeleKwai views went from 45 billion (2022–23) to 60 billion (2023–24); of the R$ 7 billion Kwai invested in Brazil, 20% went to micronovelas. The first-pass phrasing "20% of all investment in vertical formats in Brazil" was wrong: it is 20% of Kwai's own investment. Señal News reports over 100 billion cumulative views since 2022 and about 5 million per miniseries. Since Sep 2026 brands can license TeleKwai episodes for three months, non-exclusively, for a one-off fee. — [Mobile Time](https://www.mobiletime.com.br/?p=845466), [ABC da Comunicação](https://www.abcdacomunicacao.com.br/?p=265786), [Señal News](https://senalnews.com/es/data/kwai-definio-cuatro-tendencias-que-impulsaran-el-ecosistema-de-videos-cortos-en-2026), [Meio & Mensagem](https://www.meioemensagem.com.br/midia/marcas-poderao-licenciar-mininovelas-do-kwai)
- [PAGE READ] AI in Brazil: Kwai "está preparando o lançamento do Kling no Brasil" (a plan). A Kwai executive says Brazilians are "extremamente sensível a conteúdos artificiais". No confirmed Brazilian AI-generated novela with numbers was found. — [Mobile Time](https://www.mobiletime.com.br/?p=845466), [Meio & Mensagem](https://www.meioemensagem.com.br/midia/novelinhas-movimentam-area-comercial-dos-veiculos)
- [SNIPPET] Not confirmed on the pages read: "novelinhas reached 25% of Globoplay's subscriber base"; TikTok's PineDrama launch in Brazil (MPA does confirm PineDrama exists as TikTok's free app); Tele Tele as first national platform; Endemol Shine Brasil–Fábrica partnership; Globopop. — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/novelinhas-movimentam-area-comercial-dos-veiculos), [Tecmundo](https://www.tecmundo.com.br/mercado/410049-globo-planeja-lancar-app-para-celular-de-videos-curtos-na-vertical.htm)
### Inferences
- A safe default brief for an LLM in December 2026: 9:16, 60–120 s per episode, hook within 3 s, one dominant turn (at most one reversal per 60 s), cliffhanger every episode, micro-arc every 3–5 episodes, paywall cliffhanger at the platform's last free episode (commonly 10; ask the platform) with the answer landing 1–2 episodes later. Episode count: 60–100 for coin-paywall apps, about 50 for a Brazilian broadcaster-style novelinha.
- Brazilian broadcaster output (Globo 2–3 min × 50 chapters in weekly blocks of 10; TeleKwai up to 2 min) is funded mainly by sponsors, subscriptions and brand licensing, so block-end ganchos and sponsor-safe content matter more than coin-paywall placement; app-native Brazilian titles (90 episodes, pay from episode 11) follow the ReelShort model.
- Because AI supply is flooding the market while live action still holds the charts, the differentiator the sources point to is premise freshness and serial craft, not volume. Brazil's audience skews female (71% per Omdia), which supports romance/revenge engines there more than in the UK or US.
- The 60–100 episode norm, the "about episode 10" paywall and the 3-second hook are each confirmed by at least two independent trade sources; the exact-second retention claims are not.

### Gaps
- No official ReelShort/DramaBox/Kwai writer guideline document was found; the numbers above come from trade blogs, vendors and press.
- No sourced data on completion rate, episode-1 retention or revenue by trope. The only retention-style numbers are Holywater's own conversion rates and the unsourced "seconds 55–58" claim.
- No sourced figure for Brazil's microdrama revenue. The first-pass "$1.5bn / half of non-China revenue" line was a misreading: Convergência Digital says $3 billion comes from outside China and the US is the largest market; it gives no Brazil revenue figure.
- No confirmed Brazilian AI-generated novela case with numbers.
- Not opened: Screen Daily, MediaPost, Advanced Television, Apptopia, Variety, Deadline, Hollywood Reporter.

---

## 2. Telenovela structures (ganchos, núcleos, escaleta, sinopse) and how to turn them into LLM prompts

### Takeaway
Brazilian novela writing is organised around a sinopse that already names the núcleos, an escaleta where the real scene planning happens, chapters built as a "fishbone" in which every scene points to the final gancho, and a known long-run curve (seduce in the first 20 chapters, first big turn near chapter 50, sag near chapter 80). These map directly onto a chained set of LLM prompts, but I found no published Portuguese prompt templates for novela writing, so the templates below are my own proposals.

### Cited Findings
- [PAGE READ] Gancho, levels and rhythm: Maria Cristina Castilho Costa (USP), "Importância e função dramática do gancho na telenovela": the gancho is "uma suspensão da ação dramática num momento de tensão e expectativa"; her shot-by-shot breakdown found ganchos not only at chapter ends but "entre um bloco e outro" and between scenes ("cada unidade/cena terminava com uma ..." suspension). Tension is graded: a high-tension gancho is "próprio de uma sexta-feira"; ganchos tied to secondary plots carry less tension. A gancho loses force "Quando ... diversos conflitos são tratados paralelamente, eles se rivalizam e disputam a atenção do espectador"; it gains force when the block is built "num crescendo". — [Costa, Intercom/Portcom](https://www.portcom.intercom.org.br/pdfs/7ead5fcafc9912c1f3202cd9603a6f9d.PDF)
- [PAGE READ] Costa's typology by who can answer the gancho's question: a question that "podem ser respondidas por um personagem e pelo público, somente pelo personagem ou somente pelo autor", producing respectively "ansiedade", "surpresa e curiosidade", or "inquietação e crítica". By scene type: "as cenas de gancho são de três tipos: líricas, dramáticas e pedagógicas"; the "Gancho dramático" is one "que acrescenta um novo ingrediente à história". (Corpus: O Rei do Gado, 1996; older.) — [Costa, Intercom/Portcom](https://www.portcom.intercom.org.br/pdfs/7ead5fcafc9912c1f3202cd9603a6f9d.PDF)
- [PAGE READ] Weekly hierarchy: Lamounier Lucas Pereira Júnior (Intercom 2013) quoting Alencar (2002): "Há ganchos para os intervalos comerciais, menos intensos, e graus de finalização do capítulo, para o dia seguinte, que são mais fortes. Há ganchos para os dias da semana e ganchos para o último capítulo da semana, aos sábados." And: "É o gancho que determina o ritmo e o movimento no roteiro de uma telenovela." (First pass attributed this to a Unitins paper; this is the source actually read.) — [Pereira Júnior, Intercom 2013](https://www.intercom.org.br/papers/nacionais/2013/resumos/R8-1010-1.pdf)
- [PAGE READ] Chapter microstructure (Gabriela Rodrigues, UFRJ monograph, drawing on Renata Pallottini 2012): chapters are "divididos em 3 ou 4 blocos de cenas intercalados por intervalos comerciais. O primeiro bloco é iniciado pela resolução ou repercussão do gancho estabelecido no capítulo anterior, portanto ele inicia com uma intensidade alta de conflito que vai se dissipando no decorrer do capítulo, para se elevar novamente ao final do último bloco, criando um novo gancho". A chapter needs "uma efetiva mudança ... envolvendo os protagonistas", "a presença de um gancho no final - e de um gancho mais intenso no último capítulo da semana", and subplot conflicts. — [Rodrigues, UFRJ](https://pantheon.ufrj.br/bitstream/11422/23702/1/DGabriela%20Rodrigues.pdf)
- [PAGE READ] Núcleos and subtramas (same source): fixed conflicts are resolved only in the last chapters; passing conflicts arise and resolve along the way, usually in secondary núcleos. Subtramas number "Entre 10 a 20 em cada telenovela", each with its own characters, sets and conflicts, relating internally and with other núcleos. "A multiplicidade de núcleos é também essencial para viabilizar o modelo de negócio da telenovela". Two signature devices: "a redundância e o gancho"; redundancy repeats earlier events "a fim de manter o espectador a par". The gancho "trata do saber e do não saber, é pergunta e resposta" (Pallottini). — [Rodrigues, UFRJ](https://pantheon.ufrj.br/bitstream/11422/23702/1/DGabriela%20Rodrigues.pdf)
- [PAGE READ] Rosane Svartman (Globo author): a telenovela has "150 capítulos ou mais"; she works in steps: "Primeiro, me dedico à aprovação da sinopse pela casa, depois ao primeiro bloco de capítulos e assim por diante". The form "ganhou ritmo com cenas mais curtas, núcleos diferentes que possibilitam a produção diária de capítulos mais longos"; tools for the occasional viewer include "objetos sagrados que levam aos flashbacks e a repercussão dos acontecimentos em vários núcleos". — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/rosane-svartman-sociedade-foi-o-agente-transformador-das-novelas)
- [PAGE READ] Long-run curve (PUC-Rio dissertation chapter): "o autor deve se concentrar em seduzir o público nos vinte primeiros capítulos"; "O trabalho da escrita acontece por blocos de capítulos. A partir do capítulo 30, a equipe discute os caminhos que a história irá tomar. Por volta do capítulo 50, acontece a primeira grande virada na trama. Em torno do capítulo 80, normalmente começa a barriga da trama, ou seja, a história fica mais lenta e os assuntos tornam-se repetitivos." — [PUC-Rio](https://www.maxwell.vrac.puc-rio.br/11172/11172_5.PDF)
- [PAGE READ] Course syllabi by Valéria Motta (collaborator on 10 Record novelas): "A criação de uma sinopse: história principal e paralelas"; "As portas de fuga, o mapa dos núcleos – o quem conhece quem-, o perfil dos personagens"; "A estrutura espinha de peixe – tudo caminha para o gancho. O balanceamento de um capítulo, os alívios cômicos"; "escaleta aberta e escaleta fechada"; "os balizadores de produção, montagem e observação de capítulo – levantar as pontas soltas, os erros de continuidade"; dialogue: "O poder do bordão, a reiteração da informação e o uso das rubricas"; scene types include "Cenas coral, cenas de ação, cenas românticas ... e merchandising". Working rhythm: "um capítulo por dia, num prazo de vinte e quatro horas". — [Roteiros e Narrativas](https://roteirosenarrativas.com.br/curso-roteiro-para-novela/), [ABC Cursos de Cinema](https://abcinecursos.org.br/roteiro-novela/)
- [PAGE READ] Vertical adaptation in Brazil: producers say núcleos and sets are smaller in vertical novelas and that excess subplots fail; Globo's first vertical novela ran 50 chapters in weekly blocks of 10 (sources in section 1). — [Meio & Mensagem](https://www.meioemensagem.com.br/midia/do-amador-ao-estudio-produtoras-criam-hubs-de-microdramas)
- [SNIPPET] Not opened: "a chapter averages 34 scenes" (UEG paper, access denied); "the creative scripting happens in the escaleta" (UFRGS thesis, timeout); Spanish-language definition of escaleta (CEU repository). — [UEG](https://www.anais.ueg.br/index.php/sau/article/view/2670/1676), [UFRGS](https://lume.ufrgs.br/bitstream/handle/10183/169827/001046919.pdf?sequence=1&isAllowed=y)
- [PAGE READ] Microdrama equivalents of novela tools (Premise Contract, Reveal Ladder, Antagonist Ladder, Payoff Debt Ledger, State Delta) are quoted in section 3. — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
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
- No Portuguese or Spanish LLM prompt templates specific to telenovela writing were found; the three PT templates above remain my own untested proposals.
- No source describes the physical layout of a Globo escaleta or pages per chapter; the UFRGS thesis and UEG paper could not be opened.
- Save the Cat material was not retrieved.
- Portuguese speech rate: see section 5 gaps.

---

## 3. Verbatim prompt templates and system prompts (script generation, scene to shot list, shot-by-shot video prompts, JSON schemas); who published them; evidence

### Takeaway
The best-documented open templates in late 2026 are packaged as agent "skills" (SKILL.md files for Claude Code/Codex) rather than custom GPTs: `ai-short-drama` and `short-drama-factory` for the writing stage, and `DirectorSKILL` for script-to-shots-to-prompts. Vendor blogs (WaveSpeed, invideo, Atlas Cloud, Kapwing, Magic Hour) add copy-paste prompts and one three-LLM JSON pipeline, and OpenAI and Google publish official per-shot templates. The only comparative evidence found is one community blind evaluation (Oct 2026) in which four screenwriting skills beat a no-skill baseline, with notable caveats; none of the vendor templates comes with outcome data.

### Cited Findings

**3.1 Evidence of results (community benchmark)**
- [PAGE READ] `awesome-short-drama-skills` lists "121 skill projects + 16 related open-source platforms · metadata updated 2026-11-30". Round 1 (2026-10-18): 10 screenwriting skills plus a no-skill control each wrote the same brief 3 times, judged blind by two AI reviewers (Opus and GPT). Four beat the control in all 3 runs: `zenstory-ai/drama-skills`, `Shanyin-ai/shanyin-screenwriting-master`, `jtydhr88/screenwriting-skills`, `adoria111/emma-screenwriting-skills`. All four are flagged for weak or "understated" episode-ending hooks. Stated limits: reviewers disagreed on hooks ("Opus often preferred the control and GPT did the opposite"), only one model was tested (claude-opus-5-5), judges were AIs not audiences, and "Every skill's drafts carry numbering and checklists that must be deleted before AI production." — [awesome-short-drama-skills README.en.md](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)
- [PAGE READ] Round 2 (2026-10-20), premises for a revenge-fantasy story: top three were `Tomsawyerhu/Chinese-WebNovel-Skill`, `lingfengQAQ/webnovel-writer`, `Hao0321/ai-short-drama`; the no-skill control placed 9th of 12, with 3 skills below it; reviewers disagreed on 63 of 198 pairs. — [same README](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)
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

- [PAGE READ] Greenlight score, 8 dimensions scored 0–5: Instant legibility, Emotional voltage, Escalation runway, Reveal runway, Freshness, AI-native spectacle, Production repeatability, Compliance / IP. Suggested threshold: total ≥30/40 before a pilot; if Freshness, Escalation runway or Production repeatability is below 3, fix the concept first. The author labels this an internal heuristic, not a platform algorithm. — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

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

- [PAGE READ] Antagonist ladder verbatim: "E1 近身羞辱者：能立刻傷害日常 / E2 守門人：掌握機會、名譽或資源 / E3 組織權力：能改規則 / E4 幕後對手：理解主角能力並主動反制 / E5 鏡像敵人：與主角相似，但做出相反道德選擇". — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
- [PAGE READ] Payoff Debt template verbatim (English): — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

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

- [PAGE READ] Pilot-first rule: write a 3–5 episode pilot first (E1 proves the premise and the secret gap, E2 delivers the first small payoff but raises risk, E3 completes the first public reversal); "不可一次生成整季台詞後直接投產" (do not generate a whole season of dialogue and send it straight to production). — [ai-short-drama SKILL.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/SKILL.md)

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

- [PAGE READ] Eight cliffhanger types (verbatim labels): Recognition, Evidence, Decision, Reversal, Deadline, Identity collision, Rule exception, Emotional truth. "Fake cliffhangers" to avoid: cutting a normal line in half; the next episode's first second proves there was no consequence; every episode ends with "the big shot just reached the door"; characters could resolve it in one sentence but collectively stay silent; recap eats most of the next episode. — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)
- [PAGE READ] Scene check: each scene must change at least one of: who holds power, who knows what, who trusts whom, who owns the object/evidence, goal or cost, space and safety. — [story-architecture.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/story-architecture.md)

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

- [PAGE READ] Self-description: "turns a script, a paragraph of prose, or a single keyframe into a complete production plan — beats, director's book, blocking, shot list with coverage, keyframe prompts, image-to-video motion prompts, a sound plan, an edit timeline, a continuity bible, and a coded QC repair loop." Rationale: "Most "cinematic" AI prompts are adjective soup — *cinematic, dramatic, masterpiece, 8K*. They don't tell a model where the camera is, what the body is doing, where the action ends, or which anchors must not drift."
- [PAGE READ] Shot-list row fields (verbatim): "Each shot: number, duration, scene/location, story function, shot size, lens, angle, camera movement, blocking as start → motion → end, light direction and atmosphere, continuity anchors, transition, risk, AI generation note."
- [PAGE READ] Intake block (verbatim excerpt, YAML):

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

- [PAGE READ] The four video prompt shapes (verbatim):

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

- [PAGE READ] Keyframe strategy: single first frame for simple action; first + last frame for a definite endpoint; per-shot keyframes "whenever identity, costume, location, or blocking must hold". — [SKILL.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/SKILL.md)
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

**3.11 Official Google Veo 3.1 templates (verbatim)** — [Google Cloud blog, "Ultimate prompting guide for Veo 3.1"](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1) [PAGE READ]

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

**3.12 Script written as generatable shots, then per-shot prompts (verbatim, English)** — publisher: WaveSpeed blog (vendor of model access; no outcome evidence) — [WaveSpeed](https://wavespeed.ai/blog/ai-guides/write-a-vertical-ai-short-drama-script-that-ends-on-a-cliffhanger/) [PAGE READ]

Writing rules quoted: "One location per scene. Each scene heading becomes a location reference image." "One action per shot. If a sentence contains "and then", it is two shots." "Name the speaker on every line. No "they argue". Write the lines." "Write sound. Rain, a door bell, a phone buzzing. Native-audio models use it."

Example episode script (numbered shots with durations):
```text
EP 01 - "WRONG ADDRESS"
INT. FLOWER SHOP - NIGHT
1. Rain on the window. Neon "BLOOM" sign flickers. (4s, no dialogue)
2. MARA (late 20s, copper bob, green apron) trims stems. Door bell rings. (5s)
3. JUN (30s, yellow rain jacket, delivery bag) steps in, soaked. (5s)
 JUN: Same address as last night. Fourteen Orchard Lane.
4. MARA doesn't look up. (5s)
 MARA: There is no Fourteen. The street ends at twelve.
5. JUN sets the empty delivery slip on the counter. (6s)
 JUN: Then who keeps signing for them?
6. MARA turns the slip toward herself. A beat. (4s)
7. INSERT - the slip. The signature reads: MARA. (4s, rain only)
8. MARA's face. She has never signed it. The bell rings again behind her. (4s)
 CUT TO BLACK.
```
Per-shot prompt in three layers ("a one-sentence summary, a timed breakdown, then consistency notes"), shot 5, Seedance 2.5 text-to-video with three reference images:
```text
Jun from @Image 2 places a delivery slip on the counter of the flower shop from @Image 3 in front of Mara from @Image 1, night drama, medium two-shot, static camera.
0-2s: Jun lays the damp slip flat on the counter.
2-6s: He looks at Mara and says quietly, "Then who keeps signing for them?"
Warm shop light, rain on the window behind them, soft rain ambience, no music, no subtitles.
Settings: aspect_ratio 9:16, duration 6, resolution 480p for the draft, generate_audio true.
```
Insert shot (no people, cheaper model):
```text
Extreme close-up of a damp paper delivery slip on a wooden counter. A handwritten signature reads "Mara". A drop of rain water runs across the paper. Very slow push-in, shallow depth of field, warm light. Only the sound of rain.
```
Cliffhanger shot as image-to-video from an approved close-up ("let the prompt carry only the motion and the sound"):
```text
She stares at the slip, very still. Her eyes lift slowly toward the door behind the camera. The door bell rings once. Static close-up, the rain outside goes quiet.
```
Next-episode cold open written at the same time ("it replays the last image, it answers one part of the question, and it opens a new one"):
```text
EP 02 - "SIGNED"
INT. FLOWER SHOP - NIGHT (continuous)
1. Replay: MARA's face, the bell ringing behind her. (2s)
2. She turns. The doorway is empty, the door swinging. (3s, rain louder)
3. On the counter: a fresh bouquet that was not there before, with a card. (4s)
4. MARA reads the card. (4s)
 MARA (V.O., reading): Fourteen Orchard Lane. Thank you for signing.
```
Five cliffhanger patterns from the same page: the reveal, the arrival ("Cut on their face, not on the reaction"), the choice, the overheard line, the countdown.

**3.13 Brief block for an agentic "creative producer" (verbatim, English)** — publisher: invideo blog, 15 Jul 2026 (vendor) — [invideo](https://invideo.io/blog/ai-micro-drama-hooks-cliffhangers/) [PAGE READ]
```text
Episode structure rule (applies to every episode):
Every episode opens on a cold-open shot in the first 3 seconds: a face mid-reaction, a shock line, or a reveal in motion. Never an establishing shot. Generate 3–4 options for this shot at premium quality.
One reversal beat at the episode midpoint. No more than one flip per 60 seconds.
Every episode closes on a hook-out shot: cliffhanger type = reveal, threat, revelation, or decision. End one beat before resolution. Storyboard this frame as a vertical composite for my approval before generating video.
```
The page describes "a showrunner agent holding the show bible, tone, and world context, with a director agent per episode", with the structural rule at showrunner level. Four cliffhanger types: reveal, threat, revelation, decision.

**3.14 Hook and cliffhanger formula bank (verbatim examples, English)** — publisher: Genra blog (vendor) — [Genra](https://genra.ai/blog/ai-short-drama-script-formula-hooks-cliffhangers) [PAGE READ]
- Status Reversal: "Three years ago, they threw me out like garbage. Today, I own the company that fired them."
- Impossible Situation: "My husband's mistress is standing at the altar. The priest just asked if anyone objects. And I'm holding proof that could destroy them both — but also my daughter's future."
- Hidden Identity: "Everyone thinks I'm just the maid. They don't know my father owns this entire city."
- Ticking Clock: "I have 24 hours to find $1 million, or they'll release the video that ends my career."
- Shocking Revelation: "The DNA test came back. My twin sister? She's been dead for 20 years. So who is the woman living in my house?"
- Eight cliffhanger types: physical danger ("Sparingly"), revelation, decision, arrival, betrayal ("Mid-series turning points"), countdown, emotional confession, twist ("Season finales or major arc conclusions").

**3.15 Beat-to-prompt structure for image/video generation (verbatim, English)** — publisher: Kapwing resources — [Kapwing](https://www.kapwing.com/resources/how-to-create-a-high-quality-micro-drama/) [PAGE READ]
- "Do not try to generate an entire micro-drama episode in one prompt." Break the episode into visual beats (its example lists seven one-line beats), then use: `Character + action + emotion + setting + shot type + lighting + style + format`
```text
Vertical 9:16 cinematic close-up of Maya, a 24-year-old junior designer with shoulder-length dark hair, wearing a beige blazer and small gold earrings, standing in a sleek glass-walled office at night. She grips a black smartphone tightly in both hands, her knuckles tense, eyes wide with controlled shock as she looks down at evidence on the screen. Behind her, a blurred presentation slide shows a stolen design concept on a conference room monitor. Cool blue office lighting reflects off the glass walls, soft shadows across her face, shallow depth of field, realistic dramatic style, high detail, tense corporate thriller mood.
```
Note: this is the adjective-heavy style that DirectorSKILL's lexicon argues against (section 4); it suits a still keyframe more than a motion prompt.

**3.16 Three-LLM JSON pipeline for Seedance (verbatim, English)** — publisher: Atlas Cloud blog, "Kishi", 7 Aug 2026 (vendor selling Seedance access; its performance claims are unverified marketing, and it names older models such as Claude 3.5 Sonnet and GPT-4o) — [Atlas Cloud](https://www.atlascloud.ai/blog/guides/seedance-2-5-json-prompts-workflow) [PAGE READ]

Schema:
```json
{
  "project_title": "Cinematic Short Scene",
  "technical_specs": { "duration": "30s", "resolution": "4K", "aspect_ratio": "16:9", "fps": 24 },
  "multimodal_references": {
    "@image1": "character_identity_portrait.png",
    "@video1": "camera_motion_reference.mp4",
    "@audio1": "ambient_soundtrack.mp3"
  },
  "shot_list": [
    { "shot_id": "Shot 1",
      "action": "Character turns toward rain-slick window",
      "camera": "Slow tracking dolly-in, shallow depth of field f/1.8",
      "audio": "Soft whisper \"It is starting again\" with heavy rainfall SFX" },
    { "shot_id": "Shot 2",
      "action": "Extreme close-up of water droplets running down glass",
      "camera": "Static macro lens, rack focus to city lights",
      "audio": "Thunder rumble with muffled traffic noise" }
  ]
}
```
(Content verbatim; I re-indented it and escaped the inner quotation marks, which the page leaves unescaped. The page lists six blocks: technical_specs, multimodal_references, shot_list, camera, lighting_and_grade, audio.)

System prompt, phase 1 (script ingestion; the page assigns it to Kimi):
```text
Role: Master Screenplay & Asset Indexer.
Task: Parse the attached script into temporal beats for a 30-second Seedance 2.5 scene.
Instructions:
1. Break the script into discrete 10-second temporal shots.
2. Index every character, outfit, and prop with explicit handle tags (e.g., @image_detective, @image_outfit).
3. Output a structured Beat Sheet and Asset Catalog.
```
System prompt, phase 2 (the page assigns it to Claude):
```text
Role: Cinematographer & Seedance 2.5 Schema Architect.
Task: Convert Kimi's Beat Sheet & Asset Index into a raw multi-shot Seedance 2.5 JSON schema.
Rules:
1. Enforce strict key-value pairs for technical_specs, camera, lighting, and audio.
2. Use "// Cut to:" as transition markers between shot arrays to ensure sharp cuts.
3. Map camera mechanics with exact lens focal lengths (e.g., 85mm prime, f/1.4).
```
Phase 3 uses a third model to validate the JSON and bind `@image/@video/@audio` handles; the page warns that "silent JSON corruption caused by special characters in dialogue strings" is a common failure. Its 10-second shots conflict with the 3–5 s character-shot guidance in section 5.

**3.17 Official OpenAI Sora 2 prompt template (verbatim)** — [OpenAI Cookbook, Sora 2 prompting guide](https://cookbook.openai.com/examples/sora/sora2_prompting_guide) [PAGE READ]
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
Dialogue block example from the guide:
```text
Dialogue:
- Detective: "You’re lying. I can hear it in your silence."
- Suspect: "Or maybe I’m just tired of talking."
- Detective: "Either way, you’ll talk before the night’s over."
```
Guide statements: "Describing multiple shots in a single prompt is also valid ... keep each shot block distinct: one camera setup, one subject action, and one lighting recipe at a time." Supported clip lengths "4", "8", "12", "16", "20" seconds; "We recommend no more than 2 characters per generation."

**3.18 Veo dialogue prompt formula and three structures (verbatim)** — publisher: Magic Hour blog (third party) — [Magic Hour](https://magichour.ai/blog/how-to-prompt-for-speaking-in-veo-3) [PAGE READ]

`[Shot and camera] + [speaker] + [action] + [exact dialogue] + [delivery] + [ambience and sound] + [visual style].`
```text
Locked medium close-up of a woman in a quiet pottery studio, looking into the camera. She says, ‘Every piece starts with a patient hand,’ in a natural, thoughtful voice. Soft room tone and a faint pottery wheel; no music. Warm documentary lighting.
```
```text
Static two-shot in a small train compartment at night. The conductor looks at the traveler and quietly asks, ‘Are you sure this is your stop?’ The traveler glances toward the dark window and replies, ‘It has to be.’ Low train rumble, no music, restrained suspense.
```
Fallback if Veo prints the line as on-screen text: "write "The speaker says: The room is ready."" (colon, no quotation marks).

**3.19 DirectorSKILL asset templates (verbatim; extracted in second pass)** [PAGE READ]

Shot table header — [shot-plan-template.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/assets/shot-plan-template.md):
```text
| # | Sec | Beat / function | Loc | Frame content | Blocking start → move → end | Size / Angle | Lens | Move | Light dir | Light / atmos | Continuity anchors | Risk | Transition | Gen note |
```
Good-versus-bad cell examples from its field dictionary: Blocking good "starts squared to the door → right hand rises, knuckles stop 3cm short → ends hand down at his thigh, still facing the door", bad "he hesitates to knock"; Move good "slow dolly-in, 25cm over 6s", bad "slight push with a bit of drift"; Continuity anchors bad "same character and setting"; Gen note good "say "his knuckles stop short and never touch the door"; negative: knocking, hand on door. If it knocks anyway, drop to 3s."

Compact three-column variant (worked example rows):
```text
| # | Frame | Action → end state |
| 01 | WS · 35mm · high +15° · locked · 4s | He climbs into the landing, crosses it in three steps — ends squared to the door 60cm out, envelope at chest, motionless. |
| 02 | MCU · 50mm · eye level · locked · 5s | His right hand rises and stops 3cm short of the wood — ends hand down at his thigh, still facing the door. |
| 03 | ECU · 85mm · head-on, 15cm off the floor · locked · 3s | A shadow crosses the warm line under the door — ends on the line unbroken, the room now audibly occupied. |
```
Plan checks quoted: "Read the Blocking column alone. Each end state should be the next row's start state"; "One Red in five is a plan. Three Reds in five is a wish"; "Every shot needs one dominant camera move or none — never two."

First-frame keyframe template — [keyframe-prompt-template.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/assets/keyframe-prompt-template.md):
```text
[PROJ_SCnn_SHnn kf-first]. [Size, angle, camera height, ##mm].
[ID string verbatim]. [Static pose: limbs, hand shape, distances in cm], eyes on [target].
[Prop and its state]. [LOCK string verbatim]; [which setup within it, and where the key planes
fall for this camera]. [LIGHT string verbatim]. In this setup [camera-relative key direction].
[Placement, headroom, which plane sits under, depth layers].
[Stock, grain, palette]. The pose must read as [action] about to begin.
[Aspect]. [NEG_BASE + this frame's own risks].
```
Last-frame template:
```text
[PROJ_SCnn_SHnn kf-last]. [Slot 2 line, identical]. [ID string verbatim].
He has completed [action]; now [new static pose]. [Prop in its new state].
[LOCK string, identical]. [LIGHT string, identical]. [New placement if the body moved].
[Slot 9 line, identical]. Same face, same wardrobe, same room, same lamp, same lens as kf-first.
[Aspect]. [Constraints].
```
Character sheet template ("Generate once, before any shot keyframe"):
```text
[PROJ_CHAR-slug_vNN ref-face | ref-body]. [Views, evenly spaced, named left to right].
[ID string verbatim]. Neutral expression, relaxed shoulders, arms at sides.
Flat frontal light, 5600K, about 1:1 lit side to shadow side so neither side reads as the shadow
side, no rim. Plain mid-grey seamless background.
No lens distortion; subject occupies 80% of frame height. [Aspect]. [Exclusions].
```
The method relies on reusable invariant strings, e.g. `ID_COURIER: a 19-year-old Chinese man with a narrow jaw, deep-set eyes under a low brow, a 2 cm scar through the left eyebrow, ...`, plus `LOCK_` (location), `LIGHT_INVARIANT` and `NEG_BASE` strings pasted verbatim into every prompt.

Image-to-video template and a filled example — [video-prompt-template.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/assets/video-prompt-template.md):
```text
[Camera]. Starting from the input image, [subject] is [start state], then [one primary action
with speed and direction]. [Environment element] [moves how]. End with [explicit end state].
Maintain [invariants]. Avoid [negatives].
```
```text
Locked camera. His right hand rises until the knuckles stop 3cm short of the wood, holds about one
second, then lowers slowly to his thigh over about two seconds. The knuckles never touch the door.
His breath shows once against the cold rim behind him. End with the hand at his thigh, still facing
the door, the envelope still up at chest in his left hand. Same face, cap, jacket and satchel side;
same bulb camera-left. Avoid: the hand touching the door, knocking, the door opening, a second
person, rendered text.
```
First+last-frame template:
```text
Use the first image as the opening frame and the second image as the closing frame. The shot
travels from [first-frame state] to [last-frame state] through [one continuous action].
Camera [one move with distance and duration, or locked]. Motion is [pace word].
Preserve [invariants]. No [negatives].
```
Budget share per slot: camera 10–15%, start state 10%, one primary action 32%, environment 10%, end state 15%, continuity lock 10%, exclusions 8%; "the action and the end state are the two things the lexicon says never to cut."

**3.20 ai-short-drama templates and production-pack schema (extracted in second pass)** [PAGE READ] — [templates.md](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/references/templates.md), [production_pack.schema.json](https://raw.githubusercontent.com/Hao0321/ai-short-drama/HEAD/scripts/production_pack.schema.json)

Three-episode pilot table header (verbatim): `| 集 | Cold open | Pressure／選擇 | Dominant turn | Payoff／Progress | Cliffhanger | State delta | 驗證假設 |`

Shootable episode template (verbatim, Traditional Chinese):
```markdown
# EP [N] — [集名]

時長目標：
本集 dominant turn：
本集償還／新開爽債：
State before：
State after：

## Scene 1 — [地點 ID／日夜]
目的：
角色：

[畫面可見的行為，不寫角色內心]

角色名（表演方向）：台詞

Turn：
End state：

## 集尾 Cliffhanger
- 最後可見動作／資訊：
- 觀眾上一秒的預測：
- 新預測：
- 為何必須看下一集：

## Continuation Capsule
- 知情人：
- 道具持有人：
- 傷勢／外觀：
- 關係：
- 系統狀態：
- 未償爽債：
```
(Translation of labels: duration target; this episode's dominant turn; debts repaid/opened; scene purpose; characters; "[visible behaviour only, do not write the character's inner state]"; character name (performance direction): line; end-of-episode cliffhanger = last visible action/information, the audience's prediction a second earlier, the new prediction, why the next episode is unavoidable; continuation capsule = who knows, who holds the prop, injuries/appearance, relationships, system state, unpaid debts.)

JSON schema field names (from the schema file; all required): top level `project`, `greenlight`, `premise_contract`, `characters`, `locations`, `props`, `episodes`. Episode: `id, title, hook, turn, payoff, progress, cliffhanger, characters, locations, state_delta, debts_opened, debts_paid, continuation_capsule, scenes`. Scene: `id, purpose, location_id, characters, state_before, event, state_after, turn, end_hook, shots`. Shot: `id, duration_target, frame_intent, entities, observable_action, camera, audio, dialogue, continuity, end_state, negative`. Dialogue: `speaker_id, text, performance`. Character: `id, name, public_identity, hidden_truth, desire, visual_anchor, performance_anchor, voice_anchor`. Example episode object from templates.md (verbatim, Chinese values):
```json
{
  "id": "ep_001",
  "hook": "林被迫交出門禁卡時，董事長的私印從她包中落出。",
  "turn": "羞辱她的主管第一次懷疑她有董事會權限。",
  "payoff": "她用原始檔證明企劃未抄襲。",
  "progress": "觀眾知道她持有私印，但同事不知道原因。",
  "cliffhanger": "保全收到董事長親簽命令：任何人不得碰林雅。",
  "characters": ["char_lin_ya"],
  "locations": ["loc_boardroom_01"],
  "state_delta": ["主管開始懷疑林雅身份", "私印已被觀眾看見"],
  "debts_opened": [ {"id": "debt_public_firing", "due_episode": 3} ],
  "debts_paid": []
}
```

**3.21 Seedance timeline prompt format used by a storyboard skill (verbatim, Simplified Chinese)** — publisher: liangdabiao, `Seedance2-Storyboard-Generator` — [README](https://raw.githubusercontent.com/liangdabiao/Seedance2-Storyboard-Generator/HEAD/README.md) [PAGE READ]
```text
水墨武侠风格，9:16竖屏，灰白墨黑色调

0-3秒画面：高空俯拍，场景建立
3-6秒画面：镜头推进，主体引入
6-9秒画面：情节发展，冲突展现
9-12秒画面：高潮时刻，情感爆发
12-15秒画面：结尾落版，氛围延续

【声音】配乐风格 + 音效 + 对白
【参考】@图片1 角色，@图片2 场景...
```
(Style line, then 3-second timed segments, then a sound line and a reference line binding @image handles to character and scene. The skill also records each episode's last frame to bridge to the next.)

**3.22 Other leads**
- [PAGE READ] The awesome list recommends, for Seedance rendering, `liangdabiao/Seedance2-Storyboard-Generator` → `cclank/lanshu-awesome-ai-video-kit`, and lists 36 all-in-one pipelines and 58 storyboard/visual/video-prompt skills. Most-starred pipelines: `eternityspring/shuohao-skills` (★7.3k), `zenstory-ai/drama-skills` (★5.2k; separate skills `short-drama-storyboard` and `short-drama-video-prompts`, Chinese), `lixiaoxiao9888-create/manju-laoli-skill` (★3.4k). I did not extract their prompt bodies. — [awesome-short-drama-skills](https://raw.githubusercontent.com/UnderleveledBuilder/awesome-short-drama-skills/main/README.en.md)
- [PAGE READ] `jtydhr88/screenwriting-skills`: "27 agent skills ... for screenwriting, television writing and dramaturgy, distilled from 47 craft books and 23 volumes of published scripts"; skill bodies are in Chinese but answer in the user's language; invoked as `/screenwriting:sw-dialogue` etc. — [README](https://raw.githubusercontent.com/jtydhr88/screenwriting-skills/HEAD/README.md)
- [SNIPPET] `TokenRhythm/opensquilla` "ai-video-script" skill (Tessl page now 410; skill path not found in the repo) and the `smixs/visual-skills` routing claim (Seedance for multi-shot drama, Veo for dialogue) were not verified. — [Tessl](https://tessl.io/registry/skills/github/TokenRhythm/opensquilla/ai-video-script)

### Inferences
- The practical pattern across sources is a gated chain, not one mega-prompt: premise contract → greenlight score → bible with ladders and ledgers → 3-episode pilot → season skeleton → episode (with state delta) → shot timeline → per-shot prompts → QC. Each step's approved output is treated as read-only input for the next.
- LLM-written scripts carry scaffolding (numbering, checklists) that must be stripped before feeding video models; plan a "clean export" step.
- Skills help most on bible/outline and dialogue; even the best ones produce soft episode-ending hooks, so cliffhangers deserve a separate dedicated pass (for example, forcing a choice among the eight cliffhanger types).
- JSON is useful as the hand-off format between the LLM and an automation pipeline (shot id, duration, prompt, negative, audio), but the cited sources give no evidence that JSON-formatted prompts make the video model itself perform better.

### Gaps
- Custom GPT instructions for directors/storyboarders, Reddit threads (403, not pursued), Curious Refuge course material and YouTube creators' written workflows were not found: no URL was held and no new searches could be run in the second pass.
- Anthropic prompting docs were not consulted; qwe.edu.pl (ChatGPT vertical-drama guide) returns 403.
- No audience or revenue evidence links any of these templates to a commercially successful drama. The only evidence is the AI-judged blind benchmark and vendors' own unnamed case claims.
- Prompt bodies of the most-starred Chinese pipelines (shuohao-skills, zenstory drama-skills, manju-laoli-skill) and DirectorSKILL's beat-sheet, director-book, sound-plan and QC templates were not extracted.

---

## 4. How AI filmmakers structure shot prompts so edits cut together; most useful cinematography vocabulary

### Takeaway
A video model is stateless, so continuity has to be written into every keyframe and prompt as visible facts: screen side, gaze direction, travel direction, start state and end state. The most complete open reference found is DirectorSKILL's `cinematic-language.md`; all quotes below are from it unless stated.

### Cited Findings
(All [PAGE READ]; source: [cinematic-language.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/cinematic-language.md) unless another link is given. Community-authored; no external validation.)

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

**Second-pass additions (all [PAGE READ])**
- Replacing abstract words with observable behaviour (prompt lexicon "replacement table", selected rows): "realizes" → "the eyes stop scanning and fix on one point; the hand holding the cup lowers to the table"; "is angry" → "the jaw sets; the fist closes at the side until the knuckles pale; he does not raise his voice or move"; "hesitates" → "the raised hand stops 5 cm from the door and lowers back to the side without touching it"; "cinematic" → "name the lens, the frame, and the light: 40mm-equivalent, eye level, single hard source from camera-left"; "masterpiece" → "delete; it maps to nothing photographable"; "8K" → "delete; resolution is a render setting, not a prompt token". Working budgets: "40-80 words for image-to-video, 60-120 for text-to-video". "Never cut: the primary action verb, its direction, and the end state." — [prompt-lexicon.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/prompt-lexicon.md)
- Capability matrix (author's own hedge: "capability classes as of writing, not a live feature list"): dialogue + lip-sync is rated `yes` for Veo, Kling and Sora-class, `part` for Runway, Seedance/Jimeng, Wanxiang, Hailuo, Pika and Vidu, `no` for Luma; multi-shot timestamps `yes` for Wanxiang, `part` for Veo, Kling, Seedance and Sora-class; last-frame slot `yes` for Kling, Luma, Seedance, Wanxiang and Vidu. Veo: "write audio as its own sentence naming sources ... Say "no music" whenever you intend to score in the edit"; typical failure "an unrequested orchestral bed plus a camera move you never asked for". Seedance/Jimeng: "vertical is first-class on this family"; write the whole prompt in Chinese on Chinese-UI tools; prompt length 80–130 characters with a negative field, 130–180 without. — [ai-video-tool-adapters.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/ai-video-tool-adapters.md)
- Language rule: "Never write the whole prompt twice in one field — the duplicate competes with the original"; "Once a take is close, do not switch prompt languages between retries." (This contradicts the bilingual prompt strings in the story-shot-agent JSON example, section 3.10.) — [ai-video-tool-adapters.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/ai-video-tool-adapters.md)
- Splitting one action across two clips: end clip A at the "pivot" (the instant of commitment) with motion still in progress, start clip B just after it, and change angle by 30° or size by two steps. — [ai-video-tool-adapters.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/ai-video-tool-adapters.md)
- Official OpenAI guidance agrees on the unit: "Each shot should have one clear camera move and one clear subject action. Actions work best when described in beats or counts". — [OpenAI Cookbook, Sora 2 guide](https://cookbook.openai.com/examples/sora/sora2_prompting_guide)
- Vertical writing (Filmustage): "the frame is filled with a face the vast majority of the time"; location descriptions can be minimal; "reaction beats deserve explicit scripting ... What does she do with her hands? Does she look away?"; action sequences "that rel[y] on spatial storytelling and movement" do not translate to the narrow frame. — [Filmustage](https://filmustage.com/blog/how-to-write-a-vertical-drama-script/)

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
(All [PAGE READ] from DirectorSKILL unless marked; community-authored rules.)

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
- [PAGE READ] Magic Hour (third party, Veo 3.1): "Use one primary speaker per shot. Multi-person speech increases attribution and timing complexity." "Keep the line short. A line that does not fit naturally in the chosen duration is likely to rush, truncate, or drift." "If speaker attribution, timing, or lip sync fails, generate each line as a separate shot and assemble the exchange in an editor." Lip-sync aid: "Describe visible mouth orientation. A speaker facing away, covered, tiny in frame, or moving rapidly gives the model less visual information". Veo 3.1 Lite in Flow is listed at 4, 6 or 8 seconds. For non-English dialogue: "have a fluent reviewer check wording and pronunciation on the exact current model". No word count given. — [Magic Hour](https://magichour.ai/blog/how-to-prompt-for-speaking-in-veo-3)
- [PAGE READ] WaveSpeed gives a second, looser number: "people speak roughly two to three words per second. A 6-second shot holds one line of about 12 words, plus a beat of reaction"; runtime check: "count the dialogue words, divide by about 2.5 for seconds of speech, and add the seconds of each action-only shot. If the total is far over your target, cut a scene rather than squeezing every shot." — [WaveSpeed](https://wavespeed.ai/blog/ai-guides/write-a-vertical-ai-short-drama-script-that-ends-on-a-cliffhanger/)
- [PAGE READ] OpenAI (official, Sora 2): "a 4-second shot will usually accommodate one or two short exchanges, while an 8-second clip can support a few more. Long, complex speeches are unlikely to sync well and may break pacing." "The model generally follows instructions more reliably in shorter clips ... you may see better results by stitching together two 4 second clips in editing instead of generating a single 8 second clip." "label speakers consistently and use alternating turns". — [OpenAI Cookbook](https://cookbook.openai.com/examples/sora/sora2_prompting_guide)
- [PAGE READ] Script-level budget: Jenova cites "roughly 500 words per 90-second episode" (about 5.5 words/s, so this must count action lines as well as dialogue; vendor figure); StudioBinder and Bookish Elf use one to two screenplay pages per 60–120 s episode. — [Jenova](https://www.jenova.ai/en/resources/ai-microdrama-screenwriter-guide), [StudioBinder](https://www.studiobinder.com/blog/micro-drama-script/)
- [PAGE READ] Speech-rate reference points (not Portuguese): Wikipedia's "Speech tempo" gives "A typical speaking rate for English is 4 syllables per second" and a radio-bulletin study where "the average rate of bulletins varied from 168 (English, BBC) to 210 words per minutes (Spanish, RNE)", i.e. 2.8 to 3.5 words per second for read news. — [Wikipedia, Speech tempo](https://en.wikipedia.org/wiki/Speech_tempo)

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
- [PAGE READ] Motion budget (DirectorSKILL): score subject, camera and environment motion 0–3 each, multiply by duration ("×1.0 for ≤5s, ×1.3 for 6-10s, ×1.6 for >10s"), add 1 per extra person with independent action, 1 if a face fills more than a third of frame, 1 for fine hand work. Ceilings: "4 for close character work, 6 for medium and wide shots with people, 8 for environment, product, or anything with no legible face." Worked example: two men arguing with a whipping handheld camera for ten seconds scores 9.8 against a ceiling of 4; rebalanced as two locked singles scoring 3 each. "Identity error accumulates with frame index, so the earliest seconds are almost always the cleanest frames in a generation." — [ai-video-tool-adapters.md](https://raw.githubusercontent.com/wuwangzhang1216/DirectorSKILL/HEAD/references/ai-video-tool-adapters.md)
- [PAGE READ] invideo: "Write reversals as visual beats where possible, not dialogue exchanges ... a two-person dialogue scene, where packing lines into one generation flattens the pacing." WaveSpeed: readable handwriting in a generated insert "is the most likely thing to fail"; make it as a still and animate it. Kapwing: "Do not try to generate an entire micro-drama episode in one prompt." — [invideo](https://invideo.io/blog/ai-micro-drama-hooks-cliffhangers/), [WaveSpeed](https://wavespeed.ai/blog/ai-guides/write-a-vertical-ai-short-drama-script-that-ends-on-a-cliffhanger/), [Kapwing](https://www.kapwing.com/resources/how-to-create-a-high-quality-micro-drama/)
- [SNIPPET] Other third-party Veo guides (not opened): avoid combining pan, orbit and zoom with several actions; whole-prompt length of about 100–150 words. — [DreamHost](https://www.dreamhost.com/blog/veo-3-1-prompt-guide/), [VEED](https://www.veed.io/learn/veo-3-1-prompts)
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
- **Portuguese speaking rate: no figure found.** No Portuguese-specific source was reachable without a new search. The only numbers held are English (2.5 words/s planning rate; 4 syllables/s) and Spanish read news (210 words per minute). Portuguese words average more syllables than English ones, so a lower words-per-second cap than 2.5 is the cautious assumption for PT-BR dialogue (my inference, untested); the proposed PT template in section 2 should be calibrated by timing a few generated lines.
- The 6-word on-camera limit comes from one community repository; WaveSpeed allows about 12 words in a 6-second shot and OpenAI gives only qualitative guidance. No vendor publishes an official words-per-clip figure.
- Model capabilities move quickly: multi-speaker lip-sync is rated available on Veo, Kling and Sora-class in the DirectorSKILL matrix, which itself says to verify against current documentation.
- Reddit and creator-forum evidence on failure rates could not be accessed.
