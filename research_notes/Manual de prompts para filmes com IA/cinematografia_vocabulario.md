# Vocabulário de cinematografia e direção para prompts de imagem/vídeo com IA (estado em dezembro de 2026)

> **Leia antes de usar (limites desta pesquisa).**
> - Data da coleta: 2026-12-04. O orçamento de buscas da sessão esgotou-se a meio (só 12 buscas foram executadas; 8 foram recusadas) e a rede da sessão bloqueou quase todos os sites (kingy.ai, openart.ai, higgsfield.ai, dev.to, studiobinder.com, hailuoai.video, imagine.art, promptzone.com, arxiv.org, docs.cloud.google.com). Só foi possível **abrir de facto** páginas em `cloud.google.com` e `github.com`.
> - Segunda tentativa (após aviso do coordenador de que a rede estaria aberta): 10 páginas reabertas + 2 repetições — todas voltaram a falhar com `ENOTFOUND` (kingy.ai, openart.ai, nodaro.ai, aivideobootcamp.com, hailuoai.video, screenweaver.ai, dev.to, studiobinder.com, imagine.art). Nenhum item [SNIPPET] pôde ser promovido a [ABERTO]. Não usei o Bing via WebFetch como substituto de busca porque a mensagem de limite do WebSearch proíbe contornar o orçamento por outros meios.
> - Por isso há três níveis de evidência, marcados em cada item:
>   - **[ABERTO]** = página lida na íntegra; citações verbatim confiáveis.
>   - **[SNIPPET]** = só vi o resumo/trecho devolvido pelo motor de busca; a frase pode estar truncada e a atribuição à URL é a mais provável, não confirmada. **Verificar antes de publicar como citação.**
>   - **[NÃO SOURCED]** = vocabulário padrão de cinema e frases de prompt montadas por mim; não testadas; ficam sempre em "Inferences".
> - Quase todas as fontes [SNIPPET] são blogs de fornecedores (OpenArt, Higgsfield, PixVerse, invideo, Hailuo, Morphic) = interesse comercial; tratar como "alegação da comunidade/fornecedor", não como benchmark.
> - Não encontrei NENHUM teste lado-a-lado controlado (com braço placebo, várias seeds, avaliação cega) para termos de lente, film stock ou corpo de câmera. Isso é uma lacuna real, não omissão.

---

## 1. Que termos mudam de facto o output em testes lado-a-lado (e quais são placebo)?

### Takeaway
A evidência disponível aponta para: (a) tamanho de plano, ângulo, UM movimento de câmera simples (push-in, pull-back, pan, tilt, tracking, orbit, estático), profundidade de campo e descrição concreta da fonte de luz são os termos que os guias oficiais (Google, OpenAI) e os testes de fornecedores tratam como fiáveis; (b) movimentos compostos/temporais (dolly zoom, whip pan, rack focus) falham com frequência; (c) "cinematic", "masterpiece", "8k" e nomes de realizador são rótulos fracos. Não existe teste controlado público que prove ou refute film stocks / corpos de câmera — o estatuto deles é "muda o look segundo guias, sem prova de placebo".

### Cited Findings

