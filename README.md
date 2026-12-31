# ECG Sandbox

A self-contained, single-file ECG monitor simulator — no build step, no dependencies. Open `index.html` in any browser.

**Live:** https://brandonzjg-ctrl.github.io/ecg-sandbox/  ·  **Source:** https://github.com/brandonzjg-ctrl/ecg-sandbox

- **`index.html`** — windowed monitor with a **⛶ Fullscreen** link.
- **`fullscreen.html`** — full-viewport monitor optimized for a second screen: **F** native fullscreen, **H** hides the controls dock, live clock.

## Features

- Scrolling Lead II trace at 25 mm/s with 1 mV calibration, ECG grid, and pulse-oximetry (pleth) waveform.
- 17 rhythms: Sinus, Bradycardia, Tachycardia, SVT, ATach, AFlutter, AFib, STEMI, PVCs, Couplet (one sinus beat with a P wave, two wide QRS complexes, then a pause), Triplet runs, AV Fusion, VTach, Coarse VFib, Fine VFib, Asystole, and PEA (pulseless electrical activity).
- Untreated rhythms deteriorate along a ladder every 5–12 seconds (e.g. sinus → tachycardia → SVT → … → VF → fine VF → asystole).
- **Defibrillate** anywhere: VF/VT respond (ROSC → post-shock bradycardia → sinus), asystole and PEA are non-shockable, and a mis-aimed shock on an organised rhythm can make things worse.
- **Rate slider** — your chosen rate carries across rhythm changes.
- **Patient State panel** — for each rhythm: consciousness, pulse, breathing, what it would feel like, and what to do. Unstable rhythms make the patient unconscious; arrest rhythms show no pulse / no breathing.
- **Heart in this mode** — a square inset card in the bottom-right corner of the scope shows a small anatomical-heart illustration that changes with the rhythm: it beats at the current rate (slow for bradycardia, racing for SVT/VT), quivers in VFib, goes grey and still with a flat line in asystole, shows a dark starved patch and a blocked-vessel clot in STEMI, purple with a no-pulse badge in PEA, yellow inward arrows in AV fusion, 1/2/3 lightning bolts for PVCs/couplet/triplet, a sawtooth for AFlutter, an irregular scribble for AFib, speed lines for tachycardias, an hourglass for bradycardia, and a compression animation in CPR mode. A one-line caption under the picture names what the heart is doing.
- Optional beep tone (pitch follows SpO₂) and alarms; pause with Space.
- **CPR mode** — flatline-only practice: hides the whole control bar and locks the monitor on asystole, and adds a hold-to-compress control plus an overlay ✕ Exit CPR button (button or Space). Compressions at 110/min draw as waves on the trace and generate a pulse; let go and it is flatline again. Each compression has a 30% chance of ROSC into bradycardia (flash `ROSC — BRADYCARDIA AFTER CPR`), which exits CPR mode and then recovers to sinus like post-shock bradycardia.
- Fullscreen and compact responsive layouts.

## Disclaimer

This is an educational simulation for playing with ECG waveforms. It is not a medical device and must not be used for clinical decisions or training on real patients.

## Entry gate

The page opens with the same one-time entry gate as the hub (brandonzjg-ctrl.github.io): player
name, birthdate, parent/guardian's Gmail when under 13, Valley Policies tick, then a 6-digit seal
code shown on the slip. The card is stored in `localStorage` `sandbox-hub-card-v1`, shared with the
hub and the other sandboxes on GitHub Pages, so entering on any one of them signs you in
everywhere and the browser remembers you. `window.__gate.status()` → `'passed' | 'pending'`,
`window.__gate.state()`, `window.__gatePass()` hook. The `<!-- sandbox-gate:start -->` block sits
right after `<meta charset>` and blocks the game's keys while it is up.
