<h1 align="center">U He Twangstrom - Spring Reverb Plugin for Windows 10/11</h1>

<p align="center"><i>U He Twangstrom is a spring reverb audio plugin that recreates the physical character of tube-driven spring tanks inside a DAW. It is aimed at mix engineers, producers, and guitarists who want the splash and drip of a real spring unit without hauling hardware into the studio.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-23a5d5?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="U He Twangstrom on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://querylabblue08.github.io/u-he-twangstrom/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About U He Twangstrom

U He Twangstrom is a spring reverb plugin from U-He that models the behavior of analog spring tanks rather than approximating them with generic algorithmic reverb. Unlike convolution reverbs that freeze a single recorded impulse, it simulates the springs themselves, so the decay, dispersion, and metallic ring respond to how hard you drive the input. Unlike most spring emulations that offer one fixed tank, it ships with two distinct spring tank models and lets you switch between them.

The plugin was built for studio mixing and guitar tracking on Windows, where it runs as a VST2, VST3, or AAX plugin inside a host such as a DAW. It sits in the same session as your other insert effects, processing mono or stereo tracks in real time. The tube-driven dwell stage and tone controls let you push the springs into saturation the way a real reverb tank is driven by its recovery amplifier, and true stereo output keeps the left and right spring responses separate.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement | No GPU requirement |
| Storage | 100 MB for plugin files | 250 MB with presets and docs |
| Host | VST2, VST3, or AAX compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Models two separate spring tank types so you can pick the shorter, brighter tank or the longer, darker one per track.
* Drives the spring input through a tube-style dwell stage that adds harmonic saturation as you increase the level.
* Shapes the reverb tone with a dedicated tone control that tilts the balance between the spring's low body and high splash.
* Adds modulation depth settings that introduce subtle pitch movement in the springs, matching the wobble of a real tank.
* Outputs true stereo so the left and right channels carry independent spring responses instead of a summed mono reverb.
* Runs as a plugin inside your DAW on Windows, processing audio in real time with low latency.
* Saves and recalls presets so a reverb setting you dial in on one session can be reused on the next.

## Why It's Useful

If you record electric guitar, you already know the sound of a spring reverb tank is hard to fake. Convolution plugins get close on a single note but fall apart when you play harder, because the real tank compresses and rings differently under drive. Twangstrom responds to input level the way the hardware does, so strummed chords bloom and single notes stay articulate without you automating anything.

For mixing, the two tank models cover ground that one reverb usually cannot. A short tank works on a vocal or a snare when you want ambience without washing out the part, while a long tank gives a guitar or a synth pad that surfy tail. Because the modulation and tone controls are separate from the decay, you can dial in the character you want without changing how long the reverb lasts.

The true stereo output matters more than it sounds. Many spring emulations collapse to mono, which pulls the reverb to the center and muddies the mix. Twangstrom keeps the springs panned apart, so the reverb sits around the dry signal instead of on top of it, and your stereo bus stays open.

## Getting Started

1. Run the installer and choose the plugin formats you use, typically VST3 for most modern DAWs on Windows 11.
2. Open your DAW, rescan plugins if needed, and insert Twangstrom on a guitar or vocal track.
3. Start with the default tank model and set the dwell control around the middle, then play or loop a part.
4. Raise the tone control until the spring splash sits where you want it, and lower the mix so the dry signal stays forward.
5. Switch to the second tank model and compare, then save the version you prefer as a preset.

## Common Tasks

**Add spring reverb to a guitar track.** Insert Twangstrom on the guitar channel, pick the longer tank model, and set the mix to roughly 20 percent. Push the dwell until the springs start to bite, then back off the tone if the top end gets brittle.

**Use the short tank on a snare.** Load the shorter tank model and set the decay low so the reverb sits behind the hit. Keep the modulation shallow so the tail stays tight and does not smear the transient.

**Drive the springs for a surfy lead.** Raise the dwell control well past the middle and lower the tone to tame the saturation. The tube stage adds grit to the reverb itself, which is the sound most surf records get from an overdriven outboard tank.

**Keep the reverb stereo in a busy mix.** Leave the true stereo output on and pan the reverb return slightly opposite the dry source. The independent left and right springs fill the sides without crowding the center.

## FAQ

### Does Twangstrom need an internet connection to run?

No. Once installed and authorized, the plugin works offline inside your DAW. You only need a connection for the initial license activation and for downloading updates.

### Can I use two different tank models in the same session?

Yes. Twangstrom instances are independent, so you can load the short tank on one track and the long tank on another. Each instance keeps its own dwell, tone, and modulation settings.

### Does the plugin add latency that affects tracking?

Twangstrom reports its latency to the host, and the amount is small enough for normal tracking. If you monitor through the DAW, enable latency compensation in your host so the dry and wet paths stay aligned.

### Will my presets carry over between VST2 and VST3 versions?

Presets are stored in a shared location, so a preset saved in the VST2 build loads in the VST3 build. If a host hides one format, check that the plugin scan includes the folder where Twangstrom installed its presets.

## Notes

U He Twangstrom is a product of U-He. Windows, VST, VST3, and AAX are trademarks of their respective owners. Spring tank behavior described here reflects the plugin's modeling approach and may vary with host settings.