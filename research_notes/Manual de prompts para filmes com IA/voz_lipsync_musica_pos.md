# Voz, lip-sync, música, SFX e pós-produção para filmes / novelas / microdramas com IA (estado em dezembro de 2026)

> **Notas de método (2ª passada, 2026-12-04):**
> - **Rótulos:** **[LIDO-OFICIAL]** = li a página oficial diretamente nesta sessão e o texto entre aspas/blocos de código é cópia literal. **[LIDO-COMUNIDADE]** = li diretamente uma fonte não oficial (blog de criador, fornecedor concorrente, newsletter). **[RESUMO-DE-BUSCA]** = veio só de resumo do buscador na 1ª passada; **página não aberta**, tratar como direcional. **[RASCUNHO MEU – NÃO TESTADO]** = texto escrito por mim, nunca gerado/ouvido.
> - Na 2ª passada abri diretamente: docs ElevenLabs (v4, best practices, Voice Design, SFX, Music, Text to Dialogue, Voice Changer, Voice Cloning, Use Policy, Music Terms), docs sync.so, Termos e Help da Suno, Kling (blog oficial), HeyGen/Runway/MiniMax/Fish/Cartesia/OpenAI/Google Lyria/Topaz docs, e várias fontes de comunidade.
> - **Não consegui:** Reddit (devolve 403 a acesso automatizado; não contornei); o orçamento de WebSearch da sessão esgotou no meio da 2ª passada e **não** usei buscadores por outra via, então só abri URLs que já conhecia. Por isso seguem em aberto: testes publicados de sotaque PT-BR, fórmulas de comunidade específicas do Suno v6 para trilha, teste controlado de lip-sync em close dramático, CapCut/Premiere.
> - Nada foi gerado e nenhum crédito foi gasto. O conector MCP da ElevenLabs foi usado só para ler guias/listas de modelos.
> - **Versões atuais confirmadas em páginas oficiais:** Eleven v4 / v4 Turbo (v3 = geração anterior), SFX v3 (`eleven_text_to_sound_v2` será removido em 01/03/2027), Music v2.5 (`music_v1` removido em 31/01/2027), sync-3 ("Default model for all users", doc atualizada em 20/11/2026), Suno v6 (termos com cláusula de download), Lyria 3.5, MiniMax speech-2.8-hd, Fish Audio S3 Pro e Drama 3, Cartesia Sonic 3.6, HeyGen Avatar 6.

---

## 1. Como manter a voz de cada personagem idêntica em dezenas de clipes e episódios? Qual o melhor fluxo (áudio nativo + voice changer, ou vídeo mudo + TTS + lip-sync)?

### Takeaway
Travar **uma fonte de voz + uma configuração salva por personagem** e reutilizá-la em todas as falas; o áudio nativo do modelo de vídeo serve de rascunho ou de "performance-guia" e é substituído por TTS + lip-sync, ou convertido com Voice Changer quando se quer manter timing e emoção. Para PT-BR o áudio nativo do Kling não serve como final: o blog oficial da Kling lista só chinês, inglês, japonês, coreano e espanhol para diálogo nativo.

