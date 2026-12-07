# Approved introductions for random-access episodes

**Editorial status:** Both explanations below were explicitly selected by the producer. **Recordings have not yet been updated with these words.** Preserve wording verbatim unless the producer changes it.

The corresponding machine-readable source for the audio production scripts is [`approved_random_access_intros.json`](https://github.com/udeudeude/udeudeude.github.io/blob/main/thdies-cast/production/approved_random_access_intros.json) in the website repository. A production script must read that file instead of maintaining an independent variant of the prose.

## Dice episodes: exact approved spoken text

> You may be accustomed to podcasts that reward listening from beginning to end. This is not one of them. In fact, I would advise against that here. It may resemble a podcast, but you should think of it as a set of dice. You are not meant to hear every roll, and certainly not in order.
>
> Seek to a random point among the rolls. Disregard whatever roll you happen to interrupt. The next complete roll is yours.

Applies to all published dice episodes: **01, 02, 03, 06, 07, 08, 09, 10, 11, 12, 13**, including the archival original 2D6 and D100 episodes. Specific dice constructions and spoken results must remain intact. A brief episode-specific explanation of the die/method may precede the approved common paragraph; do not intersperse other sentences within the approved block.

## Encounter oracles: exact approved spoken text

> You may be accustomed to podcasts that reward listening from beginning to end. This is not one of them. In fact, I would advise against that here. You are not meant to hear the whole recording, and certainly not in order.
>
> Seek to a random point during the encounters. Ignore any encounter already in progress. Your encounter is the next complete scene you hear from its beginning.

Applies to episodes **04, 14, 15**. Each episode **identifies itself aloud** before this common spoken explanation:

- 04: **“This is the Wilderness Oracle.”**
- 14: **“This is Creatures Behaving Strangely.”**
- 15: **“This is Relics and Curiosities.”**

A typical introduction is: an episode-specific poetic opening observation; a short pause; **“I am Brother Rubicon. The die's cast.”** as one utterance; a short pause; the spoken episode identifier; then the approved common script above. No synthetic chimes or artificial long gaps. Preserve each set of 80 encounters, the original closing remarks, and their timing within the body.

## What is deliberately excluded

**05, Ten Minutes to Disaster:** This is a continuous countdown soundtrack designed to play from its beginning. The random-seeking introductions would be actively misleading. Keep its precise ten-minute event timing, audio, and end cue unchanged.

## Next production pass: pending

1. Replace *introductions only* in all fourteen applicable published recordings. Avoid rebuilding dice rolls or the 240 oracle scenes. Preserve each episode's existing opening observation, Brother Rubicon identity, method-specific explanation where useful, all results, and codas.
2. Synthesize the approved script with the established Brother Rubicon Kokoro Lewis / Saved 02 voice using the working **GitHub Actions** audio environment. For current actions and dependencies, see [AUDIO_PRODUCTION_RUNBOOK.md](AUDIO_PRODUCTION_RUNBOOK.md).
3. Keep introduction, result narration and ending at consistent speaking levels; use `check-thdies-voice-levels.yml` and explicit absolute volume comparisons. Do not use dynamic whole-file loudness processing.
4. Verify that every original dice result, every encounter and every closing coda remains intact, sequence unchanged; only introduction length and subsequent timestamps may shift.
5. Update each episode's first-result and closing timestamps, manifest, MP3 enclosure byte length, duration, and revisioned audio URL in the RSS feed and listening page. Preserve all **15 stable episode identifiers**, including the original archival episodes. Confirm successful GitHub Pages deployment.
6. Retain completed MP3 artifacts if publication fails; do not rerun expensive synthesis unnecessarily. Only publish after verification and producer's request to regenerate the audio.

**Previously approved editorial constraints remain:** no recording-end wraparound instruction; no chimes in oracles; spoken encounter titles/numbers omitted; short natural pauses between encounters; keep technical implementation commentary out of public podcast descriptions. The new introductions are meant to clarify that these are *random-access instruments*, not conventional beginning-to-end podcasts.
