# Earbirding East Asia: Tools & Methodology

Welcome to the tools repository for the **[Earbirding East Asia](https://www.inaturalist.org/projects/earbirding-east-asia)** project on iNaturalist.

This repository contains some resources for sound-based bird identification with a particular focus on the East Asia region. 

## Purpose
The goal of this project is to make sound-based identification easier and a more popular part of birding. To ensure data integrity, we rely on objective, spectrogram-based comparisons rather than just auditory impressions. These tools are designed to make that rigorous methodology faster and easier for every contributor.

## What's in this Repository?

*   **[Earbirding Comment Generator](https://tantry.github.io/earbirding-tools/earbird_e-asia_generator.html)**: A simple, browser-based tool that generates standardized HTML citation blocks. It formats your spectrogram images, reference links (Xeno-Canto and Macaulay Library), species names, and locations into a clean, professional comment for iNaturalist. Access it from the page, or download the file from [github](https://github.com/tantry/earbirding-tools/blob/main/earbird_e-asia_generator.html) to run locally offline. *(Requires your own [Xeno-Canto API key](https://xeno-canto.org/explore/api) for the auto-fill feature; your key stays stored locally in your browser regardless of how you open the tool.)*
*   **[Reference Google Spreadsheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vTspNMEK6uuPShUcEoMH8NnYBZE2jb5dhxu01wWBe-pU2RkJDsVnkoDiLLo5F82jPpFu-1qbQMSS02d/pubhtml) (In constant development)**: Evolving list of reference recordings for birds in the East Asian flyway, providing direct links to both Macaulay Library and Xeno-Canto and short descriptions.
*   **[Bioacoustics & Spectrogram Reference Guide](./bioacoustics-linux-reference.md)**: Quick reference for reading fundamental (`F₀`) vs. peak (`Fₚ`) frequencies, spotting harmonic ladders vs. MP3 compression artifacts, and typing standard bioacoustic symbols on Linux.


## How to Use the HTML Generator

You do not need to install any software or know how to code to use this tool. 

1. Download the `earbird_e-asia_generator.html` file from this repository or open the [github-hosted page](https://tantry.github.io/earbirding-tools/earbird_e-asia_generator.html)
2. Double-click the file to open it in any web browser (Chrome, Firefox, Safari, etc.).
3. Fill in the text boxes with the required information (XC ID, Macaulay ID, URLs, Species Name, Location, etc.).
4. Click **"Generate & Copy HTML"**.
5. Go to your observation on iNaturalist, switch to the HTML/Source view in the comment box, and paste the generated code.

*Note: The tool requires exact URLs. Please copy and paste the observation links directly from Xeno-Canto and Macaulay Library to ensure accuracy.*

## The Methodology

To maintain high standards for audio identification, we encourage the following workflow:
1.  **Analyze the Audio:** Compare the spectrogram of the observation against reference recordings.
2.  **Focus on Sonograms:** As Taichikato notes in his [excellent guide to spectral analysis](https://www.inaturalist.org/journal/taichikato/140583-spectral-analysis-of-vocalization-text-in-japanese), rely on the mathematical reading of the spectrogram rather than just "impression to ears."
3.  **Cite your Sources:** Use the HTML generator to leave a transparent, verifiable trail of the exact reference recordings used to make your identification.
4.  **Model the Behavior:** When agreeing with an observation, state clearly whether you verified the *photo* or the *audio*, as multi-media observations require separate verification.

## Contributing

All contributors are welcome. Whether you are a casual listener or a dedicated recordist, your input helps make sound-based birding easier and more popular across the region. 

If you have suggestions, want to help behind the scenes, or wish to contribute to the reference spreadsheet, please feel free to open an Issue or reach out via the iNaturalist project.

Happy listening!

**73s**
