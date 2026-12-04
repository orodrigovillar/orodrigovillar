# Prompting de modelos de vídeo IA (Kling, Seedance, Hailuo/MiniMax, Wan, Luma Ray, Pika, Higgsfield, Grok Imagine, LTX) — estado em dezembro de 2026

> NOTA METODOLÓGICA (ler primeiro). Nesta sessão o acesso direto às páginas (WebFetch) estava bloqueado para todos os domínios tentados (kling.ai, docs.byteplus.com, www.alibabacloud.com, fal.ai, blog.fal.ai, lumaai-help.freshdesk.com). Tudo abaixo vem de resultados de busca web (resumos + trechos citados das páginas). Consequências:
> 1. Os trechos entre aspas são exatamente o que a busca devolveu como citação da página; são fragmentos, não prompts completos. Não foi possível copiar prompts longos na íntegra. Onde existe um prompt completo, registro a URL onde ele está.
> 2. Nenhuma página oficial foi lida integralmente. Afirmações "oficiais" são o que a busca reportou sobre a página oficial; devem ser conferidas na URL antes de publicação.
> 3. Muitas fontes de 2026 são blogs de agregadores/afiliados (SEO). Estão marcadas como "terceiros/comunidade".
> 4. Modelos "padrão ouro" de fora do escopo (Veo 3.1, Sora 2, Runway) aparecem só em comparações.

Versões mais recentes identificadas (dez/2026), com grau de confiança:
- Kling: VIDEO 3.0 / 3.0 Omni ("O3") bem documentados; Kling 4.0 anunciado fim de set/2026, disponibilidade geral reportada em out/2026 (datas divergem) — confiança média.
- Seedance: 2.0 (guia oficial BytePlus existe); Seedance 2.5 lançado ~31/jul–7/ago/2026 — confiança média-alta (vários terceiros + navegação do BytePlus lista tutorial 2.5).
- Hailuo/MiniMax: MiniMax-H3 (= Hailuo 3.0), jul/2026; Hailuo 2.3/02 viraram "legacy" — confiança média (terceiros).
- Wan: guia oficial do Model Studio cobre Wan 3.0, 2.7, 2.6, 2.5; Wan 3.0 lançado 24/ago/2026 como modelo hospedado (aparentemente sem pesos abertos); open-source local continua sendo Wan 2.2 — confiança média.
- Luma: Ray 3.2 (e Ray3.14 antes) — confiança média-alta (learning center oficial da Luma).
- Pika 2.5 (Pikaframes); Higgsfield Cinema Studio (versões 2.5/3.0/3.5/4.0 conflitantes); Grok Imagine (1.5 citado); LTX-2.5.

---

## 1. Que fórmula de prompt cada fornecedor recomenda oficialmente?

### Takeaway
Todas as fórmulas convergem para: Sujeito + Ação/Movimento + Cena + Câmera + Luz/Estilo + (Som/Diálogo), com um bloco extra de "referências" (@tags) nos modelos omni e um bloco de "planos numerados com tempo" para multi-shot. A fórmula mais explicitamente documentada por fonte oficial é a da Alibaba (Wan); Kling e Seedance têm guias oficiais, mas só pude confirmar seus termos via citações de terceiros.

### Cited Findings