**Movimentos de câmera — o que obedece**
- [SNIPPET] OpenArt Arena (avaliação "Video Film"): Seedance 2.5 é 1.º em "Camera & lighting" com 1.222 pontos, 62 pontos acima do Seedance 2.0 e 195 acima do Kling 3.0 Omni. A mesma página conclui: "Detailed camera terminology does not guarantee stronger execution." — [OpenArt](https://openart.ai/blog/openart-arena-best-ai-video-model-camera-control/) (blog de fornecedor; ranking tipo arena, metodologia não verificada)
- [SNIPPET] PixVerse: "AI video models can follow camera movement, but they are easier to control when the movement has one primary direction. Stacking camera cues often creates jitter, drifting, or unwanted transitions." — [PixVerse](https://pixverse.ai/en/blog/ai-video-prompt-guide-7-tested-fixes)
- [SNIPPET] O guia de controlo de câmera do Kling documenta: "push in, pull back, pan left or right, tilt up or down, track forward, orbit slowly, and static camera." (atribuição provável; pode ser eachlabs ou OpenArt) — [OpenArt](https://openart.ai/blog/control-camera-movement-in-ai-video/) / [EachLabs](https://www.eachlabs.ai/blog/ai-video-camera-movement-prompts)
- [SNIPPET] Teste de criadora (Sophia Banton), inputs idênticos: Veo 3 foi "most obedient to prompts in terms of both subject matter and camera movement"; Runway Gen-4 "less effective with complex animation requests." **INFO ANTIGA** (Veo 3/Gen-4 = 2025). — [Higgsfield](https://higgsfield.ai/blog/ai-video-prompt-adherence-comparison) (atribuição provável)
- [SNIPPET] Whip pan é "inconsistent"; whip pan e rack focus são fracos porque exigem dados de movimento temporal (teste de "5 modelos", metodologia não vista). — [AI Video Bootcamp](https://aivideobootcamp.com/blog/cinematic-ai-video-prompts-2026/)
- [SNIPPET] Estudo de 147 vídeos da Nodaro: num teste de dolly zoom o enquadramento rodou (roll) ~90° em vez de esticar a profundidade — o movimento falhou. — [Nodaro Camera Motion Lab](https://nodaro.ai/docs/research/camera-motion-lab)
- [ABERTO] Guia oficial Google Veo 3.1 (16-out-2025, **mais de um ano; ainda é a referência oficial que encontrei**) lista como vocabulário suportado — Camera movement: "Dolly shot, tracking shot, crane shot, aerial view, slow pan, POV shot"; Composition: "Wide shot, close-up, extreme close-up, low angle, two-shot"; Lens & focus: "Shallow depth of field, wide-angle lens, soft focus, macro lens, deep focus". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Guia Sora 2 (OpenAI Cookbook, 6-out-2025 segundo resultados de busca; lido via espelho no GitHub; **INFO ANTIGA**): "Each shot should have one clear camera move and one clear subject action." Exemplos de enquadramento: "wide establishing shot, eye level", "aerial wide shot, slight downward angle"; de movimento: "slowly tilting camera", "handheld eng camera". — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md); original: [OpenAI Cookbook](https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide.md)
- [ABERTO] Repo comunitário Veo-3-Meta-Framework (v3.0, jan-2026, ~420 estrelas; **comunidade, não oficial**) lista movimentos "static, pan, tilt, dolly, truck, crane, handheld, arc" e efeitos "shallow depth of field, rack focus, wide-angle, fisheye, dolly zoom ('vertigo effect')"; declara obsoleta a sintaxe "(thats where the camera is)". — [GitHub](https://github.com/snubroot/Veo-3-Meta-Framework)

**Rótulos fracos / placebo**
- [ABERTO] Sora 2 guide, tabela fraco→forte: "Cinematic look" → "Anamorphic 2.0x lens, shallow DOF, volumetric light."; "A beautiful street at night" → "Wet asphalt, zebra crosswalk, neon signs reflecting in puddles." — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md)
- [SNIPPET] "'Cinematic' is a label, not a specification"; variáveis não especificadas são preenchidas com médias genéricas; citar nome de realizador é "another label the model averages over". — [invideo FAQ](https://invideo.io/faq/why-does-using-cinematic-in-an-ai-video-prompt-produce/) e [invideo FAQ estilo de realizador](https://invideo.io/faq/how-do-you-write-an-ai-video-prompt-in-the-style-of-a/)
- [SNIPPET] "masterpiece" e "8k" "buy nothing on models that read full sentences" e podem trabalhar contra o look de película. — [PromptZone](https://www.promptzone.com/arlo_mensah/writing-film-photography-prompts-that-work-across-models-21gl) (blog de autor; sem dados vistos)
- [SNIPPET] Um blogger testou 4 modelos de imagem com os mesmos prompts: a diferença entre imagem descartável e utilizável veio de "six or seven extra words in the prompt, not from switching models" (posição da câmera incluída). — [Segmind](https://blog.segmind.com/image-generation-prompting-tips-10-fixes-i-tested-across-4-models/)

**Film stock, corpos de câmera, lentes**
- [ABERTO] Guia oficial Google Nano Banana (6-mar-2026): nomear a câmera muda o carácter visual — GoPro (ação imersiva, distorcida), Fujifilm ("authentic color science"), câmera descartável (flash cru, nostálgico). Lente/abertura: "low-angle shot with a shallow depth of field (f/1.8)", "Wide-angle lens", "Macro lens" (o guia NÃO dá distâncias focais em mm). Película: "as if on 1980s color film, slightly grainy". Grade: "Cinematic color grading with muted teal tones". Luz: "three-point softbox setup", "Chiaroscuro lighting with harsh, high contrast", "Golden hour backlighting creating long shadows". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [SNIPPET] Alegação de fornecedor sem teste: usar o nome de um stock "triggers the model's internal weights associated with that stock's specific sensitometry". — [Hailuo](https://hailuoai.video/knowledge/photometric-film-emulation-prompting-guide)
- [SNIPPET] Photoworkout pediu ao GPT-Image-2 para imitar 10 câmeras famosas só com modelo, EXIF e cena; o veredicto não apareceu no trecho. — [Photoworkout](https://www.photoworkout.com/?p=221019)
- [SNIPPET] Marca de câmera, tipo de lente e film stock "can dramatically influence the final result—especially when stacked with lighting styles and scene context." — [The Creative Possible](https://creativepossible.substack.com/p/the-cinematic-ai-prompt-method-cameras)

**Papers académicos (camera-control / compreensão cinematográfica)**
- [ABERTO] ShotBench (Vchitect): 3,5k+ pares QA anotados por especialistas de 200+ filmes, 8 dimensões (Shot Size, Shot Framing, Camera Angle, Lens Size, Lighting Type, Lighting Conditions, Shot Composition, Camera Movement), 24 VLMs avaliados; o melhor (GPT-4o) fica em 59,3% de média. — [GitHub ShotBench](https://github.com/Vchitect/ShotBench)
- [ABERTO] CineTechBench: 7 dimensões ("shot scale, shot angle, composition, camera movement, lighting, color, and focal length"), 600+ imagens e 120 clips de filmes; avalia geradores de vídeo a reconstruir movimentos de câmera estimando trajetórias com MonST3R. (Resultados por modelo não estão no README.) — [GitHub CineTechBench](https://github.com/PRIS-CV/CineTechBench)
- [ABERTO/SNIPPET] CameraBench (NeurIPS 2025 Spotlight): no README, exemplos em que o modelo falha perguntas direcionais/compostas ("Does the camera move backward while zooming in?" modelo errado). O paper nota que amadores confundem "zoom-out" (lente, intrínseco) com "dolly-out" (câmera recua, extrínseco) e define dolly zoom como câmera a avançar enquanto faz zoom out. — [GitHub CameraBench](https://github.com/sy77777en/CameraBench); [arXiv 2504.15376](https://arxiv.org/pdf/2504.15376)
- [SNIPPET] "Geometry-Guided Camera Motion Understanding in VideoLLMs" (CVPRW 2026): "substantial errors in recognizing camera motion primitives" em VideoLLMs comuns. — [arXiv 2603.13119](https://arxiv.org/pdf/2603.13119)
- [SNIPPET] Stable Cinemetrics formaliza controlos em 4 taxonomias: Setup, Event, Lighting, Camera (resultados não vistos). — [Hugging Face papers](https://huggingface.co/papers?q=automated+filmmaking)

### Inferences

**Tabela de fiabilidade (síntese minha a partir dos achados acima — não é um benchmark):**

| Termo | Estatuto | Base |
|---|---|---|
| Tamanho de plano (wide/medium/close-up/ECU), ângulo (low/high/eye-level) | Fiável | Listas oficiais Veo e Sora |
| push-in / pull-back, pan, tilt, tracking, orbit lento, static | Fiável (um por plano) | Kling list, PixVerse, Sora "one camera move" |
| crane / aerial / POV | Fiável no Veo (lista oficial) | Google |
| shallow depth of field, macro, wide-angle | Fiável | Google Veo + Nano Banana |
| Descrição concreta da fonte de luz ("harsh fluorescent overhead lights") | Fiável | exemplos oficiais Google |
| Combinação de 2+ movimentos | Arriscado (jitter, drift) | PixVerse |
| whip pan, rack focus | Inconsistente | AI Video Bootcamp |
| dolly zoom | Falha frequente | Nodaro; confusão zoom/dolly documentada em CameraBench |
| "cinematic", "masterpiece", "8k", nome de realizador | Fraco/placebo | Sora guide, invideo, PromptZone |
| Film stock / corpo de câmera / mm exatos | Muda o look segundo guias; **sem prova controlada** | Google (câmeras), Hailuo (alegação) |

- Como os VLMs que legendam os dados de treino erram ~40% das perguntas de cinematografia (ShotBench) e confundem primitivas de movimento (CameraBench), é plausível que termos raros/compostos estejam mal rotulados no treino dos geradores — o que explicaria porque "dolly zoom" e "rack focus" falham e "close-up" não. É inferência, não foi afirmado por nenhuma fonte.
- Regra prática decorrente: descrever o EFEITO visível além do termo (ex.: em vez de só "rack focus", "focus shifts from the glass in the foreground to her face behind it").

**Glossário A — Tamanhos de plano e ângulos [NÃO SOURCED: vocabulário padrão + frases minhas, não testadas]**

| EN | PT | Definição (1 linha) | Frase de prompt |
|---|---|---|---|
| Extreme wide shot (EWS) | Grande plano geral | Paisagem domina; figura minúscula | `extreme wide shot, tiny figure in a vast landscape` |
| Wide / long shot (WS) | Plano geral | Corpo inteiro + ambiente | `wide shot, full body, environment visible` |
| Full shot | Plano inteiro | Cabeça aos pés, justo | `full shot, head to toe` |
| Cowboy shot | Plano americano | Meio da coxa para cima | `cowboy shot, framed from mid-thigh up` |
| Medium shot (MS) | Plano médio | Cintura para cima | `medium shot, waist up` |
| Medium close-up (MCU) | Plano médio fechado / plano próximo | Peito para cima | `medium close-up, chest up` |
| Close-up (CU) | Close / primeiro plano | Rosto enche o quadro | `close-up on her face` |
| Extreme close-up (ECU) | Primeiríssimo plano / plano detalhe | Olhos, boca, objeto | `extreme close-up of her eyes` |
| Insert shot | Plano de inserção / detalhe | Objeto/ação pequena que a cena precisa | `insert shot of the phone screen lighting up on the table` |
| Two-shot | Plano de dois | Duas pessoas no quadro | `two-shot, both characters in profile facing each other` |
| Over-the-shoulder (OTS) | Sobre o ombro | Ombro/nuca de A em 1.º plano, B de frente | `over-the-shoulder shot from behind X, Y facing camera` |
| POV | Câmera subjetiva | Vemos o que a personagem vê | `POV shot, we see her hands open the letter` |
| Eye-level | Altura dos olhos | Neutro | `eye-level camera` |
| Low angle | Contra-plongée | Câmera de baixo; poder | `low-angle shot looking up at him` |
| High angle | Plongée | Câmera de cima; vulnerabilidade | `high-angle shot looking down on her` |
| Bird's-eye / top-down | Plano zenital | 90° de cima | `top-down overhead shot` |
| Dutch angle | Plano holandês / inclinado | Horizonte torto; desconforto | `Dutch angle, tilted horizon` |
| Establishing shot | Plano de estabelecimento | Situa local/hora | `establishing shot of the mansion at dusk` |

**Glossário B — Movimentos de câmera [definições NÃO SOURCED; coluna "obedece?" resume achados citados acima]**

| EN | PT | Definição | Frase de prompt | Obedece? |
|---|---|---|---|---|
| Static / locked-off | Câmera fixa / tripé | Sem movimento | `static camera, locked-off tripod shot` | Sim (Kling list) |
| Pan | Panorâmica horizontal | Roda no eixo, esq./dir. | `slow pan right` | Sim |
| Tilt | Panorâmica vertical | Roda no eixo, cima/baixo | `slow tilt up from her hands to her face` | Sim |
| Push-in / dolly in | Travelling para a frente | Câmera aproxima-se fisicamente | `slow push-in on her face` | Sim (mais fiável) |
| Pull-back / dolly out | Travelling para trás | Câmera afasta-se | `camera slowly pulls back to reveal the room` | Sim |
| Truck | Travelling lateral | Câmera desloca-se de lado | `camera trucks left, parallel to the subject` | Parcial ("truck" é menos comum; "tracking" mais seguro) — inferência |
| Tracking / follow | Travelling de acompanhamento | Segue o sujeito | `tracking shot following her from behind` | Sim (lista Veo) |
| Crane / jib / boom | Grua | Sobe/desce em arco | `crane shot starting low and rising high above` | Sim no Veo (exemplo oficial) |
| Orbit / arc | Órbita / arco | Circula o sujeito | `camera orbits slowly around him` / `smooth 180-degree arc shot` | Sim (Kling; exemplo Veo c/ first+last frame) |
| Handheld | Câmera na mão | Tremor orgânico | `handheld camera, subtle natural shake` | Sim como textura (Sora: "handheld eng camera") |
| Steadicam | Steadicam | Flutua suave seguindo | `smooth Steadicam shot gliding behind her` | Sem teste encontrado |
| Drone / aerial | Drone / aéreo | Vista aérea em movimento | `aerial drone shot flying forward over the coast` | Sim (lista Veo "aerial view") |
| Zoom | Zoom | Lente muda; câmera parada | `slow zoom in (lens zoom, camera stays in place)` | Confunde-se com dolly (CameraBench) |
| Whip pan | Chicote | Pan muito rápida com blur | `fast whip pan to the right with motion blur` | Inconsistente |
| Rack focus | Mudança de foco | Foco passa de um plano a outro | `focus shifts from the foreground glass to her face in the background` | Fraco |
| Dolly zoom (vertigo) | Efeito vertigo / travelling compensado | Dolly in + zoom out; fundo estica | `dolly zoom: subject stays the same size while the background stretches away` | Falha frequente |

**Glossário C — Lentes, foco, anamórfico [NÃO SOURCED salvo indicação]**

| EN | PT | Efeito | Frase |
|---|---|---|---|
| Wide-angle (14–24mm) | Grande-angular | Espaço exagerado, distorce rostos perto | `wide-angle lens` (termo oficial Veo/Nano Banana) |
| 35mm | 35mm | Natural, "documental"/cinema | `shot on a 35mm lens` |
| 50mm | 50mm (normal) | Próximo da visão humana | `50mm lens, natural perspective` |
| 85mm | 85mm (retrato) | Comprime, favorece rostos, fundo desfocado | `85mm portrait lens, shallow depth of field` |
| Telephoto (135mm+) | Teleobjetiva | Compressão forte, isolamento | `telephoto lens, compressed background` |
| Macro | Macro | Detalhe extremo | `macro lens` (oficial) |
| Shallow depth of field | Profundidade de campo reduzida | Fundo desfocado | `very shallow depth of field`; `(f/1.8)` aparece no guia Nano Banana |
| Deep focus | Foco profundo | Tudo nítido | `deep focus` (oficial Veo) |
| Bokeh | Bokeh | Qualidade do desfoque | `soft creamy bokeh` |
| Anamorphic | Anamórfico | Flares horizontais, bokeh oval, 2.39:1 | `Anamorphic 2.0x lens, shallow DOF, volumetric light` (verbatim Sora guide) |
| Soft focus | Foco suave | Difusão, glamour | `soft focus` (oficial Veo) |

**Glossário D — Iluminação [NÃO SOURCED salvo indicação]**

| EN | PT | Definição | Frase |
|---|---|---|---|
| Three-point lighting | Luz de três pontos | Key + fill + back | `three-point softbox setup` (verbatim Nano Banana) |
| High-key | High-key / luz alta | Clara, uniforme, poucas sombras (novela, sitcom, comercial) | `bright high-key lighting, soft even light on faces, minimal shadows` |
| Low-key | Low-key / luz baixa | Escura, contraste alto (drama, thriller) | `low-key lighting, deep shadows, single hard key light` |
| Rembrandt | Rembrandt | Key a 45°; triângulo de luz na face de sombra | `Rembrandt lighting, small triangle of light on the shadow-side cheek` |
| Chiaroscuro | Claro-escuro | Contraste dramático luz/sombra | `Chiaroscuro lighting with harsh, high contrast` (verbatim Nano Banana) |
| Motivated light | Luz motivada/justificada | Luz que parece vir de fonte da cena | `lit only by the desk lamp and the glow of the monitor` |
| Practicals | Luzes práticas / de cena | Candeeiros, velas, néons visíveis | `warm practical lamps in the background` |
| Golden hour | Hora dourada | Sol baixo, quente, sombras longas | `Golden hour backlighting creating long shadows` (verbatim Nano Banana) |
| Blue hour | Hora azul | Crepúsculo frio | `blue hour, cool ambient twilight` |
| Backlight / rim | Contraluz / luz de recorte | Contorno luminoso | `warm backlight with soft rim light` (Sora guide recomenda par enquadramento + "warm backlight with soft edge light", parafraseado) |
| Neon | Néon | Cor saturada, reflexos | `neon signs reflecting in puddles` (verbatim Sora) |
| Volumetric light | Luz volumétrica | Raios visíveis em fumo/pó | `volumetric light` (verbatim Sora) |
| Hard vs soft light | Luz dura / suave | Sombras nítidas vs difusas | `hard direct sunlight` / `soft diffused window light` |

- Regra de luz do Sora guide [ABERTO]: "Describe both the quality of the light and the color anchors that reinforce it." + nomear 3–5 cores para estabilizar a paleta entre planos. — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md)

### Gaps
- Não consegui abrir o teste "AI camera moves tested on 8 video models" (kingy.ai), o "40 Cinematic Shots Tested" (gigwise.com), nem os detalhes do Nodaro (147 vídeos) e do OpenArt Arena — são as fontes mais próximas de testes lado-a-lado e precisam ser lidas na íntegra.
- Nenhum teste controlado encontrado para Kodak Portra/Vision3, ARRI Alexa/RED, ou distâncias focais em mm (24 vs 85mm) em modelos de 2026.
- Nenhum teste de câmera que inclua Sora foi encontrado nas buscas.
- Resultados por modelo do CineTechBench, Stable Cinemetrics e CameraBench (quais movimentos os geradores falham) não foram acessíveis (arxiv.org bloqueado).
- Listas de câmera da Higgsfield, Luma, Runway Academy, Hailuo director-mode: não acedidas.

---

## 2. O que recomendam cineastas/diretores de fotografia que trabalham com IA sobre como "falar" com os modelos?

### Takeaway
Não encontrei nenhuma citação verificável de DPs/realizadores na Promise, Asteria, Wonder, Secret Level, Curious Refuge, ASC Magazine ou British Cinematographer — esta pergunta fica essencialmente por responder. O que existe (guias oficiais Google/OpenAI + blogs de praticantes) converge numa regra: escrever o prompt como um briefing de plano para a equipa, por ordem fixa, com uma decisão por variável.

### Cited Findings
- [ABERTO] Fórmula oficial Veo 3.1: "[Cinematography] + [Subject] + [Action] + [Context] + [Style & Ambiance]". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Fórmula oficial Nano Banana (imagem): "[Subject] + [Action] + [Location/context] + [Composition] + [Style]"; boa prática: "Use photographic and cinematic terms like 'low angle' and 'aerial view'." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [ABERTO] Sora 2 guide: tratar o prompt como shot brief; especificar enquadramento, ângulo e profundidade de campo (o modelo preenche o que faltar); prompts curtos dão liberdade criativa, detalhados dão controlo; iterar mudando um elemento de cada vez (parafraseado). — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md)
- [SNIPPET] Resumos secundários descrevem o guia Sora 2 como "briefing a cinematographer who has never seen your storyboard". — [OpenAI Cookbook](https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide.md) (frase vista só em resumo de terceiros)
- [SNIPPET] Guia de praticante: "Give the AI what you would give a crew, in order: the shot (size and angle), the lens feel (focal length, depth of field), the light (direction, quality, mood), any movement, and the look (film stock, era, grade)." — [Storytella](https://storytella.ai/blog/ai-cinematography) (atribuição provável)
- [SNIPPET] invideo descreve "director-level prompting" como prompting "like a director prompts his crew" e lista uma pilha fixa: câmera, lente e aspect ratio, fonte de luz, paleta, composição, atmosfera, registo emocional, atribuição de filme/DP, negative prompt. — [invideo](https://invideo.io/faq/what-is-director-level-prompting-for-ai-video-and-how-do/); [invideo](https://invideo.io/faq/what-cinematography-terms-work-best-in-ai-video-prompts/)
- [SNIPPET] Fixar a luz numa imagem parada antes de animar: "Every subsequent shot inherits it without re-prompting." — fonte provável [invideo](https://invideo.io/faq/how-do-you-describe-lighting-in-an-ai-video-prompt-to/) ou [Figma](https://www.figma.com/resource-library/ai-cinematography/)
- [SNIPPET] "a lens and a camera move have fixed meanings" (por isso funcionam melhor que adjetivos). — [Figma](https://www.figma.com/resource-library/ai-cinematography/)
- [SNIPPET] Three-point lighting produz "clean, professional output that works for interviews, talking-head content, product showcases"; Rembrandt e high-key são citados como keywords a que os modelos respondem. — [Fruit Love Island AI](https://fruitloveisland.ai/blog/ai-cinematography-lighting-prompts) (blog; anedótico)
- [ABERTO] Google recomenda descrição positiva em vez de negação: preferir "a desolate landscape with no buildings or roads" a "no man-made structures". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [SNIPPET] Existe um capítulo académico de acesso aberto "Prompting the Frame" de Milton Santiago (Taylor & Francis) e uma decomposição de curta "Santiago breakdown" na Higgsfield — não lidos. — [Taylor & Francis](https://www.taylorfrancis.com/chapters/oa-edit/10.4324/9781003487623-20/prompting-frame-milton-santiago); [Higgsfield](https://higgsfield.ai/blog/Santiago-breakdown)

### Inferences
- Ordem de briefing que concilia as fontes: **plano (tamanho+ângulo) → lente/DoF → sujeito → ação (1) → luz (fonte+qualidade+cor) → movimento (1) → look (stock/época/grade) → áudio/diálogo**.
- "Image-first": gerar e aprovar o still (luz, lente, figurino) e só depois animar é a forma mais barata de garantir consistência de luz entre planos — coerente com o snippet "lock lighting on a still" e com os workflows first/last-frame do Google.

### Gaps
- Zero fontes de imprensa especializada (ASC, British Cinematographer, No Film School, PremiumBeat) ou de estúdios (Promise, Asteria, Wonder, Secret Level) e instrutores Curious Refuge: a única busca dirigida não devolveu nenhum; as restantes buscas foram recusadas por limite de orçamento.
- O capítulo de Milton Santiago e o "Santiago breakdown" parecem ser as fontes mais próximas de um cineasta a explicar o método — recomendável ler.

---

## 3. Que "look recipes" (sufixos completos) estão publicados por género, verbatim com fonte?

### Takeaway
Consegui muito poucas receitas verbatim: as páginas com bibliotecas de género (imagine.art "50+ Cinematic Examples", Morphic, Shoty, Alici) estavam bloqueadas. Abaixo estão as únicas frases copiadas de fontes; as receitas completas por género estão em "Inferences", montadas por mim e não testadas.

### Cited Findings
- [ABERTO] Look retro anos 80 (Veo, oficial): "Medium shot, a tired corporate worker, rubbing his temples in exhaustion, in front of a bulky 1980s computer in a cluttered office late at night. The scene is lit by the harsh fluorescent overhead lights and the green glow of the monochrome monitor. Retro aesthetic, shot as if on 1980s color film, slightly grainy." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Drama melancólico/romance (Veo, oficial): "Close-up with very shallow depth of field, a young woman's face, looking out a bus window at the passing city lights with her reflection faintly visible on the glass, inside a bus at night during a rainstorm, melancholic mood with cool blue tones, moody, cinematic." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Épico/fantasia (Veo, oficial): "Crane shot starting low on a lone hiker and ascending high above, revealing they are standing on the edge of a colossal, mist-filled canyon at sunrise, epic fantasy style, awe-inspiring, soft morning light." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Noir/detetive, diálogo (Veo, oficial): "…create a medium shot of the detective behind his desk. He looks up at the woman and says in a weary voice, "Of all the offices in this town, you had to walk into mine."" — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Editorial de moda / película (imagem, oficial): "[Style] Fashion magazine style editorial, shot on medium-format analog film, pronounced grain, high saturation, cinematic lighting effect." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [ABERTO] Sufixos curtos oficiais (imagem): "as if on 1980s color film, slightly grainy"; "Cinematic color grading with muted teal tones"; "Chiaroscuro lighting with harsh, high contrast"; "Golden hour backlighting creating long shadows". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [SNIPPET] Telenovela (página de fornecedor, fragmento): "high-key warm light across a marble dining table, scheming villainess in a crimson suit, slow push-in as the secret lands". — [Morphic](https://morphic.com/resources/videos/telenovela-videos)
- [SNIPPET] Soap/telenovela viral (breakdown comunitário): pistas de luz "bright, soft light emphasizing pinks and reds" e luz focada nos rostos; usa negative prompt junto com o positivo. — [Alici](https://alici.ai/formulas/media/elena-aistudio/77ad16e6-5afb-5e0e-b7bd-82e2312ab4f6-elena-aistudio-telenovela-ai-drama-video)
- [SNIPPET] K-drama: mencionar "golden hour, fairy lights, narrow alley, autumn, or rain"; cinematografia descrita como "soft lighting, pastel tones, golden hour"; nomear estação, luz, cenário e ritmo de câmera. — [Domer](https://domer.io/ai-video/korean-ai-video-generator); [Morphic](https://morphic.com/resources/videos/k-drama-videos)
- [SNIPPET] Existe uma coleção "AI Film Prompts by Genre: 50+ Cinematic Examples That Actually Work (2026)" e uma galeria de prompts de drama para Seedance 2.0 — não lidas. — [imagine.art](https://imagine.art/blogs/ai-film-prompts-guide); [Shoty](https://www.shoty.ai/community/use-cases/drama)

### Inferences
**Receitas de look por género — [NÃO SOURCED: montadas por mim com vocabulário padrão; NÃO testadas; usar como ponto de partida para testes A/B, não citar como publicadas].** Os componentes entre aspas com (†) são verbatim de fonte oficial citada acima.

| Género (PT) | Sufixo sugerido |
|---|---|
| Novela / telenovela | `bright high-key lighting, soft even light on faces, warm saturated colors, glossy interior with practical lamps, medium close-up, eye-level, slow push-in, clean digital broadcast look` |
| K-drama | `soft diffused lighting, pastel tones, gentle backlight glow, shallow depth of field, 85mm portrait lens, slow push-in, clean skin tones, golden hour` |
| Microdrama vertical | `vertical 9:16, medium close-up, face in the upper third, bright soft key light, shallow depth of field, static camera with a slow push-in, glossy high-contrast color` |
| Thriller | `low-key lighting, hard side light, deep shadows, cool desaturated palette with muted teal tones, slow push-in, shallow depth of field` |
| Drama de época | `soft window light and candlelight, warm practicals, muted earthy palette, static wide compositions, deep focus, fine film grain` |
| Terror | `underexposed low-key lighting, single motivated light source, deep black shadows, cold green-blue tint, handheld camera with subtle shake, wide-angle lens close to the subject` |
| Romance | `golden hour backlighting†, warm soft rim light, shallow depth of field, soft focus, slow orbit, pastel warm palette` |
| Ação | `handheld tracking shot, wide-angle lens, hard directional sunlight, high contrast, teal-and-orange grade, motion blur` |
| Documentário | `handheld eng camera†, natural available light, 35mm lens, eye-level, observational framing, unpolished realistic color` |
| Anos 80 | `Retro aesthetic, shot as if on 1980s color film, slightly grainy†` + `neon practicals, soft halation` |
| Anos 90 | `shot on 1990s 35mm film, slightly faded warm colors, visible grain, soft contrast` (ou `1990s camcorder home video, 4:3, interlaced look` para look vídeo) |
| Anime | `2D cel-shaded anime style, clean line art, flat colors with soft gradients, dramatic rim light` |
| 3D estilizado | `stylized 3D animation, soft global illumination, subsurface scattering on skin, shallow depth of field` |

- A diferença novela vs. drama resume-se a rácio de contraste: novela = high-key, fill forte, rostos sem sombras; drama = low-key, uma fonte, sombras assumidas. Nos snippets, "telenovela" aparece associado a "high-key warm light" e K-drama a "soft lighting, pastel tones, golden hour" — coerente com a tabela.

### Gaps
- Sem receitas verbatim publicadas para: thriller, terror, ação, documentário, drama de época, anime/3D, anos 90. As fontes prováveis (imagine.art, Shoty, Morphic, LTX Studio, Artlist, Freepik, fal.ai, Replicate) não foram acessíveis.
- Nenhuma receita testada de "high-key beauty lighting" com rácios key/fill para modelos de vídeo foi encontrada.
- Nenhuma referência a nomes de film stock (Kodak Vision3 500T, Portra 400, CineStill 800T) ou corpos (ARRI Alexa 35, RED) com fonte verificada — são muito usados pela comunidade, mas não tenho citação.

---

## 4. Como escrever emoção e performance para obter atuação subtil e credível (Veo / Sora / Kling / Seedance)?

### Takeaway
As fontes concordam em três pontos: descrever comportamento físico observável em vez de rótulos de emoção, usar modificadores de contenção ("subtle", "fleeting", "micro", "slight") e limitar cada plano a uma ação, com o tom de voz indicado na própria frase de diálogo. Tudo isto vem de guias oficiais (exemplos) e de fornecedores; não há teste controlado.

### Cited Findings
- [ABERTO] Exemplo oficial Veo de atuação contida (gesto pequeno + adjetivo de qualidade + fala): "A slight, mysterious smile plays on her lips as she replies, "You were highly recommended."" — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Tom de voz dentro da frase de fala: "He looks up at the woman and says in a weary voice, …". Sintaxe de diálogo: aspas, ex.: `A woman says, "We have to leave now."`; `SFX: thunder cracks in the distance`; `Ambient noise: the quiet hum of a starship bridge`; etiqueta `Emotion: Wonder and reverence.` em prompts com timestamps. — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Ação física como veículo de emoção (exemplo oficial): "a tired corporate worker, rubbing his temples in exhaustion". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Sora 2: "Each shot should have one clear camera move and one clear subject action."; descrever ações em beats/contagens (n passos, pausa); diálogo num bloco separado por baixo da descrição, falas curtas, oradores rotulados de forma consistente; um clip de 4 s cabe 1–2 trocas curtas (parafraseado, exceto a 1.ª frase). Exemplo de falas: "You're lying. I can hear it in your silence." — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md)
- [SNIPPET] Hailuo: usar "subtle", "fleeting" e "micro" para travar a tendência do modelo para exagerar; contrasta um prompt de sorriso largo (mais artefactos) com um contido; gerar três takes e escolher o de transição mais fluida. — [Hailuo](https://hailuoai.video/knowledge/directing-micro-expressions-cinematic-ai-close-ups) (fornecedor)
- [SNIPPET] Nemo Video: pôr desvios de olhar, viragens de cabeça e movimentos de câmera em instruções separadas para as notas faciais ficarem limpas. — [Nemo Video](https://www.nemovideo.com/tools/micro-expressions) (fornecedor)
- [SNIPPET] invideo FAQ: Kling 3.0 "currently produces the strongest facial expressions and character performance"; a geração multi-shot do Seedance 2.0 mantém expressão e identidade através de cortes em diálogo. (alegação secundária, sem fonte primária) — [invideo](https://invideo.io/faq/how-do-you-improve-facial-expression-quality-in-ai/)
- [SNIPPET] O guia Vertex AI do Veo trata a "ação" como o lugar para descrever expressões subtis junto com movimentos. — [Google Vertex AI docs](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
- [ABERTO] Repo comunitário Veo (jan-2026): descrições de sujeito incluem "emotional state and demeanor"; ações pedem "emotional expressions and subtle gestures"; lista negativa sugerida inclui "subtitles, captions, watermark, text overlays…". — [GitHub](https://github.com/snubroot/Veo-3-Meta-Framework) (comunidade)
- [SNIPPET] Existem guias Hailuo sobre subtexto/conflito e rostos rígidos — não lidos. — [Hailuo subtext](https://hailuoai.video/pages/knowledge/prompting-ai-actors-conflict-subtext); [Hailuo stiff faces](https://hailuoai.video/knowledge/fix-stiff-ai-faces)

### Inferences
**Método (síntese minha):** rótulo de emoção → comportamento visível + intensidade baixa + 1 beat.

| Em vez de… | Escrever… [NÃO SOURCED, não testado] |
|---|---|
| `she is sad` | `her eyes glisten; she swallows and looks down at her hands` |
| `he is angry` | `his jaw tightens; he exhales slowly through his nose, holding her gaze` |
| `she is shocked` | `she freezes mid-motion; her lips part slightly; a slow blink` |
| `he lies` | `he answers a beat too fast, then glances away to the left` |
| `they are in love` | `she holds his gaze a second too long, then a faint smile she tries to hide` |

**Glossário E — Direção de atores [NÃO SOURCED]**

| EN | PT | Uso em prompt |
|---|---|---|
| Micro-expression | Microexpressão | `a fleeting micro-expression of doubt crosses her face` |
| Subtext | Subtexto | escrever o que ela FAZ enquanto diz outra coisa: `she says "I'm fine." while twisting her wedding ring` |
| Beat | Beat / pausa dramática | `a beat of silence, then…`; `she pauses for one second before answering` |
| Eye-line | Linha do olhar | `looking just off-camera to the right`, `she avoids his eyes` |
| Physical business | Ação de cena / "business" | `stirring her coffee without drinking it` |
| Reaction shot | Plano de reação | `close-up reaction: she listens, barely breathing` |
| Underplayed / restrained | Contido | `restrained, naturalistic performance, minimal facial movement` |

- Anti-overacting: (1) evitar superlativos ("furious", "ecstatic", "screams"); (2) um só beat emocional por clip; (3) fechar no MCU/CU, onde gestos pequenos leem; (4) separar instruções de rosto, olhar e câmera em frases diferentes; (5) dizer o tom na tag de fala (`says quietly`, `in a weary voice`); (6) gerar 3 takes e escolher.
- Para vertical drama, o registo do género é intencionalmente mais enfático que o cinema — "subtil" aqui significa legível sem careta, não ausência de emoção (inferência minha, sem fonte).

### Gaps
- Sem guias oficiais Kling 3.0/4.0 e Seedance 2.0/2.5 lidos sobre performance; a alegação "Kling melhor em rostos" é secundária.
- Nenhum teste A/B "rótulo de emoção vs. descrição física" encontrado.
- Os exemplos verbatim bom/mau da Hailuo não foram acessíveis.

---

## 5. Cobertura de diálogo, continuidade, transições e regras de composição para drama vertical 9:16

### Takeaway
Os modelos não mantêm continuidade entre gerações por conta própria: eixo de 180°, lado de ecrã, linha do olhar, lente e tamanho de plano têm de ser reescritos em cada prompt (ou garantidos por imagens de referência / first-last frame). No vertical, os guias coincidem em close-ups e planos médios, sujeito na zona central (ou rosto no terço superior), blocking "empilhado" e legendas fora das zonas de UI — mas não obtive números de safe zone por plataforma nem citações de produtores ReelShort/DramaBox.

### Cited Findings

**Cobertura e continuidade**
- [SNIPPET] "shot-reverse-shot continuity, eyeline matching across cuts, motivated cuts, and 180-degree rule logic do not exist for the model — each generation is shot-local." — [invideo](https://invideo.io/faq/how-do-you-describe-camera-movements-and-shot-types-in/) (atribuição provável)
- [SNIPPET] Frase OTS recomendada: "Over-the-shoulder shot from behind Theo's shoulder, Mara facing camera," + declarar explicitamente a direção do olhar de cada personagem, que tem de casar com o contracampo. — [Screenweaver](https://www.screenweaver.ai/blog/dialogue-scene-prompts)
- [SNIPPET] No contracampo, manter "size, lens and height consistent" e as duas câmeras do mesmo lado da linha. — [Screenweaver](https://www.screenweaver.ai/film-techniques/camera-angles/reverse-angle)
- [SNIPPET] Exemplos para Seedance 2.0 e Kling atribuem lados de ecrã fixos a cada personagem, dizem que a linha de 180° fica fixa e que "screen direction never flips". — [Screenweaver](https://www.screenweaver.ai/blog/dialogue-scene-prompts) (atribuição provável)
- [SNIPPET] Kling entende "shot-reverse-shot dialogue" como termo (guia baseado em fal). — [Higgsfield Kling guide](https://higgsfield.ai/blog/Kling-3.0-is-on-Higgsfield-User-Guide-AI-Video-Generation) (atribuição incerta)
- [SNIPPET] Seedance 2.0: recarregar o fim de cada clip + referências de personagem e local para o momentum de câmera atravessar o corte; Seedance não usa negative prompts — formular pela positiva. Identidade: "repetition is the continuity"; manter identidade e figurino idênticos entre cortes. — [Screenweaver](https://www.screenweaver.ai/blog/dialogue-scene-prompts) (atribuição provável)
- [ABERTO] Workflow oficial Veo 3.1 para cena de diálogo com personagens consistentes ("ingredients to video"): mesmo conjunto de imagens de referência em cada prompt, um prompt por plano — "Using the provided images for the detective, the woman, and the office setting, create a medium shot of the detective behind his desk…" e depois "…create a shot focusing on the woman…". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Cobertura multi-plano numa geração com timestamps (Veo, oficial): "[00:00-00:02] Medium shot from behind a young female explorer… [00:02-00:04] Reverse shot of the explorer's freckled face… [00:04-00:06] Tracking shot following the explorer… [00:06-00:08] Wide, high-angle crane shot…". — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Sora 2: num prompt com vários planos, cada bloco mantém um setup de câmera, uma ação e uma receita de luz (parafraseado). — [espelho GitHub](https://github.com/daveebbelaar/ai-cookbook/blob/main/models/openai/08-video/docs/sora2-prompting-guide.md)
- [SNIPPET] Paper PersonaShot (arXiv, 2026): narrativas multi-shot dependem de "the 180-degree rule, eyeline matching, screen-direction consistency, and transition logic, which cannot be evaluated by treating shots independently." — [arXiv 2608.16717](https://arxiv.org/pdf/2608.16717)

**Transições / match cuts**
- [ABERTO] Transição dirigida por first+last frame (Veo 3.1, oficial): "The camera performs a smooth 180-degree arc shot, starting with the front-facing view of the singer and circling around her to seamlessly end on the POV shot from behind her on stage." — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)
- [ABERTO] Playbook comunitário "Short narrative": quatro clips (establishing, action, reaction, resolve) ligados por controlo first/last-frame. — [GitHub](https://github.com/snubroot/Veo-3-Meta-Framework) (comunidade)

**Vertical 9:16**
- [SNIPPET] Filmar/gerar nativo em 9:16; quem filma 16:9 e recorta obtém resultado que "looks like garbage". — [DEV Community (cartney)](https://dev.to/cartney/vertical-video-composition-for-drama-4-rules-they-dont-teach-c0l) (blog individual)
- [SNIPPET] Dividir o quadro em três zonas horizontais — "Upper (0-30%), Middle (30-70%), Lower (70-100%)"; o sujeito dramático ocupa a zona do meio; deixar uma zona vazia para respirar. — [DEV Community (cartney)](https://dev.to/cartney/vertical-video-composition-for-drama-the-2026-guide-567l)
- [SNIPPET] Convenção alternativa, com prompt: "vertical 9:16 frame, close-up, her face in the top third, rain-streaked window filling the lower two thirds" "produces a phone-native composition". — [invideo](https://invideo.io/blog/ai-micro-drama-vertical-shot-generation/) (as duas convenções não coincidem exatamente: zona central vs. terço superior)
- [SNIPPET] "close-ups and eye-level shots dominate since they fill the screen and create intimacy"; planos gerais perdem detalhe, enquanto close-ups, planos médios e OTS tornam as emoções mais legíveis. — [Film Threat](https://filmthreat.com/features/what-are-the-characteristics-of-vertical-micro-dramas-key-insights-on-length-and-format/); [Kapwing](https://www.kapwing.com/resources/how-to-create-a-high-quality-micro-drama/) (atribuição provável)
- [SNIPPET] Citação de produção: o 9:16 exige "close-up-driven scenes and stacked blocking for character positioning". — [TVB Europe](https://www.tvbeurope.com/production-post/the-rise-of-the-microdramas) (atribuição provável; pode ser [Morphic](https://morphic.com/resources/how-to/microdrama-scene-blocking))
- [SNIPPET] Duas camadas de safe zone: "visibility safe zone" (rostos, mãos, rótulos têm de ficar dentro) e "text safe zone" (legendas próprias sem colidir com a UI); como cada app põe a UI em sítios diferentes, desenha-se para "most likely overlays". — [Cursa](https://cursa.app/en/page/mobile-composition-framing-and-safe-zone-design)
- [SNIPPET] Ritmo de produção: 60–80 episódios em 5 a 10 dias de filmagem; as duas restrições definidoras são formato e velocidade. — [TVB Europe](https://www.tvbeurope.com/production-post/the-rise-of-the-microdramas) (atribuição provável)
- [ABERTO] Playbook comunitário Veo "Vertical social teaser (9:16)": 3–4 clips de 4–6 s, 720p para iterar, com zonas seguras para legendas. — [GitHub](https://github.com/snubroot/Veo-3-Meta-Framework) (comunidade)
- [ABERTO] Veo 3.1 suporta "Aspect ratio: 16:9 or 9:16" (sem orientação adicional para vertical). — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1)

### Inferences

**Glossário F — Cobertura e montagem [NÃO SOURCED]**

| EN | PT | Definição | Como pedir |
|---|---|---|---|
| Master shot | Plano master / de conjunto | Cena inteira num plano aberto; referência de geografia | Gerar primeiro; usar o frame como referência para os restantes |
| Coverage | Cobertura | Conjunto de planos de uma cena | Lista de planos, um prompt cada |
| Over-the-shoulder | Sobre o ombro | Ver Glossário A | frase Screenweaver acima |
| Shot / reverse shot | Campo / contracampo | Alternância A↔B | mesmo tamanho, lente e altura; lados de ecrã fixos |
| 180-degree rule | Regra dos 180° / eixo | Câmera sempre do mesmo lado da linha entre personagens | `A stays on screen left, B on screen right; camera stays on the same side of the line` |
| Eyeline match | Raccord de olhar | Olhares cruzam-se entre planos | A `looks screen right`; B `looks screen left` |
| Cutaway | Plano de corte | Corta para algo fora da ação principal | `cutaway to the clock on the wall` |
| Insert | Inserção / detalhe | Detalhe dentro da ação | `insert shot of her hand sliding the envelope across the table` |
| Match cut | Raccord gráfico / match cut | Corte que casa forma, movimento ou posição | fim do clip A e início do B com a mesma forma/posição; usar first/last frame |
| Match on action | Raccord de movimento | Ação continua através do corte | terminar A a meio do gesto; usar último frame de A como 1.º de B |
| Jump cut | Jump cut | Salto no mesmo eixo | feito na montagem, não no prompt |
| J-cut / L-cut | Corte em J / L | Som entra antes / fica depois da imagem | feito na montagem (áudio) |

**Modelo de prompts para campo/contracampo que corta bem (síntese minha, não testada):**
1. Bloco fixo repetido verbatim em todos os planos: local, hora, luz (fonte+cor), figurino/identidade de A e B, `A on screen left, B on screen right`.
2. Master: `wide two-shot, eye-level, static camera`.
3. OTS sobre A: `over-the-shoulder shot from behind A's right shoulder, B facing camera, B looks screen left toward A, medium close-up, 50mm, eye-level`.
4. OTS sobre B: espelhar — mesmo tamanho, lente, altura; `A looks screen right toward B`.
5. Insert/cutaway com a mesma luz para esconder descontinuidades.
6. Reutilizar o still do master (ou último frame) como referência em cada geração.

**Regras 9:16 (síntese; números de safe zone NÃO sourced):**
- Plano base = MCU/CU ao nível dos olhos; planos gerais só para estabelecer e curtos.
- Olhos entre o terço superior e o centro; pouco headroom; deixar o quinto inferior livre para legendas e o topo/lateral direita livres de informação crítica (zonas habituais de UI — sem valores em píxeis verificados).
- Dois em cena: empilhar em profundidade (um à frente, outro atrás, OTS) em vez de lado a lado.
- Movimento: push-in lento ou estático; evitar pans largas (o quadro é estreito).
- Ritmo: gancho no primeiro plano e cliffhanger no último são convenções do formato amplamente citadas, mas não obtive fonte nesta sessão.

### Gaps
- Safe zones em píxeis (TikTok/Reels/Shorts/ReelShort/DramaBox, 1080×1920) — busca recusada por limite; sem números verificados.
- Nenhuma citação direta de produtores de microdrama (ReelShort, DramaBox, COL/Crazy Maple) sobre headroom, duração de plano ou ritmo de corte; o artigo StudioBinder "How to Film Short Drama Clips for Vertical Video" e o guia dev.to não puderam ser abertos.
- Regras de pacing (duração média de plano, cortes por minuto) em drama vertical: nada encontrado.
- Prompts de match cut / whip-pan transition específicos para Kling/Seedance: busca recusada.
- Sem benchmark verificado de quão bem Kling 3.0/4.0 ou Seedance 2.0/2.5 mantêm o eixo de 180° em modo multi-shot (os resultados do PersonaShot não foram acessíveis).
