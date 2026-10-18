---
layout: home
title: Home
---

<style>
.hero{margin:6px 0 22px}
.hero img{width:100%;max-width:720px;height:auto;border-radius:14px;display:block}
.hero figcaption{font-size:.85em;color:#666;margin-top:6px}
.cards{display:flex;flex-wrap:wrap;gap:16px;margin:10px 0 24px}
.card{box-sizing:border-box;flex:1 1 220px;max-width:340px;border:1px solid #e3e3e3;border-radius:12px;padding:12px;background:#fafafa}
.card img{width:100%;height:auto;border-radius:8px;image-rendering:pixelated;display:block;margin-bottom:8px}
.card h3{margin:0 0 6px;font-size:1.1em}
.card p{margin:0;font-size:.92em;line-height:1.4}
.tl-embed{position:relative;aspect-ratio:16/9;margin:6px 0 8px;border-radius:14px;overflow:hidden;border:1px solid #2a2f55;
  background:#05060b url(assets/timeline-poster.jpg) center/cover;box-shadow:0 14px 40px rgba(10,12,40,.25)}
.tl-embed iframe{position:absolute;inset:0;width:100%;height:100%;border:0;display:block}
.tl-cap{font-size:.9em;color:#555;margin:0 0 24px}
@media (max-width:600px){ .tl-embed{aspect-ratio:4/5} }
.post-content table, .page-content table{display:block;overflow-x:auto;max-width:100%}
</style>

Practical, tested guides for the **M-VAVE FM-1** pocket synth. They cover the free **Felucca** firmware, the stock firmware, and updating it all from **Linux**. Every step was tried on a real FM-1 or in an emulator running the real firmware, and the screenshots are real screens.

<div class="tl-embed" markdown="0"><iframe id="tlframe" src="timeline.html?embed=1" title="The FM-1 Story: an animated 3D timeline. Click to play it full screen with sound." loading="lazy" allow="fullscreen; autoplay" allowfullscreen></iframe></div>
<p class="tl-cap"><b>The FM-1 Story</b>, a 3D timeline: 46 milestones from June to October 2026, with an FM soundtrack made live in your browser. <b>Click it</b> to play it full screen, or <a href="timeline.html">open it on its own page →</a></p>
<script>
(function(){ var f = document.getElementById("tlframe"); if (!f || !("IntersectionObserver" in window)) return;
  new IntersectionObserver(function(es){ es.forEach(function(e){ try { f.contentWindow.postMessage({ fm1tl: "vis", v: e.isIntersecting }, "*"); } catch (x) {} }); }, { threshold: 0.05 }).observe(f);
})();
</script>

<figure class="hero"><img src="assets/felucca/panel.png" alt="The FM-1 panel running Felucca, drawn by Felucca's browser version"><figcaption>The FM-1 running Felucca 1.6.1: four knobs on the left, KNOB 1–4 on the right, 12 buttons and 27 keys.</figcaption></figure>

## Try an FM-1 in your browser

<div class="cards">
<a class="card" href="https://joakimeriksson.github.io/fm1-emu/?fw=felucca&amp;mhz=100" style="text-decoration:none;color:inherit"><img src="assets/stock/stock-panel.png" alt="fm1-emu emulator" style="image-rendering:auto"><h3>fm1-emu: the whole FM-1, emulated →</h3><p>Joakim Eriksson's emulator of the FM-1's chip runs the <b>real firmware files unchanged</b>: Felucca, SLOOP, X0X and more, or M-VAVE's own V15 if you open its <code>FM-1.fwsc</code>. Keys, knobs, sound and MIDI in. The link starts Felucca at 100 MHz; raise the clock if your computer keeps up.</p></a>
<a class="card" href="https://hugelton.github.io/Felucca/webapp/try/" style="text-decoration:none;color:inherit"><img src="assets/felucca/home.png" alt="Felucca in the browser"><h3>Felucca in your browser →</h3><p>Felucca's own browser version: the same firmware compiled for the web, with the panel on screen. The screenshots in the Felucca tutorials come from it.</p></a>
</div>

## Felucca (custom firmware, free)

[Felucca](https://github.com/hugelton/Felucca) by Hügelton Instruments turns the FM-1 into a **4-track synth and sequencer** with 13 sound engines, songs, effects and MIDI. These guides are written for **1.6.1**. Felucca's author [stepped back from active development](https://github.com/hugelton/Felucca#maintenance-notice) on 16 October 2026, so 1.6.1 may stay the current version for a while.

<div class="cards">
<a class="card" href="felucca.html" style="text-decoration:none;color:inherit"><img src="assets/felucca/drum-beat.png" alt="Drum grid"><h3>Felucca for beginners →</h3><p>The four rules behind the buttons, then a first sound, beat and melody, mixing, saving projects, and building a song with a lane per track. 24 screenshots.</p></a>
<a class="card" href="felucca-advanced.html" style="text-decoration:none;color:inherit"><img src="assets/felucca-adv/lock-held.png" alt="Parameter lock"><h3>Felucca advanced →</h3><p>Ten recipes: chance and conditions, ratchets, parameter locks, recorded knob moves, EUCLID, synced LFOs, the MOD matrix, chords and arps, INSERT effects, live play, MIDI LEARN and DAW use.</p></a>
</div>

**Install:** use the [web installer](https://hugelton.github.io/Felucca/) in Chrome or Edge over USB, or [from Linux](linux-update.html#custom-firmware). You can also [try it in your browser](https://hugelton.github.io/Felucca/webapp/try/) without an FM-1.

## SLOOP (custom firmware, free)

[SLOOP](https://github.com/isod89/sloop-fm1) by isod89 is a live groovebox built on Felucca, with three synths and a drum track. You play it the way you'd play a sampler: hold a button, touch a key.

<div class="cards">
<a class="card" href="sloop.html" style="text-decoration:none;color:inherit"><img src="assets/sloop/beat-playing.png" alt="SLOOP tracks"><h3>SLOOP in 10 minutes →</h3><p>The layer idea, your first beat (by steps or live at your own tempo), a bassline, one-finger chords, punch-in effects, mute and solo, undo, and a song in four sections. Plus Felucca or SLOOP: which to pick.</p></a>
</div>

## Stock firmware (M-VAVE V15)

<div class="cards">
<a class="card" href="sequencer.html" style="text-decoration:none;color:inherit"><h3>Using the stock sequencer →</h3><p>Record patterns, long notes, pattern length, Chain and voice binding, plus a 3-pattern song to build.</p></a>
<a class="card" href="reverb.html" style="text-decoration:none;color:inherit"><h3>Getting the long reverb back →</h3><p>Why the reverb tail seems to vanish after V15, and the measurements that show it (decay 100 ≈ the old fade).</p></a>
<a class="card" href="linux-update.html" style="text-decoration:none;color:inherit"><h3>Updating from Linux →</h3><p>V14 → V15 with no Windows or macOS app: verify the file, send it over USB-MIDI, and check the result.</p></a>
</div>

<details markdown="1">
<summary><b>What V15 changed (2026-07-30)</b></summary>

From M-VAVE's own release note, linked from [m-vave.com/download](https://www.m-vave.com/download):

| Area | Change |
|---|---|
| Display | Brighter base LED backlight |
| Global | **Voice reset** per bank (A–D); **Glide** 0–1 s (mono voices only, GLOB page 2) |
| Sequencer | **Long notes**, **Step** count, **Chain** 1–16 (SEQ page 1); **voice binding** per pattern (SEQ page 2) |
| Edit | **Init voice**, **rename**, **copy & replace** (EDIT → GLOBE sub-page, page 2: K1 / K2 / K3); long-press an **OP** button to mute it |
| FX & ENV | Ranges went from 0–10 to **0–100**. Old values are not converted, see [the reverb page](reverb.html) |
| MIDI | Note-on with velocity 0 now counts as note-off. Effect CCs use the 0–100 scale |

Earlier versions:
- **V13** (2026-07-03):
  - ARP and the sequencer sync to the BPM.
  - The sequencer can transpose.
  - Global velocity setting.
  - The MIDI channel defaults to ALL.
  - Program Change selects voices.
  - ARP rates 1/1 and 1/2 added.
- **V09** (2026-06-24):
  - ENV on/off switch.
  - Rests and note replacement in the sequencer.

</details>

## The custom firmware scene

The FM-1's update path is open, and since 14 October 2026 M-VAVE itself publishes an [official open firmware](https://github.com/m-vave/fm1_open) and a [browser workbench](https://open.m-vave.com/fm1-workbench). Forty-plus community firmwares and ports exist. The best known, as of **18 October 2026**:

| Firmware | Latest | What it is | Source |
|---|---|---|---|
| [SLOOP](https://github.com/isod89/sloop-fm1) | 2.7.1 | live 4-track groovebox (3 synths + drums), built on Felucca. [Our tutorial](sloop.html) | open, GPL-3.0 |
| [Felucca](https://github.com/hugelton/Felucca) | 1.6.1 | multi-engine 4-track synth and sequencer, the base of most others. Its author [stepped back](https://github.com/hugelton/Felucca#maintenance-notice) on 16 Oct: occasional maintenance only | open, GPL-3.0 |
| [FM1 Open](https://github.com/m-vave/fm1_open) (M-VAVE) | V13 | M-VAVE's official open firmware: 8 tracks, 8 sample slots, an SDK | GPL app + binary engine SDK |
| [X0X](https://github.com/charlesvestal/fm1-x0x) | 1.1.0 | 909, 808 and two 303s, ReBirth-style | open, GPL-3.0 |
| [Melodee](https://github.com/keremimo/melodee) | 1.4.3 | Felucca-family synth, now with chord strums | open, GPL-3.0 |
| [OberVave](https://github.com/zvenson/obervave) | 1.3 | an Oberheim-style 8-voice polysynth (FM-1 and SMK-37) | open |
| [FoMni](https://github.com/charlesvestal/fm1-fomni) | 0.4 | Omnichord-style: strum the white keys, chords on the black | open, GPL-3.0 |
| [Jangada](https://github.com/zednaked/jangada) | 1.0.1 | virtual-analog synth with a mod matrix and drones | open, GPL-3.0 |
| [zp12](https://github.com/zvenson/zp12) | 2.4 | SP-12-style sampling drum machine | open, GPL-3.0 |
| [Baud Girl FM-1+VA](https://baudgirl.com/work/FM-1+VA) | 101 | the stock FM sound plus a virtual-analog engine and a 64-step sequencer | closed (free) |
| Groove OS | – | 8-track groovebox | closed (paid) |

All of them install over USB with no tools to open the case. To go back, use M-VAVE's updater or the installer's "Return to official V15". The same chip is in the **SMK-37 Pro** keyboard, which now has its own ports (Snoop37, X0X37, FoMni37, OberVave, Speak37, Baud Girl SMK-37+VA). See them all in [the timeline](timeline.html).

---

<small>Not affiliated with M-VAVE, Baud Girl or Hügelton Instruments. M-VAVE and FM-1 are trademarks of their owners. Felucca screenshots come from its official GPL-3.0 browser version. Corrections welcome via [issues](https://github.com/fuleo/fm1-guide/issues).</small>
