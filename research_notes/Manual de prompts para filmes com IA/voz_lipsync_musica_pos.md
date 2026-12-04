# Voz, lip-sync, música, SFX e pós-produção para filmes / novelas / microdramas com IA (estado em dezembro de 2026)

> **Notas de método (ler antes de usar):**
> - Pesquisa feita em 2026-12-04. Nesta sessão o `WebFetch` estava bloqueado para quase todos os domínios (elevenlabs.io, sync.so, fal.ai, hackernoon.com, yage.ai, blakecrosley.com etc. deram `ENOTFOUND`). Só abriram `raw.githubusercontent.com` e o conector MCP oficial da ElevenLabs. Portanto:
>   - **[VERBATIM-PRIMÁRIO]** = texto copiado literalmente de fonte primária que consegui abrir (guias de modelo do conector MCP da ElevenLabs; repositório oficial `elevenlabs/skills` no GitHub).
>   - **[VERBATIM-COMUNIDADE]** = copiado literalmente de fonte da comunidade que consegui abrir.
>   - **[RESUMO-DE-BUSCA]** = afirmação vinda de resumo do buscador sobre a página citada; a página **não** foi aberta por mim. Tratar como direcional e conferir antes de publicar.
> - Versões mais recentes confirmadas: **Eleven v4 / v4 Turbo** (lançado 28/09/2026; v3 agora é "geração anterior"), **Suno v6** (09/09/2026), **Sync 3** (sync-3), **ElevenLabs SFX v3**, **Eleven Music v2.5**, **Kling 4.0**, **Seedance 2.5**, **HeyGen Avatar 6**, **Veo 3.1** (ainda é o Veo listado; não achei "Veo 4"). O pedido original falava em "v3 audio tags": as tags continuam valendo e o v4 as segue melhor.
> - Fontes "guia do modelo via conector MCP ElevenLabs" não têm URL pública própria; cito a página pública de docs equivalente (não aberta) + a origem real (ferramenta `creative_get_model_guide` / `creative_get_flow_node_types`, consultadas em 2026-12-04).

---

## 1. Como manter a voz de cada personagem idêntica em dezenas de clipes e episódios? Qual o melhor fluxo (áudio nativo + voice changer, ou vídeo mudo + TTS + lip-sync)?

### Takeaway
O consenso dos guias de 2026 é **separar a voz do modelo de vídeo**: cada personagem tem um perfil de voz salvo (voice_id fixo na ElevenLabs ou equivalente) e o áudio nativo do modelo de vídeo é usado só como rascunho/guia e depois **substituído** — por TTS + lip-sync, ou por Voice Changer (speech-to-speech) quando se quer preservar o timing e a atuação do áudio nativo. Para PT-BR isso pesa ainda mais, porque o lip-sync/voz nativos de alguns modelos (ex.: Kling 3.0) são reportados como limitados a 5 idiomas sem português.

