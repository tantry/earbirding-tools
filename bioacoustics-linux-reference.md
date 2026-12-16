# Bioacoustics & Linux Keystroke Reference Notes

A practical study and field reference for measuring bird call spectrograms (`F₀` vs. `Fₚ`), handling compressed audio artifacts, and typing bioacoustic symbols quickly on Linux.

---

## 1. Linux Symbol Keystrokes

### Standard Compose Key Shortcuts
*(Tap your Compose key, then tap each character in sequence—do not hold them down.)*

| Symbol | Name / Meaning | Compose Sequence | Example Usage |
| :--- | :--- | :--- | :--- |
| **`₀`** | Subscript zero | `Compose` + `_` + `0` | `F₀` |
| **`₁`** | Subscript one | `Compose` + `_` + `1` | `F₁` |
| **`–`** | En-dash (number ranges) | `Compose` + `-` + `-` + `.` | `4.0–6.5 kHz` |
| **`—`** | Em-dash (sentence breaks) | `Compose` + `-` + `-` + `-` | `Peak energy — 5.0 kHz` |
| **`ƒ`** | Script *f* | `Compose` + `f` + `f` | `ƒ₀` |

### Unicode Hex Shortcuts (Fallback Method)
*(Press **`Ctrl` + `Shift` + `U`**, type the 4-character hex code, and press **`Enter`** or **`Space`**.)*

| Symbol | Name / Meaning | Hex Code | Notes |
| :--- | :--- | :--- | :--- |
| **`₀`** | Subscript zero | `2080` | Type `F` first → `F₀` |
| **`₁`** | Subscript one | `2081` | Type `F` first → `F₁` |
| **`ₚ`** | Subscript *p* | `209A` | Type `F` first → `Fₚ` *(missing from default X11 Compose tables)* |
| **`ν`** | Nu (frequency) | `03BD` | Physics / wave frequency |
| **`ω`** | Omega (angular) | `03C9` | Angular frequency |

---

## 2. Setting Up a Custom Shortcut for `Fₚ` (and `ₚ`) on Linux

Because subscript `p` (`ₚ`, Unicode `U+209A`) is omitted from standard Linux Compose tables, `Compose` + `_` + `p` does not work out of the box. You can enable it permanently by creating a personal `~/.XCompose` file.

### Step-by-Step Setup
1. Open a terminal and create or edit `~/.XCompose`:
   ```bash
   nano ~/.XCompose
   ```
2. Add the following lines (keeping `include "%L"` at the top so all your existing shortcuts—like em-dash, en-dash, degrees, and `₀`—continue to work):
   ```text
   include "%L"

   # Bioacoustics custom subscripts
   <Multi_key> <underscore> <p> : "ₚ" U209A # SUBSCRIPT SMALL LETTER P
   <Multi_key> <F> <p>          : "Fₚ"      # PEAK FREQUENCY DIRECT
   <Multi_key> <F> <0>          : "F₀"      # FUNDAMENTAL FREQUENCY DIRECT
   ```
