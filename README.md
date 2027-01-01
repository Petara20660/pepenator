# Pepenator

A polyphonic retro web synthesizer in a single HTML file — no dependencies, no build step.

## Run it

Open `pepenator.html` in any modern browser (Chrome/Edge/Firefox). Click **Start Audio** to start the engine. Web MIDI is used automatically when available.

## Features

- 2-oscillator polyphonic synth: waveforms, pulse width, detune, harmonics, filter + envelopes, LFO
- FX rack: chorus, flanger, delay (tempo sync), reverb, drive, bit crusher, compressor, EQ
- Arpeggiator and 16-step sequencer with accents, ties, swing and per-step drum triggers
- 9 fully synthesized drum kits plus a built-in beat library with fills
- Jammer: 8-track loop recorder with overdub, mic input, song save/load and WAV export
- Sonar v2 (`sonar.html`): space radio synth with NOAA 1-minute magnetic-field and 5-minute solar-wind telemetry, automatic simulated Vela pulsar fallback, three scales, seven rhythm patterns, independent drum mute and synthesized kick/snare/hi-hats; reference-matched metal chassis with six main knobs, dual radar/waveform displays, 16 step LEDs and reactive starfield; keyboard-triggerable Meteor Strike, Solar Flare and 55 Hz Sub Drop pads (keys 1–3) plus a collapsible 25-key performance keyboard; cosmic noise starts at zero on POWER and preset changes; WAV/WebM recording, rhythm-aware presets, shareable URL settings and optional Web MIDI output, with Master Volume and auxiliary recording/MIDI/navigation controls in a collapsible AUX panel, six named user preset slots with JSON export/import, MIDI Learn with 16 channels, and an optional rack-style mobile/performance view with a metal chassis, touch faders, fullscreen and orientation guidance, visible Pepenator navigation and a BACK TO DEVICE control in the ADD-ONS panel, all with Rajdhani/Orbitron typography matching the other instrument pages
- Jam-Buddy: real-time accompaniment machine — play through 46 built-in instrument sounds, with 11 authentic sampled ones (concert piano, e-piano and nylon guitar, acoustic bass, violin, cello, trumpet, saxophone, flute and vibraphone from the MIT-licensed FluidR3_GM soundfont, plus a real Rhodes “Rhodesy” from the CC BY 3.0 Rhodes MKII Piano soundfont on Musical Artifacts) plus synthesized voices; the band plays a real sampled acoustic drum kit (Studio kit, MuldjordKit by Lars Muldjord, CC BY 4.0) and real sampled finger/pick/slap basses, while the electronic kits and basses stay synthesized; load a backing track it locks to, and pick from 16 genres and 8 drum kits; the band comps chords behind you (Auto picks piano/E-piano/nylon guitar/organ/strings/brass per genre, with per-style comping rhythms and jazzy rootless voicings); the backing bass improvises live with multiple groove variants per genre (walking bass for jazz/blues, funk ghost notes and octave pops, tumbao anticipations, root-fifth country two-feel and more) that react to playing intensity with chromatic approach notes at phrase ends; plug in a real instrument (guitar/line-in) it follows in real time, records jams to WAV, mixer, on-screen keyboard, A/B sections, count-in, metronome, MIDI Learn and portable .jambuddy presets
- Jam-Buddy 2 (`jam-buddy-2.html`): the next generation of the play-along partner — live chord readout, mixer with pan/solo/VU meters, SoundFont instruments via CDN (with offline fallback), new Orchestral Pop genre, Escape panic
- Web MIDI in with MIDI Learn, user presets, pattern slots and export/import
