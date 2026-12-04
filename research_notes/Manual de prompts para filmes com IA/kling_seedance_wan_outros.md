# Prompting de modelos de vídeo IA (Kling, Seedance, Hailuo/MiniMax, Wan, Luma Ray, Pika, Higgsfield, Grok Imagine, LTX) — estado em dezembro de 2026

> NOTA METODOLÓGICA (2ª passada, 4/dez/2026). Nesta passada as páginas foram baixadas e lidas diretamente. Cada item traz uma etiqueta:
> - **[LIDO-OFICIAL]** = li o texto na página do próprio fornecedor (kling.ai, docs.byteplus.com, alibabacloud.com, platform.minimax.io, docs.agents.lumalabs.ai, create.pika.art, API do huggingface.co).
> - **[LIDO-TERCEIRO]** = li o texto na página de um terceiro (fal.ai, lumalabs.ai learning center sobre modelos de outros, higgsfield.ai, minionarts, morphic).
> - **[BUSCA]** = só resumo de busca da 1ª passada; página não lida; tratar como não verificado.
>
> Limites que continuam: (1) Reddit recusa acesso automatizado (403) e não foi consultado; (2) a busca web desta sessão esgotou e os substitutos (Bing/DuckDuckGo por URL) devolveram lixo ou captcha para consultas específicas, então **não encontrei nenhum teste publicado de diálogo em português brasileiro** nem bibliotecas de prompts originais em chinês; (3) as páginas de notas de lançamento e preços do kling.ai e o guia Ray3 da Luma (help center, 404) não renderizaram texto; (4) vários prompts de exemplo da fal para o H3 são, segundo a própria página, "excerpts rather than the full text".
>
> Os prompts da seção 6 foram copiados do texto baixado; aspas e pontuação são as da fonte.

Versões confirmadas nesta passada:
- **Kling**: VIDEO 3.0 e VIDEO 3.0 Omni são as versões documentadas nos guias oficiais lidos (jun–ago/2026). **Kling 4.0** existe e está em uso: a fal publicou em 30/set/2026 um resumo pré-lançamento baseado nas notas da Kling, e a Luma publicou em 19/out/2026 um guia com gerações feitas em "Kling 4.0 Omni". A página oficial de lançamento do 4.0 não foi lida.
- **Seedance**: 2.0 e **2.5** têm guias oficiais BytePlus, ambos lidos.
- **MiniMax**: a doc oficial lista só **MiniMax-H3** (com variantes Highspeed, Lite, Max etc.).
- **Wan**: guia oficial (atualizado 11/out/2026) cobre Wan 3.0/2.7/2.6/2.5; **Wan 3.0 não tem pesos abertos** (verificado na API do Hugging Face hoje). A Alibaba também vende e recomenda **HappyHorse 1.1** no mesmo Model Studio.
- **Luma**: API oficial documenta **ray-3.2**. **Pika 2.5** é silencioso (sem áudio). **Grok Imagine Video 1.5** na fal.

---

## 1. Que fórmula de prompt cada fornecedor recomenda oficialmente?

### Takeaway
As fórmulas oficiais lidas convergem em: sujeito + ação + cena + câmera + luz/clima (+ som), com um bloco de "mapeamento de referências" nos modelos omni e planos numerados para multi-shot. Seedance e Wan dão as fórmulas mais explícitas; a Kling diz textualmente que não há "fórmula secreta", só direção de cena clara.

### Cited Findings

