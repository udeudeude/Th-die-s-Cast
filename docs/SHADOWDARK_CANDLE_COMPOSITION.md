# Shadowdark candle: original musical-timer laboratory

**Status, December 7, 2026:** Two original **six-minute SuperCollider audition recordings** have been rendered and successfully verified in the Th'die's Cast public website repository. They are *not* finished sixty-minute timers and *not* podcast episodes. The fifteen released episodes, including the existing Episode 5, were not changed.

[Listening test and random-entry comparison](https://udeudeude.github.io/thdies-cast/laboratory/shadowdark/)  
[Editable SuperCollider source](https://github.com/udeudeude/udeudeude.github.io/blob/main/thdies-cast/laboratory/shadowdark/CandleDraft.scd)  
[Production notes](https://github.com/udeudeude/udeudeude.github.io/blob/main/thdies-cast/laboratory/shadowdark/README.md)  
[Rendering workflow](https://github.com/udeudeude/udeudeude.github.io/blob/main/.github/workflows/prototype-shadowdark-candle.yml)

## Musical problem and guidance

The producer criticized Episode 5: it does not sound musical. Previous SuperCollider compositions were considered much more successful. This is a **composition and aesthetic judgment problem**, not a request for another procedural synth drone or mechanical soundtrack. Create musical phrases, harmonic identity, changing orchestration, recognizable melodic gestures and convincing instrument timbres. The code is a means to compose and render music, not the objective.

Three tabletop categories were distinguished by the producer:

1. **Escape: The Curse of the Temple** benefits from surprising audible events that players should *not* anticipate.
2. **FUSE** benefits from continuous visual time pressure and the ability to inspect remaining time instantly.
3. **Shadowdark** benefits from a real candle's unusual behavior: players can forget time, then consult the candle whenever they remember. An audible equivalent should not continuously demand attention, yet should communicate remaining time from only a short exposure.

The design challenge is to allow the timer to be forgotten and recovered, with useful remaining-time information, while giving the table music worth hearing.

## Two SuperCollider studies

- **Glass Liturgy:** glass-like tuned bell partials mark the candle's time; felt-like resonances provide short answering melodies; an airy lower voice supplies moving harmonic support.
- **Wood and Wire:** the same original score with wooden, sharper time beads and a timbral change in the melodic replies.

The original study is written in a sequence of 24 fifteen-second musical stanzas, at **64 beats per minute**, across four harmonies. A small opening sound cues a countable bead sequence; a later, separate melodic reply ensures counting is distinct from music. Six movements of one minute each lose one note from the refrain. One audition minute models ten minutes of candle life.

The rendering is made by an original NRT SuperCollider score on GitHub Actions, not by generative music services or external prerecorded songs. Samples are not currently used. Each preview is approximately **6:06**, with the extinction cue at exactly 6:00 and a short trailing decay.

## Next aesthetic evaluation

1. **Musicality before mechanism:** are the compositions actually worth hearing throughout a tabletop session? If they are not, revise melody, harmony, rhythm, timbre and production. Don't congratulate the implementation.
2. **Blind seek test:** press the random-entry control, listen briefly, infer roughly how much time remains *before* revealing the code. See whether the method is learnable and legible, not just countable when explained.
3. **Intrusion:** does the repeated acoustic information become annoying, or does it comfortably recede into the background?
4. **Physical candle equivalent:** see whether periodic beads are adequate or a different mode of continuous auditory time display is required. A real candle can be inspected instantly; a podcast recording cannot respond to a listener on demand, so cue frequency is a trade-off.
5. **If a short study passes:** compose a complete **60-minute** version at actual timing, not one that stretches or slows the six-minute audio. Precisely define the 60:00 extinction event, cross-check on ordinary podcast playback and devices, and consider a separate optional spoken mode.
6. Keep tests outside the published podcast feed until the producer explicitly approves a specific edition.

Never automatically replace Episode 5: Ten Minutes to Disaster. It has a fixed ten-minute real-time purpose, and the user has specifically found its musical quality lacking; revising that separate work requires an intentional musical recomposition, not just an improved mix.
