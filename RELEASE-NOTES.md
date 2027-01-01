# SCC — Release Notes

Every release, newest first. Each links to its full notes below.

<a name="versions"></a>
## Versions

- **[3.0.1](#v3-0-1)** — 2027-01-01
  - A new version of Spectral Coherence Control – Mastering, with a new interface. It replaces SCC 2.x: sessions, automation and presets made with SCC 2.x open unchanged. In your host it is still listed as SCC. AU and VST3 only. There is no AAX version of 3.0.1: for Pro Tools, keep using SCC 2.1.1. This is a pre-release and has not yet been confirmed on an Intel Mac.
- **[2.1.1](#v2-1-1)** — 2026-11-15
  - Fixes a channel that could come out silent, and makes the plug-in report its delay and reset correctly in every host.

---

<a name="v3-0-1"></a>
## 3.0.1 — 2027-01-01

A new version of Spectral Coherence Control – Mastering, with a new interface. It replaces SCC 2.x: sessions, automation and presets made with SCC 2.x open unchanged. In your host it is still listed as **SCC**. **AU and VST3 only.** There is no AAX version of 3.0.1: for Pro Tools, keep using SCC 2.1.1. This is a pre-release and has not yet been confirmed on an Intel Mac.

### What's new

- **New interface, same controls.** Separation, Resolution, Reference,
  Coherence and Gain, and the six bands, are named as before. The five main
  controls are now knobs; double-click one to type a value.
- **Bands.** Span and Coherence are still number fields: drag, use the mouse
  wheel, or double-click to type. Alt-click a band's power button to solo it;
  Alt+Shift changes all the bands together.
- **Original / Processing / Removed** switch, to compare the untouched audio,
  the result, and what is being taken out.
- **Live graph.** Show the bands, the spectrum, or both.
- **Output meters for up to 16 channels,** with Hold and Reset. The window gets
  wider when the track has more channels.
- **Presets built in.** The 48 factory presets are in the plug-in and appear in
  the host's program/preset list. Your own .scc presets load as before.
- **Resizable.** The window scales smoothly to any size.
- **Audio Unit and VST3.** One installer installs both.
- **Lower CPU use.** The audio processing takes much less CPU, most of all at
  high sample rates. The graph uses CPU only while the window is open.

### Fixes

- **No clicks when you change a setting.** Moving **Gain**, switching between
  Original, Processing and Removed, or bypassing in the host now fades smoothly
  instead of jumping.
- **Removed is exact.** It now plays precisely the difference between the
  original and the processed audio.
- **Host bypass stays in time.** Bypassing the plug-in in the host no longer
  shifts the track against the others.
- **Invalid audio or settings.** Invalid values in the incoming audio or in a
  damaged session no longer spread into the output.

### Fixes also in SCC 2.1.1

- **First (left) channel silent.** In an offline export, or when playing
  straight after opening a session, the first channel could come out silent.
- **Delay compensation at every sample rate.** The plug-in reports its real
  delay at 88.2/96 kHz and 176.4/192 kHz, not only at 44.1/48 kHz.
- **Reset.** When the host resets the plug-in it starts clean, so a passage
  processed again comes out the same as the first time.

---

### Installation

- Audio Unit and VST3, universal (Apple silicon and Intel), macOS 11 or later.
- Installs SCC-Mastering.component to /Library/Audio/Plug-Ins/Components and
  SCC-Mastering.vst3 to /Library/Audio/Plug-Ins/VST3, for all users.
- It uses the same plug-in IDs as SCC 2.x, so the installer removes an older
  SCC.component and SCC.vst3, from both the system and your own plug-in
  folders. An AAX version is left in place.
- Protected with PACE: the first time it opens, it may ask you to authorize
  it with your iLok account.
- If it does not appear, rescan plug-ins in your host. In Logic: **Settings ›
  Plug-In Manager › Reset & Rescan Selection**.
- To remove it, open **Uninstall SCC-Mastering** on the disk image.

[Back to the list of versions](#versions)

---

<a name="v2-1-1"></a>
## 2.1.1 — 2026-11-15

Fixes a channel that could come out silent, and makes the plug-in report its delay and reset correctly in every host.

### Fixes

- **First (left) channel silent.** In an offline export, or sometimes when the
  plug-in was opened in a DAW and played straight away, the first channel
  could come out silent while the others played. Every channel now has its
  settings before the host processes any audio.
- **Delay compensation at every sample rate.** The plug-in now reports its
  real delay for the session's sample rate, so the host lines it up with the
  other tracks at 88.2, 96 kHz and above, not only at 44.1/48 kHz.
- **Reset.** When the host resets the plug-in, it now starts clean, so a
  passage processed again (played back, or exported) comes out the same as
  the first time.

Everything else is as in 2.1.0.

[Back to the list of versions](#versions)

---
