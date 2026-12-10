# BRANA · EH KOM

[![BRANA • EH KOM — Organelle stereo sampler, revision 10](brana-banner.jpg)](https://patchstorage.com/brana-%c2%b7-eh-kom/)

**[BRANA on Patchstorage](https://patchstorage.com/brana-%c2%b7-eh-kom/)** · Organelle community page and free patch download.

**Stereo sampler, tape micro-loops and sliced echoes for Critter & Guitari Organelle.** A patch from the XENOMORPH series, built in Pure Data Vanilla.

Record a sound, play it from the keyboard, then catch it again as a tiny tape loop or a string of echoes from different moments. BRANA captures up to 12 seconds of stereo audio and can layer up to four notes in Latch mode.

**[Download the numbered Organelle ZIP and three WAV demos](../../releases)**. Get the instrument ZIP from Releases, not the repository’s “Download ZIP”. The WAVs use the same synthetic source and gain: dry, MOOD and SALTOS. They are Pure Data renders, not hardware recordings.

## Quick start

1. On the Organelle web file manager, enter the SD card’s Patches folder, upload the instrument ZIP, refresh patches and choose **Install** on the unit. Or unzip locally, copy the complete numbered folder into Patches on a compatible USB drive, and choose **Storage → Reload**.
2. Connect an audio source to **LINE IN** and start with the output low. Hold **AUX** until the LED turns red. Press **AUX** again to stop; green means the recording is ready.
3. Play a key. The recording loops by default. Press the same key to stop it. Choose **2/8 TOQUE → VOCES → 4 CAPAS** for up to four independent loops; **MONO** replaces the previous note.
4. Turn the encoder to browse pages. A short press is **Play/Stop**: Stop silences notes and effect tails without deleting the take; Play retriggers the last note. Hold and release the encoder to return to the Organelle menu.

## Guía rápida en español

Mantén **AUX** hasta que se encienda en rojo, pulsa otra vez para parar y, con el LED verde, toca la toma desde el teclado. AUX no activa efectos. El selector gira para cambiar de página y una pulsación corta corta toda la salida o vuelve a disparar la última nota.

| Página | Controles y uso |
| --- | --- |
| **1/8 TOMA** | Punto de inicio, tramo de la toma (0–100 %), reversa y nivel. |
| **2/8 TOQUE** | Disparo, pulsado o latch; octava; mono o cuatro capas en latch; tiempo de salida. |
| **3/8 MOOD** | MIX, LENGTH, CLOCK, MODIFY. Deja MIX a cero, toca o deja un loop sonando y sube MIX para capturarlo. LENGTH cambia el tamaño; CLOCK, la velocidad y el color; MODIFY, velocidad y dirección. Baja MIX a cero y vuelve a subirlo para capturar otra cosa. |
| **4/8 SALTOS** | MIX, TROZO, TIEMPO, SCAN. TROZO cambia la longitud del recorte, TIEMPO la separación entre ecos y SCAN el punto de la memoria que escuchas. |
| **5/8 MOD** | Trémolo y modulación en anillo. |
| **6/8 DIFUSIÓN** | Forma, desplazamiento de frecuencia, cola y cruce estéreo. Escúchala con MIX de SALTOS por encima de cero. |
| **7/8 COLOR** | Saturación y grano digital. |
| **8/8 SALIDA** | Ganancia general, balance, anchura estéreo y monitor de grabación. |

## Compatibility and status

Revision 10 passed **29 checks at each of 44.1 and 48 kHz** in Pure Data. Basic AUX capture and keyboard playback were confirmed on an Organelle S2 with revision 09; revision 10 has not been tested on hardware yet. Organelle S has not been tested. Takes are held in RAM, not saved across sessions. WAV import and BPM/MIDI clock are not implemented. A real S2 walkthrough is planned, not yet available.

**Revision history:** 05 VX01 → 06 freeze and grains → 07 keyboard sampler → 08 nine pages and Latch → 09 four-layer Latch and SYNTAX ERROR → 10 MOOD, SALTOS and main Play/Stop.

When reporting an issue, include your Organelle model, firmware, BRANA revision, and relevant console lines. Please omit serial numbers and IP addresses.

**EH KOM · XENOMORPH series.** Independent work, inspired by [Chase Bliss MOOD](https://www.chasebliss.com/mood-mkii) and [Habit](https://www.chasebliss.com/habit). Not affiliated with Chase Bliss or Critter & Guitari.
