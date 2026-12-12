# MONSUN

A monophonic synth for the M-VAVE FM-1 by **swtdr34mz**, in the spirit of the Dreadbox Typhon.
On the screen, the look of its panel, refined: anodised anthracite, the name glowing yellow, knurled knobs with brushed
aluminium caps on glowing teal rings, and an OLED behind glass in its yellow frame, where the real output signal, the
filter curve and the envelopes move live. It opens with falling rain and a monsoon swirl.
Built on [fm1-base](https://github.com/charlesvestal/fm1-base) and [felucca-bsp](https://github.com/hugelton/felucca-bsp).

![MONSUN](site/img/screen-main.png) ![A modulator's destinations](site/img/screen-mod.png) ![The sequencer](site/img/screen-seq.png) ![FX3](site/img/screen-fx.png)

## The voice

Two oscillators, and one **WAVE** knob that fades through their combinations instead of switching: TRI, SAW, 2 SAW,
SAW+SQR, 2 SQR, PULSE, FM SOFT, FM HARD (in the last two VCO 2 frequency-modulates VCO 1; TUNE 2 sets the ratio).
**TUNE 2** is fine around the middle (a slow beat) and coarse towards the ends (a fifth, an octave, two).

The filter is a 24 dB **ladder low-pass** (after Antti Huovilainen), four saturating stages run at twice the sample
rate; it self-oscillates and tracks the keys. Two ADSRs, for the filter and the amp. **FILTER TIME** and **AMP TIME**
scale a whole envelope, up to 10 times slower or 6 times faster, as on the Typhon. Glide (always, or AUTO: only legato),
legato, VCF FFM (VCO 2's triangle into the cutoff), velocity to cutoff and level.

**STORM** (on ALGORITHM) is MONSUN's own: a detuned copy of each oscillator, a slow wander in the filter and a moving
side channel that widens the image. Turned fully up, the mono synth becomes a wall.

If the FM-1 runs short of time (the load over 88 % for a second), MONSUN drops the oversampling by itself and shows
**ECO**.

## GROOVE

MONSUN's own extra for jamming: a beat under the synth, and the **pumping sidechain**. Ten styles, two bars each:
HOUSE, TECHHOUSE, TECHNO, TRANCE, ACID, DNB, DUBSTEP, GLITCHPOP, EDM, IDM, with their own kick, clap or snare,
hi-hats and percussion, all synthesized here, and their own swing. It runs with PLAY (and MIDI clock), in the tempo.

Every kick ducks MONSUN, its delay and reverb included, and lets it swell back: the pump. With DRUMS fully down the
beat is silent and only the pump stays (for drums from elsewhere, e.g. a second FM-1 on MIDI clock).

| Page | K1 | K2 | K3 | K4 |
| --- | --- | --- | --- | --- |
| **GROOVE** (HOME again) | STYLE | KICK (short and punchy .. long and boomy) | DRUMS (level) | PUMP (depth) |
| **GROOVE SETUP** (HOME a third time) | RELEASE (how fast the pump comes back) | HATS | TUNE (the kick, ±12) | VAR (ghost notes, rolls, fills) |

On the GROOVE pages **REC** switches the groove on and off (as on BA-55); the HOME LED flashes with every kick. The OLED shows the five
lanes with the playhead and the pump's curve, and the name in the header breathes with the pump. The groove settings
are global: changing presets keeps the beat.

## The modulators

Three, M1 to M3, as on the Typhon: each has one source, and its own level to each of 13 destinations at once
(CV, CV1, CV2, WAV, CUT, VCA, FX1, FFM, FX2, FX3, RES, EGL, HPF). Pitch levels are fine around zero (vibrato) and
reach ±24 semitones.

| Mode | K2 | K3 | K4 |
| --- | --- | --- | --- |
| LFO | RATE | WAVE: TRI, SQUARE, PULSE 25, TRAPEZ, CHAOS SAW | FADE (+ in, - out, far left: one cycle) |
| ENV | A | D/R | S |
| RANDOM | RATE | LAG | PROB |
| STEP | # (1..16 steps) | STEP | ->LVL |

Their second page: **DEST** (choose a destination), **LVL** (its level), **SYNC** (FREE, KEY, BPM, BPM KEY).
The step modulator runs at the sequencer's division and starts over with each note you play.

## The effects

In the Typhon's order: a 2-pole **high-pass** (HP CUT on the filter page), then

- **FX1** HARD CLIP, FOLDBACK, S-CURVE, TRI CLIP, SHRED, BIT CRUSH: GAIN, LVL, MIX (for the crusher: RATE, BITS)
- **FX2** CHORUS, ENSEMBLE, FLANGER: DEPTH, SPD, MIX; WIDTH and FEED on FX MORE
- **FX3** DELAY (left and right times), PING PONG, LARGE REV, SOFT REV (PRE, SIZE): MIX; FEED and DAMP (- low-pass,
  + high-pass) on FX MORE. Delay times are free or in tempo (DLY SYNC), up to 1 s.

## The sequencer

32 steps, each with a **NOTE**, a **GATE** (far left REST, far right TIE: the note slides into the next step) and a
**VEL**; for the whole sequence **LENG**, **DVS** (steps per bar), **PROB** and **SWING**. While it runs, the keys
transpose it (C3 plays it as it is), as on the Typhon.

**RECORD**: on a SEQ page press REC, then play: each key writes the selected step and moves on; past the end the
sequence grows (APPEND), up to 32. REC again, or leaving the SEQ pages, ends it. **ARP** on a SEQ page copies a step,
and pastes it on the next press.

MONSUN follows **MIDI clock and START / STOP / CONTINUE** over USB; MIDI notes play it (and transpose a running
sequence), pitch bend bends it.

## Pages

| Button | Page | K1 | K2 | K3 | K4 |
| --- | --- | --- | --- | --- | --- |
| HOME | **PANEL** | WAVE | TUNE 2 | FILTER TIME | AMP TIME |
| HOME again | **GROOVE** (REC: on / off) | STYLE | KICK | DRUMS | PUMP |
| HOME a third time | **GROOVE SETUP** | RELEASE | HATS | TUNE | VAR |
| SEL | **FILTER** | CUTOFF | RESON | EG LEVEL | HP CUT |
| ENV | **FILTER EG** (ENV again: **AMP EG**) | ATTACK | DECAY | SUSTAIN | RELEASE |
| LFO | **M1**, **M1 DEST**, **M2**, **M2 DEST**, **M3**, **M3 DEST** | MODE / DEST | (by mode) / LVL | (by mode) / SYNC | (by mode) |
| EDIT | **SET** | GLIDE | VCO LVL | VCF TRACK | VCF FFM |
| EDIT again | **SET 2** | VCA LVL | LEGATO | GLIDE MODE | HP RES |
| FX | **FX1**, **FX2**, **FX3**, **FX MORE** | TYPE | | | MIX |
| GLO | **GLOBAL** | TEMPO | VEL>CUT | VEL>VCA | DLY SYNC |
| GLO again | **SETTINGS** | BEND (semitones) | MIDI CH | VELOCITY (on / fixed) | HOLD |
| SEQ | **SEQUENCER** | STEP | NOTE | GATE | VEL |
| SEQ again | **SEQ SETUP** | LENG | DVS | PROB | SWING |

## Controls

| Control | What it does |
| --- | --- |
| SELECT | CUTOFF, on every page |
| ALGORITHM | STORM |
| PRESET | The 16 preset slots (loads at once; changes not saved are left behind, as on the Typhon) |
| SAVE | Save: PRESET picks the slot, SAVE again saves (any other button cancels) |
| ARP | HOLD: notes keep sounding after the keys are let go (HOLD in yellow in the header); on a SEQ page: copy / paste a step |
| REC | On a SEQ page: RECORD; on the GROOVE pages: the groove on / off; elsewhere held 1 s: the factory preset |
| OCT- / OCT+ | The keys' octave |
| PLAY | The sequencer: start / stop |

Presets: MONSUN, DARKSUB, ACIDRN, FMBELLS, TYPHOON, WETSEAS, THUNDER, HYDRO, SQUELCH, RAINDRP, CYCLONE, LOWPRES,
BRASS, STEPSTM, CRUSHED, EYESTRM. The sound you are working on saves itself once the sequencer stops; the slots only
with SAVE.

## The sound core

`dsp/` is plain C with no tie to the FM-1, so the same files can go into a VST3 plugin. To hear it on a computer:

    cc -O2 -Idsp dsp/monsun_core.c tools/render_demo.c -lm -o render_demo && ./render_demo .

`tools/knobcheck.c` turns every parameter from one end to the other and measures what changes.

## Building

    git clone --recursive https://github.com/swtdr34mz-afk/MONSUN
    X0X_FONTSET=terminus python3 fm1-base/tools/build.py . --host
    build/host/monsun_host tests/basic.txt build/host

GitHub Actions builds the installable `.fwsc` on every push (Actions tab > the run > Artifacts). A tag `v0.1.0` makes a
release with it.

## Licence

MPL-2.0. See [CREDITS.md](CREDITS.md). Unofficial: MONSUN is not made by or connected with Dreadbox.

## MIDI CC

Every knob from MIDI CC (any channel), the same scheme in every swtdr34mz FM-1 firmware: each page's K1-K4, the
pages in their order, from CC 20 up; 0..127 spread over the knob's range.

| page | K1 | K2 | K3 | K4 |
|---|---|---|---|---|
| PANEL | 20 | 21 | 22 | 23 |
| FILTER | 24 | 25 | 26 | 27 |
| FILTER EG | 28 | 29 | 30 | 31 |
| AMP EG | 32 | 33 | 34 | 35 |
| M1 | 36 | 37 | 38 | 39 |
| M2 | 40 | 41 | 42 | 43 |
| M3 | 44 | 45 | 46 | 47 |
| SET | 48 | 49 | 50 | 51 |
| SET 2 | 52 | 53 | 54 | 55 |
| FX1 DIST | 56 | 57 | 58 | 59 |
| FX2 ENHANCE | 60 | 61 | 62 | 63 |
| FX3 REFLECT | 102 | 103 | 104 | 105 |
| FX MORE | 106 | 107 | 108 | 109 |
| GROOVE | 110 | 111 | 112 | 113 |
| GROOVE SETUP | 114 | 115 | 116 | 117 |

**PROGRAM CHANGE** 0..n picks the slot (1 = the second, and so on). The pages after the eleventh go on at CC 102 (64 and up are the pedals and the usual controllers). The pages that only pick or edit steps (M DEST, GLOBAL, SETTINGS, the SEQUENCER's) are left out; with a MIDI channel set, only that one.

## v0.3.0: MIDI CC

<!-- no-announce -->
Every knob from MIDI CC: each page's K1-K4 in the pages' order from CC 20 (PANEL 20-23 ... GROOVE SETUP 114-117),
0..127 over the knob's range - the scheme all swtdr34mz FM-1 firmwares share. The pages after the eleventh go on at CC 102. PROGRAM CHANGE picks the slot.
(Thanks eighthblackbird for the wish!)