### Cited Findings
**Fluxo recomendado (voz separada do vídeo)**
- [RESUMO-DE-BUSCA] Guia de produção: manter um perfil ElevenLabs nomeado para cada personagem recorrente e **apagar** a trilha de voz do modelo de vídeo em vez de deixá-la como fallback ("generate the character's voice separately in a dedicated voice tool using a persistent voice profile... the original video-model voice track gets deleted rather than left in as a fallback") — [HackerNoon, "How to keep an AI voice consistent across every video clip"](https://hackernoon.com/how-to-keep-an-ai-voice-consistent-across-every-video-clip)
- [RESUMO-DE-BUSCA] Versão em 4 passos (FAQ de fornecedor, tratar como marketing): (1) gerar as falas no ElevenLabs a partir do perfil salvo do personagem, (2) silenciar as vozes nativas no editor, (3) redublar e ressincronizar, (4) renderizar — [invideo FAQ](https://invideo.io/faq/how-do-you-keep-the-same-voice-consistent-across-all/)
- [RESUMO-DE-BUSCA] "Built-in video-model voices win on speed and native lip-sync, so use them for drafts, then redub final cuts with your locked ElevenLabs profiles before render." — [invideo FAQ](https://invideo.io/faq/elevenlabs-vs-built-in-ai-video-voices-which-is-better/)
- [RESUMO-DE-BUSCA] Encadeamento ElevenLabs → Kling: "Use Kling's 'Lip Sync' feature to apply the ElevenLabs audio to the neutral video for a perfect match."; outra dica: gerar o personagem de boca fechada a partir da imagem de referência primeiro — [The Rundown, "How to replace any character voice in your AI videos"](https://app.therundown.ai/guides/how-to-replace-any-character-voice-in-your-ai-videos)
- [RESUMO-DE-BUSCA] Ressalva: "audio consistency solves the voice, not the face" — referência visual limpa continua necessária — [HackerNoon](https://hackernoon.com/how-to-keep-an-ai-voice-consistent-across-every-video-clip)

**Voice Changer / speech-to-speech (preservar a atuação do áudio nativo)**
- [VERBATIM-PRIMÁRIO] Descrição do nó Voice Changer na ElevenLabs: "Convert connected audio to a different voice using ElevenLabs Speech to Speech, preserving emotion and timing." Modelo: `eleven_multilingual_sts_v2`. — conector MCP ElevenLabs (`creative_get_flow_node_types`, 2026-12-04); doc pública: [ElevenLabs Image & Video docs](https://elevenlabs.io/docs/eleven-creative/playground/image-video)
- [RESUMO-DE-BUSCA] Voice Changer aceita áudio **e vídeo** gravado/enviado e devolve a fala transformada para recolocar sob a imagem original; "changes recorded speech into a selected voice while retaining much of the original timing and expression"; inspecionar o timing da boca, não julgar só pelo áudio; não resolve diferença de duração em roteiro traduzido — [seedance.tv, "ElevenLabs Voice Changer Video Tutorial"](https://www.seedance.tv/blog/elevenlabs-voice-changer-video-tutorial)
- [VERBATIM-PRIMÁRIO] Ordem da cadeia de áudio: "Make Audio Effects the last step: place it after Voice Changer, Voice Isolator and Dubbing, never before them. They regenerate or clean the voice, so effects applied upstream are mostly lost." (o nó Audio Effects tem presets `phone`, `old_radio`, ambientes `small_room`, `big_room`, `hall`, `tunnel`, `street`, `valley`, `forest`, e `distance` 0.25 perto / 0.6 médio / 1.0 longe) — conector MCP ElevenLabs (`creative_get_flow_node_types`); doc pública: [ElevenLabs docs](https://elevenlabs.io/docs/eleven-creative/playground/image-video)
- [VERBATIM-PRIMÁRIO] Voice Isolator: "Remove background noise from connected audio, keeping only the voice." (útil para limpar o áudio nativo antes do Voice Changer) — mesma fonte.

**Áudio nativo dos modelos de vídeo (quando usar)**
- [RESUMO-DE-BUSCA] Veo 3.1: clipes de até 8 s com áudio nativo; Kling VIDEO 3.0: clipes de 3–15 s com áudio nativo, até 6 planos por geração — [Dreamina, "7 AI Video Tools for Sound and Dialogue"](https://dreamina.capcut.com/ai-video/sound-dialogue-video-tools-audio-controls)
- [RESUMO-DE-BUSCA] Kling 3.0 permite **vincular voz ao "element" do personagem** (5–30 s de fala segundo o guia da Kling; outro guia diz ≥3 s) e "that voice stays consistent every time the character appears, without needing to re-specify it" — [Kling blog, Subject Binding](https://kling.ai/blog/kling-3-subject-binding-character-consistency); [Morphic, Kling 3.0 guide](https://morphic.com/resources/how-to/kling-3.0-guide)
- [RESUMO-DE-BUSCA] **Limite importante para PT-BR:** uma fonte lista apenas 5 idiomas para o lip-sync/diálogo nativo do Kling 3.0: inglês, chinês, japonês, coreano e espanhol (sem português) — [renoise.ai, "Kling 3.0 Omni Native Lip Sync, Explained"](https://renoise.ai/blog/kling-3-omni-lip-sync-explained). Análise cética: a voz do element "is not described as selectable, auditionable or replaceable" e não está resolvido se a voz vinculada controla qual boca se move num plano de dois — [Sentioscope](https://sentioscope.com/fields/per-character-binding/kling-ai/)
- [RESUMO-DE-BUSCA] Sintaxe de fala nativa (Veo 3.1): fala **entre aspas**, ligada ao falante, com dois-pontos; sem isso o personagem pode não falar ou o texto vira legenda na tela. Modelo: descrição do falante → fala entre aspas → nota de tom/tempo. Limite reportado (um blog só): ~15–18 palavras faladas num clipe de 8 s — [prompt-architects, "Dialogue Prompting in Veo 3.1"](https://prompt-architects.com/blog/101-veo-dialogue-prompts); [Atlas Cloud, Veo 3.1 prompt guide](https://www.atlascloud.ai/blog/ai-updates/veo-3.1-prompt-guide)
- [RESUMO-DE-BUSCA] Sora 2: diálogo num bloco "Dialogue:" abaixo da prosa, com falantes em bullets; reportado drift em consoantes. Taxa de acerto de lip-sync na primeira tentativa reportada como baixa (~25%) em todos os modelos; para monólogos longos, gerar vídeo mudo + ferramenta dedicada de lip-sync — [prompt-architects, "AI Video Lip Sync and Dialogue: What Each Model Documents"](https://prompt-architects.com/blog/310-dialogue-and-lip-sync-in-ai-video); [aivideos.eu, "Veo 3 vs Sora vs Kling 3"](https://aivideos.eu/blog/veo-3-vs-sora-vs-kling-3-dialogue-scenes)
- [RESUMO-DE-BUSCA] ElevenLabs hospeda Veo 3.1/Kling/Sora e descreve um modo de "performance transfer" (entrada "Veo 3.1 Lite" nos docs): transferir expressão facial, lip-sync e áudio sincronizado de um ator-fonte para qualquer personagem, com "the ability to change the character's voice after generation while maintaining perfect alignment with the driving performance" — [ElevenLabs Image & Video docs](https://elevenlabs.io/docs/eleven-creative/playground/image-video)

**Parâmetros de consistência do TTS**
- [VERBATIM-PRIMÁRIO] "PVCs and IVCs created prior to Eleven v4's launch need retraining with Eleven v4 to work effectively." [RESUMO-DE-BUSCA do doc oficial] — [ElevenLabs docs, Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [VERBATIM-PRIMÁRIO] Modelos (skill oficial): `eleven_v4` — "Highest quality, emotional range, audio tags, voice cloning accuracy." (90+ idiomas); `eleven_v4_turbo` (~100 ms, tempo real); `eleven_multilingual_v2` — geração anterior, "most stable on very long-form generations"; `eleven_v3` — "Previous-generation expressive model" (70+ idiomas) — [elevenlabs/skills text-to-speech/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/text-to-speech/SKILL.md)
- Settings (mesma skill, parafraseado): Stability menor = mais variação emocional porém instável, maior = entrega mais estável; Similarity boost maior = mais perto da amostra mas amplifica artefatos; **Style e Speed só existem em v2/v3, não no v4**; exemplos usam `stability=0.5`, `similarity_boost=0.75`; usar `previous_text`/`next_text` (request stitching) para reduzir estalos e mudanças de tom entre requisições; `language_code` ISO 639-1 para forçar idioma — [elevenlabs/skills text-to-speech/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/text-to-speech/SKILL.md)
- [VERBATIM-PRIMÁRIO] "Voice choice is at least as important as the text. Pick a voice whose character matches the intended delivery before iterating on wording." e "Steadier or closer to the voice: raise `stability`, or `similarity` / `similarity_boost`; `use_speaker_boost` exists only on `eleven_multilingual_v2`" — guia do modelo TTS via conector MCP ElevenLabs; doc pública equivalente: [ElevenLabs prompting best practices](https://elevenlabs.io/docs/best-practices/prompting/eleven-v3)

### Inferences
- **Árvore de decisão prática (inferida das fontes acima):**
  1. *Close dramático com fala em PT-BR* → gerar vídeo (mudo ou com fala-guia), gerar a fala final com voice_id fixo (Eleven v4), aplicar lip-sync dedicado (Sync 3 / lipsync-2-pro; ver seção 3).
  2. *Áudio nativo com atuação boa mas voz errada/variável* → Voice Isolator → Voice Changer com o voice_id do personagem (preserva timing/emoção, então o lip-sync nativo continua válido) → Audio Effects por último.
  3. *Plano aberto, costas, off-screen, narração* → só TTS; não precisa de lip-sync.
  4. *Rascunho/animatic* → áudio nativo do modelo.
- "Bíblia de voz" por personagem (inferência de boas práticas): registrar voice_id, modelo (v4), stability/similarity, 2–3 tags "padrão" do personagem, e uma frase de teste fixa para checar drift a cada episódio. Não trocar de modelo no meio da temporada (o v4 exige retreinar clones antigos).
- Como v4 não tem slider de Speed/Style, o ritmo passa a ser dirigido só por tags (`[slowly]`, `[pause]`) e pontuação; isso deve constar no roteiro.

### Gaps
- Não consegui abrir os docs oficiais da ElevenLabs para confirmar os presets de estabilidade do v3 (Creative/Natural/Robust) nem se continuam no v4.
- Não achei teste independente comparando "nativo + voice changer" vs "mudo + TTS + lip-sync" em qualidade final; as recomendações vêm de blogs de fornecedores.
- Não confirmei em fonte oficial da Kling a lista de idiomas do lip-sync nativo (nem do Kling 4.0, que já aparece listado na ElevenLabs); a ausência de português vem de um blog só.
- Veo 4 / Sora mais recente: não encontrei documentação; Veo 3.1 e "Gemini Omni Flash 1.2" são o que aparece listado.

---

## 2. Quais as tags/sintaxe exatas de emoção no ElevenLabs v3 (e v4) e outros? Como escrever prompts de Voice Design para personagens (vilão, mocinha, patriarca) em PT-BR?

### Takeaway
No Eleven v3/v4 a direção é feita por **tags livres entre colchetes, em inglês simples, colocadas imediatamente antes do trecho que colorem**; a tag vale até a próxima. SSML `<break>` não funciona em v3/v4. Para Voice Design a doc oficial recomenda um molde iniciando por "Native <Language>." + gênero, faixa etária, qualidade de áudio, persona, emoção, timbre e ritmo; não encontrei prompts oficiais prontos em português para arquétipos de novela (os rascunhos PT-BR abaixo são meus e estão marcados como não testados).

### Cited Findings
**Regras das audio tags (fonte primária — guia do modelo via conector MCP ElevenLabs, família `eleven_v4`/`eleven_v3`; doc pública equivalente: [elevenlabs.io/docs/best-practices/prompting/eleven-v3](https://elevenlabs.io/docs/best-practices/prompting/eleven-v3))** — tudo abaixo é [VERBATIM-PRIMÁRIO]:
- "Tags are free-form words in square brackets, placed right before the words they color. Descriptive phrases work too (`[frustrated sigh]`, `[laughs softly]`). A tag holds until the next one, so change tags where the delivery changes, not on every sentence."
- "**Describe how the line is spoken**, not what the speaker does. Stage directions like `[grinning]`, `[pacing]`, `[standing]`, or `[music]` are not performed."
- "**Plain words, no hyphens:** `[high voice]`, not `[high-pitched]`; `[singing]`, not `[sing-song]`."
- Lista:
  - "**Emotion:** `[excited]`, `[happy]`, `[sad]`, `[angry]`, `[nervous]`, `[curious]`, `[sarcastic]`, `[surprised]`, `[tired]`, `[warmly]`"
  - "**Delivery:** `[whispers]`, `[shouting]`, `[softly]`, `[dramatically]`, `[mischievously]`, `[cautiously]`, `[slowly]`"
  - "**Voice quality:** `[deep voice]`, `[high voice]`, `[raspy]`, `[breathless]`, `[trembling voice]`, `[childlike voice]`, `[elderly voice]`"
  - "**Non-verbal:** `[laughs]`, `[laughs harder]`, `[chuckles]`, `[giggles]`, `[sighs]`, `[exhales]`, `[gasps]`, `[clears throat]`, `[crying]`, `[snorts]`"
  - "**Pauses:** `[short pause]`, `[pause]`, `[long pause]`"
  - "**Dialogue timing:** `[interrupting]`, `[jumping in]`, `[overlapping]`"
- Empilhar: `Stack tags for layered emotion: "[sad] [whispers] I kept the porch light on every night, just in case you came back."`
- Exemplo: `"We did it. [gasps] We actually did it! [laughs] [whispers] Okay, nobody tell the boss yet."`
- Exemplos por uso:
  - Narração: `"The house had been empty for years. [nervous] And yet, that night, someone had left the porch light on."`
  - Comédia: `"[sarcastic] Oh, great. Another Monday. [sighs] Just one more meeting, they said."`
  - Diálogo (uma linha por falante): `"[excited] So I was thinking we could—" / "[jumping in] —test the new timing? [laughs] Lucky guess."`
  - Meditação: `"[softly] [slowly] Breathe in… and let it go. [long pause] Notice how your shoulders feel."`
- SFX/sotaque/canto dentro do TTS: `[applause]`, `[clapping]`, `[gunshot]`, `[explosion]`, `[swallows]`, `[gulps]`; "**Accents:** `[strong X accent]` — "[strong Scottish accent] Right, pop the kettle on and we'll get started.""; `[singing]`.
- Pontuação: "Commas and periods create natural pauses. Ellipses (…) create longer thoughtful pauses. Em-dashes (—) create short beats." / "For emphasis, capitalize key words sparingly (e.g. "I told you NOT to do that")".
- Combinação: `"[tired] Twelve hours on the road... [sighs] and they gave our room AWAY."` / "Longer passages give tags more room. For a one-line script, offer a few takes."
- Pausas: "Pauses come from `[pause]` tags and ellipses; `<break>` is for the models in the next section." Em `eleven_multilingual_v2`/Flash/Turbo: "These models speak bracket text as words, so keep audio tags out… For a precise pause, use `<break time="1.0s" />` (up to 3s)".
- Pronúncia em v3/v4: substituir a palavra pelo IPA entre barras ("Meet Siobhan" → "Meet /ʃɪˈvɔːn/"); nos modelos antigos, respelling.
- Velocidade: "`eleven_v4` and `eleven_v3` have none, so pace with `[slowly]` and `[pause]`."
- Números em v3/v4: manter como escritos (dígitos), sem converter para extenso.

**Outras fontes sobre v3/v4**
- [RESUMO-DE-BUSCA] Eleven v4 lançado em 28/09/2026 com variante Turbo; segue as tags com mais precisão que o v3; exemplo de tag composta `[said angrily in French accent]`; SSML break e sliders Style/Speed desativados — [ElevenLabs docs, Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4); [Unite.ai](https://www.unite.ai/elevenlabs-launches-eleven-v4-with-low-latency-turbo-variant/)
- [RESUMO-DE-BUSCA] É possível combinar tags por vírgula no mesmo colchete, ex. `[whispering, playful]` — [ElevenLabs blog, audio tags list (PT)](https://elevenlabs.io/pt/blog/elevenlabs-audio-tags-list)
- [RESUMO-DE-BUSCA] Tags vão antes (ou logo depois) do trecho que modificam; evitar `[whispers]` seguido direto de `[shouts]` (confunde o modelo); pares que funcionam: `[sad]` + `[sighs]` — [ElevenLabs best practices](https://elevenlabs.io/docs/best-practices/prompting/eleven-v3); [picassoia blog (comunidade)](https://blog.picassoia.com/elevenlabs-v3-audio-tags-full-list-emotion-tags-examples-and-prompting-tips)
- [RESUMO-DE-BUSCA] Central de ajuda em português confirma tags como `[curious]`, `[crying]`, `[mischievously]`, `[whispers]`, `[shouts]`, `[laughs]`, `[sighs]` e que o v4 não aceita SSML — [ElevenLabs help (PT), "How do audio tags work with Eleven v3 and v4"](https://elevenlabs.io/docs/pt/help-center/product/core-capabilities/text-to-speech/how-do-audio-tags-work-with-eleven-v3-and-v4)
- [RESUMO-DE-BUSCA] Sotaques por tag: o blog oficial diz que trocar de sotaque é só escrever a dica entre colchetes; **nenhum exemplo oficial encontrado para sotaques brasileiros regionais** — [ElevenLabs blog (PT), "Emulating accents with precision"](https://elevenlabs.io/pt/blog/eleven-v3-audio-tags-emulating-accents-with-precision)
- Modo diálogo: API "Text to Dialogue" (uma entrada por fala, cada uma com seu voice_id); no v4 Turbo roda via WebSocket — [elevenlabs/skills text-to-speech/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/text-to-speech/SKILL.md); blog oficial sobre multi-personagem: [ElevenLabs (PT)](https://elevenlabs.io/pt/blog/eleven-v3-audio-tags-bringing-multi-character-dialogue-to-life)

**Voice Design (modelo `eleven_ttv_v3`)**
- [VERBATIM-PRIMÁRIO] Nó Voice Design: "Design a brand-new voice from a text description using ElevenLabs Text to Voice, producing a voice usable by downstream nodes." — conector MCP ElevenLabs (`creative_get_flow_node_types`)
- [RESUMO-DE-BUSCA] Blog oficial: "Prompt with intent: Describe age, accent, tone, pacing, and audio quality in a single sentence." (exemplo oficial citado: voz masculina idosa escocesa) — [ElevenLabs blog, Voice Design v3](https://elevenlabs.io/blog/voice-design-v3)
- [RESUMO-DE-BUSCA] Doc oficial propõe molde estruturado: "For consistent results, structure your prompt using this format: Native <Language>." seguido de gênero, faixa etária, nível de qualidade, persona, emoção e 1–2 frases sobre timbre e ritmo — [ElevenLabs docs, Voice Design](https://elevenlabs.io/docs/eleven-creative/voices/voice-design)
- [RESUMO-DE-BUSCA, comunidade] Descrição entre 20 e 1.000 caracteres; fórmula para personagem: arquétipo + 2–3 traços de personalidade + qualidade da voz (pitch, textura) + sotaque/origem + estilo de entrega; sotaques específicos mudam muito o resultado ("British RP" vs "Cockney" vs "Scottish Highland") — [aiproductivity.ai, Voice Design v3 guide](https://aiproductivity.ai/guides/elevenlabs-voice-design-v3-guide/); [elevenlabsmagazine](https://elevenlabsmagazine.com/elevenlabs-voice-design-guide-2026/)
- [RESUMO-DE-BUSCA] **Conflito sobre guidance scale:** uma fonte indica valores altos para aderência (8–12) e baixos (3–5) para explorar; outra diz que a ElevenLabs recomenda guidance mais baixo com prompts longos e detalhados — [gptprompts.ai](https://gptprompts.ai/ai-prompts-elevenlabs) vs [aiproductivity.ai](https://aiproductivity.ai/guides/elevenlabs-voice-design-v3-guide/). Não verificado na doc oficial.

**Alternativas (qualidade PT-BR e sintaxe)**
- [RESUMO-DE-BUSCA] ElevenLabs é a mais citada como referência de naturalidade em PT-BR (teste cego de mar/2026: "Melhor qualidade vocal em português"; guia de out/2026: referência para locução de marca "pela expressividade em PT-BR e pela clonagem self-service com licença comercial") — [novascientia.com.br](https://novascientia.com.br/blog/text-to-speech); [escolheria.com.br](https://www.escolheria.com.br/melhores-ias-para-voz/)
- [RESUMO-DE-BUSCA] Fish Audio: colchetes livres de emoção (uma fonte fala em "50+ emotion tags"); S2 Pro lidera o tier aberto com 80+ idiomas, uso comercial exige licença paga — [MarkTechPost, benchmark TTS 2026](https://www.marktechpost.com/2026/05/30/best-text-to-speech-tts-models-in-2026-a-benchmark-based-comparison/); [versely.studio, State of AI voice Sept 2026](https://www.versely.studio/blog/state-of-ai-voice-sept-2026)
- [RESUMO-DE-BUSCA] Cartesia Sonic 3 / 3.5 (fontes divergem sobre qual é a atual): emoção e velocidade como campos; tags de emoção só em inglês (beta); foco em baixa latência; 42 idiomas — [versely.studio](https://www.versely.studio/blog/state-of-ai-voice-sept-2026); [sureprompts](https://sureprompts.com/blog/voice-generation-models-compared-2026)
- [RESUMO-DE-BUSCA] Hume Octave 2: modelo fala-linguagem que interpreta o sentido do texto sem tags explícitas; 11 idiomas incluindo português (alegação do fornecedor) — [versely.studio](https://www.versely.studio/blog/state-of-ai-voice-sept-2026); [MarkTechPost](https://www.marktechpost.com/2026/05/30/best-text-to-speech-tts-models-in-2026-a-benchmark-based-comparison/)
- [RESUMO-DE-BUSCA] MiniMax Speech: as fontes citam "Speech 2.6 HD", 40+ idiomas, custo menor — [befreed.ai](https://www.befreed.ai/blog/best-tts-model-2026). Gemini 3.1 Flash TTS e ElevenLabs v3 com 70+ idiomas — [MarkTechPost](https://www.marktechpost.com/2026/05/30/best-text-to-speech-tts-models-in-2026-a-benchmark-based-comparison/)

### Inferences
- **Tags ficam em inglês mesmo com texto em português** (todas as listas oficiais estão em inglês e a regra é "plain words"); não achei confirmação oficial de que `[sussurra]`/`[risos]` funcionem. Recomendo roteiro PT-BR + tags EN.
- Adaptação (minha, NÃO TESTADA) do padrão oficial para novela em PT-BR, respeitando as regras verbatim acima:
  - Vilã: `[softly] [mischievously] Você achou mesmo que eu ia deixar a fazenda pra você? [chuckles] [whispers] Eu esperei vinte anos por esse dia.`
  - Mocinha: `[trembling voice] Eu confiei em você... [crying] e você MENTIU pra mim. [long pause] [angry] Sai da minha casa.`
  - Patriarca: `[deep voice] [slowly] Nesta família... [pause] quem decide sou eu. [clears throat] [dramatically] E enquanto eu respirar, ninguém vende um palmo desta terra.`
  - Interrupção (duas vozes, uma fala por nó): `[nervous] Pai, eu posso explicar, eu só—` / `[interrupting] [shouting] CHEGA! [exhales] [softly] Chega, minha filha.`
- **Rascunhos de Voice Design em PT-BR (meus, NÃO TESTADOS; seguem o molde oficial "Native <Language>." + atributos):**
  - Vilã: `Native Brazilian Portuguese. Female, late 40s. Studio-quality recording. An elegant, wealthy São Paulo matriarch who manipulates everyone around her. Cold, controlled, quietly menacing. Low, smooth, slightly husky timbre; slow, deliberate pacing with crisp paulistano diction and a hint of contempt at the end of phrases.`
  - Mocinha: `Native Brazilian Portuguese. Female, early 20s. Studio-quality recording. A warm, sincere young woman from the interior of Minas Gerais, hopeful but easily hurt. Bright, soft, slightly breathy timbre; natural conversational pacing with a gentle mineiro lilt.`
  - Patriarca: `Native Brazilian Portuguese. Male, late 60s. Studio-quality recording. A proud cattle-ranch patriarch from the interior of Goiás, used to being obeyed. Stern, weary, authoritative. Deep, gravelly, resonant timbre; slow, heavy pacing with a rural caipira accent and long pauses.`
  - O texto de preview deve estar em português e conter a emoção-alvo do personagem (inferência do guia MCP: a criação de voz pede "a description plus the line and its language").
- Para sotaques regionais (nordestino, carioca, gaúcho, caipira), o caminho mais seguro inferido é **fixar o sotaque na própria voz** (Voice Design com "Native Brazilian Portuguese" + região, ou clone IVC/PVC de ator brasileiro com consentimento) e não depender de tag `[strong X accent]` a cada fala.

### Gaps
- Sem acesso direto às páginas oficiais: presets Creative/Natural/Robust, tamanho mínimo de texto recomendado (o guia oficial do v3 historicamente recomendava prompts mais longos), e os exemplos oficiais de Voice Design (tabela de personagens) não puderam ser copiados verbatim.
- **Nenhuma fonte encontrada com teste de sotaques brasileiros regionais** (nordestino/carioca/paulista/gaúcho) em qualquer TTS; nenhum prompt de Voice Design em PT-BR "testado" publicado.
- MiniMax Speech (versão atual), OpenAI TTS (`gpt-4o-mini-tts` ou sucessor) e Hume: não achei sintaxe de emoção nem avaliação de PT-BR em fonte confiável.
- Guidance scale / loudness do Voice Design: fontes conflitantes, sem confirmação oficial.

---

## 3. Qual ferramenta de lip-sync é a melhor no fim de 2026 para close dramático com diálogo, e que preparação de entrada dá o melhor resultado?

### Takeaway
Não existe benchmark independente e controlado de close dramático; as comparações são majoritariamente de fornecedores. O quadro mais sustentado: **Sync (sync-3 para o mais difícil/4K/perfis; lipsync-2-pro para redublar vídeo já gerado preservando identidade)** para vídeo-para-vídeo; **Hedra Character-3** para retrato + áudio; **Runway Act-Two** quando há um ator-guia (transferência de performance); **Kling** para cenas geradas com diálogo nativo (com ressalva de idioma). A dica prática recorrente: rodar o clipe mais difícil em dois modelos e ficar com o melhor.

### Cited Findings
**Catálogo atual (o que existe em dez/2026)**
- [VERBATIM-PRIMÁRIO] Modelos de lip-sync/avatar disponíveis na plataforma ElevenLabs em 2026-12-04: `Sync Lipsync 2 Pro`, `Sync 3`, `Veed Lipsync`, `Veed Lipsync 2.0`, `Veed Fabric 1.0`, `OmniHuman 1.5`, `Creatify Aurora`, `Creatify Aurora 2.0`, `HeyGen Avatar 4`, `HeyGen Avatar 6`, `HeyGen Avatar 6 Turbo`, `MiniMax H3 Max Lip Sync`, `LTX Audio-to-Video`, `Runway Act-Two`; modelos de vídeo com áudio: `Google Veo 3.1` (+Fast/Lite), `Gemini Omni Flash 1.2`, `Kling 3.0 Pro`, `Kling 4.0`, `Seedance 2.5`, `Wan 2.6`, `LTX 2 Pro`, `Runway Gen-4.5` — conector MCP ElevenLabs (`creative_get_flow_node_types`); página pública: [elevenlabs.io/video](https://elevenlabs.io/video)
- [VERBATIM-PRIMÁRIO] "A lipsync model takes 'image' and 'audio'. Never guess a port." — guia `lipsync-or-combine` do conector MCP ElevenLabs.

**Avaliações comparativas (todas com viés a declarar)**
- [RESUMO-DE-BUSCA] fal.ai: "Real footage that needs new words: Sync 3, and Sync Lipsync v2 Pro when audio and video lengths won't match"; "A photo plus a long voice track: OmniHuman 2.0" — [fal.ai, AI lip sync generators](https://fal.ai/learn/tools/ai-lip-sync-generators) (nota: cita "OmniHuman 2.0"; na ElevenLabs só há 1.5 listado)
- [RESUMO-DE-BUSCA] lipsync-2-pro: melhor preservação de identidade e detalhe facial mesmo com obstruções (máscaras, óculos), saída até 4K (alegação de comparação da ImagineArt e da página Replicate) — [ImagineArt](https://www.imagine.art/blogs/sync-labs-vs-imagine-art-lip-sync-studio); [Replicate sync/lipsync-2-pro](https://replicate.com/sync/lipsync-2-pro/readme)
- [RESUMO-DE-BUSCA] Hedra Character-3: "for raw lip-sync accuracy alone, Character-3 is still the best at Hedra's price point"; máximo listado de 10 min; é retrato único + áudio, não geração de cena — [vidwip, Hedra alternatives](https://vidwip.com/blog/hedra-alternatives); [promer.ai, Hedra review 2026](https://promer.ai/blog/hedra-review)
- [RESUMO-DE-BUSCA] Kling: roundup independente o chama de lip-sync "most cinematically convincing" para vídeo de personagem não-avatar; benchmark da VEED (concorrente) achou o Kling V2 Pro menos preciso, com artefatos de "boca flutuante"; Kling Avatar 2.0: uma imagem + um áudio, limite reportado de 5 min — [aimojo](https://aimojo.io/ai-lip-sync-video-generators/); [VEED, best lipsync API](https://www.veed.io/learn/best-lipsync-api); [morphed.app](https://morphed.app/blog/hedra-alternatives)
- [RESUMO-DE-BUSCA] Runway **aposentou a ferramenta de lip-sync avulsa em maio/2026** em favor do Act-Two; Act-Two transfere a performance de um ator (vídeo-guia de 3–30 s) para o personagem — não é correção "drop-in" de sincronia — [uselamina.ai](https://uselamina.ai/blog/best-ai-lip-sync-video-generators-in-2026); [agentpedia](https://agentpedia.codes/blog/best-ai-lip-sync-tools-2026)
- [RESUMO-DE-BUSCA] OmniHuman 1.5: corpo inteiro dirigido por prompt a partir de 1 imagem + áudio; US$ 0,16/s via fal; VEED: "No scenario favours Omnihuman at current pricing" (VEED vende concorrente) — [VEED](https://www.veed.io/learn/best-lipsync-api)
- [RESUMO-DE-BUSCA] InfiniteTalk: aparece apenas como modelo integrado em estúdios de terceiros, sem ranking de qualidade nas fontes — [ImagineArt](https://www.imagine.art/blogs/sync-labs-vs-imagine-art-lip-sync-studio)
- [RESUMO-DE-BUSCA] Conselho prático: rodar o clipe mais difícil em dois modelos e manter o melhor — [fal.ai](https://fal.ai/learn/tools/ai-lip-sync-generators)

**Preparação de entrada (docs oficiais da Sync — resumo de busca, página não aberta)** — [sync.so docs, Improving lip sync quality](https://sync.so/docs/compatibility-and-tips/improving-lip-sync-quality); [sync.so docs, models](https://sync.so/docs/models/lipsync); [sync-3](https://sync.so/docs/models/sync-3)
- "Use at least 480p resolution for reliable face detection."
- Planos frontais ou quase frontais funcionam melhor em lipsync-2/2-pro; sync-3 lida com perfis e over-the-shoulder, mas frontal segue sendo o melhor em todos.
- Obstruções: em lipsync-2/2-pro ligar `occlusion_detection_enabled`; sync-3 trata sozinho.
- lipsync-2/2-pro precisam que o falante esteja **visivelmente falando durante todo o segmento** (frame parado não funciona); **sync-3 é o único que aceita imagem estática** e tem saída 4K nativa.
- lipsync-2 = melhor equilíbrio; lipsync-2-pro = super-resolução por difusão para barba, dentes e detalhe fino, ~1,5–2× mais lento; rosto de saída 512×512 nos lipsync-2/2-pro.
- Áudio: **um único falante por faixa**; 44,1 kHz ou 48 kHz.
- Duração divergente: `sync_mode` = `cut_off`, `bounce`, `loop`, `silence`, `remap`; vídeos longos são processados em blocos — cortes dentro de um bloco causam drift (usar `cut_off` ou `remap`).

### Inferences
- **Para close dramático em PT-BR**, a escolha mais defensável com as evidências é: gerar o plano com o personagem "falando" algo (movimento de boca/mandíbula natural, fala nativa ou gibberish), depois redublar com **sync-3** (ou lipsync-2-pro se o orçamento/tempo permitir e o plano for frontal), usando áudio ElevenLabs limpo de um falante. Isso é coerente com: (a) lipsync-2 exige boca em movimento; (b) atuação facial vem do modelo de vídeo, não do lip-sync; (c) modelos de lip-sync por áudio são agnósticos de idioma, ao contrário do diálogo nativo do Kling.
- Hedra Character-3 / OmniHuman / HeyGen Avatar 6 partem de **imagem estática**: bons para monólogo longo, depoimento, "talking head"; menos adequados quando o plano precisa de câmera/ação já gerada.
- Checklist de entrada inferido: rosto ocupando boa parte do quadro; ≥720p (mínimo oficial 480p); frontal/¾; sem mão na boca; clipe por fala (um falante por faixa); gerar em resolução final só depois (upscale após o lip-sync, pois o rosto de saída do lipsync-2 é 512×512); em diálogo de dois personagens, fazer um passe por personagem.
- Act-Two é o caminho quando se quer **atuação humana real** (o criador grava a própria performance em PT-BR e depois troca a voz com Voice Changer).

### Gaps
- Nenhum teste independente controlado de "close dramático" (com choro, sussurro, grito) comparando Sync 3, Kling 4.0, Hedra, Act-Two, OmniHuman, HeyGen Avatar 6, InfiniteTalk.
- Não confirmei versão mais nova da Hedra (Character-3 é a citada), nem "OmniHuman 2.0" (citado pela fal, não listado na ElevenLabs).
- Sem dados de desempenho de lip-sync especificamente em fonemas do português (nasais, "ão", "lh").
- Preços por segundo atuais de cada modelo não verificados (só OmniHuman US$ 0,16/s via fal, de fonte concorrente).

---

## 4. Que estruturas de prompt verbatim funcionam para trilhas de filme no Suno/Udio/Eleven Music e para SFX?

### Takeaway
Música: fórmula **gênero/subgênero → mood/energia → instrumentos-chave → andamento/BPM → produção**, com "instrumental/no vocals" explícito; no Suno a estrutura vai em colchetes no campo Lyrics e o estilo no campo Style (≤1.000 caracteres); no Eleven Music descreve-se o som em 1–3 frases (ou composition plan por blocos com durações). SFX: uma frase curta e concreta — fonte do som + textura/transiente + espaço — um som por geração, montando camadas no editor. Udio está efetivamente fora do fluxo de produção (downloads desativados desde 29/10/2025).

### Cited Findings
**Eleven Music (v2.5 é o modelo padrão atual)**
- [VERBATIM-PRIMÁRIO] "Music prompts should describe how the music sounds, not visual or narrative details. Aim for 1–3 sentences." Cobrir no mínimo: "**Genre / sub-genre**… **Mood and energy**… **Key instruments**… **Tempo / rhythm cues**… **Production style**". — guia do modelo via conector MCP ElevenLabs; doc pública equivalente: [ElevenLabs music best practices](https://elevenlabs.io/docs/overview/capabilities/music/best-practices)
- [VERBATIM-PRIMÁRIO] Exemplos (mesma fonte):
  - `Dramatic orchestral score building from quiet strings to a powerful brass and percussion climax, cinematic and sweeping.`
  - `Relaxed lo-fi hip hop beat with warm vinyl crackle, mellow jazz piano chords, and a slow head-nodding drum pattern.`
  - `Upbeat funk track with slap bass, wah guitar, and a tight drum break, high-energy and danceable.`
- [VERBATIM-PRIMÁRIO] Regras: "Skip visual / narrative descriptions — describe the sound." / "Be specific about energy and tempo — "upbeat" alone is vague." / "For longer pieces, describe how the energy evolves across the duration."
- [VERBATIM-PRIMÁRIO] Parâmetros do nó Music: `duration_seconds` 3–600; `lyrics_type` = `auto` | `custom` | `instrumental`; `instrumental` booleano; modelos `eleven_music_v1`, `eleven_music_v2`, `eleven_music_v2_5` (padrão). Existe também "Video to Music" (`eleven_video_to_music_v1`): "Generate a music track matching the mood and pacing of a connected video." — conector MCP ElevenLabs (`creative_get_flow_node_types`)
- [VERBATIM-PRIMÁRIO] Exemplos da skill oficial: `"An epic orchestral piece building to a climax"`; `"A driving synthwave track with arpeggiated leads"`; descrição para video-to-music: `"Build suspense, then resolve with a warm cinematic finish."` — [elevenlabs/skills music/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/music/SKILL.md)
- Composition plan (skill oficial, parafraseado + estrutura): até 30 chunks, cada um 3.000–120.000 ms, total 3 s–10 min; chaves por chunk: `text` (rótulo de seção tipo `[Verse]`/`[Chorus]` + letra ou cues), `duration_ms`, `positive_styles` (ex.: `["pop", "upbeat", "female vocals", "acoustic guitar"]`), `negative_styles` (ex.: `["dark", "slow"]`), `context_adherence` (`low|medium|high`); pôr gênero/instrumentação em `positive_styles`, não em `text`; o primeiro chunk define o tom geral (6–7 estilos); prompts não podem citar artistas, bandas ou letras protegidas — [elevenlabs/skills music/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/music/SKILL.md)

**Suno (v6 desde 09/09/2026; guias de prompt disponíveis ainda são de v5/v5.5)**
- [RESUMO-DE-BUSCA] Suno v6 lançado globalmente em 09/09/2026, desenvolvido com Warner Music Group, BMG e Believe — [Music Business Worldwide](https://www.musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe/)
- [VERBATIM-COMUNIDADE, parcial] Exemplo cinematográfico — campo Style: `Cinematic epic orchestral trailer, massive choir swells, taiko drums,` … (segue com brass stabs, tensão crescente até clímax heroico, 120 BPM, mood dramático/heroico — trecho final não copiado literalmente); campo Lyrics: `[Instrumental, rising tension]`. Exemplo instrumental — Style: `Lo-fi hip hop instrumental with jazz samples, warm vinyl crackle, dusty boom bap drums, upright bass,` … (muted trumpet, 75 BPM, nostalgic study mood, no vocals); Lyrics: `[Instrumental]` — [Hao0321/ai-media-generator references/suno.md](https://raw.githubusercontent.com/Hao0321/ai-media-generator/0444a9392e094c47e8ee4300acb3a37f87c3c60a/references/suno.md)
- [COMUNIDADE] Fórmula de style (mesma fonte): (1) gênero + subgênero, (2) emoção/energia, (3) estilo vocal, (4) instrumentos-chave e produção, (5) ritmo/BPM; usar 4–8 tags; limitar a 3–4 instrumentos; palavras mais importantes nos primeiros 20–30 caracteres; sempre fechar com `[Outro]` e `[End]` para evitar corte abrupto/loop; **não citar compositores/artistas reais** (descrever o som) — [suno.md (GitHub)](https://raw.githubusercontent.com/Hao0321/ai-media-generator/0444a9392e094c47e8ee4300acb3a37f87c3c60a/references/suno.md)
- [VERBATIM-COMUNIDADE] Meta tags de estrutura: `[Intro]`, `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Post-Chorus]`, `[Bridge]`, `[Breakdown]`, `[Drop]`, `[Solo]`, `[Interlude]`, `[Outro]`, `[End]`; `[Guitar Solo]`, `[Synth Solo]`; vocais: `[Male Vocal]`, `[Female Vocal]`, `[Whisper]`, `[Shout]`, `[Falsetto]`, `[Spoken]`, `[Harmony]`, `[Ad-libs]`, `[Backing Vocals]`, `[Instrumental]`, `[Beat Drop]` — mesma fonte.
- [COMUNIDADE, atualizado jun/2026, cobre v5.5] Suno Field Guide: tags separadas por vírgula, ordem de prioridade gênero → mood → instrumento principal → estilo vocal → produção → atmosfera; o primeiro gênero pesa mais; 3–5 tags (simples) ou 8–15 (controle fino), máx. ~20; para instrumentais: `[Intro]` (só abertura), `[Interlude]` ("[Melodic Interlude]" é a variante mais confiável), `[Break]`, `[Solo]`, `[Instrumental Bridge]`, `[Build]` (uma vez por faixa), `[Outro]` (exatamente uma vez); exemplo de linha de style coral: "Operatic grandeur, shifting from a fragile lone soprano to a booming relentless mass choir."; sliders: Weirdness 0–100% (padrão 50%), Style Influence (tags vagas 70–90%, específicas 40–60%); negativos: campo Exclude (Custom Mode → Advanced Options) ou `no X` no fim do style, máx. 2–3 exclusões; Suno não inventa "enchimento" instrumental de forma confiável — usar Extend para alongar — [mttkllr/suno-field-guide](https://github.com/mttkllr/suno-field-guide)
- [RESUMO-DE-BUSCA] Style aceita até ~1.000 caracteres (v5/v5.5); "No vocals, instrumental only" no fim de todo style onde não se quer canto; v5.5 (26/03/2026) adicionou Voices, Custom Models e My Taste — [blakecrosley.com Suno guide](https://www.blakecrosley.com/guides/suno); [roo.beehiiv.com](https://roo.beehiiv.com/p/suno-ai-prompts-that-actually-work-in-v5-5-2026)

**Udio**
- [RESUMO-DE-BUSCA] Downloads de áudio, vídeo e stems desativados em todos os planos desde 29/10/2025 (acordo com a UMG); em out/2026 não haviam sido restaurados; serviço licenciado relançado/planejado como "walled garden" (streaming dentro da plataforma, sem exportação), com watermark inaudível e fingerprinting — [loop.fans, "What Happened to Udio?"](https://music.loop.fans/ai/what-happened-to-udio); [undetectr, Udio review 2026](https://undetectr.com/blog/udio-review-2026)

**SFX (ElevenLabs Sound Effects v3 é o padrão atual; `eleven_text_to_sound_v3`)**
- [VERBATIM-PRIMÁRIO] "SFX prompts should be short and punchy — usually one sentence, often a fragment. The model rewards specificity about *what the sound is* rather than embellishment." Bons prompts: "Name the sound concretely. / Add the texture, pitch, or transient ("crisp," "deep," "metallic," "soft thud"). / Name the space if relevant ("in a large hall," "close-mic," "distant")." — guia do modelo via conector MCP ElevenLabs; doc pública equivalente: [ElevenLabs sound effects docs](https://elevenlabs.io/docs/overview/capabilities/sound-effects)
- [VERBATIM-PRIMÁRIO] Exemplos (mesma fonte):
  - `Heavy wooden door slamming shut, deep resonant thud, faint frame rattle`
  - `Hydraulic sci-fi door sliding open with a pressurized hiss`
  - `Glass shattering on concrete, sharp bright transient`
  - `Crackling campfire, close-mic, occasional pop`
- [VERBATIM-PRIMÁRIO] Regras: "**Avoid visual or cinematic words** — they don't translate to audio." / "**One clear sound per generation.** For layered sound design, give each layer its own node; several sounds in one prompt blur together." / "**Keep generations short.** The default duration is usually right; longer clips often loop or drift."
- [VERBATIM-PRIMÁRIO] Exemplos da skill oficial: `"Thunder rumbling in the distance with light rain"`, `"Gentle forest ambiance with birds chirping"`, `"Footsteps on gravel with distant traffic"`, `"Cinematic braam, horror"`, `"Eerie wind howling through an abandoned building"`, `"Heavy rain on a tin roof"` (vs. o vago "Rain") — [elevenlabs/skills sound-effects/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/sound-effects/SKILL.md)
- [VERBATIM-PRIMÁRIO] Parâmetros: `duration_seconds` 0,5–30 (null = automático); `prompt_influence` 0–1, padrão 0,3 ("higher values follow the prompt more closely"); `loop` booleano ("seamlessly looping sound"); usar `eleven_text_to_sound_v3` "for better handling of multi-part prompts, music, and vocals" — [elevenlabs/skills sound-effects/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/sound-effects/SKILL.md)
- [RESUMO-DE-BUSCA, comunidade] Estrutura: fonte → textura → espaço → envelope de tempo (impacto súbito, build lento, cauda longa, loop contínuo); influence alto para sons literais, baixo para sons criativos; ambiência em loop de ~20 s e repetir no editor — [grainzilla](https://grainzilla.com/how-to-use-elevenlabs-sfx-v3-for-foley-ambience-and-loops-prompts-settings-and-api-calls-from-the-docs-for-your-edit/); [arcade.studio](https://arcade.studio/guides/elevenlabs-sound-effects-ai-sfx-guide)

### Inferences
- Há uma pequena tensão entre as duas fontes primárias de SFX: o guia MCP diz "evite palavras cinematográficas" e a skill oficial dá `"Cinematic braam, horror"`. Leitura razoável: nomes de **tipos de som de trailer** (braam, riser, whoosh, stinger, impact) funcionam; adjetivos visuais ("épico plano aberto") não.
- **Modelos derivados (meus, NÃO TESTADOS) aplicando as fórmulas acima a novela/microdrama:**
  - Tema de abertura (Suno, Style): `Brazilian telenovela theme, romantic MPB pop ballad, emotional female vocals in Brazilian Portuguese, nylon guitar, piano, warm strings, 84 BPM, bittersweet and hopeful` + Lyrics com `[Intro]`, `[Verse 1]`, `[Chorus]`, `[Outro]`, `[End]`.
  - Cue de tensão (Eleven Music, instrumental, 30–45 s): `Slow suspense underscore with low sustained strings, soft pulsing synth bass and sparse piano notes, tense and restrained, gradually building, no percussion until a final swell.`
  - Stinger de cliffhanger (SFX ou Music, 3–5 s): `Short dramatic orchestral sting, sudden low brass and string hit with a long dark reverb tail`
  - Ambiências PT-BR: `Busy open-air street market ambience, overlapping distant voices, close-mic footsteps` (loop=true, ~20 s); `Night crickets and distant dogs barking on a farm, wide and quiet` (loop=true).
- Para microdrama, stingers e risers curtos tendem a sair melhor no gerador de SFX (≤30 s, controle de duração) do que no Suno, que "não gera enchimento instrumental de forma confiável" e pensa em canções.
- Como os guias de prompt do Suno encontrados são de v5.5, tratar as tags como válidas mas re-testar no v6.

### Gaps
- Nenhum guia de prompt específico do **Suno v6** encontrado; help.suno.com não pôde ser aberto.
- Lyria (Google): não pesquisado com sucesso — sem achados sobre Lyria 3/RealTime, prompts ou termos comerciais.
- Docs oficiais do Eleven Music (best practices com BPM/tonalidade/"instrumental only", timing por seção) não puderam ser abertos; só o guia resumido do conector e a skill.
- Nenhum prompt verbatim testado para "tema de novela brasileira" (sertanejo, MPB, piseiro) em fonte citável.

---

## 5. Que passos de pós-produção deixam o material de IA coeso e profissional, e quais os custos típicos por minuto finalizado?

### Takeaway
A ordem mais citada é: montar → **igualar os planos dentro de cada cena (Shot Match / correção de dominantes por modelo) → look criativo → textura (leve blur + grão) por último**, com upscale (Topaz/Starlight) como etapa de limpeza e entrega em 1080×1920 H.264. Custos reportados variam enormemente: de ~¥200–300/min (contratos chineses em volume) a ~US$ 500–670/min (caso documentado por fornecedor ocidental), contra US$ 150–300 mil por temporada tradicional.

### Cited Findings
**Cor e coesão**
- [RESUMO-DE-BUSCA] A deriva de cor entre clipes vem de cada geração ser renderizada de forma independente — muda entre lotes mesmo com prompts idênticos — [invideo FAQ](https://invideo.io/faq/how-do-you-color-grade-ai-generated-video-clips-to-look/)
- [RESUMO-DE-BUSCA] No DaVinci Resolve: gradear um plano de referência e aplicar **Shot Match** nos demais (página Color; disponível na versão gratuita segundo o guia); Shot Match compara exposição, temperatura, tint, contraste e saturação; alternativa para sequência inteira: Colourlab AI — [HackerNoon, "How to Color-Match AI Video Clips When Every Model Grades Differently"](https://hackernoon.com/how-to-color-match-ai-video-clips-when-every-model-grades-differently); [passionfuelsambition](https://www.passionfuelsambition.com/ai-color-grading-pipeline-davinci-resolve/); [nerdfx](https://nerdfx.ai/blog/ai-color-grading-post-production)
- [RESUMO-DE-BUSCA] Ordem: igualar planos dentro de cada cena e tratar dominantes específicas de cada modelo **antes** do look criativo; adicionar grão **só depois** que os planos casarem — [ciaro.pro, DaVinci Resolve AI film workflow](https://ciaro.pro/blog/davinci-resolve-editing-software-ai-film-workflow)
- [RESUMO-DE-BUSCA] Leve blur para tirar a textura "plástica"/super-nítida da IA, depois grão, após o grade; grão em 2–3% de intensidade com o filtro Film Grain do Resolve, ou overlay de grão a 20–40% de opacidade — [invideo FAQ](https://invideo.io/faq/does-adding-film-grain-and-blur-to-ai-generated-video/) (fornecedor; "pipelines documentados" não nomeados — anedótico). Conflito leve de ordem com o guia ciaro (que não menciona blur).

**Upscale**
- [RESUMO-DE-BUSCA] Topaz: "Topaz is where you bring footage back to life: restoring, denoising, upscaling, and sharpening before a single edit is made, and Resolve is where you cut, grade, mix, and deliver"; Topaz roda como plugin OpenFX dentro do DaVinci Resolve Studio (beta) — [Topaz Labs vs DaVinci Resolve](https://www.topazlabs.com/learn/topaz-labs-vs-davinci-resolve)
- [RESUMO-DE-BUSCA] Project Starlight: modelo de difusão que faz upscale, enhance, denoise, de-alias e sharpen; o Starlight mais novo é o primeiro oferecido como modelo local no desktop — [Topaz docs, Starlight](https://docs.topazlabs.com/topaz-video/project-starlight-series/starlight)
- [RESUMO-DE-BUSCA] Para defeitos generativos, Topaz é apontado como upscaler mais forte; o Super Scale do Resolve tende a "passar adiante" os defeitos; grão suaviza as bordas digitais que a saída limpa do Starlight acentua — [invideo FAQ](https://invideo.io/faq/topaz-video-ai-vs-davinci-resolve-super-scale-which-is/); [invideo FAQ Starlight](https://invideo.io/faq/what-is-topaz-starlight-25-and-why-is-it-used-for-ai/)
- [VERBATIM-PRIMÁRIO] "Topaz Video Upscale" (`topaz-video-upscale-v2`) também está disponível como modelo dentro da ElevenLabs — conector MCP ElevenLabs (`creative_get_flow_node_types`); [elevenlabs.io/video](https://elevenlabs.io/video)

**Mix e montagem**
- [VERBATIM-PRIMÁRIO] Nó Composition da ElevenLabs: "A composition you add levels each generated audio clip for its role and ducks music under speech." Faixas separadas para TTS, música e SFX com volume independente — conector MCP ElevenLabs (`creative_get_flow_node_types`)
- [RESUMO-DE-BUSCA] Manter o diálogo claramente acima da música — [pexo.ai, How to make a micro drama](https://pexo.ai/tutorial/how-to-make-a-micro-drama)

**Entrega vertical 9:16**
- [RESUMO-DE-BUSCA] Padrão de trabalho: **1080×1920, H.264 MP4**; bitrate alvo 6–10 Mbps (uma fonte) ou 8–12 Mbps (outra); 24–30 fps para drama, 60 fps para ação; ReelShort e DramaBox listados como aceitando H.264 MP4 1080×1920 ou 720×1280; confirmar spec atual de cada plataforma — [Morphic, Where to distribute a microdrama](https://morphic.com/resources/guides/filmmakers/where-to-distribute-a-microdrama); [Hillary Marek, 2026 Vertical Video ecosystem](https://hillarymarek.substack.com/p/the-2026-vertical-video-and-micro); [plotparty.ai](https://plotparty.ai/tools/ai-vertical-drama-maker)
- [RESUMO-DE-BUSCA] Construir o canvas em 9:16 desde o início; manter o diálogo/ação no terço central e livre do quarto inferior (onde ficam legendas e UI da plataforma) — [powerful.live](https://powerful.live/microdramas-vertical-series-designing-episodic-shorts-for-mo)

**Custos reportados**
- [RESUMO-DE-BUSCA] Caixin: produtoras contratadas na China derrubaram preços de ¥800–1.000/min para ¥200/min — [Caixin Global, 17/03/2026](https://www.caixinglobal.com/2026-03-17/chinas-short-drama-makers-rush-to-ride-ai-boom-as-production-costs-plunge-102423944.html); contexto: [Caixin cover story, 01/06/2026](https://www.caixinglobal.com/2026-06-01/cover-story-how-ai-took-over-chinas-micro-drama-industry-in-90-days-102449814.html)
- [RESUMO-DE-BUSCA] Post de out/2026 (citando DataEye e TMTPost): custo do minuto finalizado **subiu** de ~¥100 para ¥200–300 — conflita com a tendência de queda das outras fontes — [yage.ai, 13/10/2026](https://yage.ai/share/ai-micro-drama-cost-revisited-en-20261013.md)
- [RESUMO-DE-BUSCA] invideo (fornecedor): série de 10 episódios feita por 3 pessoas em 3 dias a ~US$ 1.000/episódio → ~US$ 500–670/min para episódios de 1,5–2 min; temporada tradicional de microdrama: US$ 150.000–300.000 — [invideo, AI micro drama cost](https://invideo.io/blog/ai-micro-drama-cost/)
- [RESUMO-DE-BUSCA] TheWrap: US$ 20.000 por hora de conteúdo em contexto de microdrama com IA (~US$ 333/min) — [TheWrap](https://www.thewrap.com/media-platforms/tv/ai-generated-microdramas-could-be-the-future-of-mobile-entertainment/)
- [RESUMO-DE-BUSCA] Alegações de economia: curta com IA em <5 dias a ~10% do custo live-action; outra fonte fala em corte de 80–90% na América do Norte; Lume Studio estima economia bem menor (US$ 3.000–18.000) — [Macau Business](https://macaubusiness.com/chinas-ai-short-drama-boom-cheaper-production-bigger-audiences-harder-challenges/); [MIT Technology Review, 15/05/2026](https://www.technologyreview.com/2026/05/15/1137326/chinese-short-dramas-ai/amp/); [MediaPost](https://www.mediapost.com/publications/article/419582/)

### Inferences
- **Pipeline de finalização sugerido (síntese):** (1) seleção e montagem (CapCut/Premiere/Resolve) em timeline 1080×1920, 24 fps; (2) lip-sync nos closes; (3) upscale/limpeza (Topaz/Starlight) **depois** do lip-sync e antes do grade; (4) Shot Match por cena + correção de dominante por modelo; (5) look criativo (LUT/grade único da série); (6) leve blur + grão 2–3% unificando todos os modelos; (7) mix: diálogo > SFX > música com ducking, ambiências em loop contínuo por cena para "colar" cortes; (8) legendas com safe area (fora do quarto inferior); (9) export H.264 8–12 Mbps.
- O grão e a ambiência contínua funcionam como "cola": escondem diferenças de textura/nitidez e de ruído de fundo entre clipes de modelos diferentes.
- A diferença de 10–20× entre os custos chineses (~US$ 28–42/min a ¥200–300) e os ocidentais (US$ 333–670/min) indica que os números ocidentais embutem mão de obra/roteiro/margem, e os chineses refletem preço de fábrica em volume; nenhum dos dois detalha quanto é voz/música/pós.
- A conversão ¥→US$ acima é estimativa minha (câmbio aproximado), não vem das fontes.

### Gaps
- **Interpolação de quadros** (Topaz Apollo/Chronos, RIFE, conversão para 24 fps): nenhuma orientação específica encontrada.
- **CapCut** (legendas automáticas em PT-BR, templates 9:16) e **Premiere**: nada específico e citável encontrado nesta sessão.
- Nenhuma quebra de custo por etapa (vídeo vs voz vs música vs pós) nem custos de estúdios brasileiros.
- Versão atual do Topaz Starlight (uma fonte cita "Starlight 2.5") e preços/créditos não verificados.
- Especificações oficiais atuais de ReelShort/DramaBox/Kwai/TikTok não confirmadas em fonte primária.

---

## 6. Quais termos de licenciamento/uso comercial importam (propriedade da música, consentimento para clonagem de voz)?

### Takeaway
Música: no Suno, uso comercial exige plano pago (Pro/Premier) **e**, pelos termos pós-v6, um **download permitido** dentro de cotas mensais; faixas do plano gratuito são não-comerciais para sempre; Udio não permite exportar. A ElevenLabs se posiciona como opção "liberada" mas o plano precisa bater com o tipo de uso. Voz: Professional Voice Clone só da **própria** voz verificada; Instant clone exige consentimento explícito; no Brasil não há lei de IA em vigor (PL 2338/2023 parado na Câmara) e a voz é protegida pelos direitos de personalidade do Código Civil — contrato com autorização específica é a prática recomendada.

### Cited Findings
**Suno**
- [RESUMO-DE-BUSCA] Suno comprometeu-se com watermarking e fingerprinting de áudio no lançamento do v6 — [Music Business Worldwide](https://www.musicbusinessworldwide.com/suno-v6-ai-music-models-launch-in-partnership-with-wmg-bmg-and-believe/); [MBW, "5 things to know about Suno's BMG licensing deal, download caps, watermarks"](https://musicbusinessworldwide.com/5-things-to-know-about-sunos-bmg-licensing-deal-download-caps-watermarks-and-more)
- [RESUMO-DE-BUSCA] Cotas de download (em vigor desde 03/09/2026): Free = 7 downloads vitalícios, sem direitos comerciais; Pro = 20/mês; Premier = 60/mês; Studio = ilimitado — [Mubert, Suno download limits after v6](https://mubert.com/blog/suno-download-caps); [aitooldaily](https://aitooldaily.net/suno-ai-music-review/)
- [RESUMO-DE-BUSCA] Novos termos permitiriam uso comercial apenas quando "you have obtained a permitted download of that Output"; ripar áudio do player não dá direitos mesmo em plano pago; faixas do tier Free são não-comerciais para sempre, mesmo após upgrade; exports anteriores a 3 de setembro seriam permanentes — [undetectr, Suno commercial rights deadline](https://undetectr.com/blog/suno-commercial-rights-deadline) (blog; conferir nos termos oficiais)
- [RESUMO-DE-BUSCA] Mudança de linguagem: antes assinantes pagos "possuíam" as músicas; agora a Suno retém autoria e concede licença comercial perpétua (após acordo com a Warner); remixes feitos com recursos de remix são restritos a uso pessoal não-comercial mesmo em planos pagos; a cláusula de cessão nomeia apenas Pro e Premier — [Music in Africa](https://www.musicinafrica.net/magazine/suno-adjusts-ai-music-ownership-terms-after-warner-music-partnership); [terms.law, Suno AI music rights](https://terms.law/ai-output-rights/suno/)
- [RESUMO-DE-BUSCA] "Suno makes no representation or warranty to you that any copyright will vest in any Output"; lei dos EUA exige autoria humana, faixa puramente gerada por IA não é registrável; UMG e Sony seguem como autoras contra a Suno — [terms.law](https://terms.law/ai-output-rights/suno/); [opus.pro, AI music news April 2026](https://www.opus.pro/blog/ai-music-news-april-2026)

**Udio / ElevenLabs Music**
- [RESUMO-DE-BUSCA] Udio: acordo com a UMG encerrou a propriedade do usuário e a exportação; acordos com UMG, WMG, Merlin e Kobalt; há guia dizendo que planos pagos dão uso comercial sem atribuição — incerto, dado o bloqueio de downloads — [loop.fans](https://music.loop.fans/ai/what-happened-to-udio); [Dubspot, AI music licensing explained 2026](https://blog.dubspot.com/ai-music-licensing-explained-2026)
- [RESUMO-DE-BUSCA] ElevenLabs treina o Music com parceiros licenciados e libera faixas para uso comercial, mas exige casar o plano com o caso de uso (ex.: usar música de um plano Pro em podcast patrocinado violaria os termos) — [licenseorg.com](https://licenseorg.com/blog/ai-music-licensing-suno-elevenlabs)
- Prompts do Eleven Music não podem referenciar artistas, bandas ou letras protegidas — [elevenlabs/skills music/SKILL.md](https://raw.githubusercontent.com/elevenlabs/skills/main/music/SKILL.md)

**Clonagem de voz**
- [RESUMO-DE-BUSCA] ElevenLabs help: "You can only create a Professional Voice Clone of your own voice. Even with their consent, you cannot clone someone else's voice." O dono da voz cria e verifica o próprio PVC na conta dele e compartilha por link privado — [ElevenLabs help center](https://help.elevenlabs.io/hc/en-us/articles/36842751624209-Can-I-create-a-Professional-Voice-Clone-of-someone-else-s-voice)
- [RESUMO-DE-BUSCA] Instant Voice Cloning exige confirmar que se tem direitos e consentimento; a Prohibited Use Policy proíbe clonar voz de pessoa viva sem "explicit and informed consent or other valid authorization" — [ElevenLabs docs, Voice Cloning](https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning); [Stanford AI Learning Hub, Voices, Consent, and Likeness](https://ailearninghub.law.stanford.edu/elevenlabs-voice-and-audio/voices-and-consent/)
- [RESUMO-DE-BUSCA, blog secundário] A verificação do IVC é um checkbox + confirmação escrita, não um registro verificado do dono da voz — [margabagus.com](https://margabagus.com/elevenlabs-voice-consent-policy/)

**Brasil**
- [RESUMO-DE-BUSCA] PL 2338/2023 (Marco Legal da IA): aprovado no Senado em dez/2024; segue em comissão especial na Câmara sem votação final (tramitação mais recente vista: set/2026); nenhum artigo em vigor — [alexandrecaramaschi.com](https://alexandrecaramaschi.com/artigos/pl-2338-nao-e-lei-conar-ja-e-mapa-regulatorio-para-quem-publica-com-ia-no-brasil-2026); [tyna.com.br](https://tyna.com.br/pl-2338/); [mabex.online](https://mabex.online/marco-legal-ia-pl-2338/)
- [RESUMO-DE-BUSCA] Uso de voz e imagem por IA apoia-se nos direitos de personalidade do Código Civil: exige consentimento prévio, sob pena de ações e indenização — [IA na Cultura (Beth Ponte), "Quem é o dono da voz?"](https://ianacultura.substack.com/p/quem-e-o-dono-da-voz); [cria.digital](https://www.cria.digital/blog/marco-legal-da-ia-pl-2338)
- [RESUMO-DE-BUSCA] Guia setorial para dubladores: clonagem de voz por IA exige **autorização específica**; recomenda cláusulas separadas para réplica digital, prazo e finalidade definidos e proibição de uso ofensivo ou político — [ndgames.com.br](https://www.ndgames.com.br/noticias/clonagem-de-voz-por-ia-lei-dubladores/)
- [RESUMO-DE-BUSCA] Direito autoral é o grande impasse da regulação de IA no Brasil — [Agência Pública, nov/2025](https://apublica.org/2025/11/direito-autoral-e-a-grande-briga-na-regulacao-da-inteligencia-artificial/)

### Inferences
- Caminho de menor risco para uma novela/microdrama comercial: **vozes criadas por Voice Design** (sintéticas, sem pessoa real) ou voz de ator contratado com termo de autorização específico (finalidade, prazo, território, réplica digital); nunca clonar voz de famoso/dublador sem contrato.
- Para música: guardar comprovante do plano ativo e do download oficial de cada faixa na data de geração; não usar faixas geradas no Free; evitar o recurso de remix do Suno em obra comercial; não citar artistas nos prompts.
- Dado que a Suno pode marcar/identificar faixas (watermark/fingerprint), tentar "limpar" a origem é arriscado e contraria os termos reportados.
- Como direitos autorais sobre output puramente gerado por IA são incertos, a proteção da obra deve se apoiar em roteiro, montagem e contribuições humanas documentadas (inferência a partir da ressalva dos termos da Suno).

### Gaps
- Termos oficiais (Suno, Udio, ElevenLabs) **não foram lidos diretamente**; tudo vem de imprensa especializada e blogs — conferir antes de publicar.
- Tabela exata de quais planos ElevenLabs permitem qual uso comercial (música, SFX, TTS em obra distribuída/monetizada) não obtida.
- Sem achados sobre termos de Lyria/Google, MiniMax, Fish Audio, Hedra, Sync, HeyGen para uso comercial.
- Status do PL 2338 depois de set/2026 e eventuais projetos específicos sobre dublagem/voz no Brasil não confirmados em fonte oficial (Câmara).