**Kling (Kuaishou)**
- [LIDO-OFICIAL] Guia de 7/ago/2026: "Strong cinematic prompts are built from clear scene direction rather than secret formulas. A useful prompt usually defines the subject, action, setting, camera language, lighting, and atmosphere in plain, readable language." Tabela de elementos: Subject, Action, Scene, Camera, Lighting and Mood — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide). (A fórmula "Subject + Subject Movement + Scene + (Camera Language + Lighting + Atmosphere)" citada por terceiros na 1ª passada NÃO aparece com essas palavras na página atual.)
- [LIDO-OFICIAL] Multi-shot: "In prompt-led Multi-Shot creation, describe the scene, dialogue, camera coverage, and visual rhythm clearly." / "Custom Multi-Shot gives creators shot-level control over duration, shot size, perspective, narrative content, and camera movement." / "A strong Multi-Shot prompt should define the setting first, then organize the scene by shot order so each beat has a clear purpose." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- [LIDO-OFICIAL] Diálogo: "Use clear speaker labels in dialogue prompts"; "Keep the speaker's name, line, and delivery close together in the prompt." Tabela Omni: "Write the speaker, line, tone, and scene sound clearly." / "Name the language and delivery for each speaker." / "Keep the speaking face visible and the line clear." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide); [kling.ai Omni reference workflows (29/jun/2026)](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- [LIDO-OFICIAL] Roteiros longos: estrutura F.O.R.M.S (Focus, Outcome, Realism, Motion, Setting); começar pelo ambiente, depois sujeitos e ações em ordem cronológica; reutilizar o mesmo descritor do personagem ("the woman in a blue striped shirt") em todo o prompt — [kling.ai 10s script guide (30/jun/2026)](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide)
- [LIDO-OFICIAL] Referências Omni: "The prompt should describe how each selected asset appears and what role it plays in the scene."; exemplo oficial usa tags `@kling lipstick` e `@logo` — [kling.ai Omni](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- [LIDO-TERCEIRO] fal (5/fev/2026, parceira de API): "Think in Shots, Not Clips"; "Anchor Your Subjects Early for Consistency"; "Describe Motion Explicitly"; "Use Native Audio Intentionally"; image-to-video: "Lock First, Then Move". Quatro princípios de diálogo: P1 nomes únicos e consistentes sem pronomes; P2 ancorar a fala numa ação (ação primeiro, fala depois); P3 rótulo de tom/emoção por personagem; P4 conectivos temporais ("Immediately, …") — [fal Kling 3.0 Prompting Guide](https://blog.fal.ai/kling-3-0-prompting-guide/)
- [LIDO-TERCEIRO] Kling 4.0 (Luma, 19/out/2026): "SUBJECT → ENVIRONMENT → ACTION → CAMERA → VISUAL DETAILS → AUDIO"; avançado: "ASSET ROLES → SETTINGS → TIMELINE → CAMERA → AUDIO → CONTINUITY". Cinco regras: "Give every reference a job. Describe evidence, not adjectives. Describe what SHOULD happen. Scope your references. Start short. Earn complexity." — [Luma Kling 4.0 Prompting Guide](https://lumalabs.ai/learning-center/articles/kling-4-complete-guide)

**Seedance (ByteDance)**
- [LIDO-OFICIAL] Seedance 2.0, fórmula avançada: "precise subject + action details + scene/environment + lighting & color tone + camera movement + visual style + image quality + constraints". Padrões básicos por tarefa: referência ("Reference … in … to generate…"), edição, extensão — [BytePlus Seedance 2.0 prompt guide](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] 2.0, ordem dentro de cada plano: (1) movimento de câmera ou transição, (2) ações e expressões, (3) posição/espaço, (4) áudio. Ações: partes do corpo + amplitude/velocidade/força; "Prioritize slow, gentle, continuous small movements"; emoção exteriorizada em detalhes físicos (tabela Sadness/Joy/Anger…) em vez de "very sad" — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] 2.0, símbolos: Música `()`, Efeito sonoro `<>`, **Diálogo `{}`**, Legendas `[]`. "If the dialogue is in a less common language (neither Chinese nor English), the language must be marked, such as: says in Japanese {こんにちは}." — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5, estrutura: mapeamento de assets → "One-Sentence Summary: Subject + Location + Event + Genre/Style + Camera movement..." → descrição detalhada por timestamps ou "Shot N" → notas adicionais de consistência. "Use positive descriptions whenever possible. Negative constraints are supported for subtitles and audio control" — [BytePlus Seedance 2.5 prompt guide](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-TERCEIRO] fal (18/jun/2026): Subject + Motion obrigatórios; Environment, Look, Camera, Audio opcionais; "Put spoken lines in double quotes for lip-synced dialogue. Stack shots with 'cut to' cues."; escrever "no music" porque "an open prompt tends to come back scored like a car advert" — [fal Seedance 2.0 guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)

**Wan (Alibaba) — guia oficial, atualizado 11/out/2026**
- [LIDO-OFICIAL] Básica: "Prompt = Entity + Scene + Motion". Avançada: "Prompt = Entity (description) + Scene (description) + Motion (description) + Aesthetic control + Stylization". Image-to-video: "Prompt = Motion + Camera movement" ("The image defines the entity, scene, and style.") — [Model Studio prompt guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Som (Wan 3.0/2.7/2.6/2.5): "Prompt = Entity + Scene + Motion + Sound description (voice/sound effect/background music)"; "Voice = Character's lines + Emotion + Tone + Speed + Timbre + Accent"; "Sound effect = Source material + Action + Ambient sound"; "Background music = Background music/score + Style" — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Multi-shot (Wan 3.0/2.7/2.6): "Prompt = Overall description + Shot number + Timestamp + Shot content". Plano único: "write 'Generate single shot.'" (Wan 2.7 não aceita mais shot_type) — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Referência-para-vídeo Wan 3.0/2.7: "Prompt = Reference identifier + Action + Scene + Lines (optional) + Background music (optional)", com 'Image n'/'Video n' pela ordem de upload (em inglês com maiúscula e espaço: "Image 1"). Wan 2.6: "Prompt = Character + Action + Lines + Scene" com 'character1', até três personagens — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Intenção emocional da câmera: "a push-in creates intimacy or tension, a pull-out reveals scale or isolation, a tracking shot places the viewer alongside the subject, an orbit emphasizes the subject's importance, and a fixed camera signals stillness and focus." — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)

**Hailuo / MiniMax H3**
- [LIDO-OFICIAL] A doc descreve H3 como "an open, general-purpose multimodal video model" com Text-to-Video, Image-to-Video (primeiro e/ou último frame) e Reference Generation; oferece a tarefa "H3-Context-IR" que produz um prompt enriquecido antes da geração. Não há guia de fórmula de prompt nessa página — [MiniMax video generation guide](https://platform.minimax.io/docs/guides/video-generation)
- [LIDO-TERCEIRO] fal (31/jul/2026), oito técnicas: 1 dar função a cada referência; 2 lista de planos com tempo ("[0 to 2 seconds] … [2 to 4 seconds] …"); 3 dirigir o áudio; 4 dizer o que não quer ("Negative direction is unusually effective here"); 5 listar os traços a preservar; 6 em edições, nomear mudança e restrição juntas; 7 linguagem de câmera/filme; 8 descrever transições como eventos físicos — [fal MiniMax H3 guide](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal)
- [LIDO-TERCEIRO] Luma: "H3 understands common camera language including push, pull, pan, truck, tilt, tracking, arc, static shots, camera shake, POV, and roll."; I2V: "Opening image → first movement → continued action → final reaction." — [Luma MiniMax H3 Complete Guide](https://lumalabs.ai/learning-center/articles/minimax-h3-complete-guide)
- [BUSCA] Comandos em colchetes dos modelos Director antigos ("[Push in]", "[Pan left]"…) — legado, não verificado — [minimax-ai.chat](https://minimax-ai.chat/models/minimax-hailuo-director-models/)

**Luma Ray 3.2**
- [LIDO-OFICIAL] A API documenta parâmetros, não fórmula; exemplo de prompt i2v: "The character turns to face the camera and smiles" — [Luma Agents API, video generation](https://docs.agents.lumalabs.ai/guides/videos/generation)
- [BUSCA] Ray3 "interprets every word in your prompt"; ~100 palavras, presente, um movimento nomeado; evitar "vibrant"/"hyper-realistic" — páginas da Luma que deram 404 nesta passada ([help center](https://lumaai-help.freshdesk.com/support/solutions/articles/151000223059-how-do-i-use-ray3-prompting-effectively-), [field guide](https://lumalabs.ai/learning-center/articles/luma-video-models-field-guide)); não verificado.

**Pika 2.5**
- [LIDO-OFICIAL] "Attach a still and the subject, the framing and the grade come with it — the prompt only has to say what moves."; só texto: "A prompt on its own is the whole brief: subject, camera move, lens language, grade." — [create.pika.art Pika 2.5](https://create.pika.art/apps/pika-2-5)

**Higgsfield**
- [LIDO-TERCEIRO/fornecedor] O guia Higgsfield para Seedance abre os prompts multi-shot com uma linha de estilo, depois um parágrafo-resumo, depois "Shot 1: … Shot 6: …" e fecha com "Total: 15s / 6 shots / 16:9"; dicas: "add "no 3D, no cartoon, no VFX"" contra pele plástica; "Be explicit about what the camera is NOT doing. "No cuts, no zoom, natural head movement"" — [Higgsfield Seedance prompting guide](https://higgsfield.ai/blog/seedance-prompting-guide)
- [BUSCA] Presets de câmera na UI e Soul ID (5–10 fotos) — não verificado nesta passada — [hooked.so](https://www.hooked.so/prompts/higgsfield)

**Grok Imagine**
- [LIDO-TERCEIRO] "Any shot with more than one beat, or a line of spoken dialogue, works best written as time-coded segments like (0-4s) and (4-8s)"; "Dialogue works through double quotes." — [fal How to use Grok Imagine](https://fal.ai/learn/tools/how-to-use-grok-imagine)

### Inferences
- Gramática comum para drama: [mapeamento de referências com função] → [resumo de uma frase + estilo] → [planos numerados: enquadramento, câmera, ação, fala] → [áudio: ambiente/SFX/música ou "No background music"] → [continuidade + restrições]. É a estrutura dos exemplos oficiais de Seedance 2.5 e do template "Director Prompt" da Luma para Kling 4.0.
- "Ação antes da fala" (ancoragem visual) aparece igual na fal/Kling e no guia oficial da Alibaba; vale como regra transversal.

### Gaps
- Guia de prompt oficial da MiniMax para H3 e guia Ray3 da Luma não lidos (não localizados / 404).
- Página oficial de lançamento do Kling 4.0 e o "guia oficial" que a Luma cita não foram lidos.
- LTX-2.5, Midjourney Video e presets do Higgsfield: só [BUSCA] ou nada.

---

## 2. Quais modelos geram áudio/diálogo nativo, como se escreve o diálogo, e funciona em português?

### Takeaway
Áudio e fala nativos: Kling 3.0/3.0 Omni/4.0, Seedance 2.0/2.5, Wan 2.5+, MiniMax H3, Grok Imagine; **Pika 2.5 e (pelo que a API mostra) Ray 3.2 não geram fala**. Português: o Kling 3.0 lista só cinco idiomas (sem português); o **Kling 4.0 lista português** segundo a tabela de specs reproduzida pela fal; o Seedance 2.5 declara "more than 10 languages" sem lista no guia. Nenhum teste publicado de PT-BR foi encontrado.

### Cited Findings
- [LIDO-OFICIAL] Kling 3.0: "The current series supports five major languages: Chinese, English, Japanese, Korean, and Spanish. The system also supports dialects and accents, and dialogue in different languages within the same scene." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide). Sotaques podem ser pedidos no texto ("an Indian or British accent") — [kling.ai 10s guide](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide)
- [LIDO-OFICIAL] Kling 3.0 Omni: Element Voice Control liga uma voz a um element; Video Element Reference captura traços visuais e de áudio de um vídeo de personagem (3 a 10 s; a tabela da mesma página diz "3 to 8 seconds") — [kling.ai Omni](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element); [kling.ai 10s guide](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide)
- [LIDO-TERCEIRO] **Kling 4.0** (fal, citando a tabela de specs da Kling): "Languages: Chinese, English, Japanese, Korean, Spanish, Portuguese, German (new), French (new), and more"; texto na tela nos mesmos idiomas; áudio "Two-channel stereo (new)"; "Reference audio: Voice reference only" — [fal What is Kling 4.0 (30/set/2026)](https://fal.ai/learn/tools/what-is-kling-4-0). A fal ressalva: "Kling also promises more accurate lip sync, and dialogue scenes will be the real test of that claim."
- [LIDO-TERCEIRO] Kling 4.0, sintaxe (Luma): `[Character A], [VOICE / DELIVERY]:“[EXACT LINE]”`, com o idioma no descritor ("Davicho, American English, slightly out of breath…"); "its guide recommends putting spoken dialogue in quotation marks when specifying language or speech. Direct audio input currently functions as a voice-profile reference rather than an uploaded soundtrack" — [Luma Kling 4.0 guide](https://lumalabs.ai/learning-center/articles/kling-4-complete-guide)
- [LIDO-TERCEIRO] Kling 3.0, sintaxe (fal): `[Character A: papel, descritor de voz]: “fala”`, depois `[papel, tom]: “fala”`; "Immediately," entre falas — [fal Kling 3.0 guide](https://blog.fal.ai/kling-3-0-prompting-guide/)
- [LIDO-OFICIAL] Seedance 2.0: diálogo em `{}`; idioma menos comum deve ser marcado ("says in Japanese {…}"); "The language of dialogue must be consistent, and mixing Chinese and English should be avoided (except for proper nouns)." — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5: "native generation in **more than 10 languages**" (lista não consta no guia). Os exemplos oficiais usam as duas notações: `Dialogue: <Lina> speaks in natural American English, using a young, soft, curious child's voice: {It's showing us the way.}` e `Dialogue (elderly woman): "Fly safe, my child. Come back to me."`. Voz por referência: "Image 1 depicts the protagonist John and uses the voice timbre from Audio 1." Edição de fala: "Only edit the man's dialogue in Video 1: change it to 'Don't come over here,' and adjust the accent to an American English accent..." — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-TERCEIRO] Seedance 2.0 na fal: aspas duplas geram voz e lip-sync; "Keep the lines short. Long monologues drift out of sync, so I split a speech into a couple of shorter lines and let the cuts carry it." — [fal Seedance 2.0 guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)
- [LIDO-OFICIAL] Wan: falas no formato "X says: 'xxx'" são preservadas exatamente; sem falas descritas "the model adds them freely"; "No dialogue." suprime fala; "No background music." suprime música. Sotaque é parte da fórmula de voz (exemplo: "in American English") — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Wan, aviso na mesma página (tabela "What not to prompt"): "Lip-synced dialogue to specific words — Lip sync to exact words does not work reliably" — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL] Wan, quatro princípios para vários falantes: rótulos únicos (`[Character A: Black-suited Agent]`), ancoragem visual, rótulos de voz distintos, ligação temporal ("Immediately,") — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-OFICIAL/TERCEIRO] MiniMax H3: aceita até 3 áudios de referência (2–15 s cada, total ≤ 15 s) — [MiniMax docs](https://platform.minimax.io/docs/guides/video-generation); clonagem de voz por prompt "Match the voice in Audio 1." e troca de fala num vídeo existente — [fal H3 guide](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal). Lista de idiomas não encontrada.
- [LIDO-OFICIAL] Pika 2.5: "Does Pika 2.5 generate sound? No — renders come back silent." — [Pika](https://create.pika.art/apps/pika-2-5)
- [LIDO-OFICIAL] Luma ray-3.2: os parâmetros da API são resolução, duração, loop, hdr, exr_export, frames e keyframes; nenhum parâmetro de áudio aparece — [Luma API](https://docs.agents.lumalabs.ai/guides/videos/generation)
- [LIDO-TERCEIRO] Grok Imagine: imagem e som numa passada; diálogo entre aspas duplas — [fal Grok guide](https://fal.ai/learn/tools/how-to-use-grok-imagine)
- [LIDO-TERCEIRO] Dublagem como alternativa: Morphic recomenda dublar (transcrever, traduzir, revozear) e rodar lip-sync, e "Test a non-English scene first before committing a season." — [Morphic, best models for microdrama](https://morphic.com/resources/list/best-ai-models-for-microdrama)
- [BUSCA] Alegações de lip-sync em português no Seedance ("8+ languages") — blogs de baixa autoridade, não verificado — [similarlabs](https://similarlabs.com/blog/kling-vs-seedance-vs-veo-3-vs-higgsfield)

### Inferences
- Para novela em PT-BR, ordem de teste sugerida: (1) Kling 4.0 com `Personagem, Brazilian Portuguese, <tom>: “fala”` — único com português listado numa tabela de specs; (2) Seedance 2.5 com `says in Brazilian Portuguese {fala}` (a regra oficial do 2.0 manda marcar idiomas que não sejam chinês/inglês); (3) qualquer modelo com voz de referência gravada em português (Seedance 2.5 "voice timbre from Audio 1", H3 "Match the voice in Audio 1", Kling voice reference). Plano B: gerar com "No dialogue." e dublar + lip-sync.
- Kling 3.0 não lista português: usar 3.0 para planos sem fala ou com dublagem posterior.
- Sotaque (PT-BR vs. PT-PT) deve ser declarado, já que Kling e Wan tratam sotaque como campo explícito.

### Gaps
- Nenhum teste publicado de fala em português brasileiro em qualquer destes modelos; precisa de teste próprio.
- Lista de idiomas do Seedance 2.5, do Wan 3.0 e do H3 não encontrada nas páginas lidas.
- Tabela de specs do Kling 4.0 vista apenas via fal, não no kling.ai.

---

## 3. Como funciona o multi-shot numa única geração?

### Takeaway
Kling 3.0: até 6 planos em até 15 s, modo automático ou Custom Multi-Shot. Seedance 2.0: "Shot 1/2/3" sem timestamps (o próprio guia diz que tempo exato é instável); Seedance 2.5: timestamps de segundos inteiros ou "Shot N", até 30 s. Wan 2.6+: "Shot n [a–b s]". Kling 4.0: 3–30 s, multi-shot por padrão na Luma. H3: lista de planos com tempo em até 15 s.

### Cited Findings
- [LIDO-OFICIAL] Kling: "Kling VIDEO 3.0 and Kling VIDEO 3.0 Omni support Multi-Shot generation and up to 15 seconds of video"; estrutura-exemplo de 4 planos (villa: geral → close da mulher falando → close do homem sussurrando → médio dos dois); vocabulário: "shot-reverse-shot dialogue, cross-cutting dialogue, voice-over, push-in camera movement, close-up, wide shot, or tracking shot" — [kling.ai Omni](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- [LIDO-OFICIAL] Kling "AI Director": "a complete scene with up to six distinct shots in one pass". Automático: o modelo decide os cortes a partir de verbos e substantivos; Custom: conteúdo e duração por plano (exemplo: 3 s + 4 s + 3 s) — [kling.ai 10s guide](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide)
- [LIDO-OFICIAL] Kling, notação usada no exemplo oficial: `[Shot 1: Wide shot] … [Shot 2: Medium shot] … [Shot 3: Close-up shot] …` — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- [LIDO-TERCEIRO] Kling na API fal: "Master Prompt: …" + "Multi shot Prompt 1: … (Duration: 5 seconds)" — [fal Kling 3.0](https://blog.fal.ai/kling-3-0-prompting-guide/)
- [LIDO-TERCEIRO] Kling 4.0: template "SCENE CONTEXT / SHOT 1 — 0:00–0:03 (Framing, Camera, Action) / … / CONTINUITY / AUDIO"; "give each shot one primary idea"; para evitar cortes: "One continuous [DURATION] master shot. No cuts, no angle changes, and no scene transitions." — [Luma Kling 4.0 guide](https://lumalabs.ai/learning-center/articles/kling-4-complete-guide)
- [LIDO-OFICIAL] Seedance 2.0: "Use identifiers such as Shot 1, Shot 2, and Shot 3 … Do not impose strict limits on the duration of each segment"; "The model's support for precise timing (such as 0–3 seconds) is unstable, and forcibly limiting duration may lead to abnormal generation results."; "Try to specify only 1 type of camera movement in a single shot." — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.0, extensão vs. costura: plano-sequência por extensão para "dialogue scenes" numa só cena; clipes separados costurados para viradas e ação. Ao costurar extensões: cortar 6 frames do fim do clipe anterior e 1 frame do início do seguinte — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5: "Seedance 2.0 does not respond to timestamps and only responds to shot numbers, while Seedance 2.5 supports integer-second timestamps."; formatos "0-3 seconds...3-7 seconds...7-15 seconds", "[1s-4s]....[4s-8s]", ponto no tempo ("at the 5-second mark") e tempo relativo ("After 3 seconds, …"); sem lacunas na linha do tempo; conteúdo demais num intervalo gera cortes em excesso ou omissões — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5, storyboard multi-painel: até 15 painéis; preferir storyboard de traço simples sem texto; para alinhamento estrito usar keyframes — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-TERCEIRO] Seedance 2.5: "around three or four meaningful beats per 15 seconds" como ponto de partida — [Luma Seedance 2.5 guide](https://lumalabs.ai/learning-center/articles/seedance-2-5-complete-guide)
- [LIDO-OFICIAL] Wan: 'Shot 1 xxxx, Shot 2 xxxx' ou 'Shot 1 [0–3 s] xxxx, Shot 2 [3–6 s] xxx'; transições escritas ("Hard cut transition, fixed camera position") — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt). Contradição na mesma página: a tabela "What not to prompt" diz "Rapid scene changes within a single clip — Cuts happen between clips, not within them. One clip = one continuous shot".
- [LIDO-TERCEIRO] H3: blocos com tempo "[0 to 2 seconds] … [10 to 15 seconds] …"; setas "→ Hard cut." nos exemplos — [fal H3](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal)
- [LIDO-OFICIAL] Pika: Frames = 2 a 5 stills com uma transição por par (1–5 s cada, ou 10 s com dois frames); é interpolação, não corte — [Pika](https://create.pika.art/apps/pika-2-5)
- [LIDO-OFICIAL] Luma ray-3.2: 1–64 keyframes com índices de frame (5 s → 0–120; 10 s → 0–240), mutuamente exclusivos com start_frame/end_frame/loop — [Luma API](https://docs.agents.lumalabs.ai/guides/videos/generation)

### Inferences
- Para campo/contracampo: Kling 3.0 (rótulos de falante + "Immediately,") ou Seedance (Shot 1/2/3 com a fala dentro do plano). No Seedance 2.0 não pôr segundos; no 2.5, Wan e Kling 4.0, pôr.
- Cenas longas de conversa: gerar um plano contínuo e estender (recomendação oficial Seedance) costuma ser mais estável que forçar muitos cortes numa geração.
- Esqueleto abaixo é RECONSTRUÇÃO DO PESQUISADOR (não verbatim), combinando as convenções lidas: `Image 1 = <personagem A>; Image 2 = <personagem B>; Image 3 = <cenário>. Resumo: <quem, onde, o quê, estilo>. Shot 1 (0-4s): plano geral, câmera fixa, <ação>. Shot 2 (4-9s): plano médio sobre o ombro; <A> <gesto>; <A>, voz baixa e tensa, em português do Brasil: "<fala curta>". Shot 3 (9-15s): close em <B>, push-in lento, reação em silêncio. Áudio: <ambiente>; No background music. Manter rosto, figurino e direção da luz em todos os planos. No subtitles.`

### Gaps
- Limite de planos por geração no Seedance e no Wan não consta nos guias lidos.
- Como o multi-shot do Kling 4.0 aparece no app da própria Kling (só visto via Luma).

---

## 4. Que vocabulário de câmera cada modelo obedece?

### Takeaway
Todos os guias oficiais lidos aceitam terminologia clássica em linguagem natural e recomendam um movimento por plano. Seedance 2.5 publica a lista mais completa; Wan publica um dicionário inteiro de termos de luz, plano e ângulo.

### Cited Findings
- [LIDO-OFICIAL] Kling: "close-up, wide shot, low angle, slow push-in, pan, tilt, or tracking shot"; enquadramentos Extreme Close up, Medium Close up, Full Body Shot, Establishing Wide Shot; composição "centered", "rule of thirds", "off center"; ritmo "slow push-in", "steady tracking shot", "quick cut to a close-up reaction" — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- [LIDO-TERCEIRO] Kling 3.0 entende "profile shots, macro close-ups, tracking shots, POV, and shot-reverse-shot dialogue" — [fal Kling 3.0](https://blog.fal.ai/kling-3-0-prompting-guide/); Kling 4.0 promete movimentos mais naturais em "push-ins, pans, orbits and shot-size changes" — [fal Kling 4.0](https://fal.ai/learn/tools/what-is-kling-4-0)
- [LIDO-OFICIAL] Seedance 2.0: "medium shot, close-up, wide shot, slow push-in, smooth lateral tracking, fixed shot"; um tipo de movimento por plano — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5: planos "extreme wide shot/wide shot/medium shot/medium close-up/close-up"; movimentos "push in/pull out/pan/track/follow/orbit/dive/pull back/tilt up/handheld shake"; ângulos "low angle/overhead shot/first-person perspective"; técnicas "one-shot/long take, Hitchcock zoom/dolly zoom, aerial perspective, FPV, bullet time, handheld shot, and speed ramp". Termo técnico raro → [termo + explicação], ex.: "Rack focus: the focus shifts smoothly; …". Transições: dizer gatilho e método — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5 permite copiar câmera de um vídeo: "Refer to the action of casting the spell in Video 1 and the wrap-around camera movement in Video 2." — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- [LIDO-OFICIAL] Wan i2v: "camera pushes in", "camera moves left"; para travar: "fixed camera". Prompts oficiais abrem com etiquetas de estética separadas por vírgula ("Rim light, low contrast, medium close-up, daylight, left-heavy composition, clean single shot, warm tones, soft light, …") — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- [LIDO-TERCEIRO] H3: "push, pull, pan, truck, tilt, tracking, arc, static shots, camera shake, POV, and roll" — [Luma H3 guide](https://lumalabs.ai/learning-center/articles/minimax-h3-complete-guide); também lente e película ("subtle handheld shake, then push in quickly and rack focus", "fine grain, soft highlight halation") — [fal H3](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal)
- [LIDO-TERCEIRO] Seedance na fal: "Dolly, pan, tilt, crane, push-in, rack focus, locked-off, the model reads all of these cleanly, where "epic cinematic camera" can go a hundred directions." — [fal Seedance 2.0](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)
- [BUSCA] Wan 2.2 local: "slow dolly in", "orbital camera", "pan left", "static camera", "no zoom, no pan" — não verificado nesta passada — [HF forum](https://discuss.huggingface.co/t/how-to-get-the-most-out-of-prompts-for-wan-models/170354)

### Inferences
- Lista segura para todos: locked-off/fixed camera, slow push-in, pull back, pan, tilt, tracking/follow, orbit/arc, handheld, over-the-shoulder, close-up/medium/wide, hard cut. Sempre com velocidade.
- Em diálogo, câmera fixa ou push-in lento + "Keep the speaking face visible" (Kling oficial).

### Gaps
- Motion brush do Kling: nenhuma menção nos guias 3.0 lidos (o nav cita "Motion Control"); não verificado.
- Presets de câmera do Higgsfield: não lidos.

---

## 5. Qual modelo é melhor para qual trabalho? (specs, preços, falhas)

### Takeaway
As fontes lidas recomendam rotear por tipo de plano. Seedance (2.0/2.5) é apontado para diálogo, lip-sync e continuidade de personagem; Kling para movimento/ação, 4K e custo; Veo 3.1 para planos de estabelecimento; Wan 3.0 para tomadas longas multipersonagem; Grok Imagine para "talking heads". Todas essas comparações vêm de plataformas que vendem os modelos.

### Cited Findings

**Comparações (terceiros, com interesse comercial)**
- [LIDO-TERCEIRO] Higgsfield (20/out/2026): "Seedance 2.5 is the best model for multi-shot films that need synced audio"; "Veo 3.1 is the best model for wide, outdoor and weather-driven scenes"; "WAN 3.0 is the best model for long takes with several characters on screen"; "Kling 3.0 is the best model for character-driven, multi-shot stories, in 4K, with consistent voices, and among the cheapest of the ten at 10 credits per 5-second 720p clip"; "Grok Imagine 1.5 is the best model for talking heads and animated stills with dialogue"; "HappyHorse is the best model for motion quality and scene coherence" — [Higgsfield, best AI video models 2026](https://higgsfield.ai/blog/5-Best-AI-Video-Models-2026-Tested-Compared)
- [LIDO-TERCEIRO] MinionArts (16/jun/2026, Seedance 2.0 vs Kling 3.0 para microdrama): diálogo/lip-sync → Seedance; ação/movimento → Kling; consistência em 8–12 planos → Seedance ("95 percent reported identity preservation rate" — número reportado, não medido pelo autor); custo "broadly comparable: $0.50 to $2.50 per 10-second clip at 1080p"; recomendação: "route by scene type". ATENÇÃO: o texto afirma que o Kling 3.0 "has limited native audio capabilities" e "native 4K at 60fps", o que conflita com os guias oficiais da Kling (áudio nativo completo; 60 fps não aparece) — [MinionArts benchmark](https://www.minionarts.com/blogs/seedance-2-vs-kling-3-microdrama-production-benchmark)
- [LIDO-TERCEIRO] Morphic: "There is no single best AI model for a microdrama… route each shot to the engine that handles it best"; Seedance "Best for: Dialogue beats and draft-then-final"; Kling "Best for: Character motion with lip sync"; Veo "Best for: Cinematic establishing shots… Overkill for routine dialogue coverage" — [Morphic](https://morphic.com/resources/list/best-ai-models-for-microdrama)

**Specs confirmadas**
- [LIDO-OFICIAL] Kling 3.0/3.0 Omni: até 15 s; até 6 planos; áudio nativo; 5 idiomas; element = até 4 imagens de referência ou vídeo de 3–10 s; modo 4K nativo — [kling.ai Omni](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element); [kling.ai 10s guide](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide); [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- [LIDO-TERCEIRO] Kling 4.0 (tabela da Kling via fal): 3–30 s; 720p/1080p/4K; 21:9, 16:9, 1:1, 9:16, Auto; até 10 keyframes; primeiro e último frame; prompt até 8.000 tokens; até 10 imagens, 5 vídeos (30 s somados), 7 elements (até 3 de vídeo), 15 referências no total; HDR 10-bit e extensão até 2 min "coming soon"; edição com até 5 clipes. Flash: 3–20 s, 720p, acesso antecipado desde 28/set. Lançamento: "October is the month Kling has given for the full release, without a specific day" — [fal Kling 4.0](https://fal.ai/learn/tools/what-is-kling-4-0). Em uso na Luma em 19/out/2026 — [Luma Kling 4.0](https://lumalabs.ai/learning-center/articles/kling-4-complete-guide). As datas "15/out" e o limite "26.000 caracteres" da 1ª passada não foram confirmados.
- [LIDO-TERCEIRO] Seedance 2.0: duração "auto" ou de 4 a 15 s; 720p e 1080p na fal — [fal Seedance 2.0](https://fal.ai/learn/tools/seedance-2-0-prompting-guide). [LIDO-OFICIAL] Configuração recomendada de 4–5 assets (1–2 imagens de personagem + 1 de cena + 1 vídeo de câmera + 1 áudio); acima de 4 pessoas de referência a estabilidade cai — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- [LIDO-OFICIAL] Seedance 2.5: até 30 s; 30 imagens + 10 vídeos + 10 áudios (flash: 10/5/5); 1–5 sujeitos por referência áudio/vídeo e 1–8 por imagem funcionam melhor; proporção livre entre 0,4 e 2,5; saída MOV; edição melhor em vídeos de até 20 s — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md). [LIDO-TERCEIRO] Resolução: 480p, 720p, 1080p e 4K na fal ("native 30-second single-shot video at up to 4K") — [fal Seedance 2.5 model page](https://fal.ai/models/bytedance/seedance-2.5/text-to-video). Isto resolve o conflito da 1ª passada: 4K existe na fal; "API máx. 720p" não se confirmou.
- [LIDO-OFICIAL] Wan 3.0 (wan3.0-video / -prime): até 30 s, 480P/720P/1080P, proporção adaptativa, duração inteligente, liga/desliga áudio, áudio de referência, primeiro/último frame, referências múltiplas de imagem, vídeo e áudio. HappyHorse 1.1: 1080P, 3–15 s, com áudio; a Alibaba o recomenda para t2v, i2v e r2v — [Model Studio video generation](https://www.alibabacloud.com/help/en/model-studio/video-generation)
- [LIDO-OFICIAL] Wan aberto: o modelo mais recente no Hugging Face da Wan-AI é Wan2.2-Animate-2-14B (ago/2026) e Wan-Dancer-14B (jul/2026); não há Wan 2.5, 2.6, 2.7 nem 3.0 — [API Hugging Face, autor Wan-AI](https://huggingface.co/api/models?author=Wan-AI&sort=lastModified&direction=-1&limit=30). Coincide com [wan30.video](https://wan30.video/wan-3-0-open-source/) [LIDO-TERCEIRO]. A alegação "Apache 2.0" da 1ª passada está errada para o 3.0.
- [LIDO-OFICIAL] MiniMax-H3: 768P ou 2K; 4–15 s (inteiros); até 3 vídeos e 3 áudios de referência — [MiniMax docs](https://platform.minimax.io/docs/guides/video-generation). [LIDO-TERCEIRO] Na fal: 5–15 s, 24 fps, 2K, estéreo, prompt até 7.000 caracteres, até 9 imagens + 3 vídeos + 3 áudios (12 arquivos); a fal o descreve como "released with open weights" — [fal H3](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal). Não verifiquei o repositório de pesos.
- [LIDO-OFICIAL] Luma ray-3.2: duração 5 s ou 10 s; 360p/540p/720p/1080p; HDR só em 720p/1080p e não com 10 s; start/end frame não com 10 s; 1–64 keyframes — [Luma API](https://docs.agents.lumalabs.ai/guides/videos/generation). ("20 s" e "16 keyframes" da 1ª passada não se confirmam na API.)
- [LIDO-OFICIAL] Pika 2.5: 5 s só com texto; 5 ou 10 s com imagem; 720p/1080p; sem áudio — [Pika](https://create.pika.art/apps/pika-2-5)
- [LIDO-TERCEIRO] Grok Imagine Video 1.5: até 15 s; edição de vídeo limitada a 8 s e 854×480 — [fal Grok](https://fal.ai/learn/tools/how-to-use-grok-imagine); Higgsfield Cinema Studio 4.0: até 30 s, até 50 referências — [Higgsfield](https://higgsfield.ai/blog/5-Best-AI-Video-Models-2026-Tested-Compared)

**Preço por segundo (onde a página declara)**
| Modelo | Preço | Fonte |
|---|---|---|
| MiniMax-H3 | 2K $0,13/s; 768P $0,08/s | [LIDO-OFICIAL] [MiniMax pricing](https://platform.minimax.io/docs/pricing/overview) |
| MiniMax-H3-Highspeed | 768P $0,06/s; 480P $0,04/s | idem |
| MiniMax-H3-Lite | 768P $0,04/s; 480P $0,025/s | idem (vídeo de entrada cobrado igual; áudio de entrada grátis; 5 primeiras imagens grátis) |
| wan3.0-video-prime | 480P $0,068/s; 720P $0,14/s; 1080P $0,28/s | [LIDO-OFICIAL] [Model Studio pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing) (entrada + saída cobradas por segundo) |
| wan3.0-video | 480P 0,05; 720P 0,1; 1080P 0,2 (por segundo; 30 s grátis em Singapura) | idem |
| wan2.7-t2v / wan2.6-t2v | 720P $0,10/s; 1080P $0,15/s | idem |
| Kling 3.0 Pro (fal) | $0,112/s sem áudio; $0,168/s com áudio; $0,196/s com voice control | [LIDO-TERCEIRO] [fal Kling v3 Pro](https://fal.ai/models/fal-ai/kling-video/v3/pro/text-to-video) |
| Kling 3.0, modo 4K (app) | 30 créditos por segundo | [LIDO-OFICIAL] [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide) |
| Seedance 2.0 (fal) | 720p $0,3034/s; 1080p $0,682/s, áudio incluído | [LIDO-TERCEIRO] [fal Seedance 2.0](https://fal.ai/learn/tools/seedance-2-0-prompting-guide) |
| Seedance 2.5 (fal) | 480p ~$0,2205/s; 720p ~$0,4730/s; 1080p ~$1,164/s; 4K ~$1,840/s (16:9) | [LIDO-TERCEIRO] [fal Seedance 2.5](https://fal.ai/models/bytedance/seedance-2.5/text-to-video) |
| Grok Imagine (fal) | t2v $0,05/s 480p, $0,07/s 720p; i2v 1.5 $0,08/s 480p, $0,14/s 720p + $0,01 por imagem | [LIDO-TERCEIRO] [fal Grok](https://fal.ai/learn/tools/how-to-use-grok-imagine) |

**Modos de falha e correções (oficiais salvo indicação)**
- Seedance 2.0 — rosto muda no meio (ID drift): usar close do rosto + corpo inteiro como imagens separadas; pôr os assets mais críticos primeiro; "Using multi-view character images is not recommended" no 2.0 (o 2.5 já aceita multi-view) — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- Seedance — legendas indesejadas: "Keep it subtitle-free" / "Avoid generating any text or subtitles"; gerar em paisagem e recortar para vertical ("the probability of generating subtitles in landscape is significantly lower than in portrait") — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- Seedance — personagens duplicados ("gêmeos"): ligar cada personagem à sua imagem a cada menção e acrescentar a restrição global "Do not generate duplicate avatars or a twin effect…"; não colar o roteiro inteiro como prompt — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- Seedance — degradação ao estender várias vezes: limitar o número de extensões; converter para "white 3D model" antes de continuar — [BytePlus 2.0](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md)
- Seedance 2.5 — olhos brilhando com emoção intensa: trocar "fanatical"/"extremely shocked" por termos neutros como "amazed" — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- Seedance 2.5 — música apesar de "no BGM": abrir com uma "Audio policy (applies to all shots)", enumerar sinônimos (music, BGM, score, instrumental, melody, synth, ambient pad…) e repetir no fim; ou isolar vozes na pós — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- Seedance 2.5 — mapear referências só dentro da imagem (nome escrito na foto) causa confusão; mapear no texto — [BytePlus 2.5](https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md)
- Wan — evitar: pessoas reais pelo nome; texto legível exato; sequências de ação longas; lip-sync de palavras exatas ("does not work reliably") — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- Kling/Wan — falas fundidas ou atribuídas ao personagem errado: rótulos únicos, ação antes da fala, "Immediately," entre falas — [fal Kling 3.0](https://blog.fal.ai/kling-3-0-prompting-guide/) [LIDO-TERCEIRO]; [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- Seedance (fal) — monólogos longos saem de sincronia: dividir em falas curtas entre cortes — [fal Seedance 2.0](https://fal.ai/learn/tools/seedance-2-0-prompting-guide) [LIDO-TERCEIRO]
- [BUSCA] Wan 2.2 local: com LoRA Lightx2v usar CFG 1 (prompt negativo deixa de atuar); shift 8 (T2V) / 5 (I2V) contra câmera lenta — não verificado — [thundercompute](https://www.thundercompute.com/blog/wan-2-2-comfyui-ai-video-model)

### Inferences
- Custo: H3 e Wan 3.0 são várias vezes mais baratos por segundo via API oficial do que Seedance 2.5 na fal (ex.: 1080p/2K ≈ $0,13–0,28/s contra ≈ $1,16/s); Kling 3.0 Pro com áudio fica no meio ($0,168/s). Preços de plataformas diferentes não são diretamente comparáveis.
- Roteamento para novela (inferência): diálogo com elenco fixo → Seedance 2.5 ou Kling 4.0 (este com português listado); ação e inserts → Kling 3.0/4.0; volume barato e rascunhos → H3 Lite/Highspeed ou Wan 3.0; estabelecimento premium → Veo 3.1; local/aberto → Wan 2.2 (sem fala nativa) ou, se os pesos do H3 forem confirmados, H3.

### Gaps
- Nenhuma comparação independente com notas publicadas; todas as lidas são de plataformas vendedoras.
- Preços oficiais BytePlus (Seedance), tabela de créditos do app Kling, preço do Kling 4.0 e do Luma Ray 3.2 não capturados.
- "Pesos abertos" do H3 não verificados em repositório.

---

## 6. Prompts de exemplo verbatim para drama/cinema

### Takeaway
Abaixo, 30 entradas numeradas de prompts copiados das páginas lidas (14 de fontes oficiais Kling/ByteDance/Alibaba; o restante de fal, Luma, Higgsfield, deAPI e uma coleção comunitária no GitHub), incluindo multi-shot com diálogo, uso de @referência e um original em chinês com tradução. Nenhum está em português; os de diálogo servem de molde para trocar as falas.

### Cited Findings

**KLING**

P1 — Kling 3.0, discussão de casal, diálogo com tom [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
A dim kitchen late at night.
Only the refrigerator hum fills the silence.
A plate is set down too hard.
Ceramic clinks sharply.
[Character A: Exhausted Partner, trembling frustrated voice]: “You never listen to me.”
Immediately, the other partner turns around, eyes wide.
[Character B: Defensive Partner, shouting loudly]: “Because you never stop blaming!”
The exhausted partner exhales shakily.
[Exhausted Partner, voice cracking]: “I’m not blaming… I’m begging.”
Silence.
The defensive partner sighs heavily.
[Defensive Partner, softly, regretful]: “I don’t know how to fix this.”
A sad piano chord enters quietly.
```

P2 — Kling 3.0, interrogatório [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
A sleek modern interrogation room with cold LED lighting.
Muted gray walls, a glass window, security cameras blinking red.
Low atmospheric suspense music hums with deep bass drones.
A detective in a navy suit leans forward slowly.
His hands rest calmly on the table.
[Character A: Lead Detective, controlled serious voice]: “Let’s stop pretending.”
Immediately, the suspect shifts in their chair, tense.
[Character B: Prime Suspect, sharp defensive voice]: “I already told you everything.”
The detective slides a folder across the table.
Paper scraping sound.
[Lead Detective, calm but threatening tone]: “Then explain why your fingerprints are here.”
The suspect’s breathing quickens.
[Prime Suspect, voice trembling]: “That’s impossible…”
The detective stands suddenly, chair scraping back.
Music tightens with a rising pulse.
```

P3 — Kling 3.0, dois amigos no carro à noite [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
Inside a parked car at night.
Rain tapping softly on the roof.
Low lo-fi music playing from the speakers.
A driver grips the steering wheel, nervous.
[Character A: Driver Friend, hesitant voice]: “So… are you mad at me?”
Immediately, the passenger stares out the window.
[Character B: Passenger Friend, quiet cold tone]: “I don’t know.”
The driver swallows.
[Driver Friend, softly speaking]: “That’s worse than yes.”
The passenger sighs deeply.
[Passenger Friend, tired voice]: “I just didn’t expect it from you.”
```

P4 — Kling 3.0, reencontro no banco da praça [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
A quiet park bench in the late afternoon.
Birds chirping. Wind through trees.
Soft acoustic guitar music.
Two old friends sit side by side.
One smiles softly.
[Character A: Old Friend 1, warm nostalgic voice]: “It’s been… what, ten years?”
Immediately, the other laughs quietly.
[Character B: Old Friend 2, emotional voice]: “Too long.”
Pause.
[Old Friend 1, softly speaking]: “I missed you.”
The other nods slowly.
[Old Friend 2, whispering]: “Me too.”
```

P5 — Kling 3.0, família de manhã, quatro falantes [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
A busy kitchen in the morning.
Cereal pouring. Coffee machine buzzing.
Kids running footsteps. Backpack zippers.
A mother flips toast quickly, stressed.
[Character A: Mom, fast urgent voice]: “Shoes on! We’re leaving in five minutes!”
Immediately, a little girl whines from the hallway.
[Character B: Little Daughter, crying voice]: “I can’t find my sweater!”
The older brother groans dramatically.
[Character C: Older Brother, annoyed sarcastic tone]: “Because you never put it away.”
Mom sighs heavily.
[Mom, shouting louder]: “Nobody is fighting before 8 AM!”
The dad walks in calmly sipping coffee.
[Character D: Dad, sleepy amused voice]: “Good morning, team.”
Mom turns sharply.
[Mom, exhausted voice]: “Help.”
```

P6 — Kling 3.0, formato multi-shot da API (master + planos com duração) [LIDO-TERCEIRO, fal] — https://blog.fal.ai/kling-3-0-prompting-guide/
```
Master Prompt: Joker begins his iconic dance descent down the stairs, arms outstretched, pure chaotic joy. 
Multi shot Prompt 1: Man in red suit starts dancing at top of stairs, taking first exaggerated steps down, arms spreading wide, head tilting back in ecstasy, cigarette smoke trailing (Duration: 5 seconds)
Multi shot Prompt 2: Continuing wild dance down concrete steps, spinning and kicking, coat flapping dramatically, pure liberation and madness, reaching the bottom with triumphant pose (Duration: 5 seconds)
```

P7 — Kling 3.0, três planos rotulados [LIDO-OFICIAL] — https://kling.ai/blog/kling-ai-prompt-guide
```
[Shot 1: Wide shot] A futuristic cyberpunk female pilot walking through a neon-lit hangar toward her starship. 
[Shot 2: Medium shot] She stops and looks at the ship, a determined expression on her face. 
[Shot 3: Close-up shot] Her hand touches the cold metallic hull of the ship. 
High consistency, cinematic lighting, 4K, realistic textures.
```

P8 — Kling 3.0, movimento de câmera composto (dolly-in + pan + tilt) [LIDO-OFICIAL] — https://kling.ai/blog/kling-ai-prompt-guide
```
A smooth and deliberate dolly-in tracking shot approaching a classical marble statue of a graceful female figure standing on an elegant stone terrace. The camera starts from a medium-wide distance and slowly moves forward toward the statue with cinematic precision. As the dolly-in progresses, the camera simultaneously performs a subtle pan right and a gentle tilt upward, gradually revealing the statue’s intricate details, flowing drapery, serene facial expression, and elegant posture from a lower angle to a more heroic low-angle view. The movement is fluid, professional-grade, steady, and perfectly controlled, showcasing masterful camera work. Highly cinematic, realistic lighting with soft natural daylight, subtle god rays, and gentle atmospheric haze. Photorealistic, 8K detail, masterpiece cinematography
```

P9 — Kling 3.0 Omni, referências por @element [LIDO-OFICIAL] — https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element
```
Pure black background where a river of color matching the @kling lipstick bullet flows out of the darkness, leaving a saturated and flawless trail; subsequently, the trail comes alive like a liquid river, spreading and bleeding elegantly across the surface to form the pattern of @logo; then the liquid color converges into the actual bullet of the @kling lipstick placed on a water surface; the lipstick is surrounded by delicate water and flower buds, where the flowers slowly bloom as subtle ripples spread across the water surface.
```

P10 — Kling 3.0, estrutura oficial de cena de diálogo em 4 planos (esboço, não prompt completo) [LIDO-OFICIAL] — https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element
```
● Shot 1: Wide shot of a European villa terrace where a man and woman sit.
● Shot 2: Close-up on the woman as she speaks about the trees turning yellow.
● Shot 3: Close-up on the man as he whispers a response.
● Shot 4: Medium shot showing both characters as the woman smiles.
```

P11 — Kling 4.0 Omni, diálogo com dois personagens referenciados (8 s; "both lines land as written") [LIDO-TERCEIRO, Luma] — https://lumalabs.ai/learning-center/articles/kling-4-complete-guide
```
Davicho turns toward Brennan. 
Davicho, American English, slightly out of breath, dry understated delivery: 
“Please tell me that wasn't your plan.”
Brennan pauses before replying.
Brennan, lower male voice, calm and completely serious: 
“It was most of the plan.”
Ambience: distant alarms, light wind, debris settling.
SFX: small pieces of metal hitting the pavement.
No background music.
```

P12 — Kling 4.0, image-to-video com @Image1 e lista do que preservar [LIDO-TERCEIRO, Luma] — https://lumalabs.ai/learning-center/articles/kling-4-complete-guide
```
@Image1 defines Brennan and the opening loading bay. Preserve his facial features, mustache, short dark hair at the sides, pale yellow oxford shirt, the roll-up door, and the direction of the red alarm light. He slowly turns toward screen-right after hearing the alarm behind him, pauses, then cautiously steps backward. The camera performs a subtle handheld push-in. Maintain the same character identity and wardrobe throughout.
```

P13 — Kling 4.0, text-to-video de suspense com áudio [LIDO-TERCEIRO, Luma] — https://lumalabs.ai/learning-center/articles/kling-4-complete-guide
```
Brennan, a night-shift guard with a thick mustache, stands alone at a warehouse loading dock at 2 AM. He hears a clank inside the bay and slowly turns toward the half-open roll-up door. Handheld medium close-up slowly pushes toward his face. Cold fluorescent tubes overhead contrast with the red rotating alarm light leaking under the door. Wet concrete reflects each sweep of red. A refrigeration unit hums behind him. Distant highway traffic. No background music.
```

**SEEDANCE**

P14 — Seedance 2.0, curta de dormitório com diálogo em { } e @referências (assets: @Image 1 protagonista, @Image 2 cenário, @Video 1 câmera, @Audio 1 ambiente) [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md
```
Use the girl in @Image 1 as the main character, use @Image 2 as the dormitory scene style reference, and refer to the camera movement in @Video 1.
Shot 1: At dusk, girl @Image 1 walks briskly to the dormitory entrance @Image 2. The camera follows steadily in a medium shot. Warm yellow sunlight spills into the hallway from the window. She pauses at the doorway, takes a deep breath, and looks slightly nervous.
Shot 2: Girl @Image 1 pushes the door open and enters the dormitory. The camera cuts to an indoor medium shot. Her roommates look up at her while organizing their books. One of them smiles and asks {How did the exam go? Did you pass?}. The camera slowly cuts between half-body close-ups of several people.
Shot 3: Girl @Image 1 first lowers her head with a dejected expression. The camera gives her a close-up. Then she raises her head, unable to hold back a smile, laughs out loud, and says {I was kidding}. Her roommates start chasing and play-fighting with her. The camera slowly pulls back and freezes on a wide shot of the dormitory filled with laughter.
The entire video should have a high-definition cinematic documentary style, with warm tones and soft lighting. The character’s face remains stable without deformation; movements are natural and smooth, with no stutter or flicker. The ambient sound blends naturally with @Audio 1.
```

P15 — Seedance 2.0, confronto no penhasco (ação/atmosfera) [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md
```
Use the woman in red from @Image 1 as the female lead, use the woman in black from @Image 2 as the opponent, use the cliff and bamboo forest environment in @Image 3 as the scene reference, refer to the overall camera movement and action rhythm in @Video 1, and synchronize the background sound effects with @Audio 1.
Shot 1: At dusk, the camera slowly pushes in from a side medium shot of woman in red @Image 1. She stands at the edge of the cliff and lifts a wine flask to drink. Her sleeves and robe hem sway gently in the mountain wind. The camera circles halfway around her, moving from the front to her back. In the distance, a figure in black is faintly visible in the bamboo forest.
Shot 2: The camera zooms and fades into a long shot. From a drone perspective, it overlooks the entire cliff and bamboo forest. The two characters stand at opposite ends of the cliff. The mountain wind lifts their robe hems and dust, and the rhythm slightly accelerates with the drum beats.
Shot 3: The camera cuts back to a ground-level close shot. The two slowly draw their swords and face off. Woman in red @Image 1 shifts from a careless expression to a cold gaze. Woman in black @Image 2 looks determined, and the sword tip trembles slightly. The camera steadily follows the two as they circle each other, finally freezing on a close-up of the instant before the two swords meet.
The overall visual style should feel like a cinematic wuxia world in misty rain, with cool tones, low saturation, a film-grain texture, and rich light-and-shadow layers. The characters’ faces and body proportions remain stable without deformation. Movements are continuous and natural, not stiff, with no clipping or stutter.
```

P16 — Seedance 2.0, definir sujeitos por rótulo (perseguição) [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md
```
Define the tall man in Video 1 as police officer, and define the other short man as thief. The scene is set in a crowded daytime market, with bright sunlight, many fruit stalls, and dense pedestrian traffic, creating a lively street-market atmosphere. Thief runs forward in panic through the crowded market, while police officer follows closely behind at full speed. The two quickly weave through the stalls. A handheld camera rapidly tracks forward, with slight realistic camera shake, creating a tense chase atmosphere.
```

P17 — Seedance 2.5, drama realista em 6 planos com storyboard e @Image (personagens Li Tian e Li Qian) [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md
```
Visual Style: Domestic realistic short drama, shot on Arri Alexa Mini LF, 35 mm cinema lens, cinematic realistic lighting, indoor night scene with snow-falling night view outside the window, film grain, authentic skin texture, natural lifelike performance, subtle micro-expressions, real adult facial bone structure and facial features, no excessive beautification or skin smoothing.
Asset Bindings: Storyboard @Image1, bedroom @Image2, Li Tian @Image3, Li Qian @Image4, book *Happy Times* @Image5.
Shot 1: [Wide shot, locked-off camera, eye-level, rule-of-thirds composition] Room on a snowy winter night. In front of floor-to-ceiling windows, a man stands sideways with both hands in his pockets, gazing out at falling snow. A young girl stands beside him, watching the man quietly. Calm and restrained atmosphere. Snowflakes keep drifting against the glass window.
Shot 2: [Medium shot, over-the-shoulder shot] The girl's back serves as foreground. The man turns his head and looks gently toward the girl. The girl bows her head slightly in silence. Snow keeps falling outside the window.
Shot 3: [Medium close-up, diagonal composition] The man holds the book *Happy Times* and extends it slowly. The young girl raises her hands to receive the book.
Shot 4: [Close-up on the girl's face, central composition] The girl clutches the book tight against her chest. Her eyes turn red, teardrops roll slowly down her cheeks with a sorrowful look.
Shot 5: [Close-up on the man's face, oblique composition] The man wears a soft faint smile, gazing quietly at the tearful girl with melancholy in his eyes.
Shot 6: [Wide shot, locked-off camera] The girl turns and walks slowly out of frame. Only the man remains standing alone by the window, hands in pockets, staring out into the blowing snow. The room feels empty and still.
```

P18 — Seedance 2.5, 9 planos em ~30 s com falas por plano (o bloco de mapeamento "Image 1…4", [Subject settings], [Overall style] e [Strictly exclude] precede esta lista na fonte) [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md
```
[Shot list] (9 shots, approximately 30 seconds)
Shot 1 (0-3s): Extreme wide shot, ultra-low camera position close to the ground, looking upward, handheld camera slowly tilting downward. Refer to the grassland composition in Image 2. The dusk grassland feels vast and empty. Knee-high wild grass in the foreground sways out of focus, and warm golden lens flare sweeps across the frame.
Shot 2 (3-6s): Medium front shot with a handheld camera. The robot supports the elderly woman.
Shot 3 (6-10s): Facial close-up. The elderly woman looks reluctant to part. Dialogue (elderly woman): "Fly safe, my child. Come back to me."
Shot 4 (10-14s): Extreme wide shot tilting upward. The rocket rises with a thick white smoke trail. Dialogue (elderly woman): "There he goes... there he goes."
Shot 5 (14-18s): Extreme wide shot. The rocket explodes and breaks apart in midair. Dialogue (elderly woman): "No... no, no—"
Shot 6 (18-22s): Extreme facial close-up. The elderly woman's pupils contract and tears fall. Dialogue (elderly woman): "...he was almost there."
Shot 7 (22-25s): Close-up transitioning to a medium close-up. The elderly woman breaks down in tears. Dialogue (elderly woman): "Bring him back! Please—bring him back!"
Shot 8 (25-28s): Ultra-low-angle, nearly vertical upward shot. The robot embraces the elderly woman, forming a protective dome around her. Dialogue (robot): "Don't look up. I've got you."
Shot 9 (28-30s): Extreme wide rear shot. The two figures embrace tightly in silhouette. Dialogue (robot): "I'm still here. I'll stay... as long as you need."
```

P19 — Seedance 2.5, bloco de tempo com fala em { } e política de áudio sem música (trechos do exemplo "After optimization"/"Before optimization") [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-5-prompt-guide.md
```
Audio policy (applies to all shots): The soundtrack contains only the specified spoken dialogue plus faint natural night ambience at a low, constant level. Absolute silence otherwise. No music, BGM, score, instrumental, melody, soundtrack, synth, ambient pad, drone, swelling tone, crescendo, musical build, or stinger at any moment, especially during a reveal or when the camera looks up.
```
```
(5s-10s) | 5s
Visual: <Lina> is now dressed in a white short-sleeved top, light purple overalls, and beige canvas shoes. She slowly sits up and points at a particularly bright firefly in the grass. <Pip> lifts its head, its long ears drooping gently, and follows the direction of her finger with its shiny black eyes. Both remain on the blanket by the cabin porch. Use a low-angle medium close-up; the camera performs a restrained, steady, slow push-in toward their faces. Cool-toned moonlight outlines their silhouettes, while warm yellow window light gently illuminates <Lina>'s cheek and <Pip>'s fur. The green glow of fireflies flickers faintly in the foreground. The atmosphere is serene and intimate. Dialogue: <Lina> speaks in natural American English, using a young, soft, curious child's voice: {It's showing us the way.}
```

P20 — Seedance 2.0, diálogo de escritório com aspas e direção de entrega [LIDO-TERCEIRO, fal] — https://fal.ai/learn/tools/seedance-2-0-prompting-guide
```
Two coworkers stand at a glass office wall at dusk, the city switching its lights on behind them. The senior woman, arms crossed, says: "You ran that client call better than I would have." The younger man glances at the floor, then back up, and answers: "I nearly hung up twice." Play her line dry and a little proud, his quiet and worn out. Hold a two-shot through the exchange, then cut to a tight single on whoever is speaking, lips matched to each line. Low room tone underneath, the soft drone of an air vent, no score.
```

P21 — Seedance 2.0, narração em off com legenda sincronizada [LIDO-TERCEIRO, fal] — https://fal.ai/learn/tools/seedance-2-0-prompting-guide
```
A high aerial glides over a slot canyon as night gives way to first light, the stars thinning out while the far rim catches the earliest sun. A low, unhurried female voice narrates: "The river was carving this canyon long before anyone arrived to name it." Her line runs as a subtitle along the bottom edge, timed to the voice. Cinematic documentary grade, cool blue easing into amber as the sun clears the rock. Ambient sound: a thin high wind, the narration over it, a slow string swell beneath.
```

P22 — Seedance 2.0 (Higgsfield), comédia de horror em 6 planos / 15 s [LIDO-TERCEIRO, Higgsfield] — https://higgsfield.ai/blog/seedance-prompting-guide
```
Montage, multi-shot action Hollywood movie, don't use one camera angle or single cut, cinematic lighting, photorealistic, 35mm film quality, professional color grading, sharp focus, high detail texture, film grain, depth of field mastery, ARRI ALEXA aesthetic
A pink-haired girl with glasses, cream top and jeans sits on the hood of a white pickup truck under a concrete overpass at dusk, casually eating a burger. A shallow river channel stretches behind her, power lines and distant bridges framing the golden sky. A pale zombie with wet dark hair, bruised eyes and a blood-stained white shirt sprints toward her from the shadows of the channel. The girl calmly sets down the burger, her body erupts into a massive pale tusked creature with elongated limbs and clawed hands, devours the zombie whole, then shrinks back to human form and picks up the burger. Handheld shake throughout, dark comedy pacing with horror undertones.
Shot 1: Medium shot of the girl sitting cross-legged on the truck hood, chewing the burger lazily, golden dusk light catching her glasses and pink hair. Camera sways gently, ambient and calm.
Shot 2: Wide shot of the concrete channel as the zombie bursts from the shadows under the bridge, sprinting with jerky unnatural strides across the dry riverbed toward the truck. Camera shakes tracking the approaching threat.
Shot 3: Close-up on the girl's face as she notices the zombie, chewing slows, eyebrows rise with mild annoyance rather than fear. She sets the burger down on the hood beside her.
Shot 4: Medium shot as the girl drops off the hood and her body violently expands and twists upward into the massive pale tusked creature, spine cracking, limbs stretching, jaws splitting open wide, towering over the truck. Camera jolts with each bone-snap of the transformation.
Shot 5: Wide low-angle as the creature lunges forward and catches the charging zombie in its enormous clawed hand, lifts it off the ground and swallows it whole in one grotesque bite, jaw unhinging. Camera shudders with the impact.
Shot 6: Medium shot as the creature rapidly shrinks back into the girl, standing calmly beside the truck. She hops back onto the hood, picks up the burger, takes another bite and keeps chewing as if nothing happened.
Total: 15s / 6 shots / 16:9
```

**WAN**

P23 — Wan 3.0/2.7/2.6, exemplo oficial multi-shot [LIDO-OFICIAL] — https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
```
This story is a short play about giving up and regaining hope, told from a third-person perspective. 
Shot 1 [0–3 s] A boy sits alone in a corner of a playground, looking down at a letter in his hand. He sighs softly, his eyes filled with confusion. 
Shot 2 [4–6 s] Hard cut transition, fixed camera position, focusing on the boy's eyes, which are glistening with tears, showing loss and helplessness. 
Shot 3 [7–10 s] Hard cut transition, the scene changes to a simple classroom. A girl with a gentle and firm gaze, dressed in plain clothes, walks over to the boy with a warm and determined smile to comfort him.
```

P24 — Wan (gerado com Wan 2.5 Preview), conversa a dois à mesa [LIDO-OFICIAL] — https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
```
Group conversation,warm colors, daylight from large window, soft lighting, medium shot, center composition. A vintage wood-paneled dining room features dark wooden walls and a large window revealing lush green plants outside. Sunlight streams in through the window, casting gentle side lighting across the scene. The dining table is laden with roasted ham, fresh bread, grapes, silver cutlery, and a gleaming tea pot. A Caucasian man on the left wears a dark suit with a white shirt and black vest, his expression serious and focused as he speaks deliberately, forming clear lip movements. Across from him, a Caucasian woman with short brown hair sits in a dark dress adorned with delicate floral patterns, her calm face tinged with melancholy, eyes slightly downcast in quiet contemplation. Their hands rest lightly on the table, unmoving. The man speaks in a low tone: "We can't keep pretending everything is unchanged." The woman exhales softly, then murmurs, "But what if forgetting hurts more than remembering?"
```

P25 — Wan (Wan 2.5 Preview), sussurro com timbre e ambiente [LIDO-OFICIAL] — https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
```
Moonlight, soft lighting, side lighting, medium close-up shot, center composition. Inside a cozy children's bedroom, pale silver moonlight streams through the window, casting gentle shadows across the wooden floor. A young Caucasian girl, around 6 years old, sits curled up against a fluffy pillow, wearing a pastel pink pajama set with tiny star patterns. She tightly embraces an oversized brown teddy bear, her small face buried momentarily in its soft fur before she pulls back slightly to whisper with innocent tenderness: "Don't be afraid, I'll protect you." Her wide eyes glisten faintly in the dim light, filled with sincerity and quiet courage. The camera holds steady at eye level, capturing the delicate movement of her lips as she speaks again, voice barely above a breath: "I'm here." Faint ambient sounds of a creaking house and distant crickets fill the silence,while a soft wind rustles the sheer curtains near the window.
```

P26 — Wan 2.6 referência-para-vídeo com character1/character2 e fala; e exemplo Wan 3.0/2.7 com Image/Video [LIDO-OFICIAL] — https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt
```
This is a whimsical fairytale scene. character1 jumps and plays on the grass. character2 plays piano under a nearby apple tree. An apple falls on character2's head. character1 points at character2 and says happily, "You're going to become a scientist!".
```
```
Video 2 holds Image 3 while playing a soothing American folk song in a café. Video 1 smiles at Video 2.
```
Também da mesma página, exemplo curto de voz: `A man is doing a stand-up comedy routine. He says, "Study hard and make progress every day," in a relaxed tone, at a moderate speed, with a clear voice, in American English.` e de plano com luz de fogo (Wan 2.2): `Firelight, over-the-shoulder shot. A man in a white shirt and brown vest stands in front of a fireplace, looking at a person to the right of the camera.`

**MINIMAX H3** (a fal avisa que a maioria é trecho, não o prompt inteiro)

P27 — H3, confronto familiar vertical 9:16 (microdrama) e teaser de romance vampiresco [LIDO-TERCEIRO, fal] — https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal
```
A 9:16 vertical family-confrontation scene with grounded live-action performances, set in a Chinese family home or small restaurant. Use warm interior light, red decorations and calligraphy in the background, shallow depth of field, intense emotion, and tight pacing.
Performance: natural short-form drama, never theatrical. Qin Haoxuan argues back with anger, hurt, and urgency. The older woman questions him in a sharp, forceful, relentless tone. Build the confrontation steadily.
Shoot mainly in medium-close shots with frequent shot/reverse-shot cutting. Keep the setting lived-in and realistic. No sci-fi, period costume, or animation styling. Do not show subtitles, added text, platform watermarks, or stickers.
```
```
Create a 15-second, 9:16 live-action vampire-romance teaser for an international short-drama audience. Use Image 1 for the leads’ appearance and Image 2 for the setting. Preserve both identities throughout and maintain premium live-action production value.
Story: an innocent human woman strays into a forbidden wing of an old castle and awakens a sleeping vampire noble. He senses that she carries a trace of an ancient war, which sparks dangerous fascination and a possessive need for control. She fears him but refuses to submit completely and pushes back against his dominance.
Style: ReelShort / DramaBox vampire romance—darkly romantic, fate-bound, oppressive, and charged with dangerous attraction, with a strong hook and a high-impact turn. Keep it polished, restrained, and tightly paced like the opening 15 seconds of a breakout series. No gore, cheap horror, Halloween styling, or modern street aesthetic.
Compose for TikTok / ReelShort / DramaBox. Favor medium-close shots, close-ups, and extreme close-ups that emphasize faces, eye contact, pressure, and relationship tension.
```
Prompts curtos de voz do mesmo guia: `The character says: “Follow the wind, live free. Leave worries behind, enjoy the moment.” Match the voice in Audio 1.` e `In Video 1, replace the woman’s line—“There’s no way we can be together. It’s not that I don’t love you; we simply can’t make it to the end.”—with the line from Audio 1: “Please don’t go. This time, let’s not let each other go.” Adjust the performance subtly to match the new dialogue.`

**COMUNIDADE (GitHub) e LTX-2.5 — acrescentados na 3ª rodada**

P28 — Seedance 2.0, microdrama "herdeira verdadeira vs. falsa" (豪门恩怨), 3 cenas com fala [LIDO-TERCEIRO, coleção comunitária no GitHub, que credita SuperMaker AI; estilo descrito como viral no X no início de 2026; usa timestamps, que o guia oficial do 2.0 considera instáveis] — https://github.com/makesupday/Awesome-Seedance-2.0-Prompt-and-Examples
```
Style: High society, true vs. fake heiress trope, extreme plot twists,
haute couture gowns, glamorous domineering sister vibe (豪门恩怨)

Characters:
- True heiress: Flaming red lips, black swan evening gown, commanding presence
- Fake heiress: Innocent white flower look, pitiful tears

Scene 1 (0:00-0:05): Luxurious banquet setting. Fake heiress deliberately
breaks an antique vase and cries pitifully while guests whisper.
[Dialogue: "Sister, I know you hate me for taking your place, but this
was Grandma's heirloom!"]

Scene 2 (0:05-0:10): True heiress smirks coldly, pulls DNA test document,
slaps it across fake's face. Papers scatter dramatically.
[Dialogue: "Had enough acting, you bastard?"]

Scene 3 (0:10-0:15): Guests gasp. True heiress walks to throne, removes
crown from fake, places it on herself.
[Dialogue: "This is my house. Get out."]

Camera: Dramatic slow motion, quick cuts on reactions, face close-ups
Audio: Dramatic music swells, gasps, paper rustling
```

P29 — Seedance 2.0, prompt ORIGINAL EM CHINÊS (wuxia) [LIDO-TERCEIRO, mesma coleção GitHub, que credita reportagem da PetaPixel] — https://github.com/makesupday/Awesome-Seedance-2.0-Prompt-and-Examples
```
武侠风格，一名剑客在竹林中与敌人对峙。

角色：白衣剑客，长发飘逸，手持古剑
场景：月光下的竹林，薄雾缭绕

动作序列：
- 剑客抽剑，剑光一闪
- 快速移动，身影如鬼魅
- 剑招凌厉，竹叶纷飞
- 定格pose，衣袂飘飘

Camera: 360度环绕镜头，慢动作特写
Style: 古装武侠，电影质感
Audio: 剑鸣声，竹叶沙沙，BGM配乐
Duration: 15 seconds
```
Tradução (do pesquisador): "Estilo wuxia; um espadachim enfrenta um inimigo num bambuzal. / Personagem: espadachim de branco, cabelo longo esvoaçante, espada antiga na mão. Cenário: bambuzal sob o luar, envolto em névoa fina. / Sequência de ação: — o espadachim saca a espada, um clarão da lâmina; — movimento rápido, a silhueta como um fantasma; — golpes cortantes, folhas de bambu voando; — pose congelada, as vestes esvoaçando. / Câmera: plano orbital de 360 graus, close em câmera lenta. Estilo: wuxia de época, textura de cinema. Áudio: zunido da espada, farfalhar do bambu, trilha de fundo. Duração: 15 segundos."

P30 — LTX-2.5, dois planos com corte seco e uma fala (cortes escritos em prosa) [LIDO-TERCEIRO, deAPI, 4/set/2026] — https://deapi.ai/blog/ltx-2-5-prompting-guide-multi-shot-scenes-native-audio-and-prompts-that-actually-cut
```
Rain bursts across neon-slicked asphalt in a tight low-angle shot, red and cyan bleeding over the wet surface. A paper umbrella lowers into the top of the frame and a pair of white sneakers steps to the kerb, the hem of a translucent plastic raincoat swinging with the step. Rain hisses on the pavement and a low synth drone hums beneath distant traffic. A hard cut transitions to a medium close-up of the woman under that same paper umbrella, tilted back now to clear her face, neon catching in her eyes as she looks off-frame left; the synth continues across the cut and the rain softens behind her. She says quietly in English, “You came.” She lowers the umbrella and holds still as steam drifts past her shoulder and a train rumbles overhead.
```
Regras LTX-2.5 lidas na mesma página [LIDO-TERCEIRO]: "Shot lists, numbered beats and screenplay sluglines get ignored unless you also describe the cut in sentences."; em cada corte: nomear a transição ("A hard cut transitions to…"), restabelecer o plano, reutilizar a mesma etiqueta visual do personagem, dizer o que o som faz; "Two to four shots per generation works best… Each shot needs roughly three seconds to establish itself"; "Dialogue goes in quotation marks with the language named."; "budget roughly two and a half spoken words per second and leave a beat of silence at each end"; pôr a fala no meio do último plano, não no fim ("Whatever you put in the last second tends to arrive half-finished"); apresentar o rosto só em plano próximo; "quote them exactly, in the native script of the language, and name the language."

Wan 2.2 local [LIDO-TERCEIRO, fórum Hugging Face — confirma o item que estava como BUSCA] — https://discuss.huggingface.co/t/how-to-get-the-most-out-of-prompts-for-wan-models/170354 : "If CFG=1, classic negative prompts are effectively disabled"; exemplo de plano travado: “static camera, eye-level, medium shot of both people from the waist up”.

**Templates reutilizáveis (verbatim, com campos entre colchetes)**
- Kling 4.0, cena de diálogo [LIDO-TERCEIRO, Luma] — https://lumalabs.ai/learning-center/articles/kling-4-complete-guide
```
CHARACTERS
@Image1 defines [CHARACTER A].
@Image2 defines [CHARACTER B].
ACTION
[Describe physical performance.]
DIALOGUE
[Character A], [VOICE / DELIVERY]:“[EXACT LINE]”
[Character B], [VOICE / DELIVERY]:“[EXACT LINE]”
AMBIENCE
[ENVIRONMENTAL AUDIO]
SFX
[SOUND EFFECTS]
MUSIC
[MUSIC DESCRIPTION / NO BACKGROUND MUSIC]
```
- Kling 4.0, consistência de dois personagens [LIDO-TERCEIRO, Luma] — mesma URL
```
@Image1 defines [CHARACTER A]. Preserve [IDENTITY DETAILS].
@Image2 defines [CHARACTER B]. Preserve [IDENTITY DETAILS].
Exactly [NUMBER] characters appear throughout the sequence.
[CHARACTER A] [ACTION].
[CHARACTER B] [ACTION].
Maintain their individual identities, clothing, body proportions, and positions. Do not interchange their appearances.
```
- Seedance 2.0, restrição anti-duplicata [LIDO-OFICIAL] — https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md
```
Throughout the video, characters with completely identical appearance, clothing, and accessories are prohibited. Do not generate duplicate avatars or a twin effect. Keep only a single corresponding character in the same frame, and do not reproduce repeated copies of characters
```

### Inferences
- Três "dialetos" de diálogo emergem: (a) Kling/Wan: `[Rótulo, tom]: “fala”` com ação antes; (b) Seedance: fala dentro do plano com `{fala}` ou `Dialogue (quem): "fala"`, idioma declarado; (c) prosa com aspas (fal/Seedance, Grok). Um manual pode ensinar os três com as mesmas falas.
- Os exemplos oficiais de drama mantêm cada plano com uma ação e no máximo uma fala curta; nenhum exemplo oficial põe mais de uma troca de falas por plano.

### Gaps
- Nenhum prompt verbatim em português. Só um prompt original em chinês foi obtido (P29, de coleção comunitária); as versões chinesas dos guias oficiais não foram obtidas (zh-CN do BytePlus sem conteúdo extraível, Volcengine 404). O exemplo oficial de keyframes do Seedance 2.5 contém só texto de tela em chinês ("江湖风云", "武功秘籍", "今日闯江湖!").
- A coleção GitHub de Seedance 2.0 repete alegações não oficiais ("phoneme-level lip-sync in 8+ languages", "Native 2K resolution (2048×1080)"); não constam nos guias oficiais lidos.
- Nota de método: antes da correção do coordenador, fiz algumas consultas a Bing e DuckDuckGo por URL; devolveram lixo ou captcha e nenhum resultado delas foi usado ou citado neste arquivo.
- Reddit e fóruns de criadores não consultados (403 / busca indisponível).
- Nenhum prompt verbatim completo para Luma Ray 3.2, Pika 2.5, Grok Imagine ou LTX-2.5 focado em drama.
- P6 usa personagem protegido (Joker) no original da fal; trocar por personagem próprio em produção.
