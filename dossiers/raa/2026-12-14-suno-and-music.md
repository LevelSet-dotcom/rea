# Suno and music: what it is, how it works, and what music is made of

RAA dossier, first real subject. Method: `reverse-analyze-anything` version 2
(`.agents/skills/reverse-analyze-anything/`). Evidence gathered 2026-12-14.
Every fact about Suno is dated, because the product changes monthly (see S3
under [Method signals](#method-signals-for-self-review)).

## Answer

1. **Suno as an application.** Suno is a hosted service: a browser and mobile
   client sends a text brief (style tags, lyrics or a plain description, plus
   optional audio, voice, persona or custom model) to a server-side
   generator, then runs a set of analysis and editing services over the
   result (lyric alignment, downbeats, section detection, stems, Studio
   projects, WAV export) (E1 to E9, observed; E10, inferred). The part that
   does the work, the model, is not observable from outside; everything
   visible is the packaging layer around it (U1). Weakest label: inferred.
2. **How AI music generation works.** The published lineage, Suno's own Bark
   and comparable open models, turns audio into a stream of discrete codec
   tokens (Bark: 6 kbps, about 235 times smaller than CD audio) and trains a
   transformer to predict the next token, conditioned on text (E12 to E17,
   observed and derived). Suno's founders describe their commercial models the
   same way (E11, external testimony), but no current architecture is
   published (U1). Weakest label: inferred for Suno, observed for the lineage.
3. **What music is made of.** Music is organized sound: periodic pressure
   waves heard as pitch, nested inside slower periodicities heard as beat,
   bar, phrase and section, shaped by tuning systems, harmony, timbre and
   production, and carried by a social system of authorship and rights
   (E20 to E33). The nesting of periodicities is a real recurrence across
   about six orders of magnitude in time, with a break near 20 Hz where
   repetition stops being heard as pitch and starts being heard as rhythm
   (R1, observed and derived). Weakest label: inferred (the definition of
   music itself stays open, U6).
4. **How the two meet.** A model like Suno's learns the statistics of the
   whole level stack at once from recordings, without explicit music theory
   (E11), and its client then re-imposes the stack from outside: sections,
   downbeats, stems, aligned lyrics, MIDI (E5 to E7). The mapping "music
   generation is language modeling" is exact for the training objective and
   only an analogy for meaning (M1). Weakest label: inferred.

The legal and economic layer is now part of what Suno is: licensing
settlements with Warner, BMG and Believe, open suits from UMG, Sony and
others, download caps and a model family rebuilt in September 2026 (E34 to
E41). Who owns what in an output remains unresolved (U4, U5).

## Subject identity

- **Subject A:** Suno, the hosted AI music service (suno.com and its apps),
  as observable on 2026-12-14. Current public model family: v6, v6-wild,
  v6-mini (E34).
- **Subject B:** AI music generation as a technique (text-to-music by
  generative models), as published.
- **Subject C:** music, physically and conceptually: acoustics, perception,
  theory, structure, production, and its social system.
- **Questions:**
  - Q1. What is Suno made of as an application, and how does an input become
    a song?
  - Q2. How does AI music generation work underneath?
  - Q3. What is music made of, at every level?
  - Q4. How do Suno's model and music's own structure relate, and what does
    the model leave out?
- **Boundary:** in scope are the public client, its observable API surface,
  published research, company statements, court and press record. Out of
  scope: Suno's servers, weights and training data (not reachable), and any
  person's own music system (handled in a separate thread).
- **Routes and lenses:**
  - Software (REA's territory) for Subject A. REA's own tools were not run;
    the client was observed read-only in a browser, using REA's method
    (inventory first, provenance, no claims beyond the observed boundary).
    See S1.
  - Physical systems (acoustics) and living systems (hearing) for Subject C.
  - Formal systems (tuning and interval arithmetic) for Subject C.
  - Concepts and arguments (what counts as music, as authorship) for C and A.
  - Social, economic and institutional systems (rights, licensing,
    distribution) for A and C.

## Level stack

### Subject A: Suno, the application

| Level                    | Parts                                                                                                                                                              | Key relations and flows                                                                                     | Invariants and constraints                                                  | Evidence    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------- |
| Larger system            | Record labels, publishers, collecting societies, streaming services, distributors, courts                                                                          | Licences and lawsuits flow in; songs flow out to DSPs through distributors                                  | Copyright in compositions and recordings; distributor policies on AI tracks | E34 to E42  |
| Service                  | Web app, iOS and Android apps, Studio (browser DAW), MCP connector (beta)                                                                                          | Users send briefs and media; receive clips, stems, projects, video                                          | Credits and plan tiers; monthly download caps                               | E1, E8, E37 |
| Client surface           | About 277 distinct `/api/...` paths in 157 first-party scripts, grouped into about 60 families                                                                     | Browser talks to `suno.com/a/api` and `studio-api.prod.suno.com`; auth through Clerk (`clerk.suno.com`)     | Account-gated; no public, documented API (partner programme only, E9)       | E1, E2      |
| Generation request       | Fields: `mv` (model), `tags`, `negative_tags`, `gpt_description_prompt`, `make_instrumental`, `persona_id`, `custom_model_id`, `vocal_gender`, sliders and weights | Brief plus optional conditioning clips (`cover_clip_id`, `continue_clip_id`, `artist_clip_id`) go to server | One request per `transaction_uuid`                                          | E3          |
| Model                    | Server-side generator; client knows model IDs `chirp-v3-0` to `chirp-v4-5-plus` and codenames `chirp-auk`, `-bluejay`, `-crow`                                     | Not observable                                                                                              | Unknown                                                                     | E4, E11, U1 |
| Post-generation analysis | Aligned lyrics (v2, v3), downbeats, novelty sections, waveform aggregates, stems, WAV conversion, upsample                                                         | Each is a separate call on a finished clip                                                                  | Works on the rendered audio, not on a symbolic score                        | E5, E6, E7  |
| Editing and assembly     | Extend (`continue_at`), infill (`infill_start_s`, `infill_end_s`), concat, crop, fade, Studio projects and revisions, MIDI upload                                  | Long songs are built from clips joined at time points; Studio holds multitrack projects with revisions      | Edits create new versions; originals are kept (release note, 2026-12-07)    | E3, E6, E8  |

### Subject C: music

| Level                      | Parts                                                                    | Key relations and flows                                         | Invariants and constraints                                                           | Evidence      |
| -------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------- |
| Social system              | Writers, performers, producers, labels, publishers, listeners, platforms | Money flows back as royalties along two separate rights chains  | Two copyrights in a recorded song: the composition and the sound recording           | E32, E33      |
| Song form                  | Sections: intro, verse, pre-chorus, chorus, bridge, outro                | Repetition with variation; contrast between sections            | Genre conventions (not laws)                                                         | E28           |
| Phrase and bar             | Phrases of commonly 4 or 8 bars; bars of a time signature                | Hierarchical grouping of beats                                  | Meter as nested regular grid                                                         | E27, E28      |
| Beat and rhythm            | Pulse, about 0.3 to 1.5 seconds per beat in most popular music           | Onsets cluster on and between beats                             | Perceived pulse range limited by human timing                                        | E26           |
| Note, chord, key           | Pitches, intervals, chords, scales                                       | Harmony: simultaneous intervals; melody: successive ones        | In 12-tone equal temperament, every semitone is the ratio 2^(1/12)                   | E23, E24, E25 |
| Tone                       | Fundamental plus overtones; envelope                                     | Timbre is the overtone spectrum and its change over time        | Harmonic sounds have partials at integer multiples of the fundamental                | E21, E22      |
| Sound                      | Pressure waves in air                                                    | Source vibrates, air carries, ear transduces                    | Human hearing roughly 20 Hz to 20 kHz                                                | E20           |
| Production (cross-cutting) | Recording, editing, mixing (EQ, compression, reverb), mastering          | Shapes timbre, balance, space and loudness of every level above | Streaming loudness normalization (around −14 LUFS on several services) caps "louder" | E31           |

## Mechanism

### How an input becomes a song in Suno (Q1)

Rebuilt from the observed client surface (E1 to E8), Suno's own statements
(E11) and the published lineage (E12 to E17). Steps 3 and 4 are inferred;
the server is not observable.

1. **Brief.** The person writes style tags (with `negative_tags` to exclude
   styles), lyrics, or a plain description. A description goes in
   `gpt_description_prompt`, which suggests a language model writes the lyrics
   and tags from it (E3; inferred from the field name). Suno also ships its own
   lyric tools (ReMi in 2024, Lyricist in 2026, E8).
2. **Conditioning.** Optional inputs narrow the output: an uploaded or recorded
   audio clip, a voice or persona, a custom model trained on six or more of
   the person's tracks, a cover source clip, sliders (`weirdness`,
   `style_weight`, `audio_weight`) and vocal gender (E3, E8).
3. **Generation.** A server-side model turns the brief into audio. Suno's CEO
   describes this as a transformer predicting "the next tiny little bit of
   audio" over discrete audio tokens, with no hand-coded music or phoneme
   rules (E11). The model ID travels as `mv` (E3, E4).
4. **Decoding.** Tokens become a waveform through a codec decoder (inferred
   from E12, E13; Suno does not say).
5. **Analysis of the result.** The finished clip is analysed like any
   recording: word-level lyric alignment, downbeat tracking, novelty-based
   section detection, waveform summaries, and source separation into stems
   (E5, E7). Novelty-based segmentation is a standard music-information-retrieval
   method (E29).
6. **Editing and assembly.** Clips are extended from a time point, sections
   are replaced by infill, clips are concatenated, cropped and faded, or opened
   as multitrack Studio projects with MIDI, effects and automation (E3, E6,
   E8).
7. **Export.** Downloads (MP3 and WAV), video, and sharing, within plan
   download caps (E6, E37).

The rebuilt shape is a **generate-then-analyse loop**: the model produces a
flat audio recording, and the product recovers music's structure from that
recording so the person can edit by sections, beats, stems and lines.

### How AI music generation works (Q2)

The published, checkable lineage (E12 to E19):

1. **Tokenize.** A neural audio codec (EnCodec in Bark and MusicGen) compresses
   audio into frames, each described by several codebook indices from a
   residual vector quantizer: the first codebook captures the coarse shape, and
   each further codebook encodes what the previous ones missed (E12, E14).
2. **Model.** A GPT-style transformer is trained to predict the next token
   given all previous tokens and a text conditioning signal (T5 embeddings in
   MusicGen; text tokens in Bark) (E12, E14).
3. **Stage or interleave.** Bark predicts in three stages: text to
   "semantic" tokens (49.9 per second, 10,000-word vocabulary), then two
   coarse codebooks, then the remaining fine codebooks (E13). MusicGen predicts
   four codebooks in one pass using a delay pattern, so 30 seconds is 1,500
   steps (E14).
4. **Decode.** The codec decoder turns the predicted codes back into a
   waveform (E12, E14).
5. **Control.** Melody can be imposed by conditioning on a chromagram
   (pitch-class energy over time) (E15). Length is handled by extending:
   generate, then continue from a time point (E3, E14).

Bit-rate arithmetic shows why tokenization is the heart of it: Bark's 8
codebooks × 10 bits × 75 frames per second is 6 kbps, about 1/235 of CD audio
(1,411.2 kbps); MusicGen's 4 × 11 bits × 50 is 2.2 kbps, about 1/640 (E16,
derived). A three-minute song at MusicGen's rate is 9,000 autoregressive
steps (E17, derived), which is why long-range form is hard for these models
and why products extend and stitch.

## Evidence

Sources were read on 2026-12-14 unless the row says otherwise.

### Suno, the application

| ID  | Claim                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Label    | Authority          | Method                                           | Source                                                                                                                | Conditions and limits                                                                                                                                                      | Links |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------ | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| E1  | The `suno.com/create` page loaded 157 first-party scripts containing about 277 distinct `/api/...` path strings in about 60 families, including `generate`, `gen`, `studio`, `uploads`, `custom-model`, `persona`, `edit`, `clip`, `video_gen`, `visual`, `billing`.                                                                                                                                                                                                                               | observed | primary-object     | String extraction from the loaded client bundles | suno.com client, 2026-12-14                                                                                           | Strings only; a path in a bundle may be unused or dead. Server routes not called by this client are invisible. Read in a signed-in browser, read-only.                     |       |
| E2  | Client bundles reference `studio-api.prod.suno.com`, `clerk.suno.com` and `auth.suno.com`, CDNs `cdn1.suno.ai`, `cdn2.suno.ai`, `cdn-o.suno.com`, and a host prefix `suno-ai--orpheus-`.                                                                                                                                                                                                                                                                                                           | observed | primary-object     | Same                                             | Same                                                                                                                  | Hosts named in code; not all were contacted.                                                                                                                               |       |
| E3  | Generation-related field names present in the client: `mv`, `tags`, `negative_tags`, `gpt_description_prompt`, `make_instrumental`, `persona_id`, `custom_model_id`, `artist_clip_id`, `cover_clip_id`, `continue_clip_id`, `continue_at`, `infill_start_s`, `infill_end_s`, `weirdness`, `style_weight`, `audio_weight`, `vocal_gender`, `control_sliders`, `create_mode`, `generation_type`, `transaction_uuid`. Generation paths: `generate/v2-web`, `generate/concat/v2`, `generate/upsample`. | observed | primary-object     | Targeted string search in the same bundles       | Same                                                                                                                  | Presence of a name, not its request shape or meaning. No generation request was sent, so payloads were not observed.                                                       |       |
| E4  | Model ID strings in the client: `chirp-v3-0`, `chirp-v3-5`, `chirp-v3-5-b`, `chirp-v3-5-tau`, `chirp-v4`, `chirp-v4-tau`, `chirp-v4-5`, `chirp-v4-5-plus`, `chirp-auk`, `chirp-auk-turbo`, `chirp-auk-infill`, `chirp-bluejay`, `chirp-crow`. The create form shows a "v6 Model" selector.                                                                                                                                                                                                         | observed | primary-object     | Same; accessible names of form controls          | Same                                                                                                                  | Which codename is which public version is not stated in the client (U3).                                                                                                   |       |
| E5  | Per-clip analysis endpoints: `gen/{clip_id}/aligned_lyrics/v2` and `/v3`, `gen/{clip_id}/downbeats`, `gen/{clip_id}/novelty-sections`, `gen/{clip_id}/waveform-aggregates`, `clip/{clip_id}/stems`.                                                                                                                                                                                                                                                                                                | observed | primary-object     | Same                                             | Same                                                                                                                  | Names only.                                                                                                                                                                |       |
| E6  | Editing, export and project endpoints: `edit/crop/{clip_id}`, `edit/fade/{clip_id}`, `gen/{clip_id}/convert_wav`, `gen/{clip_id}/wav_file`, `download/clip/{clip_id}`, `studio/create-project`, `studio/save-project`, `studio/project_revision/{revision_id}/clone`, `studio/render-state-multitrack`, `uploads/audio`, `uploads/midi`, `uploads/video`, `uploads/image`.                                                                                                                         | observed | primary-object     | Same                                             | Same                                                                                                                  | Names only.                                                                                                                                                                |       |
| E7  | Suno's release notes list stem separation with "Split from Mix" and "Advanced Split (about 100 instruments)" (2026-06-11), and 12-stem extraction (2025-06-03).                                                                                                                                                                                                                                                                                                                                    | observed | external-testimony | Reading the vendor's own notes                   | [suno.com/release-notes](https://suno.com/release-notes)                                                              | Vendor's description of its features.                                                                                                                                      |       |
| E8  | Dated features from release notes: Personas (2024-10-31), v4 with ReMi lyrics (2024-11-19), v5 and remaster (2025-09-23), Studio for Premier (2025-09-25), v5.5 with Voices and Custom Models trained on 6+ tracks (2026-03-26), Studio 2.0 with MIDI and automation (2026-08-13), v6 family (2026-09-09), Speech beta (2026-10-01), Suno MCP beta (2026-10-28), Visuals (2026-11-17), Edit Lyrics saves a new version (2026-12-07).                                                               | observed | external-testimony | Same                                             | Same                                                                                                                  | As of 2026-12-14.                                                                                                                                                          |       |
| E9  | Suno has no public developer API; in July 2026 its CPO said it is "exploring" one, starting with "a curated group of partners". Unofficial wrappers exist.                                                                                                                                                                                                                                                                                                                                         | observed | external-testimony | Press report of an executive statement           | [Digital Music News, 2026-07-03](https://www.digitalmusicnews.com/2026/07/03/suno-is-opening-an-api-partner-program/) | Status after July 2026 not confirmed (U7). The MCP connector (E8) is a separate, end-user integration.                                                                     |       |
| E10 | Suno's product is a generate-then-analyse loop: the model emits flat audio and separate services recover beats, sections, lyrics timing and stems from it.                                                                                                                                                                                                                                                                                                                                         | inferred | analyst-inference  | Reading E3 to E7 together                        | This dossier                                                                                                          | Wrong if the generator emits structure (for example section boundaries or stems) directly and these endpoints only serve stored results. Not distinguishable from outside. | E3–E7 |
| E11 | Suno's CEO (March 2024): they prefer transformers; the model predicts "the next tiny little bit of audio"; the key work is tokenizing audio into discrete representations similar to open-source approaches; they avoid hard-coded music or phoneme rules; models skew small for streaming speed; training includes non-music vocals.                                                                                                                                                              | observed | external-testimony | Podcast interview                                | [Latent Space, 2024-03-14](https://latent.space/p/suno)                                                               | Describes the v3 era. Nothing published confirms that v5 or v6 keep this design (U1).                                                                                      |       |

### AI music generation, the published lineage

| ID  | Claim                                                                                                                                                                                            | Label    | Authority          | Method                           | Source                                                                                                                                                                                                                                                                                      | Conditions and limits                                                                                | Links    |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- | ------------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | -------- |
| E12 | Bark (Suno, April 2023) is a GPT-style text-to-audio model "similar to AudioLM and Vall-E" using quantized EnCodec audio, with no intermediate phonemes.                                         | observed | primary-object     | Reading the published repo       | [suno-ai/bark README](https://github.com/suno-ai/bark)                                                                                                                                                                                                                                      | Bark is a speech-first model, not Suno's music model.                                                |          |
| E13 | Bark's code fixes: semantic tokens at 49.9 Hz with a 10,000 vocabulary; EnCodec 24 kHz model; codebook size 1,024; 2 coarse and 8 total codebooks at 75 Hz.                                      | observed | primary-object     | Reading source constants         | [bark/generation.py](https://github.com/suno-ai/bark/blob/main/bark/generation.py)                                                                                                                                                                                                          | Constants of the released code.                                                                      |          |
| E14 | MusicGen: EnCodec at 32 kHz, 50 Hz frames, 4 codebooks of 2,048; delay interleaving so 30 s is 1,500 steps; T5 text conditioning; 300M to 3.3B parameters; about 20,000 hours of licensed music. | observed | reference-record   | Reading the paper                | [Copet et al. 2023, arXiv 2306.05284](https://arxiv.org/abs/2306.05284)                                                                                                                                                                                                                     | Meta's model, shown as a public analogue of the technique.                                           |          |
| E15 | MusicGen conditions on melody with a quantized chromagram fed as a prefix.                                                                                                                       | observed | reference-record   | Same                             | Same                                                                                                                                                                                                                                                                                        |                                                                                                      |          |
| E16 | Bark codes carry 8 × 10 bits × 75 Hz = 6 kbps (about 1/235 of 1,411.2 kbps CD audio); MusicGen's 4 × 11 bits × 50 Hz = 2.2 kbps (about 1/640).                                                   | derived  | formal-system      | Arithmetic                       | From E13, E14; CD rate 44,100 × 16 × 2                                                                                                                                                                                                                                                      | Raw code rate before any entropy coding.                                                             | E13, E14 |
| E17 | Three minutes at MusicGen's step rate is 9,000 autoregressive steps.                                                                                                                             | derived  | formal-system      | Arithmetic                       | From E14                                                                                                                                                                                                                                                                                    |                                                                                                      | E14      |
| E18 | MusicLM (Google, 2023) also models music as hierarchical discrete tokens (semantic, then acoustic), conditioned on a joint music-text embedding.                                                 | observed | reference-record   | Reading the paper                | [Agostinelli et al. 2023, arXiv 2301.11325](https://arxiv.org/abs/2301.11325)                                                                                                                                                                                                               |                                                                                                      |          |
| E19 | Deezer reported AI-generated tracks at 44% of daily deliveries (April 2026, with about 1 to 3% of streams) and over 50%, about 90,000 a day (June 2026 peak).                                    | observed | external-testimony | Press reports of company figures | [TechCrunch, 2026-07-21](https://techcrunch.com/2026/07/21/music-streamer-deezer-says-more-than-50-of-daily-uploads-are-ai-generated/); [AlternativeTo, 2026-04](https://alternativeto.net/news/2026/4/deezer-says-44-of-daily-uploads-are-ai-generated-but-only-represent-1-3-of-streams/) | Deezer's own detector; TechCrunch's body text says "downloads" where the headline says uploads (U8). |          |

### Music

Rows E20 to E31 are standard reference knowledge, checkable in any acoustics,
psychoacoustics or theory textbook (for example Rossing, _The Science of
Sound_; Moore, _An Introduction to the Psychology of Hearing_). A real
follow-up should cite pages; they are not re-verified here.

| ID  | Claim                                                                                                                                                                                                                            | Label    | Authority             | Method                  | Source                                                                                                  | Conditions and limits                                                          | Links |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | --------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ----- |
| E20 | Sound is a pressure wave; young adult hearing spans roughly 20 Hz to 20 kHz, narrowing with age.                                                                                                                                 | observed | reference-record      | Measurement             | Acoustics and audiology texts                                                                           | Population range; individuals differ.                                          |       |
| E21 | Pitched instruments and voices produce partials near integer multiples of a fundamental (the harmonic series); bells and drums are largely inharmonic.                                                                           | observed | controlled-experiment | Spectral measurement    | Same                                                                                                    | Strings show slight inharmonicity (piano stretch tuning).                      |       |
| E22 | Timbre depends on the spectrum of partials and how it changes over time (attack, decay).                                                                                                                                         | observed | controlled-experiment | Listening experiments   | Psychoacoustics texts                                                                                   |                                                                                |       |
| E23 | In 12-tone equal temperament each semitone is 2^(1/12) ≈ 1.05946; an octave is 2:1.                                                                                                                                              | observed | formal-system         | Definition              | Tuning theory                                                                                           | One tuning among many (just intonation, maqam, gamelan tunings).               |       |
| E24 | The equal-tempered fifth (700 cents) is 1.955 cents narrower than the just 3:2 fifth (701.955 cents); the tempered major third (400 cents) is 13.686 cents wider than 5:4 (386.314 cents).                                       | derived  | formal-system         | 1200·log2(ratio)        | From E23                                                                                                |                                                                                | E23   |
| E25 | Intervals whose partials coincide (octave, fifth) are generally judged smoother; but preference for consonance varies by culture: the Tsimane' of Bolivia showed no preference in one study.                                     | observed | controlled-experiment | Cross-cultural testing  | McDermott et al., _Nature_ 535 (2016)                                                                   | Physics sets roughness; liking is partly learned.                              |       |
| E26 | Below roughly 20 Hz a repeating click is heard as a series of events (rhythm); above it, as a pitch.                                                                                                                             | observed | controlled-experiment | Listening experiments   | Psychoacoustics texts                                                                                   | Transition is gradual, not a sharp line.                                       |       |
| E27 | Western popular music is commonly organised in metres of 4 beats per bar and phrases of 4 or 8 bars.                                                                                                                             | observed | reference-record      | Corpus and theory texts | Music theory texts                                                                                      | Convention, not law; many traditions use other metres and additive rhythms.    |       |
| E28 | Popular song form uses repeated sections (verse, chorus, bridge) with repetition plus contrast.                                                                                                                                  | observed | reference-record      | Same                    | Same                                                                                                    | Genre-dependent.                                                               |       |
| E29 | Novelty-based segmentation finds section boundaries as peaks in a novelty curve computed from a self-similarity matrix.                                                                                                          | observed | reference-record      | Reading the method      | Foote, "Automatic audio segmentation using a measure of audio novelty", ICME 2000                       | Names a method; does not show Suno uses this exact algorithm (see E5, E10).    |       |
| E30 | Music has no single cross-cultural definition; ethnomusicology treats "music" as a category that cultures draw differently.                                                                                                      | observed | reference-record      | Comparative study       | Ethnomusicology literature (for example Nettl, _The Study of Ethnomusicology_)                          | Feeds U6.                                                                      |       |
| E31 | Several streaming services normalise playback loudness, commonly to around −14 LUFS integrated, so mastering louder than the target buys no playback loudness there.                                                             | observed | external-testimony    | Platform documentation  | Platform loudness documentation (Spotify for Artists, YouTube)                                          | Targets differ by service and setting; check the current value before relying. |       |
| E32 | A recorded song carries two copyrights: one in the musical work (composition and lyrics) and one in the sound recording.                                                                                                         | observed | reference-record      | Law                     | U.S. Copyright Office Circular 56A                                                                      | U.S. framing; other countries differ in detail.                                |       |
| E33 | The U.S. Copyright Office's position is that copyright requires human authorship; prompts alone generally do not make the prompter the author of AI output, while human selection, arrangement or modification can be protected. | observed | reference-record      | Agency report           | U.S. Copyright Office, _Copyright and Artificial Intelligence, Part 2: Copyrightability_ (January 2025) | U.S. only; courts and other countries may differ (U5).                         |       |

### Legal and economic record

| ID  | Claim                                                                                                                                                                                                                                                    | Label    | Authority          | Method                             | Source                                                                                                                         | Conditions and limits                             | Links |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------ | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- | ----- |
| E34 | v6, v6-wild and v6-mini launched 2026-09-09; v6 and v6-wild are paid-only; earlier models were retired the same day.                                                                                                                                     | observed | external-testimony | Vendor notes; encyclopedia summary | [Release notes](https://suno.com/release-notes); [Wikipedia: Suno](<https://en.wikipedia.org/wiki/Suno_(platform)>)            | Older model IDs still appear in the client (E4).  |       |
| E35 | Warner Music Group settled with Suno in November 2025 and licensed it (artist opt-in, compensation); Suno acquired Songkick from WMG. BMG (August 2026) and Believe (2026-09-08) also signed.                                                            | observed | reference-record   | Encyclopedia summary of press      | Wikipedia: Suno; [Digital Music News, 2025-12-22](https://www.digitalmusicnews.com/2025/12/22/suno-warner-music-deal-changes/) | Deal terms are private.                           |       |
| E36 | UMG and Sony remain plaintiffs (original June 2024 RIAA-led suit; second suit 2026-09-18 over 60,202 recordings and v6). Other actions: GEMA won in Munich (2026-07-31), Koda, SOCAN, Round Hill, a proposed artist class action over name and likeness. | observed | reference-record   | Same                               | Wikipedia: Suno                                                                                                                | Pending matters; outcomes unknown.                |       |
| E37 | Monthly download caps from 2026-09-03: 20 songs on Pro, 60 on Premier; Studio exports on Premier uncapped.                                                                                                                                               | observed | reference-record   | Same                               | Wikipedia: Suno; [Mubert summary](https://mubert.com/blog/suno-download-caps)                                                  | Plans change; check current terms.                |       |
| E38 | In its September 2026 answer, Suno admitted obtaining YouTube audio for training using yt-dlp, and pleaded fair use.                                                                                                                                     | observed | reference-record   | Same                               | Wikipedia: Suno (citing the court filing)                                                                                      | A pleading is a party's statement, not a finding. |       |
| E39 | Suno said on 2026-09-09 that v6 was trained from scratch on licensed partner data and user preference data, not user uploads.                                                                                                                            | observed | external-testimony | Same                               | Wikipedia: Suno                                                                                                                | Contradicted in part by E40.                      |       |
| E40 | Suno told Music Business Worldwide on 2026-09-22 that v6 was trained on user "creations".                                                                                                                                                                | observed | external-testimony | Same                               | Wikipedia: Suno                                                                                                                | Contradicts E39 in part (U2).                     |       |
| E41 | 404 Media reported (2026-07-15) leaked data showing scraping from YouTube Music and other sources for training.                                                                                                                                          | observed | external-testimony | Press report of leaked material    | Wikipedia: Suno, citing 404 Media                                                                                              | Second-hand account of a leak.                    |       |
| E42 | Believe had blocked distribution of tracks from unlicensed AI platforms since April 2026, before its Suno partnership.                                                                                                                                   | observed | reference-record   | Same                               | Wikipedia: Suno                                                                                                                |                                                   |       |

## Cross-domain mappings

| ID  | Source → target                                                        | Correspondence                                                                                                                                                        | Preserved                                                                              | Breaks                                                                                                                         | Strength                                                         | Prediction                                                                                                                                                        |
| --- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M1  | Language modeling → music generation (E11 to E14)                      | Word token ↔ codec frame code; vocabulary ↔ codebook; next-word prediction ↔ next-code prediction; prompt ↔ text conditioning; context window ↔ audio span            | The training objective and sampling procedure are the same mathematics                 | Codes carry no stable meaning; several codebooks per frame; far more steps per second than words; no symbolic grammar of form  | `identity` for the objective; `analogy` for structure (inferred) | Failures will look like language-model failures: loss of long-range coherence beyond the effective context, and rare lyric words mis-sung (no phoneme model, E11) |
| M2  | Human song production roles → Suno's request fields (E3, E8)           | Songwriter ↔ lyrics or `gpt_description_prompt`; producer brief ↔ `tags`, `negative_tags`; vocalist ↔ persona, voice, `vocal_gender`; engineer ↔ Studio, stems, fades | The division of labour into what (lyrics), how it sounds (style) and who sings (voice) | One model does all roles jointly, so changing "style" can change melody and lyrics delivery too; no separate composition stage | `analogy`                                                        | Edits aimed at one role (style only) will often move other roles too, unless done by infill or Studio on stems                                                    |
| M3  | Residual vector quantization → progressive refinement (coarse-to-fine) | First codebook ↔ coarse approximation; later codebooks ↔ residual detail                                                                                              | Each stage encodes the error of the previous stages                                    | Learned, not fixed basis (unlike Fourier or JPEG coefficients)                                                                 | `analogy`                                                        | Dropping later codebooks degrades fine timbre before rhythm and melody (Bark's staged design relies on this, E13)                                                 |

## Recurrences across levels

- **R1. Nested periodicity.** Waveform cycles (about 0.05 to 50 ms) inside
  beats (about 0.3 to 1.5 s) inside bars inside phrases (4 or 8 bars) inside
  sections inside a song (E20, E26 to E28). The same periodic grouping, at
  about six orders of magnitude in time. **Break scale:** near 20 Hz the
  perception changes kind, from pitch to rhythm (E26); above the section level
  the pattern stops being periodic and becomes form (repetition with contrast,
  E28). Label: observed at each level; the claim that it is one pattern is
  inferred.
- **R2. Coarse-to-fine hierarchy in the generator.** Bark's semantic → coarse
  → fine stages (E13), MusicLM's semantic → acoustic (E18), and RVQ inside each
  frame (M3). The model mirrors R1's top-down nesting in its own tokens.
  **Break scale:** inside one codec frame (13 to 20 ms) there is no further
  hierarchy; long-range form above the model's span is handled outside the
  model (extend, concat, E3, E6).
- **R3. Structure recovered after the fact.** Suno recovers beats, sections,
  lines and stems from finished audio (E5, E7, E10); a human listener does the
  same (E26 to E28). Label: inferred.

## Unknowns

| ID  | Question                                                                                                | Status       | Severity | For / against                                                               | Would settle it                                                                                                    | Next probe                                                                                                             |
| --- | ------------------------------------------------------------------------------------------------------- | ------------ | -------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| U1  | What is v6's architecture (pure autoregressive transformer, diffusion, or hybrid; which codec)?         | blocked      | high     | For transformer: E11 (2024). Against: none public                           | `primary-object` (weights or paper) or `external-testimony` from Suno at v6                                        | Watch for a Suno technical report, patent filings, or court exhibits in the UMG/Sony cases                             |
| U2  | What was v6 trained on?                                                                                 | contradicted | high     | E39 vs E40; background E38, E41                                             | Court findings or a Suno data statement that reconciles E39 and E40                                                | Follow the D. Mass. dockets; Suno statements                                                                           |
| U3  | Which internal codename (`auk`, `bluejay`, `crow`) is which public model version?                       | open         | low      | E4                                                                          | `primary-object`: the `mv` value in a real generation request for each selected model                              | With the person's consent, record the `mv` value sent when each model is selected (one generation each spends credits) |
| U4  | Do outputs reproduce identifiable training recordings?                                                  | open         | high     | Plaintiffs allege it; Suno disputes                                         | `controlled-experiment`: similarity tests of many outputs against a reference catalogue                            | Read published expert reports or exhibits when they appear                                                             |
| U5  | Who owns a Suno output, and is it protectable?                                                          | open         | high     | E32, E33; Suno's terms (not read)                                           | Suno's current terms of service plus a court ruling on AI-assisted works                                           | Read Suno's terms and plan rights; follow U.S. Copyright Office registrations of AI-assisted songs                     |
| U6  | What is music, as a category?                                                                           | blocked      | low      | E30, E25                                                                    | No single method settles it; each field counts different authority (acoustics, ethnomusicology, philosophy of art) | Record which definition a given question needs, instead of settling the general one                                    |
| U7  | Is there an official developer API now?                                                                 | open         | medium   | E9 (July 2026); the MCP beta (E8) suggests integration exists for end users | Suno developer documentation                                                                                       | Check suno.com and Suno help pages for API docs                                                                        |
| U8  | Are Deezer's figures uploads or downloads, and how good is its detector?                                | open         | low      | E19                                                                         | Deezer's own newsroom post and detector evaluation                                                                 | Read the Deezer newsroom page directly (blocked by a redirect from this environment)                                   |
| U9  | Do the server analysis endpoints (E5) run on generated audio, or does the generator emit the structure? | open         | medium   | E10                                                                         | `controlled-experiment`: compare downbeats and sections for an uploaded human recording vs a generated clip        | With the person's consent, upload a known recording and compare                                                        |

## Reconstruction and check

Rebuilt model (rule set):

1. Suno = brief → (optional lyric LLM) → server generator over discrete audio
   tokens → codec decoder → flat audio → analysis services → editing → export.
2. Long form is built by extension and stitching, not by a single pass.
3. Structure the person edits (sections, beats, stems, lines) is recovered
   from audio after generation.

Declared predictions and status:

- **P1.** The client exposes a way to continue from a time point and to join
  clips. **Consistent** with E3 and E6, but those were used to build rule 2,
  so this is not an independent check.
- **P2.** Stems come from separation of a mixed recording rather than from
  separate generated tracks. **Consistent** with E7 ("Split from Mix"),
  which was not used to build rule 3. Partial independent support.
- **P3.** Section and beat analysis also works on uploaded human recordings.
  **Unchecked** (U9).
- **P4.** Rare or invented words in lyrics are mis-sung more often than common
  words (from M1 and E11). **Unchecked**; needs a listening test.

A pass here covers only P1 and P2, and P1 is weak.

## Question accounting

- **Q1 (Suno as an application):** partially answered. Client surface and
  flow: E1 to E8. Server and model: blocked (U1, U3, U9).
- **Q2 (how generation works):** answered for the published lineage (E12 to
  E18); partially for Suno itself (E11, U1).
- **Q3 (what music is made of):** answered at the level of a summary (E20 to
  E33, R1); the general definition stays open by nature (U6).
- **Q4 (how they relate):** partially answered (M1 to M3, R2, R3); the
  predictions P3 and P4 are unchecked.

## Method signals for self-review

Recorded for RAA's next [self-review](../../.agents/skills/reverse-analyze-anything/references/self-review.md).
These are observations from one dossier; per the self-review rules, most
should wait for a second instance before changing the method.

- **S1. Hosted services fall between routes.** The software route says "hand
  off to REA", but REA works on shipped artifacts. For a hosted service only
  the client is a shipped artifact; the part that does the work is on a
  server. The analysis had to record the client as a packaging layer and send
  the model to the unknown register. A sub-route for hosted services (observe
  client, document contract, treat server as testimony-only) may be warranted.
- **S2. Authority classes were coarse for the legal record.** A party's
  pleading (E38), a vendor's statement to the press (E39, E40), a press report
  of leaked data (E41) and an encyclopedia summary of all of them were forced
  into `external-testimony` or `reference-record`. A pleading's admission
  against interest carries different weight from marketing. Watch for this
  with self-analysis U2.
- **S3. No observed-at date.** Facts about a fast-changing subject expire. The
  evidence model has `conditions` but no "as of" field, so every Suno row
  needed a date written into the claim or source. Candidate change: an
  optional `observed_at` field.
- **S4. Same source, changing story.** The contradictions rule assumes two
  sources. E39 and E40 are the same source two weeks apart. The rule worked
  when applied as written, but the template has no place for "superseded by".
- **S5. No storage convention for dossiers.** RAA says to write a dossier but
  not where. This one is at `dossiers/raa/`; the skill should name a place so
  self-review can find "recent dossiers".
- **S6. Taste has no label.** Whether a Suno song is good, or sounds human, is
  a `first-person-report` at best; the dossier avoided it rather than labelling
  it. Not a defect yet, but subjects in the arts will keep raising it.
- **S7. Cost.** Three subjects in one dossier produced long tables. Summary
  first held, but a dossier per subject (Suno, AI generation, music) linked by
  mappings might read better.
- **S8. Authority over the subject.** Observation used the person's signed-in
  browser, read-only, and sent no generation. Probes U3 and U9 would spend
  credits and create content in the person's account, so they wait for
  consent. The scope rule covered this well.