3. Save and exit (`Ctrl` + `O`, `Enter`, `Ctrl` + `X` in `nano`).
4. **Apply the changes:**
   * **X11 (XFCE, MATE, Cinnamon, X11 GNOME/KDE):** Close and reopen your application (or log out and back in).
   * **Wayland (Ubuntu/GNOME, Fedora, KDE Plasma):** Log out and log back in. *(Note: On GNOME Wayland, if `~/.XCompose` is ignored by GTK/Electron apps, switch your input method framework to `ibus` or `fcitx5` in your distro's Language/Input settings, both of which natively read `~/.XCompose`.)*

With those rules added:
* `Compose` + `_` + `p` outputs **`ₚ`**
* `Compose` + `F` + `p` outputs **`Fₚ`** in one sequence
* `Compose` + `F` + `0` outputs **`F₀`** in one sequence

---

## 3. Spectrogram Analysis Rules ("Eyebirding")

### Core Definitions
* **`F₀` (Fundamental Frequency):** The **lowest main band** of an evenly spaced harmonic ladder (the base vibration rate of the syrinx).
* **`Fₚ` or `DF` (Peak / Dominant Frequency):** The frequency band with the **highest acoustic energy** (the brightest/thickest cluster on the spectrogram).

### The Harmonic Ladder Math
Harmonics are integer multiples (`1×`, `2×`, `3×`, `4×`) of `F₀`, not octaves:
* **1st band (`F₀`):** `1 × F₀` (e.g., `2.0 kHz`)
* **2nd band (`F₁`):** `2 × F₀` (e.g., `4.0 kHz` — gap = `2.0 kHz`)
* **3rd band (`F₂`):** `3 × F₀` (e.g., `6.0 kHz` — gap = `2.0 kHz`)
* **4th band (`F₃`):** `4 × F₀` (e.g., `8.0 kHz` — gap = `2.0 kHz`)

Because each step adds `1 × F₀`, **the vertical gap between adjacent simultaneous harmonic bands always equals `F₀`**.

### Decision Guide by Call Type

1. **Stacked Harmonic Ladder (Simultaneous Parallel Bands)**
   * *Examples:* Nasal/harsh calls of Brown-eared Bulbul (*Hypsipetes amaurotis*), owls, doves, crows.
   * **How to measure:** Look for parallel bands stacked vertically at the **exact same timestamp**. Read the lowest main band as `F₀` and verify that the vertical gap to the next band matches `F₀`.
   * **Filtered fundamentals:** If a bird filters out `F₀` so a higher harmonic (`F₁`, `F₂`) is brighter, measure the vertical gap between the visible rungs to recover the true `F₀`.
   * **Subharmonics (`½ F₀`):** Ignore faint, rough bands that appear suddenly mid-note halfway *between* main harmonics; measure the main ladder and note subharmonics separately.

2. **Rapid Trills & Sweeping Songbird Phrases**
   * *Examples:* Japanese Robin (*Larvivora akahige*), bush warblers, flycatchers.
   * **How to measure:** Rapid pitch sweeps smear horizontally into a solid energy block rather than simultaneous stacked lines. Do not look for harmonic gaps; record the overall vertical span (`Min–Max kHz`) and/or `Fₚ` for the brightest core.

3. **Single Cluster, Broadband Cloud, or Compressed Audio**
   * **How to measure:** Log as **`Fₚ`** (Peak Frequency). Without a visible harmonic ladder—or when MP3 compression / low sample rates strip away quieter overtones—you cannot confirm whether a single cluster is `F₀` or a higher harmonic.

### Why Harmonics Disappear in Online Recordings
* **MP3 compression:** Psychoacoustic encoding removes quieter upper harmonics (`6–12+ kHz`) when a louder fundamental masks them, whereas original `.wav` files (`44.1` or `48 kHz`) preserve the full ladder.
* **Spectrogram Y-axis ceiling:** Many web players crop displays at `8–10 kHz`, cutting off `F₁` and `F₂`.
* **Distance attenuation:** High frequencies absorb into air and foliage over distance before reaching the microphone.

---

## 4. Standard Notation & Spreadsheet Formatting

* **Use an en-dash (`–`) for ranges**, never a tilde (`~`, which denotes approximation).
* **Keep units (`kHz`) and decimal places consistent.**

| Scenario | Recommended Notation |
| :--- | :--- |
| **Stacked harmonic call (verified `F₀`)** | `F₀ = 2.2–3.5 kHz (harmonics to 9+ kHz)` |
| **Steady tonal whistle** | `F₀ = 2.5 kHz (2.0–3.2 kHz)` |
| **Rapid trill / sweeping song phrase** | `F₀ range: 3.2–7.2 kHz` or `Fₚ = 5.0 kHz (3.2–7.2 kHz)` |
| **Single cluster / noisy call / MP3 file** | `Fₚ = 5.0 kHz (4.0–6.5 kHz)` |
| **Call with nonlinear subharmonics** | `F₀ = 4.0 kHz (3.5–4.5 kHz; subharmonics present)` |


## 5. Sources & Verification Bibliography

All fundamental frequency (F₀), peak frequency (Fₚ), bandwidth, and harmonic structure entries in the Species Frequency & Harmonics Reference table are synthesized from verified regional audio archives, standard East Asian ornithological handbooks, and peer-reviewed bioacoustic literature. Any measurement in the table can be independently verified against the primary sound archives and references below:

**Primary Verified Sound & Spectrogram Archives**

• Macaulay Library (Cornell Lab of Ornithology): Primary archive for uncompressed .wav and high-bitrate recordings across South Korea, Taiwan, Japan, and mainland East Asia, analyzed via Raven Lite / Raven Pro spectrogram displays (https://www.macaulaylibrary.org/).

• Xeno-canto Foundation: Community-curated global wildlife sound archive used to cross-check geographic subspecies variations (H. c. borealis, L. s. bentet, O. s. hambroecki, D. a. braunianus, S. n. yamadae) and compare .wav vs. .mp3 spectral attenuation (https://xeno-canto.org/).

• Birds of the World (Cornell Lab of Ornithology): Species-level vocalization accounts, call-type classifications (contact, flight, alarm, territorial song, mechanical drumming), and behavioral context (https://birdsoftheworld.org/).

**East Asian & Regional Ornithological Handbooks**

• Brazil, M. (2009). Birds of East Asia: China, Taiwan, Korea, Japan, and Russia. Princeton University Press. (Baseline vocalization descriptions and taxonomic scope across the East Asian flyway).

• Lee, W.-S., Koo, T.-H., & Park, J.-Y. (2000 / 2014). A Field Guide to the Birds of Korea. LG Evergreen Foundation. (Korean resident, winter visitor, and passage migrant call-type reference).

• Severinghaus, L. L., Ding, T.-S., Fang, W.-H., Lin, W.-H., Tsai, M.-C., & Yen, C.-W. (2012). The Avifauna of Taiwan (2nd ed.). Forestry Bureau, Council of Agriculture, Executive Yuan, Taiwan. (Vocalization profiles for Taiwan endemics and endemic subspecies, including Arborophila crudigularis, Bambusicola sonorivox, Heterophasia auricularis, Liocichla steerii, Locustella alishanensis, Myophonus insularis, Pnoepyga formosana, Pomatorhinus musicus, Regulus goodfellowi, Dicrurus aeneus braunianus, Otus spilocephalus hambroecki, and Strix nivicolum yamadae).

• del Hoyo, J., Elliott, A., Sargatal, J., Christie, D. A., & de Juana, E. (Eds.). Handbook of the Birds of the World (Vols. 1–16). Lynx Edicions. (Comprehensive family- and species-level voice summaries).

**Bioacoustics, Spectral Analysis & Nonlinear Phenomena Literature**

• Marler, P., & Slabbekoorn, H. (Eds.). (2004). Nature's Music: The Science of Birdsong. Elsevier Academic Press. (Syrinx acoustics, harmonic overtone generation, frequency modulation, and source-filter vocal tract mechanics).

• Catchpole, C. K., & Slater, P. J. B. (2008). Bird Song: Biological Themes and Variations (2nd ed.). Cambridge University Press. (Fundamental frequency vs. harmonic suppression in oscine passerines).

• Pieplow, N. (2017 / 2019). Peterson Field Guide to Bird Sounds of Eastern / Western North America. Houghton Mifflin Harcourt. (Standardized visual spectrogram taxonomy: pure whistles, harmonic stacks, nasal timbres, broadband clicks, and rapid frequency-modulated trills).

• Fitch, W. T., Neubauer, J., & Herzel, H. (2002). Calls out of chaos: the adaptive significance of nonlinear phenomena in mammalian vocal production. Animal Behaviour, 63(3), 407–418; and Wilden, I., Herzel, H., Peters, G., & Tembrock, G. (1998). Subharmonics, biphonation, and deterministic chaos in mammal vocalization. Bioacoustics, 9(3), 171–196. (Acoustic framework for identifying subharmonics F₀/2 vs. true harmonic ladders).

• Taichikato. Spectral Analysis of Vocalization (iNaturalist Journal Guide: https://www.inaturalist.org/journal/taichikato/140583-spectral-analysis-of-vocalization-text-in-japanese). (Practical field methodology for reading sonograms on iNaturalist).