**Kling (Kuaishou)**
- Fórmula oficial segundo terceiros que citam o guia da Kling: "Subject + Subject Movement + Scene + (Camera Language + Lighting + Atmosphere)" — [Atlas Cloud, Kling AI Video Prompt Guide 2026](https://www.atlascloud.ai/blog/guides/kling-ai-video-prompt-guide); outra fonte descreve como Subject, Movement, Scene, Camera Language, Lighting — [Screenweaver](https://www.screenweaver.ai/blog/prompting-kling-guide). Guia oficial: [kling.ai/blog/kling-ai-prompt-guide](https://kling.ai/blog/kling-ai-prompt-guide) (não lido diretamente).
- Guia oficial Kling (via busca): Kling VIDEO 3.0 "gives creators a broader video workflow with Native Audio, Multi-Shot creation, flexible duration, stronger prompt adherence, and reference-based consistency." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- Multi-shot (oficial, via busca): "For prompt-led Multi-Shot, describe the scene, dialogue, camera coverage, and visual rhythm." / "For Custom Multi-Shot, specify shot duration, shot size, perspective, narrative content, and camera movement." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- Diálogo (oficial, via busca): "Write the speaker, line, tone, and scene sound clearly." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- Citação atribuída à Kling: "Camera movement and subject movement need to work together."; recomendação de um movimento de câmera principal por plano — [Screenweaver](https://www.screenweaver.ai/blog/prompting-kling-guide)
- Estrutura em 5 camadas (terceiros): Scene → Characters → Action → Camera → Audio & Style — [ImagineArt Kling 3.0 guide](https://www.imagine.art/blogs/kling-3-0-prompt-guide)
- fal (terceiros, parceiro de API): com áudio nativo ligado, indicar explicitamente quem fala e quando, sobretudo em cenas com vários personagens; rotular claramente os planos e descrever enquadramento, sujeito e movimento de cada um — [fal Kling 3.0 Prompting Guide](https://blog.fal.ai/kling-3-0-prompting-guide)

**Seedance (ByteDance)**
- Guia oficial existe: "Dreamina Seedance 2.0 series prompt guide" no BytePlus ModelArk — [docs.byteplus.com](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md) (corpo não recuperado); navegação lista também tutorial do Seedance 2.5. Guia antigo do Seedance 1.0 Pro (possivelmente desatualizado) — [BytePlus 1631633](https://docs.byteplus.com/docs/ModelArk/1631633).
- Fórmula 2.0 (terceiros): subject, motion, environment, camera, aesthetics, audio — tudo depois de "motion" é opcional — [heyuan110](https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/); variante: subject, action, environment, shot direction, visual style, sound, reference instructions — [seedance3.tools](https://seedance3.tools/blog/seedance-2-0-prompt-guide)
- Fórmula 2.5 (terceiros, dizendo reproduzir a oficial): subject and action, setting, visual style, camera work, sound — [tryonr](https://tryonr.com/blog/seedance-2-5-prompt-guide); o guia aceita timestamps ou rótulos "Shot N" — [suno.bi](https://suno.bi/en/blog/seedance-2-5-prompt-guide)
- Runway (terceiros): multi-shot funciona melhor escrito como Shot 1, Shot 2, Shot 3 na ordem dos eventos, com a ação principal primeiro — [Runway Seedance 2.0 prompt guide](https://runway.com/resources/seedance-2-0-prompt-guide)

**Wan (Alibaba) — fonte oficial Model Studio**
- Fórmula com som (lista Wan 3.0, 2.7, 2.6, 2.5): "Prompt = Entity + Scene + Motion + Sound description (voice/sound effect/background music)"; voz = falas + emoção + tom + velocidade + timbre + sotaque — [Alibaba Cloud Model Studio prompt guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- Fórmula multi-shot (Wan 3.0, 2.7, 2.6): "Prompt = Overall description + Shot number + Timestamp + Shot content"; "Generate coherent multi-shot narratives with control over structure, camera position, and duration." — [Model Studio prompt guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- Para plano único contínuo, incluir "Generate single shot." no prompt; Wan 2.7 não aceita mais o parâmetro shot_type — [help.aliyun.com prompt guide](https://help.aliyun.com/en/model-studio/text-to-video-prompt)
- Wan 2.7 referência-para-vídeo: padrão Subject + Scene + Motion + Dialogue + BGM; escrever "No dialogue" suprime falas; se não houver roteiro de fala, o modelo inventa diálogo — [resumo japonês da doc Wan 3.0 (secundário)](https://note.com/old_pgmrs_will/n/nc1bb0ed40979?hl=en)
- Blog oficial: [Model Studio: WAN 2.6 & WAN 2.5 Video Generation Prompt Guide](https://www.alibabacloud.com/blog/602776)

**Hailuo / MiniMax**
- H3 (terceiros citando o guia da MiniMax): pensar movimento de câmera em termos de movimento, amplitude e velocidade, em linguagem natural — [Luma learning center, MiniMax H3 Prompt Guide](https://lumalabs.ai/learning-center/articles/minimax-h3-prompt-guide)
- Ordens sugeridas (terceiros): References → Retention → Scene → Timeline → Camera → Audio → Constraints — [mixio.studio](https://mixio.studio/hailuo-h3-prompt-guide); ou Subject → Scene → Action → Camera → Visual Style → Audio, limitando ações principais por prompt — [hailuo3.me](https://hailuo3.me/blog/minimax-h3-prompt-guide)
- Modelos Director antigos (legacy, possivelmente desatualizado): comandos entre colchetes "[Push in]", "[Pan left]", "[Tilt up]", "[Tracking shot]", "[Static shot]"; 15 comandos documentados — [minimax-ai.chat (não oficial)](https://minimax-ai.chat/models/minimax-hailuo-director-models/); [fal video-01-director](https://fal.ai/models/fal-ai/minimax/video-01-director/llms.txt)

**Luma Ray**
- Oficial (help center): Ray3 "interprets every word in your prompt", linguagem vaga ou contraditória gera resultados inesperados — [Luma help: How do I use Ray3 prompting effectively](https://lumaai-help.freshdesk.com/support/solutions/articles/151000223059-how-do-i-use-ray3-prompting-effectively-)
- Oficial (learning hub, Ray3.14): prompts de ~100 palavras, focados em ação, no presente; template sujeito, movimento, cenário, câmera, luz; nomear um movimento específico (dolly, descida aérea) — [Luma learning hub](https://lumalabs.ai/learning-hub/luma-video-models-guide-ray3.14-veo-sora-kling-compared)
- Oficial (field guide): palavras como "vibrant" ou "hyper-realistic" podem degradar a qualidade — [Luma Video Models Field Guide](https://lumalabs.ai/learning-center/articles/luma-video-models-field-guide)
- Ray 3.2 (oficial): só prompt = restyle guiado por prompt; só keyframes = transformação guiada por referência; combinar os dois dá o maior controle — [Ray3.2 Introduction & Core Concepts](https://lumalabs.ai/learning-center/articles/ray-3-2-introduction-and-core-concepts)
- Terceiros: escrever câmera primeiro e incluir deixa HDR ("HDR", "ACES EXR") — [fuser.studio](https://fuser.studio/articles/luma-ray-3-2-guide); para edição de vídeo, descrever o ESTADO FINAL, não comandos; com referência de personagem, NÃO redescrever a aparência — [opten.space](https://opten.space/en/models/luma-ray-3)

**Pika**
- Oficial: com imagem anexada o prompt é opcional — a imagem carrega sujeito e composição; o prompt só precisa dizer o que se move. Pikaframes: 2 a 5 imagens, uma transição por par consecutivo, 1–5 s cada (10 s com exatamente dois frames); um único prompt guia todas as transições — [create.pika.art Pika 2.5](https://create.pika.art/apps/pika-2-5)
- Não há guia de prompt na documentação de desenvolvedor da Pika; guias são da comunidade — [prompt-architects](https://prompt-architects.com/blog/255-pika-prompt-templates)

**Higgsfield**
- Regra recorrente (terceiros): escolher o preset de câmera na interface e deixar o prompt para sujeito, luz e clima — "The preset defines the camera path, so write about the subject, light and mood instead." — [hooked.so Higgsfield](https://www.hooked.so/prompts/higgsfield)
- Multi-shot (terceiros): numerar os planos, marcar referências com @image / @video e incluir detalhes de continuidade (roupa, expressão, suor) — [memons.ai cheat sheet](https://memons.ai/higgsfield-prompt-cheat-sheet)
- Higgsfield publica guia próprio para Seedance: [Seedance 2.0 — Complete Prompting Guide](https://higgsfield.ai/blog/seedance-prompting-guide)

**Grok Imagine (xAI) e LTX-2.5**
- Grok Imagine (terceiros): ordem scene, camera, style, motion, audio; diálogo entre aspas duplas; planos com vários tempos como segmentos "(0-4s)"; se o áudio não é especificado pode vir música indesejada — [fal How to use Grok Imagine](https://fal.ai/learn/tools/how-to-use-grok-imagine); [omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-native-audio)
- LTX-2.5 (terceiros): descrever ambiência, foley, música e fala; diálogo entre aspas com o idioma nomeado; cortes multi-shot escritos em prosa (não há parâmetro); ~2,5 palavras faladas por segundo — [deapi.ai LTX-2.5 guide](https://deapi.ai/blog/ltx-2-5-prompting-guide-multi-shot-scenes-native-audio-and-prompts-that-actually-cut)

### Inferences
- Um "prompt universal" para drama pode seguir: [referências e papéis] + [descrição geral/continuidade] + [planos numerados com tempo: enquadramento, câmera, ação] + [fala: quem, linha entre aspas, tom, idioma] + [som ambiente/música ou "no music"] + [restrições]. Ajustar por modelo: Kling/Seedance/Wan aceitam rótulos de plano; LTX prefere prosa; Higgsfield tira a câmera do prompt e põe em preset.
- Em image-to-video, todos os fornecedores convergem: descrever só o movimento, não redescrever a imagem (Pika oficial; Luma e Wan via comunidade).

### Gaps
- Texto integral das fórmulas oficiais Kling e Seedance (BytePlus/Volcengine/Jimeng) não pôde ser lido; conferir nas URLs oficiais.
- Não encontrei guia oficial de prompt da MiniMax para H3 nem da Higgsfield/Pika.
- Midjourney Video (V2) e "HappyHorse": nenhuma fonte útil encontrada, apenas menção de HappyHorse em lista de modelos com fala — [Pinggy](https://pinggy.io/blog/best_video_generation_ai_models/).

---

## 2. Quais modelos geram áudio/diálogo nativo, como se escreve o diálogo, e funciona em português?

### Takeaway
No fim de 2026 quase todos os modelos de ponta geram fala sincronizada; a sintaxe dominante é: nomear o falante + linha entre aspas duplas + tom/emoção + idioma. Suporte a português: há alegações (terceiros) para Seedance; Kling 3.0 lista oficialmente só chinês, inglês, japonês, coreano e espanhol; não achei nenhum teste prático publicado de português brasileiro em nenhum modelo.

### Cited Findings
- Lista de modelos com fala nativa (guia atualizado out/2026): Wan 3.0, Seedance, Kling 3.0, HappyHorse, MiniMax H3, Omni Flash, Veo 3.1 e LTX-2.5 — [Pinggy](https://pinggy.io/blog/best_video_generation_ai_models/)
- Kling 3.0 idiomas (oficial via busca): "The 3.0 series supports Chinese, English, Japanese, Korean, and Spanish, along with dialects and accents." — [kling.ai prompt guide](https://kling.ai/blog/kling-ai-prompt-guide). Português NÃO está na lista.
- Kling sintaxe de fala (terceiros): tags de falante com descritor de voz, p.ex. "[Character B: Little Daughter, crying voice]" e "[Character A: Investigator, shaky whisper]" — [Atlabs](https://www.atlabs.ai/blog/kling-3-0-prompting-guide-master-ai-video-generation); manter fala abaixo de 12 palavras por plano de 5 s — [videoai.me](https://videoai.me/blog/kling-3-0-prompt-guide); controlar qual personagem diz qual linha pareando personagem e fala — [Morphic](https://morphic.com/resources/how-to/kling-3.0-guide)
- Kling 4.0: áudio estéreo de dois canais gerado com o vídeo; idiomas não informados nas fontes — [fal What is Kling 4.0](https://fal.ai/learn/tools/what-is-kling-4-0); [Morphic Kling 4](https://morphic.com/resources/models/kling-4)
- Erro comum Kling Omni: pedir diálogo com o modo de saída sem áudio — [kling-4.ai (não oficial)](https://kling-4.ai/blog/kling-3-omni-prompt-guide)
- Seedance sintaxe: linhas faladas entre aspas duplas geram lip-sync; identificar o falante — [tryseedance.ai](https://tryseedance.ai/blog/the-seedance-2-0-prompt-guide); [fal Seedance 2.0 guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide). Fonte divergente: diálogo em chaves { } e efeitos sonoros em < >, atribuído à sintaxe documentada da ByteDance — [hooked.so](https://www.hooked.so/prompts/seedance) (não confirmado na doc oficial).
- Seedance 2.5 idiomas (terceiros): mais de dez idiomas, incluindo chinês, inglês, espanhol, japonês, coreano e árabe; nomear o idioma antes de diálogo não inglês — [tryonr](https://tryonr.com/blog/seedance-2-5-prompt-guide)
- Seedance e português (terceiros, sem teste publicado): lip-sync em nível de fonema em "8+ languages" incluindo português; outra fonte chama o Seedance 1.5 Pro de único modelo confiável para português, coreano ou árabe — [similarlabs](https://similarlabs.com/blog/kling-vs-seedance-vs-veo-3-vs-higgsfield); [freyavideo](https://freyavideo.com/blog/ai-video-native-audio-guide) (atribuição entre as duas incerta; fontes de baixa autoridade). Contraponto: um guia de prompts manda escrever todo diálogo em inglês natural — [metricsmule](https://metricsmule.com/prompts/seedance-2-0-prompts/)
- Wan: voz = falas + emoção + tom + velocidade + timbre + sotaque (oficial) — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt); "No dialogue" suprime fala — [note.com (secundário)](https://note.com/old_pgmrs_will/n/nc1bb0ed40979?hl=en); wan2.6-i2v aceita imagem de primeiro frame + áudio — [Model Studio video generation](https://www.alibabacloud.com/help/en/model-studio/video-generation)
- MiniMax H3: vídeo 2K com áudio estéreo sincronizado nativo numa passada; usar IDs de falante estáveis e manter as falas num bloco de diálogo; referência de áudio pode definir a voz do personagem; um exemplo usa tag de idioma como "[English]" — [Kapwing H3 guide](https://www.kapwing.com/resources/how-to-prompt-minimax-h3-hailuo-3-0-a-guide-for-ai-video-creators/); [mixio.studio](https://mixio.studio/hailuo-h3-prompt-guide); [hailuo3.me](https://hailuo3.me/blog/minimax-h3-prompt-guide). Lista de idiomas não encontrada.
- Grok Imagine: áudio na mesma passada; diálogo entre aspas duplas, boca animada para casar — [omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-native-audio)
- LTX-2.5: diálogo entre aspas com idioma nomeado; não inventar diálogo — alternativa "with natural lip-sync to the audio" — [deapi.ai](https://deapi.ai/blog/ltx-2-5-prompting-guide-multi-shot-scenes-native-audio-and-prompts-that-actually-cut)
- Veo 3.1 (fora do escopo, referência): apontado como melhor para diálogo/lip-sync e áudio mais polido — [Atlas Cloud](https://atlascloud.ai/blog/guides/best-ai-video-generation-models-2026); [aimlapi](https://aimlapi.com/blog/best-ai-video-generators-2026-veo-3-1-kling-sora-2-seedance-more-compared)
- Luma Ray 3.2 / Pika 2.5: nenhuma fonte encontrada sobre prompting de áudio/diálogo nativo.

### Inferences
- Para novela em PT-BR, o caminho de menor risco hoje: (a) testar Seedance 2.5 com "Brazilian Portuguese" nomeado antes da fala; (b) ou gerar a cena sem fala/"No dialogue" e fazer voz PT-BR externa (TTS/ator) + lip-sync, ou usar referência de áudio (Seedance, H3, Wan i2v aceitam áudio de entrada) para que a boca siga uma gravação real em português.
- Regras práticas transversais: uma fala curta por plano (≈12 palavras/5 s; ≈2,5 palavras/s), nomear o falante a cada linha, descrever tom, declarar música/silêncio explicitamente.

### Gaps
- Nenhum teste independente de diálogo em português brasileiro (sotaque, sincronia) em Kling, Seedance, Wan, H3, Grok ou LTX. Precisa de teste próprio.
- Lista oficial de idiomas de Seedance 2.0/2.5, Wan 3.0, H3 e Kling 4.0 não confirmada.
- Conflito não resolvido sobre a sintaxe Seedance (aspas vs. chaves).

---

## 3. Como funciona o multi-shot numa única geração? (com exemplos)

### Takeaway
Kling (até 6 planos, 15 s no 3.0), Seedance (planos numerados/timestamps, 15 s no 2.0 e até 30 s no 2.5), Wan 2.6+ (fórmula oficial com "Shot N [tempo]") e LTX-2.5 (cortes em prosa) geram sequência com cortes numa geração. A receita comum: descrição geral + planos numerados com duração, um enquadramento, um movimento de câmera e uma ação dominante por plano, mais uma linha de continuidade.

### Cited Findings

**Kling**
- Multi-shot nativo com storyboard de até seis planos numa saída; em multi-shot cada plano pode ter de 1 a 15 s (fal) — [fal Kling 3.0 guide](https://blog.fal.ai/kling-3-0-prompting-guide); [fal How to use Kling 3.0 Pro](https://fal.ai/learn/tools/how-to-use-kling-3-0-pro)
- Dois modos (oficial): multi-shot guiado por prompt e Custom Multi-Shot com duração, tamanho de plano, perspectiva, conteúdo e câmera por plano — [kling.ai](https://kling.ai/blog/kling-ai-prompt-guide)
- Formato: prompt mestre + até 6 prompts de plano; rótulos "Multi shot Prompt 1, 2, 3" — [videoai.me](https://videoai.me/blog/kling-3-0-prompt-guide); formato rotulado com duração "Shot 1 (2s)" — [fuser.studio Kling O3](https://fuser.studio/articles/kling-o3-prompt-guide)
- Fragmento literal (terceiros): "Shot 2 (3-5 seconds): Cut to hallway, little girl searching frantically. [Character B: Little Daughter, crying voice]" — [Atlabs](https://www.atlabs.ai/blog/kling-3-0-prompting-guide-master-ai-video-generation)
- Fragmento literal (terceiros): "Reverse shot of man, sly smile, deep southern voice" — [The Design Inspiration](https://thedesigninspiration.com/news/tech/kling-3-0-tutorial-crafting-the-perfect-multi-shot-prompt/)
- Linha de continuidade literal (terceiros): "Keep the same face, uniform, trench layout, and rain direction across both shots." — [GLBGPT](https://www.glbgpt.com/hub/kling-3-0-prompt-guide-for-better-ai-videos/)
- Omni: criar Elements primeiro e escrever os planos com tags @ElementName — [vidguru](https://www.vidguru.ai/blog/kling-3.0-omni-guide.html); guia oficial Omni: [kling.ai Omni reference workflows](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- Kling 4.0: fontes encontradas não descrevem o multi-shot — [fal Kling 4.0](https://fal.ai/learn/tools/what-is-kling-4-0)

**Seedance**
- Numerar os planos e declarar a duração total no início; uma ação dominante por plano — [tryseedance.ai](https://tryseedance.ai/blog/the-seedance-2-0-prompt-guide); [C.W.K. Prompt Academy](https://www.creativeworksofknowledge.com/en/cwk-quests/prompt-academy/guides/seedance-20/)
- Timestamps no prompt: "[0-4s]:", "[4-9s]:" até 15 s, cada plano com câmera, ação e luz próprias — [fal Seedance 2.0 guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)
- Template literal (seção marcada Seedance 2.5): Shot 1 [0:00-0:03] - "shot size", "camera move", "subject and action", "sound" — [seedance.tv](https://www.seedance.tv/blog/seedance-2-0-prompt-guide-2026)
- Título de plano literal: "Shot 1: The Scale (Extreme Wide Shot)" — [Higgsfield Seedance guide](https://higgsfield.ai/blog/seedance-prompting-guide)
- Seedance 2.5: até 30 s por geração, incluindo plano-sequência de 30 s com estrutura multi-shot — [cinemadrop](https://www.cinemadrop.com/blog/seedance-2-5); keyframes, grades de storyboard e referências de blockout cobertos na orientação oficial — [Luma Seedance 2.5 guide](https://lumalabs.ai/learning-center/articles/seedance-2-5-complete-guide)
- Seedance 1.0 Pro já tinha "multi-shot narrative" (possivelmente desatualizado) — [BytePlus](https://docs.byteplus.com/docs/ModelArk/1631633)

**Wan**
- Formato oficial: "Shot 1 [0–3 s]" seguido de "Shot 2 [3–6 s]"; exemplo oficial de três planos com um menino num playground, com corte seco e enquadramento fixo (sem diálogo) — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt); exemplo de detetive com "Shot 1 [0-3s]" e "Shot 2 [3-6s]" — [blog Alibaba Cloud](https://www.alibabacloud.com/blog/602776)
- API: só wan2.6-t2v usa "prompt_extend": true e "shot_type":"multi"; no 2.7 o parâmetro sumiu (controla-se pelo prompt) — [API reference](https://alibabacloud.com/help/en/model-studio/text-to-video-api-reference); [help.aliyun.com](https://help.aliyun.com/en/model-studio/text-to-video-prompt)
- Duração por plano: fontes divergem — 2 a 5 s com timestamps contíguos — [wan30.video](https://wan30.video/wan-3-0-prompt-guide/) vs. "oficial" 4 a 6 s — [note.com](https://note.com/old_pgmrs_will/n/nc1bb0ed40979?hl=en)
- Fragmento literal de template (terceiros): "Shot 1 [0-3s]: A man ... Shot 2 [3-5s]: An ox..." — [wan30.video](https://wan30.video/wan-3-0-prompt-guide/)
- Vercel (secundário): o modelo decide a estrutura de cenas a partir do prompt — [Vercel wan-v2.6-t2v](https://vercel.com/ai-gateway/models/wan-v2.6-t2v)

**Outros**
- LTX-2.5: multi-shot numa passada; cortes escritos em prosa — [deapi.ai](https://deapi.ai/blog/ltx-2-5-prompting-guide-multi-shot-scenes-native-audio-and-prompts-that-actually-cut)
- Grok Imagine: segmentos com tempo "(0-4s)" — [omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-native-audio)
- Pika: Pikaframes (2–5 stills) é interpolação entre keyframes, não multi-shot com cortes — [Pika](https://create.pika.art/apps/pika-2-5)
- Luma Ray 3.2: keyframes presos a índices de frame; endpoints corretos não garantem movimento coerente entre eles — [Luma Ray3.2 core concepts](https://lumalabs.ai/learning-center/articles/ray-3-2-introduction-and-core-concepts); [fuser.studio](https://fuser.studio/articles/luma-ray-3-2-guide)

### Inferences
- Esqueleto multi-shot (RECONSTRUÇÃO DO PESQUISADOR, não é prompt verbatim de nenhuma fonte), compatível com as convenções Kling/Seedance/Wan:
  `[Descrição geral: lugar, hora, personagens com @referência e roupa]. Shot 1 [0-4s]: plano geral, câmera fixa, <ação>. Shot 2 [4-9s]: plano médio sobre o ombro, <Personagem A> diz, em voz baixa e tensa: "<fala curta>". Shot 3 [9-15s]: close em <Personagem B>, push-in lento, reação silenciosa. Áudio: som ambiente <x>, sem música. Manter mesmo rosto, figurino e direção de luz em todos os planos.`
- Para campo/contracampo de novela, as fontes sugerem ~5 s por plano e uma fala por plano.

### Gaps
- Nenhum exemplo oficial completo de multi-shot COM diálogo foi recuperado (o exemplo oficial Wan não tem fala; exemplos Kling/Seedance são de terceiros). Exemplo de terceiros com fala em 3 planos/15 s: [Runware Wan 2.6 examples](https://runware.ai/docs/models/alibaba-wan2-6/examples).
- Limite de planos por geração no Seedance 2.0/2.5 e Wan não confirmado.

---

## 4. Que vocabulário de câmera cada modelo obedece de forma confiável?

### Takeaway
Regra universal nas fontes: um movimento de câmera nomeado por plano, com velocidade; termos clássicos (push-in/dolly in, pull back, pan, tilt, tracking, orbit, static) funcionam em todos. Hailuo legacy usa comandos em colchetes; Higgsfield usa presets fora do prompt; Wan 2.2 local responde a termos simples e a "static camera".

### Cited Findings
- Kling: um movimento principal por plano; câmera e sujeito devem trabalhar juntos — [Screenweaver](https://www.screenweaver.ai/blog/prompting-kling-guide); referência de termos (terceiros) — [videoai.me camera movement prompts](https://videoai.me/blog/kling-ai-camera-movement-prompts)
- Hailuo Director (legacy): "[Push in]", "[Pan left]", "[Tilt up]", "[Tracking shot]", "[Static shot]"; aceita linguagem natural, mas comandos explícitos dão mais precisão; 15 comandos — [minimax-ai.chat](https://minimax-ai.chat/models/minimax-hailuo-director-models/). H3: linguagem natural descrevendo movimento, amplitude e velocidade (ex.: câmera empurrando lentamente em direção a um objeto) — [Luma H3 guide](https://lumalabs.ai/learning-center/articles/minimax-h3-prompt-guide)
- Wan 2.2 (ComfyUI, comunidade): "slow dolly in", "orbital camera", "pan left"; especificar tipo (pan, tilt, push-in, pull-back) e ritmo (slow, steady, brisk); para travar: "static camera", "no zoom, no pan" — [wan27.org Wan 2.2 guide](https://wan27.org/blog/wan-2-2-prompt-guide); [HF forum](https://discuss.huggingface.co/t/how-to-get-the-most-out-of-prompts-for-wan-models/170354)
- Wan 2.6+ (oficial): controle por plano de posição de câmera; exemplo com "hard cut" e enquadramento fixo — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
- Luma: nomear movimento específico (dolly, aerial descent) — [Luma learning hub](https://lumalabs.ai/learning-hub/luma-video-models-guide-ray3.14-veo-sora-kling-compared); kit de movimento: identidade do sujeito, movimento temporizado, um caminho de câmera com velocidade — [promptmake](https://promptmake.net/blog/luma-dream-machine-prompts)
- Higgsfield: presets de câmera na UI; contagens divergem (Director Panel com 18 movimentos no Cinema Studio 2.5; "30+"; "50+") — [GitHub OSideMedia skill](https://github.com/OSideMedia/higgsfield-ai-prompt-skill/blob/main/skills/higgsfield-cinema/SKILL.md); [hooked.so](https://www.hooked.so/prompts/higgsfield); [memons.ai](https://memons.ai/higgsfield-prompt-cheat-sheet)
- Pika (comunidade): manter movimento de câmera e de sujeito separados, não sobrecarregar — [promptmake Pika](https://promptmake.net/blog/pika-ai-prompts-guide)
- Seedance template de plano: "shot size", "camera move", "subject and action", "sound" — [seedance.tv](https://www.seedance.tv/blog/seedance-2-0-prompt-guide-2026)

### Inferences
- Vocabulário seguro para drama em todos: static/locked-off shot, slow push-in (dolly in), slow pull-back, pan left/right, tilt up/down, tracking/follow shot, orbit/arc, handheld, over-the-shoulder, close-up/medium/wide, hard cut. Sempre com velocidade ("slow", "steady").
- Para diálogo, câmera fixa ou push-in lento reduz risco de deformar rosto/lip-sync (inferência a partir da regra de um movimento por plano).

### Gaps
- Listas oficiais completas de termos de câmera (Kling, Seedance, Wan, 15 comandos Hailuo) não recuperadas. Motion brush do Kling: nenhuma fonte de 2026 encontrada (possivelmente recurso de versões 1.x/2.x; não verificado).

---

## 5. Qual modelo é melhor para qual trabalho (comparações do fim de 2026)?

### Takeaway
Não há veredito único; as fontes recomendam rotear planos por tipo. Tendência: Seedance (2.0/2.5) para diálogo com lip-sync não inglês, consistência de personagem e multi-shot com áudio; Kling (3.0/4.0) para movimento, custo, 4K e áudio em inglês; Veo 3.1 para diálogo/realismo premium; Wan 3.0 para planos longos com vários personagens e Wan 2.2 para uso local/aberto. Muitas fontes são de vendedores — tratar como provisório.

### Cited Findings
- Higgsfield (vendedor): Seedance 2.5 melhor para filmes multi-shot com áudio sincronizado; WAN 3.0 melhor para planos longos com vários personagens; Veo 3.1 melhor para cenas amplas externas/clima; lista Kling 3.0 e MiniMax Hailuo 2.3 entre os líderes — [Higgsfield 5 Best AI Video Models 2026](https://higgsfield.ai/blog/5-Best-AI-Video-Models-2026-Tested-Compared)
- Microdrama: benchmark favorece Seedance 2.0 para diálogo/lip-sync por geração conjunta áudio-vídeo; ~95% de consistência de personagem é número autodeclarado — [minionarts](https://www.minionarts.com/blogs/seedance-2-vs-kling-3-microdrama-production-benchmark); Seedance com lip-sync em nível de fonema, forte fora do inglês; Kling 3.0 fechou boa parte da diferença em consistência — [Screenweaver Kling 3 vs Seedance 2](https://www.screenweaver.ai/blog/kling-3-vs-seedance-2)
- Kling 4.0 vs Seedance 2.5: Kling com melhor consistência audiovisual geral em inglês; Seedance segura melhor a identidade sob efeitos pesados (chuva) — [piclumen](https://www.piclumen.com/blog/kling-4-0-vs-seedance-2-5/); Seedance mais forte para continuidade de personagem humano e diálogo complexo, Kling 4.0 Flash melhor para product shots rápidos e rascunhos baratos — [Atlas Cloud](https://www.atlascloud.ai/blog/tips/kling-4-flash-vs-seedance-2.5)
- Custo: Kling 3.0 apontado como vencedor por tier gratuito e menor custo por vídeo — [dev.to/tekmag](https://dev.to/tekmag/veo-31-vs-runway-gen-45-vs-kling-30-best-ai-video-generator-compared-2026-14bl)
- Atlas Cloud (vendedor): Seedance 2.0 no topo geral de 2026; áudio do Veo 3.1 o mais polido — [Atlas Cloud](https://atlascloud.ai/blog/guides/best-ai-video-generation-models-2026)
- Lista dedicada: [Morphic, Best AI Models for Microdrama 2026](https://morphic.com/resources/list/best-ai-models-for-microdrama) (conteúdo não lido).
- A consistência ainda depende de "character bible" limpo, descrições estáveis de figurino e adereços e aprovação separada de frames vizinhos — [codedesigns.eu](https://codedesigns.eu/ai-video-production-in-2026-character-consistency-finally-makes-it-usable/)

**Specs reportadas (terceiros, conferir)**
- Kling 3.0: multi-shot até 6 planos, até 15 s; Omni: até 7 imagens/elements por geração sem vídeo anexado — [fuser.studio](https://fuser.studio/articles/kling-o3-prompt-guide)
- Kling 4.0: 3–30 s até 4K; Flash 3–20 s a 720p; até 10 keyframes de entrada; Omni Reference até 15 assets; limite de 26.000 caracteres em inglês / 11.000 não inglês no prompt Omni; HDR 10-bit e extensão até 2 min "em breve" — [Morphic](https://morphic.com/resources/models/kling-4); [monolithdesign](https://monolithdesign.agency/insights/kling-4-0-features-specs-flash); [anikuku](https://anikuku.com/blog/kling-4-release-date-latest-version-2026)
- Seedance 2.0: 4–15 s; até 15 arquivos de referência (9 imagens, 3 vídeos, 3 áudios) — [Kapwing](https://www.kapwing.com/resources/how-to-use-seedance-2-0-a-guide-for-ai-video-creators/); na prática usar 4–5 referências — [hooked.so](https://www.hooked.so/prompts/seedance)
- Seedance 2.5: até 30 s; até 50 referências (30 imagens, 10 vídeos, 10 áudios), citadas por posição [Image1]/[Video1]; resolução em conflito (1080p nativo + 4K vs. API máx. 720p) — [aivideobootcamp](https://aivideobootcamp.com/blog/seedance-2-5-complete-guide-2026/); [Morphic](https://morphic.com/resources/how-to/seedance-2-5-guide); edição por região sem regenerar o clipe — [Atlas Cloud prompt hub](https://www.atlascloud.ai/prompts-hub/seedance-2-5-prompt)
- Wan 2.6: 720P/1080P; 5/10/15 s (outra entrada: inteiro de 2 a 15 s); wan2.6-i2v e i2v-flash aceitam primeiro frame + áudio — [Model Studio video generation](https://www.alibabacloud.com/help/en/model-studio/video-generation)
- Wan 3.0: lançado 24/ago/2026 hospedado; em 16/out/2026 sem repositório/pesos no Hugging Face da Wan-AI — [wan30.video](https://wan30.video/wan-3-0-open-source/); contradito por guia que o chama "Apache 2.0 Open Source" — [resultado de busca, jxp.com](https://www.jxp.com/wan/blog/wan-3-0-prompt-guide)
- MiniMax H3: 4–15 s (ou 5–15 s), 2560×1440 (2K), 24 fps, áudio estéreo nativo; até 9 imagens, 3 vídeos, 3 áudios; áudio sozinho não é aceito como única entrada — [Kapwing](https://www.kapwing.com/resources/how-to-prompt-minimax-h3-hailuo-3-0-a-guide-for-ai-video-creators/); [mixio.studio](https://mixio.studio/hailuo-h3-prompt-guide)
- Luma Ray 3.2: até 16 keyframes e clipes de até 20 s a 1080p (anúncio); endpoints de edição em fal/Scenario listam até 64 keyframes, mutuamente exclusivos com start_image_url; vídeo-para-vídeo até 18 s — [fal ray-3.2](https://fal.ai/ray-3.2); [Scenario](https://help.scenario.com/articles/1727809780-luma-ray-3-2-the-essentials); [yuzoki](https://www.yuzoki.com/tools/luma)
- Pika 2.5 Pikaframes: 2–5 stills, 1–5 s por transição — [Pika](https://create.pika.art/apps/pika-2-5)
- Higgsfield Soul ID: 5–10 fotos de referência (outra fonte: 20+) travam o rosto entre planos — [frankx.ai](https://www.frankx.ai/guides/higgsfield-ai-video-guide); [cropupai](https://cropupai.com/blog/higgsfield-ai-prompting-guide/)
- Grok Imagine: clipes de 6 a 15 s conforme guia/versão — [Replicate xai/grok-imagine-video](https://replicate.com/xai/grok-imagine-video)

**Modos de falha e correções**
- Seedance: tag @ sem papel declarado é falha comum → dizer o que cada referência é (personagem, cenário, movimento) e religar o sujeito à referência a cada menção — [heyuan110](https://www.heyuan110.com/posts/ai/2026-07-11-seedance-2-prompt-guide/); [hooked.so](https://www.hooked.so/prompts/seedance)
- Grok: sem instrução de áudio, vem música indesejada → declarar ambiência, 1–2 efeitos e música/silêncio — [omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-native-audio)
- Wan: sem roteiro de fala, inventa diálogo → escrever as falas ou "No dialogue" — [note.com](https://note.com/old_pgmrs_will/n/nc1bb0ed40979?hl=en)
- Wan 2.2 local: com LoRAs Lightx2v/Lightning usar CFG 1.0, o que desativa o prompt negativo (alternativas: NAG, CFGlessNegativePrompt); câmera lenta indesejada → shift 8 (T2V) ou 5 (I2V) e deixas como "24 fps"; negativo inicial: blur, flicker, morphing faces, watermarks; workflow 5B do ComfyUI vem com negativo padrão em chinês — [thundercompute (dez/2026)](https://www.thundercompute.com/blog/wan-2-2-comfyui-ai-video-model); [HF forum](https://discuss.huggingface.co/t/how-to-get-the-most-out-of-prompts-for-wan-models/170354); [aistudynow](https://aistudynow.com/how-to-write-better-wan-2-2-prompts-tested-in-comfyui/)
- Luma: palavras vagas/contraditórias; "vibrant"/"hyper-realistic" degradam; checar o trajeto entre keyframes — [Luma help](https://lumaai-help.freshdesk.com/support/solutions/articles/151000223059-how-do-i-use-ray3-prompting-effectively-); [Luma field guide](https://lumalabs.ai/learning-center/articles/luma-video-models-field-guide)
- Kling: falas longas demais por plano; diálogo pedido em modo sem áudio — [videoai.me](https://videoai.me/blog/kling-3-0-prompt-guide); [kling-4.ai](https://kling-4.ai/blog/kling-3-omni-prompt-guide)

### Inferences
- Roteamento sugerido para novela/microdrama (inferência): cenas de diálogo com personagens recorrentes → Seedance 2.5 (ou 2.0) com referências; ação/movimento, inserts e volume barato → Kling 3.0/4.0 Flash; estabelecimento/exteriores premium → Veo 3.1; controle fino quadro a quadro e HDR → Luma Ray 3.2; pipeline local sem censura de custo → Wan 2.2 em ComfyUI (sem fala nativa confiável); Higgsfield como "hub" com presets de câmera e Soul ID sobre modelos de terceiros.

### Gaps
- Nenhuma comparação independente e controlada com notas publicadas (dez/2026) foi encontrada; rankings neutros tipo Artificial Analysis não foram consultados.
- Preços por segundo/crédito não levantados.
- Resolução real do Seedance 2.5 e status open-source do Wan 3.0 em conflito.

---

## 6. Prompts de exemplo testados para drama/cinema (verbatim)

### Takeaway
Por causa do bloqueio de acesso direto, só foi possível registrar fragmentos literais curtos; abaixo estão todos os trechos exatos obtidos mais um índice de onde ficam as bibliotecas de prompts completos. O escritor do relatório NÃO deve apresentar reconstruções como prompts verbatim.

### Cited Findings

**Fragmentos literais obtidos (exatamente como retornados pela busca)**
1. Kling 3.0, multi-shot com fala: "Shot 2 (3-5 seconds): Cut to hallway, little girl searching frantically. [Character B: Little Daughter, crying voice]" — [Atlabs](https://www.atlabs.ai/blog/kling-3-0-prompting-guide-master-ai-video-generation)
2. Kling 3.0, tag de falante (terror): "[Character A: Investigator, shaky whisper]" — [Atlabs](https://www.atlabs.ai/blog/kling-3-0-prompting-guide-master-ai-video-generation)
3. Kling 3.0, contracampo: "Reverse shot of man, sly smile, deep southern voice" — [The Design Inspiration](https://thedesigninspiration.com/news/tech/kling-3-0-tutorial-crafting-the-perfect-multi-shot-prompt/)
4. Kling 3.0, continuidade: "Keep the same face, uniform, trench layout, and rain direction across both shots." (prompt de dois planos: close fixo de soldado em trincheira; no plano 2 ele sussurra em "low exhausted voice") — [GLBGPT](https://www.glbgpt.com/hub/kling-3-0-prompt-guide-for-better-ai-videos/)
5. Kling Omni, rótulo: "Shot 1 (2s)" + enquadramento — [fuser.studio](https://fuser.studio/articles/kling-o3-prompt-guide)
6. Seedance 2.0, diálogo a dois: The woman speaks first, saying: "You always arrive just on time — do you enjoy that feeling of cutting it close?" — fonte entre os resultados da busca de guias Seedance 2.0 (página exata não identificada; candidatas: [fal](https://fal.ai/learn/tools/seedance-2-0-prompting-guide), [Higgsfield](https://higgsfield.ai/blog/seedance-prompting-guide), [GitHub issastash](https://github.com/issastash/AI_Complete_Prompting_Guides/blob/main/Seedance_2.0_Complete_Prompting_Guide.md))
7. Seedance, título de plano: "Shot 1: The Scale (Extreme Wide Shot)" — [Higgsfield](https://higgsfield.ai/blog/seedance-prompting-guide) (atribuição provável)
8. Seedance 2.5, template: Shot 1 [0:00-0:03] - "shot size", "camera move", "subject and action", "sound" — [seedance.tv](https://www.seedance.tv/blog/seedance-2-0-prompt-guide-2026) (atribuição provável)
9. Seedance, timestamps: "[0-4s]:", "[4-9s]:" — [fal Seedance 2.0 guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)
10. Wan (oficial), frase de controle: "Generate single shot." — [help.aliyun.com](https://help.aliyun.com/en/model-studio/text-to-video-prompt)
11. Wan (oficial), rótulos: "Shot 1 [0–3 s]" / "Shot 2 [3–6 s]" — [Model Studio](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt)
12. Wan 3.0, template: "Shot 1 [0-3s]: A man ... Shot 2 [3-5s]: An ox..." — [wan30.video](https://wan30.video/wan-3-0-prompt-guide/)
13. Wan, supressão de fala: "No dialogue" — [note.com](https://note.com/old_pgmrs_will/n/nc1bb0ed40979?hl=en)
14. Wan 2.6 (Runware), entrega de fala: "she begins speaking reassuringly" (prompt de 3 planos/15 s, talking head) — [Runware](https://runware.ai/docs/models/alibaba-wan2-6/examples)
15. Wan 2.2, plano travado: "static camera, eye-level, medium shot..." / "no zoom, no pan" — [HF forum](https://discuss.huggingface.co/t/how-to-get-the-most-out-of-prompts-for-wan-models/170354)
16. Hailuo Director (legacy): "[Push in]", "[Pan left]", "[Tilt up]", "[Tracking shot]", "[Static shot]" — [minimax-ai.chat](https://minimax-ai.chat/models/minimax-hailuo-director-models/)
17. LTX-2.5: "with natural lip-sync to the audio" — [deapi.ai](https://deapi.ai/blog/ltx-2-5-prompting-guide-multi-shot-scenes-native-audio-and-prompts-that-actually-cut)
18. Grok Imagine, segmento de tempo: "(0-4s)" — [omniart.studio](https://omniart.studio/blog/models-insights/grok-imagine-native-audio)

**Índice de bibliotecas com prompts completos (abrir para copiar na íntegra)**
- Kling oficial: [prompt guide](https://kling.ai/blog/kling-ai-prompt-guide); [roteiros de 10 s](https://kling.ai/blog/kling-ai-long-video-prompts-10s-script-guide); [Omni reference workflows](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- Kling terceiros: [fal Kling 3.0 guide](https://blog.fal.ai/kling-3-0-prompting-guide); [ImagineArt, 16 prompts](https://www.imagine.art/blogs/kling-3-0-prompt-guide); [Atlabs, 16 exemplos](https://www.atlabs.ai/blog/kling-3-prompt-examples-templates); [ManyMotions, 10 exemplos](https://manymotions.com/models/kling-3/prompting); [useapi multi-shot](https://useapi.net/blog/260216); [exemplos Omni](https://dev.pika.art/models/kling/kling-3.0/omni-video/examples)
- Seedance oficial: [BytePlus Seedance 2.0 prompt guide](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md); [versão zh-CN](https://docs.byteplus.com/zh-CN/docs/modelark/seedance-2-0-prompt-guide)
- Seedance terceiros: [Higgsfield full prompt library](https://higgsfield.ai/blog/seedance-prompting-guide); [fal](https://fal.ai/learn/tools/seedance-2-0-prompting-guide); [Runway](https://runway.com/resources/seedance-2-0-prompt-guide); [ImagineArt, 70 prompts](https://imagine.art/blogs/seedance-2-0-prompt-guide); [GitHub Awesome-Seedance-2.0](https://github.com/makesupday/Awesome-Seedance-2.0-Prompt-and-Examples); [GitHub seedance-2-5-prompts](https://github.com/magiccreator-ai/seedance-2-5-prompts/blob/main/seedance-2-5-prompt-guide.md); [OpenArt 2.5, 30 prompts](https://openart.ai/blog/seedance-2-5-prompt-guide/); [Luma Seedance 2.5 guide](https://lumalabs.ai/learning-center/articles/seedance-2-5-complete-guide)
- Wan oficial: [Model Studio prompt guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt); [blog 602776](https://www.alibabacloud.com/blog/602776); [recipe 602777](https://www.alibabacloud.com/blog/model-studio-wan-video-generation-prompts-recipe_602777)
- Wan terceiros: [GitHub Awesome-wan-3-0-prompts](https://github.com/imagineVid/Awesome-wan-3-0-prompts-and-skills); [Oxen WAN 3.0 guide](https://www.oxen.ai/blog/wan-30-prompting-guide); [GitHub Wan 2.2 ComfyUI guide](https://github.com/Zambav/ComfyUI-Agent-Toolkit/blob/main/prompting-guides/wan-2.2-prompting-guide.md); [Picsart, 24 prompts](https://picsart.com/blog/wan-prompt-guide/)
- Hailuo/H3: [fal, 44 exemplos em vídeo](https://fal.ai/learn/devs/minimax-hailuo-3-prompting-guide-44-video-examples-fal); [ImagineArt, 40 prompts](https://www.imagine.art/blogs/hailuo-3-0-prompt-guide); [Krea, 10 prompts](https://www.krea.ai/blog/10-best-minimax-h3-prompts-for-ai-film-influencers-and-omni-reference-2026); [GitHub awesome-minimax-h3-prompts](https://github.com/xianyu110/awesome-minimax-h3-prompts/blob/main/README.md)
- Luma: [Ray3 prompting (help)](https://lumaai-help.freshdesk.com/support/solutions/articles/151000223059-how-do-i-use-ray3-prompting-effectively-); [field guide](https://lumalabs.ai/learning-center/articles/luma-video-models-field-guide)
- Higgsfield: [guia de curta-metragem](https://higgsfield.ai/blog/ai-short-film-youtube-guide); [hooked.so, 24 exemplos](https://www.hooked.so/prompts/higgsfield)
- Pika: [memons.ai, 36 prompts](https://memons.ai/best-pika-prompts); Grok: [fal](https://fal.ai/learn/tools/how-to-use-grok-imagine)

### Inferences
- Os fragmentos mostram um padrão estável o bastante para o manual ensinar a "gramática" (rótulo de plano + tempo + enquadramento + ação + [Falante: papel, tom] + linha de continuidade), mesmo sem prompts longos verbatim.

### Gaps
- Meta de 10–20 prompts completos verbatim NÃO atingida: acesso às páginas bloqueado nesta sessão. Para completar, é preciso liberar no ambiente os domínios kling.ai, docs.byteplus.com, www.alibabacloud.com, fal.ai, blog.fal.ai, lumalabs.ai, lumaai-help.freshdesk.com, higgsfield.ai, github.com (ou raw.githubusercontent.com) e copiar dos índices acima.
- Prompts originais em chinês (Jimeng/Volcengine/Kling CN) não recuperados.
- Reddit (r/aivideo, r/StableDiffusion, r/KlingAI_Videos): a busca não retornou threads.
