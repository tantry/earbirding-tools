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

## 4. Quick Field Guide: How to Spot $F_0$, $F_p$, and Dominant Energy

When reading a bird spectrogram, you will run into three basic visual shapes. Use these rules to find the **Fundamental Frequency ($F_0$)**, **Peak Frequency ($F_p$)**, and **Dominant Energy** without doing complicated math.

### The Core Difference: $F_p$ vs. Dominant Energy
* **Peak Frequency ($F_p$):** *"At what kHz is the ink darkest?"* A single kHz reading of the loudest spot—works for every sound (whistles, ladders, and raspy smears).
* **Dominant Energy:** *"Which part of the sound holds that darkest ink?"* Tells you whether $F_p$ sits on the bottom rung ($F_0$), on an upper ladder rung ($2\times / 3\times$), or inside a raspy smudge.

| Sound Type | What You See on Screen | Does $F_0$ Exist? | Dominant Energy *(Where is the darkest ink?)* | Peak Frequency $F_p$ *(What kHz?)* |
| :--- | :--- | :--- | :--- | :--- |
| **1. Single Clean Line** *(Pure whistle)* | One lone trace (no stacked bars above it) | **Yes** (that single line is $F_0$, moving up/down across phrase parts) | **Concentrated in $F_0$** *(100% of energy sits on that lone line)* | The darkest kHz point along that line |
| **2. Harmonic Ladder** *(Stacked rungs)* | Multiple parallel bars stacked vertically ($F_0, 2\times, 3\times$) | **Yes** (the lowest bottom rung is $F_0$) | **Concentrated in $F_0$** *(if bottom rung is darkest)* **OR shifted to $2\times/3\times$** *(if an upper rung is darkest)* | The kHz value of whichever rung is darkest |
| **3. Fuzzy Smudge / Needle** *(Raspy/broadband)* | Vertical spike, click, or fuzzy cloud (no rungs) | **No** (no tonal pitch, so skip $F_0$) | **Broadband spread** *(energy smeared across a vertical band—never $F_0$)* | The single darkest core inside the smudge |

---

