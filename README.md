# AminoAria

**Every protein has a song.**

AminoAria turns real protein sequences into music. Pick a creature, an organ and a protein, and hear its amino acid sequence played on violin or flute. Then play two species together and hear evolution in a two-protein duet.

**Try it:** https://YOUR-USERNAME.github.io/aminoaria/

Created by **Pengfei Song**.

---

## Why AminoAria

Inside every cell of every living thing, proteins are written in an alphabet of just twenty amino acids. A tiger's heartbeat, a frog's skin, the gel inside an aloe leaf: each depends on these strings of letters, hundreds or thousands long.

AminoAria reads those real sequences from the NCBI Protein database and gives them a voice. Oily, water-fearing amino acids sing low. Charged, water-loving ones rise to the top. When an amino acid repeats, its note holds. Where evolution kept the same amino acid for millions of years, two species sing in unison. Where life took a different path, they part.

Biology is not only something to memorize. It is something to listen to.

## Features

- **43 species** by common name in eight groups: mammals (from humans and tigers to giant pandas and blue whales), birds (peacock, ostrich, parrot, pigeon, crow, bald eagle and more), reptiles, amphibians, fish, insects, plants (from aloe vera to oak, pine, maple and cabbage) and others (E. coli and baker's yeast). You can add any other species by its scientific name.
- **Organs for each kind of life:**
  - Animals with backbones: blood, heart, lungs, liver, brain, muscle, eye, skin, kidney
  - Insects: hemolymph, brain, flight muscle, gut, fat body, compound eye
  - Plants: leaf, root, stem, flower, seed
  - Microbes: whole cell
  - Every kind of life: **Others**, proteins found in almost every living thing, such as HSP70, ATP synthase and cytochrome c. These can be compared across kingdoms, for example human against baker's yeast.
- **20 proteins per organ,** shown 10 at a time, each with a plain-language description of what it does.
- **Four languages:** instructions and the whole interface in English, Simplified Chinese (中文), French and Spanish, including species, organ and amino acid names. Protein names stay in English, as in NCBI.
- **Live sequences from NCBI Protein,** preferring curated RefSeq records. If a species has no record, AminoAria uses its closest available relative and says so.
- **Violin or flute,** with optional harp and cello accompaniment and three moods: Bright (major), Moody (minor) and Folk (Dorian).
- **About two minutes per piece,** whatever the protein's length, or choose "Whole protein".
- **Two-protein duet:** align two sequences and play them together, with violin as A and flute as B. Shows the percentage of identical amino acids.
- **Download as MIDI (.mid)** to open in GarageBand, MuseScore, FL Studio and most music apps.
- **Make a video (.mp4)** of any solo or duet: the scrolling score plus the music, square 1080 × 1080, ready to share on Facebook. Add your own picture if you like. On phones, a Share button sends it straight to Facebook or saves it to your photos.
- **Live score:** a scrolling piano roll and highlighted sequence follow the music as it plays.

## How the music is made

1. **One note per amino acid.** The 20 amino acids are sorted by the Kyte–Doolittle hydropathy scale and given 20 consecutive notes of a D scale, from D4 up to B6. Hydrophobic (oily) residues are low and hydrophilic (water-loving) residues are high.
2. **Repeats hold.** Two or more identical amino acids in a row become one longer note.
3. **Always in key.** Every note belongs to the chosen scale, and a harmonizer picks the chord for each bar that best fits the melody.
4. **About two minutes.** The tempo adapts to the protein's length. Short proteins repeat while the accompaniment grows. Long ones play their first 600 amino acids.
5. **Duets.** Two sequences are aligned with the Needleman–Wunsch algorithm, so matching positions play at the same moment and gaps rest.

## How to use it

1. **Choose a species.** Filter by group or search by name.
2. **Choose an organ.**
3. **Choose a protein.** Press "Show 10 different proteins" for more choices.
4. **Listen.** AminoAria downloads the sequence and composes the piece. Press Play, change the instrument or mood, or download the MIDI file.
5. **Make a duet.** Press "Use as A", then either "Use as B" on a second protein, or fetch the same protein from another species with one click.

### If the automatic download does not work

You can paste a sequence by hand. Open **"Paste a FASTA sequence from NCBI"** in Step 4, then:

1. Click the NCBI link. It already searches for your protein and species.
2. Open a result. Records starting with NP_ or XP_ are curated RefSeq records. Skip any marked "partial".
3. Near the top of the record, click **FASTA**.
4. Copy everything from the `>` line to the last letter.
5. Paste it into the box and press **Compose from paste**.

## Running it yourself

AminoAria is a single file, `index.html`, with no installation or server needed.

- **On your computer:** download `index.html` and open it in Chrome, Edge, Safari or Firefox.
- **On the web:** host it with GitHub Pages (Settings → Pages → choose the `main` branch) or any static web host.

If you publish your own copy, put your email in the `NCBI_EMAIL` line near the top of the script. NCBI asks tools that use its E-utilities service to include a contact email. AminoAria already keeps to NCBI's limit of 3 requests per second.

## Privacy

AminoAria runs entirely in your browser. It has no accounts, no tracking and no ads. The only outside requests are to NCBI (and, as a backup, UniProt) for protein sequences, and to Google Fonts for the typefaces. Your settings are saved only in your own browser.

## Data and credits

- Protein sequences: **NCBI Protein**, National Center for Biotechnology Information, U.S. National Library of Medicine, accessed through E-utilities. NCBI is not affiliated with AminoAria. See the [NCBI disclaimer and copyright notice](https://www.ncbi.nlm.nih.gov/home/about/policies/).
- Backup source: **UniProt** (CC BY 4.0).
- Hydropathy scale: Kyte, J. & Doolittle, R. F. (1982). A simple method for displaying the hydropathic character of a protein. *Journal of Molecular Biology*, 157(1), 105–132.
- Fonts: Fraunces, Inter and JetBrains Mono, from Google Fonts (SIL Open Font License).
- MP4 packaging: [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) by Vanilagy (MIT License), included in `index.html`.

## License

Copyright © 2026 Pengfei Song.

AminoAria is released under the **GNU Affero General Public License v3.0** (see [`LICENSE`](LICENSE)). You may use, study, share and change it, but if you share a changed version or run it as a website, you must make your full source code available under the same license.

For other licensing, such as including AminoAria in a closed-source or commercial product, please contact Pengfei Song.
