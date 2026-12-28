<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/banner-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg"><img src="assets/banner.jpg" alt="beatsexuell"></picture>

<h3 align="center">I build the audio tools I want to use myself.</h3>
<p align="center">Victor Jörissen · music producer &amp; developer · <b>beatsexuell</b></p>

<p align="center">
  <a href="https://beatsex.github.io/strudel-interface/"><b>▶ Make a beat in the browser</b></a> ·
  <a href="https://beatsex.github.io/korn/"><b>▶ Play with Korn</b></a> ·
  <a href="#audio-plugins"><b>⬇ Get the plugins</b></a> ·
  <a href="https://www.instagram.com/beatsexuell"><b>Instagram</b></a>
</p>

## Audio plugins

<a href="https://github.com/Beatsex/schachtel"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/schachtel-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/schachtel-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="assets/schachtel-dark.jpg"><img src="assets/schachtel.jpg" alt="schachtel: three oscillators with wavetable display, filters, envelopes, LFO and modulation matrix"></picture></a>

**[schachtel](https://github.com/Beatsex/schachtel)**: a 16-voice polyphonic MPE synthesizer written in Rust. Each voice has three oscillators with five engines (wavetable, sampler, granular, spectral, stretch), plus sub, noise and FM/PM/AM cross-modulation. Imports Vital and Serum 2 presets, with 47 factory presets. CLAP, VST3, AU, standalone.

<a href="https://github.com/Beatsex/grainsexuell"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/grainsexuell-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/grainsexuell-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="assets/grainsexuell-dark.jpg"><img src="assets/grainsexuell.jpg" alt="grainsexuell: engine selection, grain activity display and sliders"></picture></a>

**[grainsexuell](https://github.com/Beatsex/grainsexuell)**: a granular and micro-loop multi-effect. You run two of its four engines at a time, in series or in parallel. It also has a phrase looper, reverb, MIDI learn and 56 presets. VST3, AU, LV2. **[Download](https://github.com/Beatsex/grainsexuell/releases/latest)**

<a href="https://github.com/Beatsex/gensexuell"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/gensexuell-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/gensexuell-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="assets/gensexuell-dark.jpg"><img src="assets/gensexuell.jpg" alt="gensexuell: a seed with twelve branches, one per note, above a keyboard"></picture></a>

**[gensexuell](https://github.com/Beatsex/gensexuell)**: a synthesizer you grow from a seed. Describe a sound in German or English, or drop in a sample and a neural net rebuilds it. 355 presets. VST3, CLAP, LV2, AU. **[Download](https://github.com/Beatsex/gensexuell/releases/latest)**

<a href="https://github.com/Beatsex/throwdelay"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/throwdelay-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/throwdelay-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="assets/throwdelay-dark.jpg"><img src="assets/throwdelay.jpg" alt="Throw Delay: phrase detection, throw window and echo display"></picture></a>

**[throwdelay](https://github.com/Beatsex/throwdelay)**: an automatic throw delay for vocals. It looks ahead for the end of a phrase and opens the delay there. VST3, CLAP, LV2, AU. **[Download](https://github.com/Beatsex/throwdelay/releases/latest)**

## Web tools

**[Strudel Interface](https://github.com/Beatsex/strudel-interface)**: a modular DAW in the browser, built on [Strudel](https://strudel.cc). Arrange clips, patch sounds from modules and mix in dB while the app writes your changes as readable Strudel code. Play notes in from your computer or MIDI keyboard, and automate the mixer and module knobs. You can also launch clips live and record them into the arrangement, or import MIDI files and Ableton Live Sets. It runs as a desktop app too, built with Tauri. Agents can build and measure projects from the command line or through an MCP server. [Open it](https://beatsex.github.io/strudel-interface/).

<a href="https://beatsex.github.io/strudel-interface/"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/strudel-interface-mobile-dark.jpg"><source media="(max-width: 600px)" srcset="assets/strudel-interface-mobile.jpg"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Beatsex/strudel-interface/main/docs/screenshots/main.png"><img src="https://raw.githubusercontent.com/Beatsex/strudel-interface/main/docs/screenshots/theme-frutiger-aero.png" alt="Strudel Interface: arrangement, module patcher, mixer and live Strudel code"></picture></a>

**[Korn](https://github.com/Beatsex/korn)**: a granular and spectral synth in the browser, on phone and desktop. Load or record a sound, freeze it, paint its spectrum or stretch it up to 200×. [Open it](https://beatsex.github.io/korn/).

**[SLICE // 01](https://github.com/Beatsex/SLICE-__-01)**: a multi-sample slice sequencer in plain HTML and JavaScript.

## Desktop apps

**[rusampl](https://github.com/Beatsex/rusampl)**: a sample browser for Windows and macOS, written in Rust. It scans your folders, detects BPM and key, and exports samples as kits — or sorts an unsorted folder straight into a kit. Your audio files are never modified. There is no download yet, so you build it from source. The interface is in German.

## Claude Code plugins

**[aesthetics-skill](https://github.com/Beatsex/aesthetics-skill)**: art direction for pages Claude builds. You name a feel, and it finds a matching aesthetic in a local index of the Aesthetics Wiki, with its palette, motifs and sources.

**[log-insights](https://github.com/Beatsex/claude-log-insights)**: reads your local Claude Code logs and reports which skills you use and why tool calls fail.

**[beatsexuell-dev](https://github.com/Beatsex/beatsexuell-dev)**: workflow skills for building audio plugins and music apps, plus a reviewer that checks DSP code for real-time safety.

## Tools and tech

<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/languages-mobile-dark.svg"><source media="(max-width: 600px)" srcset="assets/languages-mobile.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg"><img src="assets/languages.svg" width="520" alt="Share of code lines: Rust 53%, TypeScript 21%, C++ 10%, JavaScript 9%, CSS 3%, HTML 2%, Python 1%, Swift 1%, Other under 1%"></picture>

<details>
<summary>Full toolbox</summary>

Rust · C++ / JUCE · VST3 · CLAP · LV2 · AU · Max/RNBO · Ableton Live · FL Studio · TypeScript · JavaScript · Web Audio · Strudel · Tauri · Swift · Python · Claude Code plugins

</details>

---

<p align="center"><a href="https://www.instagram.com/beatsexuell">Instagram</a></p>
