# Earbirding East Asia: Tools & Methodology

Browser-based resources for objective, spectrogram-driven bird identification in the **[Earbirding East Asia](https://www.inaturalist.org/projects/earbirding-east-asia)** project on iNaturalist.

## 1. Project Web Tools

*Bookmark the following two pages for quick access during field and desktop identification:*

* **[Earbirding Comment Generator](https://tantry.github.io/earbirding-tools/earbird_e-asia_generator.html)**: Generates formatted HTML citation blocks with spectrogram details and direct reference links for iNaturalist comments.
   The auto-fill feature requires your personal Xeno-canto API key (stored in your browser's local storage). **Keep your API key private — never share it!**. 
* **[Species Frequency & Harmonics Reference](https://tantry.github.io/earbirding-tools/earbird_e-asia_reference.html)**: Searchable reference table of fundamental (`F₀`) and peak (`Fₚ`) frequency ranges and harmonic structure notes across East Asian bird taxa.


## 2. Methodology & Guides

* **Analyze the Spectrogram:** Compare spectrogram patterns and frequency ranges against verified reference recordings rather than relying solely on auditory impressions. If the iNaturalist platform does not display a spectrogram, we recommend installing the **iNatSpectro Browser Addon** for [Chrome/Chromium-based](https://chromewebstore.google.com/detail/inatspectro/dkcpffpppiggohlejjcoafbhhdcmnapc) and [Firefox](https://addons.mozilla.org/en-GB/firefox/addon/inatspectro/) browsers.

* **Read Spectral Features:** See the **[Bioacoustics & Spectrogram Reference Guide](./bioacoustics-linux-reference.md)** for measuring `F₀` vs. `Fₚ`, spotting harmonic ladders vs. MP3 compression artifacts, and typing bioacoustic symbols on Linux.
* **Cite Your Sources:** Paste exact observation URLs from Xeno-canto and the Macaulay Library into the Comment Generator to leave a transparent verification trail.
* **Clarify Media Type:** When agreeing with multi-media observations on iNaturalist, explicitly state whether you verified the *audio* or the *photo*.

## 3. Additional Links & Verification Sources

*   **[Taichikato's Guide to Spectral Analysis](https://www.inaturalist.org/journal/taichikato/140583-spectral-analysis-of-vocalization-text-in-japanese)**: Foundational visual guide to reading bird vocalization spectrograms on iNaturalist.
*   **[Xeno-canto API Documentation](https://xeno-canto.org/explore/api)**: Instructions for generating your personal API key.
*   **[Full Bioacoustic & Ornithological Bibliography](./bioacoustics-linux-reference.md#5-sources--verification-bibliography)**: Complete list of regional handbooks, bioacoustic monographs, and verified sound archives used to compile and cross-check every frequency range and harmonic description in the species reference table.

## 4. Project Architecture & Workflow

*Maintainer & continuity notes for editors, collaborators, and AI assistants:*

### 4.1. Master Working Spreadsheet (Single Source of Truth)
* All species rows, reference audio links (`[XC]` / `[ML]`), and hover-over acoustic notes (`Freq_kHz` in Column C and `Harmonics` in Column D) live inside a private Google Sheet shared exclusively with project editors.
* Whenever new taxa or vocal descriptions are sourced and verified, they are added directly to this working spreadsheet.

### 4.2. Generating Public HTML Snapshots
* The spreadsheet contains a container-bound Google Apps Script (`exportSearchableHTML`) wired to an in-sheet **Export HTML** button (also runnable via **Extensions → Apps Script**).
* Clicking the button compiles the active sheet—preserving rich-text hyperlinks, formulas, italics, and hover notes—into a standalone HTML file (`earbird_e-asia_reference.html`) saved to the editor's Google Drive.
* That file is uploaded to this repository to update the live searchable reference page.

### 4.3. Offline Backups & Replication
* Periodic offline backups (`.xlsx` and `.gs` exports) are stored locally rather than in the public repository so the live HTML snapshot remains the sole public reference.
* Anyone interested in replicating the spreadsheet generator or contributing new species data is welcome to open an **Issue** here, contact @nezlei (Earbirding East Asia project owner) or @bushgrad (Earbirding East Asia project admin) on iNaturalist.

**73**