### 1. The Single Clean Line (Pure Whistle)
* **What it looks like:** One lone, crisp horizontal or curved trace with empty space above it (no stacked bars).
* **Examples:** *Phylloscopus soror* (Alström's Warbler), *Brachypteryx leucophris* (Lesser Shortwing song).
* **How to read it:**
  * **Bottom line = $F_0$:** Even when there is no ladder above it, that single visible trace *is* the fundamental frequency ($F_0$). The bird's vocal tract simply filtered out the upper overtones.
  * **Moving pitch across phrases:** As the bird changes pitch from note to note inside a song phrase, $F_0$ moves up and down with it (recorded as `F₀ range min–max kHz`).
  * **Dominant Energy & $F_p$:** Because 100% of the sound energy sits in that single trace, energy is always **concentrated in $F_0$**, and $F_0 = F_p$.

---

### 2. The Harmonic Stack ("Equal-Step Wooden Ladder")
* **What it looks like:** Multiple parallel horizontal or curved bars stacked vertically on top of each other.
* **Examples:** *Urocissa erythroryncha* (Red-billed Blue Magpie), *Phasianus colchicus* (Ring-necked Pheasant), crows, and pigeons.
* **How to read it:**
  * **Bottom rung = $F_0$:** The lowest bar in the stack is always $F_0$.
  * **Darkest rung = $F_p$ & Dominant Energy:** Look for the rung that looks darkest (or glows brightest on a dark background). If the bottom bar is darkest, Dominant Energy is **concentrated in $F_0$**; if Rung 2 or Rung 3 is darkest, Dominant Energy has **shifted to $2\times$ or $3\times$**, and that rung's kHz value is $F_p$.
* **The "Equal-Step Ladder" Rule (Zero Math Needed):**
  * Unlike Fibonacci numbers (where gaps grow wider), a harmonic ladder adds the **exact same step ($F_0$)** every time you climb one rung—just like evenly spaced rungs on a wooden ladder:
    * **Rung 1 ($F_0$):** `1.6 kHz` *(bottom bar)*
    * **Rung 2 ($2\times$):** `1.6 + 1.6 = 3.2 kHz`
    * **Rung 3 ($3\times$):** `3.2 + 1.6 = 4.8 kHz`
    * **Rung 4 ($4\times$):** `4.8 + 1.6 = 6.4 kHz`
  * **Visual Ruler Trick for Missing Bottom Bars:** Sometimes a bird's throat resonates so strongly at Rung 2 (`3.2 kHz`) that Rung 1 (`1.6 kHz`) is too faint to see. Measure the vertical gap between any two adjacent rungs (`4.8 - 3.2 = 1.6 kHz`) and step down by that same gap (`3.2 - 1.6 = 1.6 kHz`) to find the hidden $F_0$.

---

### 3. The Fuzzy Vertical Smudge or Needle (Broadband / Noisy Call)
* **What it looks like:** A vertical spike, click, rasp, or fuzzy cloud with no clear horizontal rungs.
* **Examples:** Sharp `"tcheck"` alarm scolds, harsh jay screeches, dry chat clicks.
* **How to read it:**
  * **Skip $F_0$ completely:** Because there is no clear tonal pitch, $F_0$ does not exist—never describe a broadband smear as "concentrated in $F_0$."
  * **Measure $F_p$ only:** Find the single darkest core inside the vertical smudge—that frequency value is your Peak Frequency ($F_p$).


---

## 5. Standard Notation & Spreadsheet Formatting

* **Use an en-dash (`–`) for ranges**, never a tilde (`~`, which denotes approximation).
* **Keep units (`kHz`) and decimal places consistent.**

| Scenario | Recommended Notation |
| :--- | :--- |
| **Stacked harmonic call (verified `F₀`)** | `F₀ = 2.2–3.5 kHz (harmonics to 9+ kHz)` |
| **Steady tonal whistle** | `F₀ = 2.5 kHz (2.0–3.2 kHz)` |
| **Rapid trill / sweeping song phrase** | `F₀ range: 3.2–7.2 kHz` or `Fₚ = 5.0 kHz (3.2–7.2 kHz)` |
| **Single cluster / noisy call / MP3 file** | `Fₚ = 5.0 kHz (4.0–6.5 kHz)` |
| **Call with nonlinear subharmonics** | `F₀ = 4.0 kHz (3.5–4.5 kHz; subharmonics present)` |


---

## 6. Sources & Verification Bibliography

All fundamental frequency (`F₀`), peak frequency (`Fₚ`), bandwidth, and harmonic structure entries in the **Species Frequency & Harmonics Reference** table are synthesized from verified regional audio archives, East Asian ornithological handbooks, and peer-reviewed bioacoustic literature.

### Primary Verified Sound & Spectrogram Archives
* **Macaulay Library (Cornell Lab of Ornithology):** Primary archive for uncompressed `.wav` and high-bitrate recordings across South Korea, Taiwan, Japan, and mainland East Asia, analyzed via Raven Lite / Raven Pro spectrogram displays (`macaulaylibrary.org`).
* **Xeno-canto Foundation:** Community-curated global wildlife sound archive used to cross-check geographic subspecies variations (`H. c. borealis`, `L. s. bentet`, `O. s. hambroecki`, `D. a. braunianus`, `S. n. yamadae`) and compare `.wav` vs. `.mp3` spectral attenuation (`xeno-canto.org`).
* **Birds of the World (Cornell Lab of Ornithology):** Species-level vocalization accounts, call-type classifications (contact, flight, alarm, territorial song, mechanical drumming), and behavioral context (`birdsoftheworld.org`).

### East Asian & Regional Ornithological Handbooks
* **Brazil, M. (2009):** *Birds of East Asia: China, Taiwan, Korea, Japan, and Russia*. Princeton University Press. (Baseline vocalization descriptions and taxonomic scope across the East Asian flyway.)
* **Lee, W.-S., Koo, T.-H., & Park, J.-Y. (2000 / 2014):** *A Field Guide to the Birds of Korea*. LG Evergreen Foundation. (Korean resident, winter visitor, and passage migrant call-type reference.)
* **Severinghaus, L. L., Ding, T.-S., Fang, W.-H., Lin, W.-H., Tsai, M.-C., & Yen, C.-W. (2012):** *The Avifauna of Taiwan* (2nd ed.). Forestry Bureau, Council of Agriculture, Executive Yuan, Taiwan. (Vocalization profiles for Taiwan endemics and endemic subspecies, including *Arborophila crudigularis*, *Bambusicola sonorivox*, *Heterophasia auricularis*, *Liocichla steerii*, *Locustella alishanensis*, *Myophonus insularis*, *Pnoepyga formosana*, *Pomatorhinus musicus*, *Regulus goodfellowi*, *Dicrurus aeneus braunianus*, *Otus spilocephalus hambroecki*, and *Strix nivicolum yamadae*.)
* **del Hoyo, J., Elliott, A., Sargatal, J., Christie, D. A., & de Juana, E. (Eds.):** *Handbook of the Birds of the World* (Vols. 1–16). Lynx Edicions. (Comprehensive family- and species-level voice summaries.)

### Bioacoustics, Spectral Analysis & Nonlinear Phenomena Literature
* **Marler, P., & Slabbekoorn, H. (Eds.) (2004):** *Nature's Music: The Science of Birdsong*. Elsevier Academic Press. (Syrinx acoustics, harmonic overtone generation, frequency modulation, and source-filter vocal tract mechanics.)
* **Catchpole, C. K., & Slater, P. J. B. (2008):** *Bird Song: Biological Themes and Variations* (2nd ed.). Cambridge University Press. (Fundamental frequency vs. harmonic suppression in oscine passerines.)
* **Pieplow, N. (2017 / 2019):** *Peterson Field Guide to Bird Sounds of Eastern / Western North America*. Houghton Mifflin Harcourt. (Standardized visual spectrogram taxonomy: pure whistles, harmonic stacks, nasal timbres, broadband clicks, and rapid frequency-modulated trills.)
* **Fitch, W. T., Neubauer, J., & Herzel, H. (2002):** Calls out of chaos: the adaptive significance of nonlinear phenomena in mammalian vocal production. *Animal Behaviour*, 63(3), 407–418; and **Wilden, I., Herzel, H., Peters, G., & Tembrock, G. (1998):** Subharmonics, biphonation, and deterministic chaos in mammal vocalization. *Bioacoustics*, 9(3), 171–196. (Acoustic framework for identifying subharmonics `F₀/2` vs. true harmonic ladders.)
* **Taichikato:** *Spectral Analysis of Vocalization* (iNaturalist Journal Guide: `inaturalist.org/journal/taichikato/140583-spectral-analysis-of-vocalization-text-in-japanese`). (Practical field methodology for reading sonograms on iNaturalist.)