### Cited Findings
**Fluxo de voz travada (relato de criador, lido)**
- [LIDO-COMUNIDADE] "The fix for an AI voice that drifts between clips is to stop generating a new voice per clip and instead lock one reference source, one stability setting, and one saved configuration, then reuse that exact setup for every line the character speaks." — [HackerNoon, Frank Houbre](https://hackernoon.com/how-to-keep-an-ai-voice-consistent-across-every-video-clip)
- [LIDO-COMUNIDADE] Regras do mesmo autor (série "Lost Garden"): "Lock one reference source and never swap it mid-project"; "Save the exact configuration instead of rebuilding it by hand each time. Stability, pace, and any tags layered in need to be recallable"; "Never share one voice model across two characters"; "Feed the model context, not just text"; "Batch by character, not by scene. Generating every line for one character in one sitting, on the same locked settings, catches drift while it's happening". Trocar de provedor/modelo/voice ID entre cenas = "a different voice pretending to be the same character". — [HackerNoon](https://hackernoon.com/how-to-keep-an-ai-voice-consistent-across-every-video-clip)
- [LIDO-COMUNIDADE] Sobre estabilidade (o autor atribui à doc da ElevenLabs três posições — é a nomenclatura da era v3; **não aparece** nas páginas atuais do v4 que li): "Creative trades faithfulness for expressiveness… Natural sits closest to the original reference recording… Robust locks hardest to the reference and barely reacts to directional prompts." E: "a low-stability, high-expressiveness setting sounds more alive in isolation and drifts fastest across a batch of clips". Tags permitem empurrar uma voz estável para um pico emocional em uma fala "instead of loosening the stability setting for the whole scene". — [HackerNoon](https://hackernoon.com/how-to-keep-an-ai-voice-consistent-across-every-video-clip)
- [RESUMO-DE-BUSCA] "Built-in video-model voices win on speed and native lip-sync, so use them for drafts, then redub final cuts with your locked ElevenLabs profiles before render." — [invideo FAQ](https://invideo.io/faq/elevenlabs-vs-built-in-ai-video-voices-which-is-better/) (não aberto)

**Controles oficiais do Eleven v4 que afetam consistência**
- [LIDO-OFICIAL] "Both variants use two voice settings: Stability and Similarity. Stability controls how consistent the delivery stays across generations. Lower values allow more expressive, varied delivery; higher values keep the performance closer to a fixed baseline. Similarity controls how closely the output adheres to the reference voice." — [ElevenLabs docs, Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] Com PVC + v4 há um slider extra **Clone Strength**: "At lower values, the voice is smoothed slightly and the delivery gains more performance flexibility… Higher values can be especially useful for voices with distinctive traits or unique accents. For most voices, start at 0%." — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] "Style and Speed sliders are not available in Eleven v4, and SSML is not supported." — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] **Correção da 1ª passada** (eu havia escrito que IVCs e PVCs antigos "precisam ser retreinados"): IVC não tem etapa de treino ("Upload a short sample, generally one to two minutes, and within seconds you have a voice"); para PVC já existente: "open My Voices, find the voice in the list, and hover over it… Click the plus button next to Eleven v4 to start fine-tuning." — [Eleven v4, FAQ](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] "Eleven v4 may sound substantially different from Eleven v3… we recommend comparing both versions with your own content". E: "Eleven v4 is under active, continuous development… its behavior may shift over time… We recommend periodically re-testing your use case". — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] **Vozes de Voice Design no v4:** "Voice Design voices work with Eleven v4, but they may not be as performative or sound as good as with earlier models." — [Eleven v4, FAQ](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4). E no v3: "Professional Voice Clones (PVCs) are not fully optimized for Eleven v3… PVCs are supported in v4". — [ElevenLabs best practices](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices)
- [LIDO-OFICIAL] Sotaque: "When the language you're generating matches the language of your reference voice, the original accent is preserved exactly as before." Em idioma diferente, o v4 gera fala fluente no idioma-alvo em vez de carregar o sotaque. — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL] Amostra de clone: "we recommend sticking to a single speaking style in your training audio"; IVC: "Approximately 1-2 minutes of clear audio without any reverb, artifacts, or background noise"; "Avoid recording more than 3 minutes"; "The AI will attempt to mimic everything it hears in the audio. This includes the speed of the person talking, the inflections, the accent, tonality, breathing pattern". — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4); [Instant Voice Cloning](https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning/instant-voice-cloning)
- [LIDO-OFICIAL] Text to Dialogue: "Several generations might be required to achieve the desired results… consider generating several generations and allowing the user to select the best one." — [Text to Dialogue](https://elevenlabs.io/docs/overview/capabilities/text-to-dialogue)
- [LIDO-OFICIAL] Skill oficial: `previous_text`/`next_text` (request stitching) reduz estalos e mudanças de tom entre requisições; exemplos usam `stability=0.5`, `similarity_boost=0.75`. — [elevenlabs/skills text-to-speech](https://raw.githubusercontent.com/elevenlabs/skills/main/text-to-speech/SKILL.md)

**Voice Changer (speech-to-speech)**
- [LIDO-OFICIAL] "transform any source audio (recorded or uploaded) into a different, fully cloned voice without losing the performance nuances of the original. It's capable of capturing whispers, laughs, cries, accents, and subtle emotional cues". Usos listados: "Create consistent character voices across multiple languages and recording sessions". Limites: "Maximum segment length: 5 minutes"; "Billing: 1,000 characters per minute of processed audio"; `remove_background_noise=true`; "`eleven_multilingual_sts_v2` often outperforms `eleven_english_sts_v2` even for English content"; idiomas incluem "Portuguese (Brazil, Portugal)"; "Any cloned or designed voice in your library can be used as the output voice". — [ElevenLabs Voice Changer](https://elevenlabs.io/docs/overview/capabilities/voice-changer)
- [LIDO-COMUNIDADE] "An ElevenLabs voice changer video workflow has two separate jobs: transform a performance, then synchronize the new audio with picture… It does not automatically finish your video mix, repair every lip mismatch". "A wide instructional shot tolerates more timing drift than a close dramatic line." "If the target is a recurring character, record the voice ID and approved settings so the next scene begins from the same baseline." Preparação: exportar só o trecho de diálogo, com sobras antes/depois para crossfade; isolar o diálogo de música/efeitos/reverb porque "Voice conversion can reinterpret anything that reaches the speech track". — [seedance.tv tutorial](https://www.seedance.tv/blog/elevenlabs-voice-changer-video-tutorial)
- [LIDO-OFICIAL, via conector MCP] "Make Audio Effects the last step: place it after Voice Changer, Voice Isolator and Dubbing, never before them." — guia de nós do conector ElevenLabs (sem URL pública própria); efeitos de cena também existem na API de diálogo (`audio_effects`: telefone, café, salão) segundo [Text to Dialogue](https://elevenlabs.io/docs/overview/capabilities/text-to-dialogue)

**Áudio nativo dos modelos de vídeo**
- [LIDO-OFICIAL] Kling: "VIDEO 3.0 series supports native dialogue generation in Chinese, English, Japanese, Korean, and Spanish, including mixed-language dialogue, dialects, and accents." Dois fluxos: "use Lip Sync to add uploaded audio or Text-to-Speech to an existing character video, or use Native Audio in the VIDEO 3.0 series". — [Kling blog, best lip sync video AI](https://kling.ai/blog/best-lip-sync-video-ai). **Confirma** a ausência de português que na 1ª passada vinha de um blog só.
- [LIDO-OFICIAL] Kling voice binding: "When creating a character element, you can upload a voice recording of 5 to 30 seconds. The model extracts the unique tone, pitch, and emotion of the voice… The lip movements and facial expressions align perfectly with the audio in five different languages." Até 6 cortes por geração de 15 s. — [Kling blog, Subject Binding](https://kling.ai/blog/kling-3-subject-binding-character-consistency)
- [LIDO-COMUNIDADE] "Kling 3.0 Omni doesn't take an audio file. The voice is the model's own, generated from your text… it accepts no reference audio, and neither do Kling 4.0 and Kling 4.0 Omni." Um vídeo de referência "switches native audio off". (Afirmação de uma plataforma integradora; pode não valer no app da Kling.) — [renoise.ai](https://renoise.ai/blog/kling-3-omni-lip-sync-explained)
- [LIDO-COMUNIDADE] O que cada fornecedor documenta (checado pelo autor em 29/08/2026): Veo — "Dialogue: Use quotes for specific speech", exemplo oficial no formato `Man: (Hand on his hunting knife) "That's no ordinary bear."`; Sora 2 — guia se contradiz (bloco `<dialogue>` vs. rótulo `Dialogue:` com lista de falantes; "Pick the example"); Seedance 2.0/2.5 — diálogo entre `{}`, música entre parênteses, SFX entre `< >`, legendas entre `【】`, e "Seedance 2.5 supports integer-second timestamps" (`Shot 1 (0-3s):`); LTX — aspas + "Specify language and accent if needed"; Kling 3.0 — áudio **desligado por padrão** na API e sem sintaxe de diálogo documentada. Marcadores de um modelo colados em outro viram texto literal. — [prompt-architects](https://prompt-architects.com/blog/310-dialogue-and-lip-sync-in-ai-video)
- [LIDO-COMUNIDADE] Moldes do mesmo artigo: `"[LINE, 8-12 WORDS MAX]"`; `She says, in [LANGUAGE/ACCENT]: "[LINE]".`; `Voiceover, off-screen, [TONE]: "[LINE]"`; plano sem fala: `Lips closed and still.`; "A cut mid-sentence is where sync most often falls apart." — [prompt-architects](https://prompt-architects.com/blog/310-dialogue-and-lip-sync-in-ai-video)
- [LIDO-OFICIAL] Runway Act-Two na doc da ElevenLabs: "Transfers nuanced facial expressions, lip-sync, and synchronized audio directly from a source actor to any character" e "Ability to change the character's voice after generation while maintaining perfect alignment with the driving performance". (**Correção:** na 1ª passada atribuí isso por engano a "Veo 3.1 Lite".) — [ElevenLabs Image & Video](https://elevenlabs.io/docs/eleven-creative/playground/image-video)

### Inferences
- Árvore de decisão (síntese minha): close com fala em PT-BR → vídeo com boca em movimento + fala final por voice_id fixo + lip-sync dedicado (seção 3); áudio nativo com boa atuação mas voz errada → isolar diálogo → Voice Changer (até 5 min por trecho) → efeitos por último; plano aberto/off → só TTS; ator humano como guia → Act-Two + troca de voz.
- Consequência prática das duas frases oficiais sobre Voice Design/PVC: personagem criado por **Voice Design** deve ser testado em v3 **e** v4 antes de travar a série (a doc admite que pode render menos no v4); personagem baseado em **PVC** deve ir de v4. Trocar de modelo no meio da temporada muda a voz.
- Como o v4 "continua evoluindo", vale gerar em lote por personagem e guardar os arquivos aprovados; regenerar meses depois pode soar diferente.
- "Bíblia de voz" por personagem: voice_id, modelo, Stability/Similarity (e Clone Strength), tags habituais, frase de teste fixa.

### Gaps
- Nenhum teste independente comparando "nativo + Voice Changer" vs "mudo + TTS + lip-sync".
- Reddit (r/ElevenLabs, r/aivideo) não acessível; relatos de comunidade aqui vêm de blogs.
- Idiomas de diálogo nativo do Kling 4.0, Veo 3.1 e Seedance 2.5 em português: não confirmados em doc oficial (só o Kling 3.0 foi).
- O voice changer listado usa o modelo multilingual v2; não vi um STS baseado em v4.

---

## 2. Quais as tags/sintaxe exatas de emoção no ElevenLabs v3/v4 e outros? Como escrever prompts de Voice Design (vilão, mocinha, patriarca) em PT-BR?

### Takeaway
No v3/v4, direção = instruções em linguagem natural entre colchetes dentro do texto, mais pontuação e CAIXA ALTA; a doc atual mostra tanto tags curtas (`[whispers]`) quanto direções longas (`[Low, steady voice, restrained urgency]`). Voice Design tem molde oficial que começa por idioma **e variante regional**, usa "thick" para sotaque e Guidance Scale de 20–40% nos exemplos oficiais. Não achei prompts oficiais ou testados em português do Brasil.

### Cited Findings
**Audio tags — doc oficial atual ("Prompting Eleven v4", que também vale para v3)** — [ElevenLabs best practices](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices), tudo [LIDO-OFICIAL]:
- "Eleven v4 and Eleven v3 do not support SSML break tags. Use audio tags, punctuation (ellipses), and text structure to control pauses and pacing."
- Voz: `[laughs]`, `[laughs harder]`, `[starts laughing]`, `[wheezing]`, `[whispers]`, `[sighs]`, `[exhales]`, `[sarcastic]`, `[curious]`, `[excited]`, `[crying]`, `[snorts]`, `[mischievously]`. Exemplo: `[whispers] I never knew it could be this way, but I'm glad we're here.`
- Efeitos: `[gunshot]`, `[applause]`, `[clapping]`, `[explosion]`, `[swallows]`, `[gulps]`. Exemplo: `[applause] Thank you all for coming tonight! [gunshot] What was that?`
- Especiais: `[strong X accent]`, `[sings]`, `[woo]`, `[fart]`. Exemplo: `[strong French accent] "Zat's life, my friend — you can't control everysing."`
- Pontuação: "Ellipses (…) add pauses and weight / Capitalization increases emphasis". Exemplo: `"It was a VERY long day [sigh] … nobody listens anymore."`
- Ambiguidade tag de voz vs. efeito: "a tag can occasionally be interpreted as a request for a sound effect rather than a delivery instruction… Writing tags that clearly describe the voice quality you want (e.g. `[low, gravelly voice]`…) helps".
- Voz importa: "A voice that has never whispered should still be able to follow `[whispering]`… However, it might be less reliable". "A meditative voice shouldn't shout; a hyped voice won't whisper convincingly."
- Exemplo oficial de atuação (direções longas):
  ```
  [Low, steady voice, restrained urgency] Keep the lantern covered. If they see the light, they will know we crossed the river.
  [Brief pause]
  [Quietly, with controlled fear] I heard them at the bridge. Not soldiers. Something else.
  [Voice rising into firm resolve] Then we do not stop. We reach the tower before sunrise, or we do not reach it at all.
  ```
- Diálogo com sobreposição (oficial):
  ```
  Speaker 1: [starting to speak] So I was thinking we could—
  Speaker 2: [jumping in] —test our new timing features?
  Speaker 1: [surprised] Exactly! How did you—
  Speaker 2: [overlapping] —know what you were thinking? Lucky guess!
  Speaker 1: [interrupting, then stopping abruptly] Bug! ...Did I just cut you off again?
  ```
- Prompt do botão "Enhance" (oficial) — regras úteis para um LLM marcar o roteiro: tags "typically immediately before the dialogue segment they modify or immediately after. (e.g., [annoyed] This is hard. or This is hard. [sighs])"; "DO NOT use tags such as [standing], [grinning], [pacing], [music]"; lista: `[happy] [sad] [excited] [angry] [whisper] [annoyed] [appalled] [thoughtful] [surprised]` e `[laughing] [chuckles] [sighs] [clears throat] [short pause] [long pause] [exhales sharply] [inhales deeply]`; exemplos: `"[appalled] Are you serious? [sighs] I can't believe you did that!"` e `"I guess you're right. [sighs] It's just... [muttering] difficult."`
- Pronúncia no v4: IPA entre barras, ex. `The term "/ˌbaɪoʊˈkemɪstri/" refers to…`.
- Exemplos do showcase v4: `[annoyed] [under his breath] "Oh, you again... [sigh] Did you take care of that little problem I mentioned earlier?…"`; `[quietly curious] "Hmm… that mark. I haven't seen one like it in years…[giggle]"`; narração: `[Pause, dry amusement] "You lost to a turnip cart yesterday," Sir Alden said.` — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- Text to Dialogue: "Audio tags are natural-language instructions, not an enum parameter"; três famílias: emoções (`[sad]`, `[laughing]`, `[whispering]`), eventos (`[leaves rustling]`, `[gentle footsteps]`, `[applause]`), direção geral (`[football]`, `[wrestling match]`, `[auctioneer]`); interrupção: `"[cautiously] Hello, is this seat-"` / `"[jumping in] Free? [cheerfully] Yes it is."` — [Text to Dialogue](https://elevenlabs.io/docs/overview/capabilities/text-to-dialogue)
- Sotaque por tag (blog oficial em PT, atualizado em 03/11/2026): tags `[French accent]`, `[Australian accent]`, `[Southern US accent]`, `[thick Irish accent]`; "A voz de origem que você usar afeta a qualidade do sotaque definido por uma Audio Tag." Todos os exemplos são de sotaques do inglês/estrangeiros; **nenhum sotaque regional brasileiro**. — [ElevenLabs blog PT](https://elevenlabs.io/pt/blog/eleven-v3-audio-tags-emulating-accents-with-precision)
- Idiomas do v4: 90+, incluindo "Portuguese (pt)" (um único código; sem variante pt-BR separada no `language_code`). — [Eleven v4](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/eleven-v4)
- [LIDO-OFICIAL, via conector MCP] Lista complementar do guia do modelo (regras "plain words, no hyphens", pausas `[short pause] [pause] [long pause]`, qualidade de voz `[deep voice] [raspy] [breathless] [trembling voice] [elderly voice]`, exemplo `[sad] [whispers] I kept the porch light on every night, just in case you came back.`) — guia `creative_get_model_guide` do conector ElevenLabs (sem URL pública).

**Voice Design — doc oficial** — [ElevenLabs Voice Design](https://elevenlabs.io/docs/eleven-creative/voices/voice-design), tudo [LIDO-OFICIAL]:
- Molde:
  ```
  Native <Language>. <Gender>, <Age range>. <Quality level>.
  Persona: <2–5 words>. Emotion: <2–3 adjectives>.
  <1–2 sentences about timbre, pacing, delivery>
  ```
- Exemplo oficial: `Native Spanish, español europeo (sin rasgos de español latinoamericano). Female, 35–40. Ok quality. Persona: operadora de soporte confiable. Emotion: reassuring, attentive, confident. Smooth, natural timbre with gentle intonation, forward proximity, and a noise-free signal. Delivers updates at a relaxed pace with clear emphasis on helpful information, projecting empathy and professionalism.`
- Armadilhas: "Don't use "accent" when you mean intonation — this can trigger unwanted dialect shifts"; "Avoid FX words — terms like "reverb," "echo," "phone," or "tape""; "Be explicit about language and dialect — always specify the language and regional variant in the first sentence to prevent drift."
- Sotaque: "“thick” often yields better results than “strong”"; evitar "foreign"/"exotic"; exemplo: `A sarcastic old woman with a thick New York accent, speaking slowly.`
- Qualidade: `Ok quality / Good quality / Very good quality / Excellent quality / Studio quality / Broadcast quality`; aviso: essas frases "can sometimes reduce the accuracy of the prompt… if the voice is very specific or niche."
- Texto de preview: deve combinar com a descrição; "longer preview texts tend to produce more stable and expressive results".
- **Guidance Scale (resolve o conflito da 1ª passada):** "Higher values will stick to the prompt more strictly, but could result in poorer audio quality if the prompt is very niche… High values are recommended when accent or tone accuracy is of paramount importance." Os exemplos oficiais usam **20% a 40%**.
- Exemplos oficiais de personagem (prompt → guidance): `An army drill sergeant shouting at his team of soldiers. He sounds angry and is speaking at a fast pace.` (25%); `An older woman with a thick Southern accent. She is sweet and sarcastic.` (35%); `Deep, gravelly thick New York accent, tough and world-weary, often cynical` (40%); `Dramatic voice, used to build anticipation in movie trailers, typically associated with action or thrillers` (20%); `Native Polish. Male, 48–58. Excellent quality. Persona: creative dreamer. Emotion: curious, gentle, inviting.` (32%).
- Custo: cobra-se só os caracteres do texto de preview, uma vez, para 3 opções. "Voice Design is still experimental. Professional Voice Clones offer the highest quality and consistency."

**Alternativas — sintaxe oficial lida**
- [LIDO-OFICIAL] **MiniMax** (`speech-2.8-hd` / `speech-2.8-turbo`): parâmetro `emotion` com valores `["happy", "sad", "angry", "fearful", "disgusted", "surprised", "calm", "fluent", "whisper"]` ("`speech-2.8-hd` and `speech-2.8-turbo` do not support `whisper`"); pausas `<#x#>` (segundos); interjeições só no 2.8: `(laughs)`, `(chuckle)`, `(coughs)`, `(clear-throat)`, `(groans)`, `(breath)`, `(pant)`, `(inhale)`, `(exhale)`, `(gasps)`, `(sniffs)`, `(sighs)`, `(snorts)`, `(burps)`, `(lip-smacking)`, `(humming)`, `(hissing)`, `(emm)`, `(sneezes)`; `language_boost` aceita `Portuguese`. — [MiniMax T2A API](https://platform.minimax.io/docs/api-reference/speech-t2a-http)
- [LIDO-OFICIAL] **Fish Audio** S3 Pro (68 idiomas, US$ 15/M bytes) e Drama 3 (US$ 50/M bytes; promoção de lançamento até 14/12/2026): direções livres entre colchetes, ex. `[barely holding it together, forcing a smile] I'm fine. Really. Go on without me.` e `I'm fine. [shaky breath] Really. [small laugh] Go on without me.`; "Directions can be in English or your own language"; tags pareadas `<whisper>`, `<emphasis>`, `<soft>`, `<fast>`, `<slow>`, `<stress>`, `<forceful>`; diálogo multi-voz numa requisição. — [Fish Drama 3](https://docs.fish.audio/features/text-to-speech/drama-3); [S3 Pro](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro); [Emotion Control](https://docs.fish.audio/developer-guide/core-features/emotions)
- [LIDO-OFICIAL] **Cartesia** Sonic 3.6 (44 idiomas): `generation_config.speed` 0.6–1.5, `volume` 0.5–2.0, emoção por `generation_config` ou SSML; "Sonic interprets these parameters as guidance rather than strict adjustments". — [Cartesia docs](https://docs.cartesia.ai/build-with-cartesia/capability-guides/volume-speed-emotion); [Sonic 3.6](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest)
- [LIDO-OFICIAL] **OpenAI** `gpt-4o-mini-tts`: direção por campo livre `instructions`, ex. `"Speak in a cheerful and positive tone."`; "Voices are currently optimized for English"; português consta na lista de idiomas suportados. — [OpenAI TTS guide](https://platform.openai.com/docs/guides/text-to-speech)
- [RESUMO-DE-BUSCA] ElevenLabs citada como referência de naturalidade em PT-BR em comparativos brasileiros de 2026 — [novascientia](https://novascientia.com.br/blog/text-to-speech); [escolheria](https://www.escolheria.com.br/melhores-ias-para-voz/) (não abertos)

### Inferences
- As tags oficiais são todas em inglês; a ElevenLabs não diz se direções em português funcionam (a Fish diz explicitamente que sim). Recomendo texto em PT-BR + tags em inglês na ElevenLabs.
- **[RASCUNHO MEU – NÃO TESTADO]** falas marcadas, seguindo as regras oficiais:
  - Vilã: `[low, silky voice, quiet menace] Você achou mesmo que eu ia deixar a fazenda pra você? [soft chuckle] [whispers] Eu esperei vinte anos por esse dia.`
  - Mocinha: `[voice trembling, holding back tears] Eu confiei em você... [crying] e você MENTIU pra mim. [long pause] [voice rising into firm resolve] Sai da minha casa.`
  - Patriarca: `[deep, slow, tired authority] Nesta família... quem decide sou eu. [clears throat] E enquanto eu respirar, ninguém vende um palmo desta terra.`
  - Interrupção: `Speaker 1: [nervously] Pai, eu posso explicar, eu só—` / `Speaker 2: [interrupting] [shouting] CHEGA! [exhales] [quietly] Chega, minha filha.`
- **[RASCUNHO MEU – NÃO TESTADO]** Voice Design em PT-BR no molde oficial (variante regional na primeira frase; "thick" só quando quero sotaque marcado; começar com Guidance 30–40% porque sotaque importa):
  - Vilã: `Native Brazilian Portuguese, português do Brasil paulistano (sem traços de português europeu). Female, 45–50. Studio quality. Persona: matriarca rica e manipuladora. Emotion: cold, controlled, quietly menacing. Low, smooth, slightly husky timbre with deliberate, measured pacing and crisp diction; phrases end with a hint of contempt.`
  - Mocinha: `Native Brazilian Portuguese, português do Brasil do interior de Minas Gerais (sem traços de português europeu). Female, 20–25. Studio quality. Persona: jovem sincera e esperançosa. Emotion: warm, hopeful, vulnerable. Bright, soft, slightly breathy timbre with relaxed and conversational pacing and a gentle regional lilt.`
  - Patriarca: `Native Brazilian Portuguese, português do Brasil do interior de Goiás, thick rural caipira accent (sem traços de português europeu). Male, 65–70. Studio quality. Persona: fazendeiro patriarca autoritário. Emotion: stern, weary, proud. Deep, gravelly, resonant timbre, speaking slowly, drawn out, with long pauses.`
  - Preview em português, longo, com a emoção do personagem; evitar palavras de FX ("eco", "telefone").
- Para sotaque regional brasileiro estável, as duas frases oficiais ("accent is preserved" no mesmo idioma; a voz de origem afeta o sotaque por tag) apontam para **fixar o sotaque na voz** (Voice Design com região na 1ª frase, ou clone de ator da região), não para tag por fala.

### Gaps
- **Nenhum teste publicado de sotaques brasileiros** (nordestino, carioca, gaúcho, caipira) em qualquer TTS foi encontrado; sem busca disponível na 2ª passada.
- Os presets Creative/Natural/Robust não constam nas páginas v4 que li; não sei se a UI do v3 ainda os mostra.
- Hume (acting instructions): a URL que eu tinha redireciona para outro produto; não verificado.
- Qualidade de PT-BR em MiniMax/Fish/Cartesia/OpenAI: as docs confirmam suporte ao idioma, não a qualidade.

---

## 3. Qual ferramenta de lip-sync é a melhor no fim de 2026 para close dramático com diálogo, e que preparação de entrada dá o melhor resultado?

### Takeaway
Continuo sem teste independente e controlado de close dramático. A fonte primária mais específica é a própria sync.so, que posiciona o **sync-3** para "close-ups, profile shots, obstructions" com saída 4K e preservação de cadência/emoção, e o lipsync-2-pro para detalhe fino mais barato; ambos são agnósticos de idioma. O único teste lado a lado que li (fal, 16/11/2026) é de apresentador de produto e ordenado "on my own judgment".

### Cited Findings
**sync.so (oficial, lido)** — [Improving Lip Sync Quality](https://sync.so/docs/compatibility-and-tips/improving-lip-sync-quality); [Lipsync models](https://sync.so/docs/models/lipsync); [sync-3](https://sync.so/docs/models/sync-3):
- [LIDO-OFICIAL] sync-3: "Handles tight close-ups, cropped frames and partially obscured faces, so cinematic and editorial footage works"; "Keeps the original speaker's cadence and emotional expression. Closed, silent lips can be opened to speak"; processa o plano inteiro de uma vez (os anteriores usam "2-second independent chunks"); "Languages 95+"; US$ 0,107–0,133/s a 25 fps; aceita vídeo ou imagem; plugin para Adobe Premiere, ComfyUI.
- [LIDO-OFICIAL] lipsync-2-pro: "diffusion-based super resolution" para barba, dentes, rugas; US$ 0,067–0,083/s; lipsync-2: US$ 0,04–0,05/s; rosto gerado em 512×512 nos dois ("usually sufficient for most 1080p videos. If the face in your input video is quite large, you may notice some resolution differences").
- [LIDO-OFICIAL] **react-1**: "Adds emotion, facial expressions, and head movement to match audio tone (max 15s clips)".
- [LIDO-OFICIAL] Vídeo de entrada: frontal ou quase; "Well-lit faces with even lighting… Avoid harsh shadows across the face, backlighting… or flickering light"; boca livre de mãos, microfone, cabelo; footage estável; "have a single speaker visible in the frame" (senão usar Speaker Selection); "Use at least 480p… We recommend 1080p as the best balance"; MP4 H.264; para recompor sobre o original: "export SDR BT.709 with explicit color tags and use H.264 yuv444p".
- [LIDO-OFICIAL] Áudio: "Use clean speech without background noise"; "One speaker per audio track"; WAV ou MP3; "sync. labs supports any language for lip sync", mas "a single track that mixes languages can cause alignment issues".
- [LIDO-OFICIAL] Duração: `sync_mode` — "cut_off uses the shorter input duration, bounce or loop can extend short video over longer audio, silence preserves long video when audio is shorter, and remap adjusts video speed"; em drift, tentar `cut_off`.
- [LIDO-OFICIAL] Vídeos longos: divididos em blocos de 30–40 s; para long-form, segmentos abaixo de 2 min.
- [LIDO-OFICIAL] **Personagens gerados por IA:** "The character in the input video needs to look like they are talking… Solution: When creating your AI-generated video, add the text prompt “person is speaking naturally” to your generation." lipsync-2/2-pro não funcionam em trechos parados; "sync-3 can open silent lips to match audio, though results are generic rather than speaker-style matched."
- [LIDO-OFICIAL] Não suporta animais nem personagens não humanoides.

**Teste lado a lado da fal (lido; fornecedor que vende todos os modelos)** — [fal.ai, 10 Best AI Lip Sync Generators and APIs in 2026, 16/11/2026](https://fal.ai/learn/tools/ai-lip-sync-generators):
- [LIDO-COMUNIDADE] Método: um still de apresentador → clipe mudo de 10 s (Wan 3.0) → mesma locução (MiniMax Speech 2.8 HD) em 10 modelos; "I ordered the list on my own judgment for product presenter work, not on a published benchmark score."
- [LIDO-COMUNIDADE] Prompt de movimento do clipe-base: `The man speaks to the camera in a warm, conversational way while holding the travel mug at chest height… The camera stays locked off at eye level, and the grey backdrop stays unchanged behind him.`
- [LIDO-COMUNIDADE] Posicionamento e preço na fal (nov/2026): H3 Max Lip Sync (imagem+áudio, até 2K, US$ 0,05–0,32/s) = escolha do autor para apresentador a partir de still; sync-3 US$ 8/min ("Re-voicing finished footage"); HeyGen Lipsync Precision US$ 0,10/s (legendas, sincronização parcial por tempo de início/fim); **Sync Lipsync 2 Pro US$ 5/min — "Close-ups where teeth and facial detail need to hold"**; Sync React-1 US$ 10/min (único com campo `emotion`, ≤15 s); VEED Lipsync US$ 0,07/s; Kling LipSync US$ 0,014/s de entrada (o mais barato, clipes ≤10 s); PixVerse; LatentSync US$ 0,20 por vídeo até 40 s; VEED Fabric 1.0 (imagem+áudio, 480p/720p).

**Outros (oficial, lido)**
- [LIDO-OFICIAL] HeyGen Avatar 6 (`heygen-avatar-6`, `-turbo`): foto ou vídeo de referência + áudio; 1080p ou 2K; `motion_prompt` "Up to 1,200 characters on gestures, expression, posture and camera", ex. `Face the camera with a warm expression and use small, natural hand gestures.`; `motion_expressiveness` `default` ou `less`; mantém a proporção da referência (9:16 funciona); vídeo de referência de pessoa real exige acesso Enterprise e consentimento. — [HeyGen Avatar 6 docs](https://developers.heygen.com/docs/models/avatar-6)
- [LIDO-OFICIAL] Runway Act-Two (API `character_performance`): personagem = imagem ou vídeo com rosto visível; referência = vídeo de performance de 3–30 s; `expressionIntensity` 1–5 (padrão 3); `bodyControl`; proporções incluem `720:1280`. — [Runway API reference](https://docs.dev.runwayml.com/api)
- [LIDO-OFICIAL] ElevenLabs: lip-sync embutido usa "Omnihuman 1.5: Animate a static image with an audio track" e "Veed LipSync: Dub an existing video with new audio"; também hospeda Sync 3 e Sync Lipsync 2 Pro. — [ElevenLabs Image & Video](https://elevenlabs.io/docs/eleven-creative/playground/image-video)
- [LIDO-OFICIAL] Kling: ferramenta Lip Sync separada aceita áudio enviado ou TTS sobre vídeo de personagem existente (idiomas dessa ferramenta não especificados na página). — [Kling blog](https://kling.ai/blog/best-lip-sync-video-ai)
- [RESUMO-DE-BUSCA] Hedra Character-3 como melhor precisão labial por preço; Runway aposentou o lip-sync avulso em maio/2026 — [vidwip](https://vidwip.com/blog/hedra-alternatives); [uselamina](https://uselamina.ai/blog/best-ai-lip-sync-video-generators-in-2026) (não abertos). O índice atual das docs da Hedra descreve uma API de inferência multi-modelo e não menciona Character-3 — [Hedra docs](https://www.hedra.com/docs/llms.txt) (lido).

### Inferences
- Para close dramático em PT-BR, a combinação mais sustentada pelo que li: plano gerado já com boca em movimento ("person is speaking naturally"), frontal/¾, luz uniforme, um rosto, 1080p → **sync-3** (ou lipsync-2-pro se o rosto não ocupar o quadro todo e o custo pesar) com áudio limpo de um falante em WAV. Em close extremo o rosto de 512×512 do lipsync-2/2-pro pode aparecer; o sync-3 não tem esse limite.
- react-1 é a única opção documentada para **mudar** emoção/cabeça junto com a boca; útil quando o plano gerado ficou "morto", limitado a 15 s.
- A atuação facial (olhos, sobrancelhas) vem do vídeo-base ou de uma performance humana (Act-Two); lip-sync só corrige a boca. Manter falas curtas por plano (8–12 palavras) e não cortar no meio da frase.
- Upscale depois do lip-sync, não antes, quando se usa lipsync-2/2-pro.

### Gaps
- Sem teste controlado de close dramático (choro, sussurro, grito) entre sync-3, Kling, Hedra, Act-Two, OmniHuman, HeyGen, InfiniteTalk. O teste da fal é comercial/neutro e de fornecedor.
- Hedra Character-3 (ou sucessor), OmniHuman além do 1.5 e InfiniteTalk: nada verificado em fonte primária.
- Help center do Runway (403) e doc de lip-sync avulso da HeyGen (404) não abertos.
- Nenhum dado sobre fonemas do português.

---

## 4. Que estruturas de prompt verbatim funcionam para trilhas no Suno/Udio/Eleven Music/Lyria e para SFX?

### Takeaway
As docs oficiais da ElevenLabs e do Google convergem: decidir **gênero, mood, instrumentação, andamento (BPM) e era/produção**, dar tonalidade, narrar o arranjo no tempo e escrever "instrumental only". SFX: descrever ação, ambiente e atmosfera em uma frase, usar o vocabulário de trailer (braam, whoosh, drone, impact) e montar sequências em camadas. Para o Suno v6 só confirmei produto e termos; não encontrei fórmulas de trilha específicas do v6.

### Cited Findings
**Eleven Music (oficial, lido)** — [Music best practices](https://elevenlabs.io/docs/overview/capabilities/music/best-practices); [Music overview](https://elevenlabs.io/docs/overview/capabilities/music):
- [LIDO-OFICIAL] "A prompt answers five questions… genre, mood, instrumentation, tempo, and production era. Any question you leave open, the model answers with the most statistically likely choice". Vago: `upbeat electronic track`. Completo: `French house, 122 BPM, filtered disco sample chops, sidechained bass, tight four-on-the-floor kick, rooftop-at-sunset mood, warm analog glue`
- [LIDO-OFICIAL] "The model accurately follows BPM and often captures the intended musical key… include tempo cues like "130 BPM" and key signatures like "in A minor"".
- [LIDO-OFICIAL] Humor abstrato e linguagem musical funcionam: "eerie," "foreboding"; "dissonant violin screeches over a pulsing sub-bass".
- [LIDO-OFICIAL] Arranjo narrado: `UK garage, 132 BPM — start with just a shuffled drum loop, add a warm sub bassline after four bars, then bring in chopped vocal stabs for the drop` — "The load-bearing words are small: start with, just, then, bring in."
- [LIDO-OFICIAL] Instrumental e tempo: "By default, most music prompts will include lyrics. To generate music without vocals, add "instrumental only" to your prompt." Cues: "lyrics begin at 15 seconds"; "instrumental only after 1:45".
- [LIDO-OFICIAL] Loops: `boom bap drum break, 90 BPM, dusty and swung, four bars, no melody — just drums`; `dreamy guitar loop, 140 BPM, F sharp minor, emo trap, four bars, instrumental`
- [LIDO-OFICIAL] Vocabulário de estúdio: `slow soul ballad, 68 BPM, female vocal — cavernous plate reverb, tape echo throws, gospel room`
- [LIDO-OFICIAL] Stems: "solo" antes do instrumento (`solo piano in C minor`), "a cappella" antes da voz.
- [LIDO-OFICIAL] Áudio de referência (~30 s, com checagem de copyright) em Music v2/v2.5 nos planos pagos; idioma da letra por follow-up ("make it Japanese").
- [LIDO-OFICIAL] Duração: "minimum duration of 3 seconds and a maximum duration of 5 minutes" (a skill oficial fala em até 10 min via composition plan e o conector aceita até 600 s — **fontes oficiais divergem**). — [Music overview](https://elevenlabs.io/docs/overview/capabilities/music); [skill](https://raw.githubusercontent.com/elevenlabs/skills/main/music/SKILL.md)
- [LIDO-OFICIAL] Composition plan (skill): chunks com `text`, `duration_ms` (3.000–120.000), `positive_styles`, `negative_styles`, `context_adherence`; o primeiro chunk define o tom (6–7 estilos). — [elevenlabs/skills music](https://raw.githubusercontent.com/elevenlabs/skills/main/music/SKILL.md)

**Google Lyria 3.5 (oficial, lido — preenche lacuna)** — [Gemini API, music generation](https://ai.google.dev/gemini-api/docs/music-generation); [Lyria prompt guide](https://ai.google.dev/gemini-api/docs/lyria-prompt-guide):
- [LIDO-OFICIAL] Modelos: `lyria-3-clip-preview` (sempre 30 s) e `lyria-3.5` (músicas completas, "a couple of minutes"), 44,1 kHz estéreo, MP3; existe também Lyria RealTime.
- [LIDO-OFICIAL] "Be specific… Mention instruments, BPM, key, mood, and structure"; "Lead your prompt with the primary genre"; gênero reconhecido relevante: `Orchestral Score`, `Piano Ballad`.
- [LIDO-OFICIAL] Instrumental: `A bright chiptune melody in C Major, retro 8-bit video game style. Instrumental only, no vocals.`
- [LIDO-OFICIAL] Estrutura por timestamps:
  ```
  [0:00 - 0:10] Intro: Begin with a soft lo-fi beat and muffled vinyl crackle.
  [0:10 - 0:30] Verse 1: Add a warm Fender Rhodes piano melody and gentle vocals singing about a rainy morning.
  [0:30 - 0:50] Chorus: Full band with upbeat drums and soaring synth leads. The lyrics are hopeful and uplifting.
  [0:50 - 1:00] Outro: Fade out with the piano melody alone.
  ```
- [LIDO-OFICIAL] Exemplo cinematográfico: `Dark, cinematic cyberpunk synthwave at 110 BPM in D minor. Heavy distorted bass, ominous arpeggiated analog synthesizers, distant metallic percussion, and an ethereal female vocalise swelling during the climax.`
- [LIDO-OFICIAL] Idioma: "Prompt in the language you want the lyrics in." Limites: sem edição multi-turno; bloqueia pedidos de voz de artista específico e letras protegidas; "All generated audio includes a SynthID audio watermark".

**Suno**
- [LIDO-COMUNIDADE] v6 (09/09/2026) é uma família de três modelos: `v6` (preciso, segue instruções; Pro/Premier), `v6-wild` (menos previsível; um testador relatou cerca de metade das gerações inutilizáveis) e `v6-mini` (gratuito); todos os anteriores foram aposentados; recursos novos: edição por seção, refinamento de letra, mashups dos próprios sons, sampling/isolamento, entrada multimodal incluindo **vídeo→música**, criação por "vibe"; Max Mode gasta o dobro de créditos; Custom Model (beta, 100 créditos, mínimo de 6 faixas próprias). — [Roo's Newsletter](https://roo.beehiiv.com/p/suno-v6-features) (newsletter que vende pacotes de prompts)
- [LIDO-COMUNIDADE, guias de v5/v5.5 — não revalidados no v6] Exemplo cinematográfico, campo Style (início literal): `Cinematic epic orchestral trailer, massive choir swells, taiko drums,` … com brass stabs, tensão crescente, 120 BPM; campo Lyrics: `[Instrumental, rising tension]`. Meta tags: `[Intro]`, `[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Bridge]`, `[Breakdown]`, `[Drop]`, `[Solo]`, `[Interlude]`, `[Outro]`, `[End]`, `[Instrumental]`. Dicas: 4–8 tags, 3–4 instrumentos, fechar com `[Outro]` e `[End]`, não citar compositores reais. — [Hao0321/ai-media-generator suno.md](https://raw.githubusercontent.com/Hao0321/ai-media-generator/0444a9392e094c47e8ee4300acb3a37f87c3c60a/references/suno.md)
- [LIDO-COMUNIDADE, v5.5, jun/2026] Ordem: gênero → mood → instrumento principal → vocal → produção → atmosfera; para instrumentais `[Melodic Interlude]`, `[Instrumental Bridge]`, `[Build]` (uma vez), `[Outro]` (uma vez); exclusões no campo Exclude ou `no X` no fim, máx. 2–3; "Suno doesn't reliably invent instrumental filler" — usar Extend. — [mttkllr/suno-field-guide](https://github.com/mttkllr/suno-field-guide)

**Udio**
- [LIDO-COMUNIDADE] "Downloads of audio, video and stems have been disabled on every plan since October 29, 2025"; em fim de setembro/2026 os downloads não tinham voltado e a plataforma licenciada não tinha sido lançada. — [Loop Fans, 12/10/2026](https://music.loop.fans/ai/what-happened-to-udio)

**SFX — ElevenLabs (oficial, lido)** — [Sound effects](https://elevenlabs.io/docs/overview/capabilities/sound-effects):
- [LIDO-OFICIAL] SFX v3: "describe the action, setting, atmosphere and performance you want rather than a broad sound category": `Rain against a window in a quiet apartment` · `Footsteps on gravel approaching slowly` · `Football crowd cheering, hearing a ball drop, crowd booing`. "Wording affects results. For example, "a couple arguing in French" produced better results than "a couple fighting in French". Prompts that ask for an exact number of repetitions… are not always followed."
- [LIDO-OFICIAL] Simples: `Glass shattering on concrete` · `Heavy wooden door creaking open` · `Thunder rumbling in the distance`. Sequências: `Footsteps on gravel, then a metallic door opens` · `Sword being drawn, then clashing with another blade`. Musicais: `90s hip-hop drum loop, 90 BPM` · `Vintage brass stabs in F minor` · `Atmospheric synth pad with subtle modulation`.
- [LIDO-OFICIAL] Glossário: **Impact**, **Whoosh**, **Ambience**, **One-shot**, **Loop**, **Stem**, "**Braam**: Big, brassy cinematic hit that signals epic or dramatic moments, common in trailers", **Glitch**, "**Drone**: Continuous, textured sound that creates atmosphere and suspense".
- [LIDO-OFICIAL] Parâmetros: duração 0,1–30 s (automática por padrão; "Cost: 40 credits per second when duration is specified"); looping contínuo ("Generate 30s of 'soft rain' then loop it endlessly"); prompt influence alto = literal, baixo = criativo; saída MP3, ou WAV 48 kHz para não-loop. (**Correção:** a skill dizia mínimo de 0,5 s.)
- [LIDO-OFICIAL] Camadas: "Generate sound effects or speech in segments and layer them together using audio editing software"; "Combine individual sound effects manually in post-production for sequences that require precise timing." — [best practices](https://elevenlabs.io/docs/overview/capabilities/text-to-speech/best-practices)
- [LIDO-OFICIAL] O próprio Eleven Music gera sound design dentro da faixa, ex.: `a thunderstorm in 6/8 — thunder lands on the downbeat, rain fills the offbeats, distant lightning as crash cymbals`. — [Music best practices](https://elevenlabs.io/docs/overview/capabilities/music/best-practices)

### Inferences
- A tensão que apontei na 1ª passada some: a doc oficial lista "Cinematic braam" como exemplo e define braam/whoosh/drone; o guia do conector que manda evitar "palavras cinematográficas" refere-se a descrições visuais.
- **[RASCUNHO MEU – NÃO TESTADO]** aplicando as fórmulas oficiais a novela/microdrama:
  - Cue de tensão (Eleven Music): `Suspense underscore, 70 BPM, in D minor — start with just a low sustained string drone, add a soft pulsing synth bass after four bars, then bring in sparse felt piano notes; restrained and uneasy, modern cinematic production, instrumental only.`
  - Tema de abertura (Eleven Music ou Lyria, letra em PT): `Balada romântica de novela brasileira, MPB pop, 84 BPM, em Lá menor — violão de nylon, piano e cordas quentes, voz feminina emotiva, refrão que abre com harmonias empilhadas; produção moderna e limpa.`
  - Stinger de gancho (SFX, 3–4 s): `Cinematic braam, low brass and string hit, long dark tail`
  - Transição (SFX): `Fast whoosh, airy, rising pitch`
  - Ambiência (SFX, loop): `Busy open-air street market ambience, overlapping distant voices, footsteps close by` · `Night crickets on a quiet farm, distant dog barking`
- Para stingers de 2–5 s, SFX (duração exata, WAV 48 kHz) é mais controlável que geradores de canção.
- Suno v6 passou a aceitar vídeo como entrada; pode servir de "briefing" para trilha de cena, mas esbarra na cota de downloads (seção 6).

### Gaps
- Fórmulas de comunidade **específicas do Suno v6** para trilha/tema/stinger: não encontradas (Reddit inacessível, busca esgotada). Os artigos de ajuda da Suno sobre prompting não foram localizados.
- Nenhum prompt publicado e testado para tema de novela brasileira (MPB, sertanejo, piseiro).
- Divergência oficial sobre a duração máxima do Eleven Music (5 min vs. 10 min/600 s).
- Termos comerciais do Lyria não verificados.

---

## 5. Que passos de pós-produção deixam o material coeso e profissional, e quanto custa por minuto finalizado?

### Takeaway
A coesão começa antes da pós (temperatura de cor numérica e paleta repetidas em todos os prompts, plano geral como referência), segue com conformação de fps/resolução, **match por cena → correção de dominante por modelo → look → grão por último**, e upscale/interpolação no Topaz. Custos: o preço por segundo gerado caiu, mas o custo do minuto finalizado subiu (¥200–300/min na China) porque só ~1 em 5–7 gerações é aproveitável.

### Cited Findings
**Cor entre clipes de modelos diferentes**
- [LIDO-COMUNIDADE] Antes de gerar: "Name the color temperature as a number, not a mood… “3200K tungsten” or “a cool 6500K overcast”"; "Reuse a short palette line across every prompt in the scene… ”Deep black, muted amber, cold blue shadow” works better repeated verbatim"; anexar imagem de referência; "Generate the establishing wide shot first, then treat it as the reference for every closer angle". — [HackerNoon, color match](https://hackernoon.com/how-to-color-match-ai-video-clips-when-every-model-grades-differently)
- [LIDO-COMUNIDADE] Resolve: "pick a reference clip, right-click it, choose “shot match to this clip,”… It's built into the free version of Resolve's Color page". Colourlab AI: gradear um plano, marcar como referência ("fingerprint") e casar o restante da cena de uma vez, "roughly ten seconds per shot". "Neither tool cares what generated the footage." — [HackerNoon](https://hackernoon.com/how-to-color-match-ai-video-clips-when-every-model-grades-differently)
- [LIDO-COMUNIDADE] Em série: construir uma **LUT** a partir da melhor sequência casada e aplicá-la como ponto de partida a cada novo lote ("The LUT won't fix a wildly wrong color temperature from the model"); revisar em resolução cheia antes de travar; "cinematic color grading" no prompt não garante paleta igual entre gerações. — [HackerNoon](https://hackernoon.com/how-to-color-match-ai-video-clips-when-every-model-grades-differently)
- [LIDO-COMUNIDADE] Ordem no Resolve: "Match shots within the scene. Address model-specific colour casts and saturation behaviour. Add texture, grain, or finishing effects only after the shots match." — [ciaro.pro](https://ciaro.pro/blog/davinci-resolve-editing-software-ai-film-workflow)
- [LIDO-COMUNIDADE] Conformação: "One generator may return 24 fps landscape video, another 30 fps portrait video… Decide it before building the main timeline. A 24 fps project does not become a 24 fps production merely because the timeline is set to 24. Generated clips created at other frame rates still need an explicit interpretation or conversion decision." Preservar a geração original e criar versão normalizada/proxy identificada; ID de plano estável, manifesto com uma linha por versão; string-out por plano → timeline de selects; usar Replace edit para trocar planos; versionar timelines. — [ciaro.pro](https://ciaro.pro/blog/davinci-resolve-editing-software-ai-film-workflow)
- [RESUMO-DE-BUSCA] Leve blur + grão de 2–3% (ou overlay a 20–40% de opacidade) depois do grade. — [invideo FAQ](https://invideo.io/faq/does-adding-film-grain-and-blur-to-ai-generated-video/) (não aberto)

**Topaz (oficial, lido)**
- [LIDO-OFICIAL] Interpolação de quadros: "synthesizing new frames… to create more fluid movement or to slow down the speed of a video"; modelo **Apollo**: "Generates 8 interpolated frames per run… Use when you need exactly 2x, 4x, or 8x frame count multiple"; **Chronos** como alternativa; opção "**Replace Duplicate Frames** will replace duplicate frames with interpolated frames" com ajuste de sensibilidade; "Frame interpolation is only applied to the video. The audio… will be removed from the video." — [Topaz docs, Frame Interpolation](https://docs.topazlabs.com/topaz-video/filters/frame-interpolation)
- [LIDO-OFICIAL] Grão: "When digitally applied, grain adds a visual texture that gives an organic feel. Grain is also used to mask banding patterns or low quality footage." — [Topaz docs, Grain](https://docs.topazlabs.com/topaz-video/filters/grain)
- [LIDO-OFICIAL] Starlight: "diffusion-based, which means they process significantly slower… Processing times can range from several minutes to multiple days"; variantes Mini, Sharp, Fast 2 (local), HQ, Precise 2.5/2.6; app desktop roda os locais, Astra roda os de nuvem. — [Topaz docs, Starlight Series](https://docs.topazlabs.com/topaz-video/project-starlight-series)
- [LIDO-OFICIAL] "Runs as an OpenFX plugin inside DaVinci Resolve Studio (Beta)"; 19 modelos (Starlight, Nyx, Iris, Rhea, Aion, Proteus, Apollo, Chronos…); "Topaz Video is where you bring footage back to life… before a single edit is made. DaVinci Resolve is where you finish it"; planos: Personal a partir de US$ 25/mês, Pro a partir de US$ 58/mês "with full commercial use and local Starlight models". — [Topaz vs DaVinci Resolve](https://www.topazlabs.com/learn/topaz-labs-vs-davinci-resolve)

**Entrega vertical**
- [RESUMO-DE-BUSCA] 1080×1920, H.264 MP4, 6–12 Mbps, 24–30 fps para drama; manter ação e diálogo fora do quarto inferior da tela. — [Morphic](https://morphic.com/resources/guides/filmmakers/where-to-distribute-a-microdrama); [powerful.live](https://powerful.live/microdramas-vertical-series-designing-episodic-shorts-for-mo) (não abertos)
- [LIDO-OFICIAL] Act-Two e HeyGen Avatar 6 geram direto em 9:16 (`720:1280`; proporção da referência). — [Runway API](https://docs.dev.runwayml.com/api); [HeyGen](https://developers.heygen.com/docs/models/avatar-6)

**Custos**
- [LIDO-COMUNIDADE] (artigo que se declara "100% AI generated", citando DataEye, TMTPost, Yiou, 36Kr) "the production cost for finished manju footage has risen from around 100 yuan per minute to 200–300 yuan"; "the pure compute cost for an episode of manju has jumped from 17 yuan to 80 to 100 yuan"; "the usability rate of a single generation run is often under 20%… the same shot often has to be generated 5 to 7 times"; aquisição de tráfego consome ~70% da receita bruta; só 1,3% dos dramas de IA novos no Douyin passaram de 50 milhões de views. — [yage.ai, 13/10/2026](https://yage.ai/share/ai-micro-drama-cost-revisited-en-20261013.md)
- [LIDO-COMUNIDADE] invideo (fornecedor): 10 episódios de 1,5–2 min, 3 pessoas, 3 dias, "$1,000 per episode all-in"; temporada tradicional US$ 150–300 mil; orçamento por episódio: "roughly 15–25 shots", "Budget 3–4 options per shot… That multiplier is the single biggest line in the episode cost". — [invideo](https://invideo.io/blog/ai-micro-drama-cost/)
- [LIDO-COMUNIDADE] Caixin: "Producing an AI short drama takes less than five days and costs about 10% of a traditional live-action project, which usually requires 15 to 30 days." — [Caixin Global, 17/03/2026](https://www.caixinglobal.com/2026-03-17/chinas-short-drama-makers-rush-to-ride-ai-boom-as-production-costs-plunge-102423944.html). O dado "¥800–1.000 → ¥200/min" da 1ª passada continua [RESUMO-DE-BUSCA] (não estava no trecho aberto).
- **Custos unitários por etapa (oficiais, lidos):** lip-sync sync.so US$ 0,04–0,05/s (lipsync-2), 0,067–0,083/s (2-pro), 0,107–0,133/s (sync-3) — [sync.so](https://sync.so/docs/models/lipsync); SFX ElevenLabs 40 créditos/s — [docs](https://elevenlabs.io/docs/overview/capabilities/sound-effects); Voice Changer 1.000 caracteres por minuto de áudio — [docs](https://elevenlabs.io/docs/overview/capabilities/voice-changer); Fish S3 Pro US$ 15/M bytes de texto — [docs](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro); Suno Pro: 2.500 créditos/mês (~500 músicas) mas 20 downloads — [Mubert, lido](https://mubert.com/blog/suno-download-caps).

### Inferences
- Pipeline sugerido: (0) paleta + Kelvin + referência nos prompts; (1) conformar tudo ao fps/resolução do projeto (decisão explícita por clipe; Topaz "Replace Duplicate Frames" ou Apollo quando houver quadros duplicados ou conversão de taxa) — lembrar que a interpolação do Topaz **remove o áudio**, então fazê-la antes do lip-sync/mix ou religar o áudio; (2) selects; (3) lip-sync; (4) upscale/limpeza; (5) Shot Match por cena + correção por modelo, LUT da série; (6) grão unificador; (7) mix com ducking; (8) legendas em área segura; (9) export 1080×1920 H.264.
- Estimativa minha a partir dos preços lidos: um minuto com 100% de fala em sync-3 custa cerca de US$ 6,40–8,00 só de lip-sync (US$ 2,40–3,00 em lipsync-2); a geração de vídeo com fator de repetição 3–7× é a linha dominante, não voz/música/SFX.
- A distância entre ¥200–300/min e US$ 500–670/min reflete escopo diferente (preço de fábrica em volume vs. "all-in" com equipe); nenhuma fonte separa voz, música e pós.

### Gaps
- **CapCut e Premiere:** nada específico verificado (legendas automáticas em PT-BR, match de cor, presets 9:16). O único dado de Premiere é o plugin da sync.so.
- Specs oficiais de ReelShort/DramaBox/TikTok/Kwai não abertos.
- Sem quebra de custo por etapa publicada; sem dados de estúdios brasileiros.
- Valores de grão/blur vêm de FAQ de fornecedor não aberto.

---

## 6. Quais termos de licenciamento/uso comercial importam (propriedade da música, consentimento para clonagem de voz)?

### Takeaway
Suno: o direito de explorar comercialmente depende de plano pago **e** de um download permitido dentro da cota; ripar é proibido; remixes de terceiros ficam não-comerciais. Eleven Music é "cleared for nearly all commercial uses" incluindo cinema e TV, conforme tabela por plano. Clonagem: PVC só da própria voz; qualquer clone de pessoa viva exige consentimento explícito e informado. No Brasil, a voz é protegida pela Constituição, Código Civil e Lei de Direitos Autorais, e a autorização precisa ser específica e delimitada.

### Cited Findings
**Suno (Termos lidos diretamente)** — [suno.com/terms](https://suno.com/terms):
- [LIDO-OFICIAL] "Permitted Commercial Use: You may commercially exploit Output solely to the extent it adheres to Suno's Conditions of Access and Use as outlined above provided you have obtained a permitted download of that Output in accordance with the download allocations for your applicable service tier (each, a “Download”). You may not commercially exploit Output that has not been downloaded by you through an approved channel".
- [LIDO-OFICIAL] "Obtaining a copy of an Output by any means other than a download channel made available by Suno is prohibited (for example, recording or stream ripping are prohibited)." E: "You agree not to remove, alter, obscure or circumvent any fingerprint, watermark or metadata Suno appends to an Output".
- [LIDO-OFICIAL] "Pro and Premier Accounts: …Suno hereby assigns to you all of its right, title and interest in and to any Output owned by Suno and generated from Submissions made by you… Due to the nature of machine learning, Suno makes no representation or warranty to you that any copyright will vest in any Output."
- [LIDO-OFICIAL] "Free or Basic Tier Accounts: …you will only use such Outputs for your lawful, personal and non-commercial purposes."
- [LIDO-OFICIAL] Remixes (quando outro usuário remixa seu output): obra conjunta e "the Remix may only be used for lawful, personal and non-commercial purposes, regardless of your subscription tier or whether the Remix is a permitted Download."
- [LIDO-OFICIAL] Voice Model da Suno: "you can only create a Voice Model resembling your own voice."
- [LIDO-OFICIAL] Cotas: "Pro plan subscribers will receive 20 download credits per month. Premier plan subscribers will receive 60 download credits per month. Workflows in Suno Studio will not be subject to download limits." Gratuitos anteriores a 03/09/2026: até 7 downloads de teste; "Trial downloads are not eligible for commercial use." Créditos de download não acumulam. — [Suno Help, How do downloads work?](https://help.suno.com/en/articles/13876865); [Rights & Ownership](https://help.suno.com/en/categories/550145)
- [LIDO-OFICIAL] **Inconsistência interna da Suno:** um artigo de ajuda ainda diz "If you were subscribed with a Pro or Premier plan when the song was created, you are considered the owner of the song" sem mencionar download — [Suno Help](https://help.suno.com/en/articles/2416769); os Termos condicionam o uso comercial ao download permitido. Os Termos prevalecem.
- [LIDO-COMUNIDADE] O direito adquirido com um download é perpétuo e sobrevive a cancelamento/downgrade (citação dos Termos reproduzida pelo blog). — [undetectr](https://undetectr.com/blog/suno-commercial-rights-deadline)
- [LIDO-COMUNIDADE] v6 treinado em catálogo licenciado de Warner, BMG e Believe; UMG e Sony fora. — [Roo's Newsletter](https://roo.beehiiv.com/p/suno-v6-features)

**Udio:** ver seção 4 — sem download, não há como levar a faixa a um filme. — [Loop Fans](https://music.loop.fans/ai/what-happened-to-udio)

**ElevenLabs Music** — [Music overview](https://elevenlabs.io/docs/overview/capabilities/music); [Music Terms](https://elevenlabs.io/music-terms):
- [LIDO-OFICIAL] "Created in collaboration with labels, publishers, and artists, Eleven Music is cleared for nearly all commercial uses, from film and television to podcasts and social media videos, and from advertisements to gaming. For more information on supported usage across our different plans, see our music terms."
- [LIDO-OFICIAL] Prompts proibidos: nome real ou artístico de artista ou compositor (vivo ou morto), título de música ou álbum, nome de editora ou gravadora, trecho substancial de letra.
- [LIDO-OFICIAL] "you are responsible for reviewing Output for clearance before using, publishing, or distributing it"; direitos por plano na "Music Commercial Rights Table" (Exhibit A), que define "Media Rights" como o direito de sincronizar o output com conteúdo audiovisual; streaming só conforme a tabela; atribuição ("Created in collaboration with ElevenLabs") exigida em alguns planos; upgrade passa todo o output existente ao plano novo; após downgrade o output antigo segue o plano em que foi criado.

**Lyria:** todo áudio leva watermark SynthID; bloqueia voz de artista específico e letra protegida. — [Gemini API](https://ai.google.dev/gemini-api/docs/music-generation) [LIDO-OFICIAL]

**Clonagem de voz — ElevenLabs**
- [LIDO-OFICIAL] "No. You can only create a Professional Voice Clone of your own voice. Even with their consent, you cannot clone someone else's voice. All Professional Voice Clones require a verification process… If someone wants to share their voice with you, they can create and verify a Professional Voice Clone on their own account, then share it with you privately using a sharing link." — [Voice Cloning docs](https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning)
- [LIDO-OFICIAL] IVC: "confirm that you have the right and consent to clone the voice, then click Save voice." — [Instant Voice Cloning](https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning/instant-voice-cloning)
- [LIDO-OFICIAL] Política de uso: é proibido "Cloning, synthesizing, or impersonating the voice, identity, or likeness of any living individual without their explicit and informed consent or other valid authorization, or of any deceased individual in a manner that is reasonably likely to cause harm or infringes applicable post-mortem rights"; também "Circumventing… voice verification systems such as Voice CAPTCHA"; não enviar gravações de menores de 18 para criar voz; campanha política só com consentimento prévio por escrito. — [ElevenLabs Use Policy](https://elevenlabs.io/use-policy)
- [LIDO-OFICIAL] HeyGen: foto de pessoa "used with their permission"; vídeo de referência de pessoa real só Enterprise, com verificação de consentimento. — [HeyGen Avatar 6](https://developers.heygen.com/docs/models/avatar-6)

**Brasil**
- [LIDO-COMUNIDADE] "um estúdio pode treinar uma IA com a voz de um dublador e usá-la depois sem chamá-lo de volta? Pela lei brasileira, não sem autorização específica." Base citada: Constituição, art. 5º, XXVIII, "a" (proteção "à reprodução da imagem e voz humanas") e inciso X; Código Civil, art. 11 (direitos da personalidade intransmissíveis e irrenunciáveis) e art. 20 (proibir a "transmissão da palavra" com fins comerciais sem autorização); Lei 9.610/1998, art. 90 (intérprete autoriza ou proíbe fixação e reprodução; §2º estende à voz e imagem) e art. 92 (direitos morais); LGPD. "a voz não pode ser vendida “para sempre” em uma cláusula genérica… a autorização precisa ser delimitada." Contexto: campanha Dublagem Viva (jan/2024); **PL 4.041/2025** sobre IA na dublagem em tramitação. — [ndgames.com.br](https://www.ndgames.com.br/noticias/clonagem-de-voz-por-ia-lei-dubladores/)
- [RESUMO-DE-BUSCA] PL 2338/2023 (Marco Legal da IA) aprovado no Senado em dez/2024, ainda sem votação final na Câmara (última tramitação vista: set/2026). — [tyna.com.br](https://tyna.com.br/pl-2338/); [mabex.online](https://mabex.online/marco-legal-ia-pl-2338/) (não abertos)

### Inferences
- Para trilha de obra comercial hoje, Eleven Music e Lyria têm o caminho mais simples (arquivo exportável + termos que citam filme/TV, no caso da ElevenLabs); no Suno, cada faixa usada precisa de um download oficial feito com plano Pro/Premier ativo (20 ou 60 por mês) e não pode vir de remix de terceiros; Udio não é utilizável.
- Guardar por faixa: plano na data, comprovante do download oficial, prompt sem nomes de artistas.
- Voz de personagem: Voice Design (voz sintética sem pessoa real) evita a questão de consentimento; ator real exige termo específico (finalidade, prazo, território, réplica digital) e, para PVC, que o próprio ator crie, verifique e compartilhe o clone.
- Como a Suno e o Google marcam o áudio (fingerprint/SynthID) e a Suno proíbe removê-los, não tentar "limpar" a origem.

### Gaps
- Não li a tabela "Music Commercial Rights" linha a linha (qual plano cobre TV, cinema, anúncio, streaming); verificar antes de contratar.
- Termos comerciais de Lyria, MiniMax, Fish (uso comercial), sync.so, Kling para a obra final não lidos.
- Status atual do PL 2338/2023 e do PL 4.041/2025 não conferido no site da Câmara.
- Termos de uso gerais da ElevenLabs por plano (uso comercial de TTS/SFX no plano gratuito vs. pago) não abertos.
