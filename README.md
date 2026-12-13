# The Secret of Pisciarelli Mud Pool

A retro point-and-click adventure game with a procedural Web Audio chiptune soundtrack, inspired by classic graphic adventures.

## Overview

It is 9:00 AM, and Marty's thesis is due at 5:00 PM. To finish on time, he must sample a boiling, acidic hydrothermal mud pool at **Pisciarelli**, screen a metagenomic fosmid library, identify and annotate a candidate **GH179** glycoside hydrolase, purify the recombinant enzyme, and assay it at **92 °C**, all while navigating lab routines, command-line bioinformatics steps, and familiar faces along the way.

Built as a single self-contained HTML5/JavaScript file with zero external runtime dependencies, *The Secret of Pisciarelli Mud Pool* pairs pixel-art scenes and classic verb-and-inventory puzzle mechanics with real-world molecular biology, bioinformatics, and enzymology concepts.

## Features

* **Classic Point-and-Click Gameplay:** Explore 5 pixel-art rooms (Corridor, Pisciarelli field site, Molecular Biology, Bioinformatics Core, and Biochemistry lab) with a verb bar (`Look at`, `Pick up`, `Use`, `Talk to`), context-sensitive clicks, and inventory combinations.
* **Science-Driven Puzzles:** Progress through sampling and metadata labeling, metagenomic DNA (`mDNA`) extraction, `pCC1FOS` fosmid library screening with `pNP-GlcNAc`, sequencing read processing (`Bowtie2`, `SPAdes`, `Prodigal`, `run_dbcan`), `Rosetta2` + `NusA` expression, `Ni2+-NTA` purification, protease tag cleavage, and high-temperature enzymatic assays.
* **Bilingual Support (EN / IT):** Switch between **English** and **Italian** right from the start screen.
* **Procedural Web Audio Chiptune OST:** Includes 6 synthesized tracks (one per room plus a finale theme) and sound effects generated in real time via the Web Audio API.
* **In-Game Hint System:** Use **Ask Strazzulli** whenever you need a nudge on the next protocol or command.
* **Day-of-the-Week & Retro Details:** Features a Thursday outfit detail (*Nerd Thursday*) and tributes to classic graphic adventure games.

## Controls

* **Walk / Default Action:** Left-click on the scene or an object.
* **Examine:** Right-click on a hotspot or an inventory item.
* **Select Verb:** Click a verb button or press `L`, `P`, `U`, or `T`.
* **Combine Items:** Select an item in the inventory and click another item or scene hotspot.
* **Clear Selection / Verb:** Press `Esc` or click empty ground.
* **Hint & Audio:** Click **Ask Strazzulli** for hints and **Music: on/off** to toggle audio.

## How to Play

1. Download or clone the repository containing `The Secret of Pisciarelli Mud Pool V3.html`.
2. Open the HTML file in any modern web browser.
3. Select **English** or **Italiano** to start.

You can also publish it on **GitHub Pages** by renaming the HTML file to `index.html` (or linking directly to it).

## Credits

* **Written and conceived by:** Andrea Strazzulli (Department of Biology, University of Naples "Federico II").
* **Made with the support of:** Claude.ai.
* **Inspired by:** The *Discovery and Application of Extremophilic Enzymes* course and classic graphic adventure creators.
