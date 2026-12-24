# HelixCraft

**AI-powered gene engineering desktop software**

[简体中文](README.md) · **English** · [日本語](README_ja.md) · [한국어](README_ko.md) · [Français](README_fr.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Italiano](README_it.md) · [العربية](README_ar.md) · [हिन्दी](README_hi.md) · [ไทย](README_th.md) · [Tiếng Việt](README_vi.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md)

HelixCraft is a desktop application for molecular biology and gene engineering research. It supports
the complete workflow from *finding a gene → reading sequences → designing clones → in-silico
assembly → experiment verification → data management*: vector map editing, sequence analysis,
primer design, restriction digestion and gel electrophoresis simulation, cloning workflows, Sanger
chromatogram analysis, species data lookup, protein analysis, and an optional AI assistant. All
data stays on your own computer — no account, no cloud dependency. The interface is available in
20 languages.

Typical scenarios:

- Open a plasmid file and see its features and restriction sites at a glance, then export a
  publication-quality map figure;
- Simulate a Gibson / Golden Gate / restriction-ligation plan end-to-end on the computer before
  setting up a single reaction;
- Design cloning primers or exon-junction-spanning qPCR primers with scoring and evaluation
  evidence;
- Review sequencing chromatograms, assemble reads, and align results back to your recombinant
  vector;
- Annotate and quantify lanes/bands on gel photos;
- Analyze a protein sequence for physicochemical properties, subcellular localization, PTM sites
  and 3D structure;
- Organize vectors, genes, primers and sequencing files per project, transfer them between lab
  computers, and back them up.

## What's new in v0.7.0

- **Protein function workbench**: the structure viewer becomes a five-region workspace linking the 3D viewport, sequence track and Analysis / Layers / Display / Properties dock; adds confidence and PAE, residue cards, interactions / pockets / nucleic-acid contacts, membrane and channel analysis, conservation coloring, structure superposition, interaction complexes, mutation planning, construct design, cleavage-site detection and functional dossiers.
- **Vector engineering and exact assembly**: the application-system vocabulary grows to 63 systems across 11 families, with the seed component library updated to v32 (1,245 entries); insertion planning now validates orientation, reading frame and restriction sites, with Golden Gate fusion-frame correction, automatic exact insertion and base-by-base product checks.
- **Workflows, Agent and extras**: broader non-Gibson assembly coverage and ORF summaries in cloning workflows, hardened Agent tool loop, write guards and context compression; this release also includes release notes, a project intro video and an academic presentation.

## Key capabilities

- **Gene information retrieval**: local gene library search, NCBI Gene/accession import, species-plugin lookups (RAP-DB / MSU / RiceData, Ensembl Plants, Phytozome), cross-source IDs and references, expression data (ePlant / Expression Atlas), UniProt annotations, and a single gene page with alleles, phenotypes, GO/InterPro and references.
- **Vector maps & sequence editing**: linked circular/linear map and sequence text; restriction sites, primer bindings, ORFs and mutations overlaid; smart component annotation, application-system recognition and insertion planning; publication-quality SVG/PDF/PNG export.
- **Cloning design**: a 30-node workflow canvas for Gibson, Golden Gate, T4 ligation, TA/TOPO, Gateway LR/BP and BioBrick; real-time in-silico PCR, digest and assembly simulation before any bench work; 20-chapter / 163-step workflow course and 7 batch axes.
- **Primer design**: general, cloning and qPCR modes with 50+ parameters, Tm/GC/hairpin/dimer scoring, exon-junction strategies and in-silico PCR off-target checks.
- **Sequencing verification**: AB1 chromatogram viewer, CAP3 read assembly, recombinant-vector full-chain verification (coverage, junctions, variants, reference drift) with an AI build report, ClustalW alignment and trees.
- **Gel analysis & simulation**: deep-learning lane/band detection, fragment-size and DNA-amount quantitation from a marker, and virtual gel electrophoresis of digest results.
- **Protein workbench & structure analysis**: Mol* 3D viewer with a full protein function workbench (confidence, contacts/pockets, membrane & channels, conservation, superposition, complexes, mutation planning, construct design and cleavage sites); RCSB PDB / AlphaFold DB and local structures, SWISS-MODEL prediction, physicochemical/localization/PTM analysis and .hcp protein packages.
- **Lab data & collaboration**: ELN/LIMS project manager (materials, structured measurements, stage workspaces, templates, reports), vector/gene/primer/sequencing databases, encrypted LAN transfer, automatic backups; course-style guided tutorials; optional AI assistant; 20-language interface.

## Screenshots

![Gene information & cross-source annotations](screenshots/gene-detail.png)

![Vector database](screenshots/02-vectors.png)

![Vector map & sequence editor](screenshots/03-vector-editor.png)

![Cloning workflow](screenshots/06-workflow.png)

![Primer design & evaluation](screenshots/05-primers.png)

![Restriction enzyme library](screenshots/08-enzymes.png)

![Protein structure library](screenshots/protein-library.png)

![Protein 3D structure viewer](screenshots/protein-structure.png)

![SWISS-MODEL structure prediction](screenshots/swissmodel-dialog.png)

![Project manager & ELN](screenshots/01-projects.png)

![Restriction digest analysis](screenshots/digest.png)

![Sequencing alignment and verification](screenshots/align.png)

![Gel image analysis](screenshots/gel-analysis.png)

![Linear vector map](screenshots/linear-map.png)

## Contents

[Download](#download) · [Installation](#installation) · [Auto-update](#auto-update) ·
[Feature overview](#feature-overview) · [Species data plugins](#species-data-plugins) ·
[Data safety & privacy](#data-safety--privacy) · [Supported file formats](#supported-file-formats)

## Download

The latest version is always published on the
[**Releases · `latest` channel**](releases):

| Platform | Installer | How to install |
|---|---|---|
| Windows 10 / 11 (x64) | `HelixCraft.Setup.<version>.exe` | Run the installer wizard |
| macOS 13+ (universal) | `HelixCraft.Setup.<version>.dmg` | Open the `.dmg` and drag HelixCraft into Applications |
| Debian / Ubuntu (x86_64) | `helixcraft_<version>_amd64.deb` | Double-click, or `sudo apt install ./<file>` |

The `latest` channel is also the data source of the in-app "check for updates"; its assets are
replaced on every release. Older versions are archived under their own
[release tags](releases).

### Verifying the download

`latest.json` in the same release is the update manifest used by the app. It lists every
installer's file name, size and SHA-256 digest, so you can verify the download is complete and
untampered:

```bash
# Linux
sha256sum helixcraft_<version>_amd64.deb
# Windows PowerShell
Get-FileHash .\HelixCraft.Setup.<version>.exe -Algorithm SHA256
```

## Installation

### Windows

- Requirements: Windows 10 or later (x64).
- Run `HelixCraft.Setup.<version>.exe` and follow the wizard (all-users install by default,
  administrator privileges required).
- The wizard offers an optional **sample data** component (sample vectors, cloning workflows and
  species data plugins) so new users can explore right away. Sample data is imported only when the
  corresponding content does not exist yet — **it never overwrites data you have created**.
- **Installing over an existing copy keeps all your data.** Data lives in `%APPDATA%\HelixCraft`
  (species sub-databases in `%APPDATA%\HelixCraftData`); uninstalling does not remove it.

### macOS

- Requirements: macOS 13 or later (universal: Intel and Apple Silicon).
- Open `HelixCraft.Setup.<version>.dmg` and drag **HelixCraft** into **Applications**.
- The build is ad-hoc signed (not notarized): on first launch, right-click the app and choose **Open** (or allow it in System Settings → Privacy & Security). User data lives in `~/Library/Application Support/HelixCraft` and is **not removed on uninstall**.

### Linux (Debian / Ubuntu, x86_64)

- Double-clicking the `.deb` hands it to the system graphical installer (GNOME Software /
  App Center / KDE Discover / GDebi); the terminal equivalent is
  `sudo apt install ./helixcraft_<version>_amd64.deb`.
- The app installs to `/opt/HelixCraft`; user data lives in `~/.config/HelixCraft` and **is not
  removed on uninstall**.
- CJK fonts are recommended (the package declares `Recommends: fonts-noto-cjk`; installing with
  `dpkg -i` skips dependencies — use `apt install` instead).
- Dependencies are declared as alternatives such as `libgtk-3-0 | libgtk-3-0t64`, so the t64
  rename introduced in Ubuntu 24.04 does not break dependency resolution.
- No AppImage is provided.

### Opening files directly

After installation, double-clicking (or dragging onto the app window) opens files in HelixCraft:
GenBank (`.gb` `.gbk`), FASTA (`.fasta` `.fa`), SnapGene (`.dna`), EMBL (`.embl`) → sequence
editor; `.ab1` chromatograms → chromatogram viewer; protein sequences (`.faa` `.genpept`) and
protein packages (`.hcp`) → protein sequence/structure viewer; `.tif` gel images → gel image
analysis.

## Auto-update

About 20 seconds after launch the app checks for updates in the background (on by default, at most
once per 24 hours, can be disabled in settings). A new version is **announced only — nothing is
downloaded automatically**; downloads go over HTTPS with resume support and SHA-256 verification,
and installers failing verification are rejected. On Windows the NSIS wizard completes the
installation and restarts the app; on Linux the downloaded `.deb` is handed to the system software
installer, and if the system cannot launch one, the app shows the installer path with a "reveal in
folder" action.

## Feature overview

### Find and study a gene

- **Multiple ways to find genes**: search the local gene database; import by NCBI Gene ID /
  Accession; look up by species-database identifiers through plugins (rice RAP-DB / MSU / RiceData
  IDs, Ensembl Plants stable IDs, Phytozome gene IDs); import local GenBank / FASTA files or gene
  data packages shared by colleagues.
- **One detail page with everything**: annotations aggregated from species databases (alleles,
  mutant phenotypes, GO / InterPro, references); spatio-temporal expression (expression charts and
  tissue heatmaps); unified management of the gene's genomic / mRNA / CDS / protein sequences, with
  on-demand download from NCBI.
- Transcript variants open individually; protein sequences hand off to the protein structure
  viewer in one click. Duplicate entries can be merged; deletion lists affected data first and
  lets you choose the scope.

### Vector maps & sequence editing

- **Circular / linear map and sequence text, bidirectionally linked**: click the map to select the
  sequence, click the sequence to locate it on the map. Features are colored by type; restriction
  sites, primer binding positions, ORFs and mutation markers overlay on top. Map styling (colors,
  font sizes, legend, visibility) is fully customizable and exportable to SVG / PDF / PNG and more
  for publication figures.
- **Direct sequence editing**: type, delete and paste freely — feature coordinates adjust
  automatically after insertions/deletions. All sequence and feature operations support 50-step
  undo/redo.
- **Smart annotation**: the whole vector is compared against the component database to identify
  known elements (≥99% DNA identity or ≥90% translated match, with per-item preview before batch
  import), and the carrier's antibiotic resistance, host, promoter and reporter fields are inferred
  automatically (with confidence and evidence; existing values are never overwritten).
- **ORF prediction**: six-frame scanning (including ORFs spanning the origin of circular plasmids),
  results hover on the map, and translated products can be saved to the sequence database.
- **BLAST online search**: submit a selection to NCBI (blastn / blastp / blastx and other
  programs).
- **Amino-acid substitution design**: describe mutations as `G168A`; the app validates the original
  residue, picks the minimal-change synonymous codon and writes it back into the sequence.
- **Vector recognition**: combines component-database homology, backbone signatures and name semantics to identify 63 application systems in 11 families plus common cloning systems, with evidence and confidence; the seed component library is now v32 (1,245 entries).
- **Insertion planning & exact build**: recommends insertion slot, orientation, reading frame and cloning method for the chosen backbone; validates restriction-ligation and Golden Gate 4 bp fusion-frame chemistry, generates the exact insert product and verifies it base by base.

### Digestion simulation & virtual electrophoresis

- Single / double / multi-enzyme digests give fragment lists in real time, correctly handling sites
  spanning the origin of circular plasmids.
- **Virtual gel electrophoresis**: send digest results to the gel simulation, choose a marker
  (DL2000, 1 kb Ladder and 9 other common ladders), agarose concentration, voltage and run time;
  band positions follow literature-calibrated migration models, so you can preview whether the
  diagnostic digest will separate your target band.
- Methylation effects (Dam / Dcm / CpG) are checked automatically, flagging sites blocked in
  common strains.
- **Restriction site assistant**: a wizard recommends candidate sites and a first choice when you
  are not sure where to clone.

### Designing cloning experiments (in-silico rehearsal)

- **Cloning workflow canvas**: wire the experiment up like a flowchart — sequence sources → primer
  design / codon optimization → virtual PCR → digest / purification → assembly → transformation /
  colony PCR / sequencing verification → save back to the database; 30 node types in total. Every
  node's output is **computed in real time**: change an upstream input and everything downstream
  re-simulates immediately. When the graph is complete you can inspect the full sequence of the
  final recombinant plasmid — a design counts only when it matches your expectation. Undo/redo,
  autosave and JSON import/export are supported.
- **Assembly strategies**: Gibson, Golden Gate (BsaI / BbsI / BpiI / SapI, with spacer-base
  recommendations), T4 ligation, TA / TOPO cloning, Gateway LR / BP, BioBrick.
- **Molecular build canvas (Beta)**: for "pick a backbone, drop in features" design — choose the
  backbone from the vector library, fill gaps with components, pick an assembly method, and the
  app generates the linearization strategy, all primer sequences, the assembly setup, expected
  colony-PCR fragments and sequencing-primer suggestions. **Delivery requires the compiled product
  to match your design base-for-base.**
- **Cloning system knowledge base**: a semantic model of cloning systems (vector compatibility and
  conversion paths) helps plan routes "from vector A to vector B".
- **Workflow course & batch execution (v0.6.0)**: 20 chapters / 163 steps cover the workflow library, L1–L6 nodes and canvas, single runs and batch execution; batch mode supports 7 axes, up to 100 combinations after preflight, and run archives export Markdown / CSV reports.

### Primer design

- **General primer design**: three modes (amplify a selection / within a selection / from flanking
  regions); 50+ tunable parameters (Tm, GC, product length, 3′ stability, ...); top-20 candidates
  each with Tm, GC%, hairpin/dimer risk and a 100-point aggregate score.
- **Deep evaluation & human-in-the-loop**: false-priming sites, primer efficiency and stability
  profiles; when unsatisfied, just give feedback ("3′ end too stable", "Tm too low") and the app
  re-searches in a targeted way.
- **qPCR primer wizard**: automatically aligns mRNA against the genome, draws the exon structure,
  and designs in graded strategies — primers spanning exon junctions first, intron-spanning
  amplicons next — mechanistically avoiding genomic DNA interference. Results come with an MIQE
  compliance score and are linked to the gene on save.
- **In-silico PCR**: check expected product sizes and off-target amplification for any primer
  pair before ordering.
- **Primer database**: primer-pair management (qPCR / general / cloning / detection), gene links,
  project assignment, Excel import/export and an audit log of changes.

### Sequencing analysis

- **Chromatogram viewer**: open AB1 files to inspect the four-channel fluorescence traces and
  quality values, compare against a reference base by base. Manual corrections are possible — the
  instrument output remains authoritative and is never silently overwritten.
- **Read assembly**: multiple Sanger reads are assembled automatically (CAP3-style), producing
  contig consensus sequences with coverage depth and low-quality region hints; a finished contig
  can be sent straight to alignment.
- **Recombinant vector verification**: reads are aligned back onto your vector, automatically
  picking the better strand orientation (circular vectors spanning the origin included). A
  "vector features + read layout" diagram colors columns by conservation, making mismatches,
  insertions and deletions obvious. Multiple sequence alignment (ClustalW) and phylogenetic trees
  are also available.

### Gel image analysis

- **Three-step wizard**: open a gel photo → a built-in deep-learning model detects lanes and bands
  automatically (add/remove/drag to fine-tune) → quantitative analysis.
- **Quantitation**: after choosing the marker lane, ladder type and a reference band amount, a
  size calibration curve is fitted automatically, giving each band's **fragment size and DNA
  amount** (integrated optical density); label positions are draggable.
- **Export**: annotated analysis figures (PNG / JPG / BMP / TIF) and quantitation results as JSON.
  Editing annotations later automatically flags the quantitation as stale for recalculation.

### Protein analysis

- **Protein function workbench (v0.7.0)**: a five-region workspace with 3D viewport, sequence track and an Analysis / Layers / Display / Properties dock; layers can be saved, toggled and adjusted.
- **Confidence & interactions**: pLDDT / B-factor, AlphaFold PAE, PDBe validation; hydrogen bonds, salt bridges, π stacking and other interaction types; ligand / nucleic-acid contacts and pocket candidates; cross-structure superposition with per-residue deviation, conservation track and 3D coloring.
- **Membrane & channels**: local transmembrane prediction and structure-based detection, topology and depth coloring, 3D lipid-bilayer representation, channel / bottleneck analysis and adjustable membrane range/position.
- **Complexes, mutation planning & construct design**: SWISS-MODEL multi-chain modelling, PDB experimental complex lookup; residue cards, mutation plans and mutagenesis primers; construct boundaries / tags / linkers and cleavage-site detection; Markdown functional dossier export.

- **Three linked views**: topology diagram (transmembrane regions, signal peptides, secondary
  structure cartoons) ↔ amino-acid sequence panel (multi-segment selection) ↔ 3D structure
  (fetched on demand from RCSB PDB / AlphaFold DB). Clicking any site or segment highlights both
  the sequence and the structure.
- **Local analysis in seconds**: molecular weight, isoelectric point, hydrophobicity, amino-acid
  composition; subcellular localization prediction (signal peptides, transmembrane regions, NLS,
  with compartment ranking and confidence); seven classes of PTM sites including phosphorylation,
  ubiquitination and glycosylation; disordered, low-complexity, coiled-coil and antigenic regions.
- **Online refinement**: top-scoring candidates are submitted to InterProScan domain scans and
  BLAST homology searches, transferring curated Swiss-Prot annotations onto your sequence
  (additions only, never overwriting local conclusions, with source labels).
- **SWISS-MODEL structure prediction**: for proteins without a structure file, model the saved amino-acid sequence online; the result is saved locally and linked to the sequence file and its gene.
- **Protein annotations**: import/export compatible with UniProtKB / GFF3 / InterProScan /
  GenPept and more; a protein package (`.hcp`) bundles sequence, structure, annotations and
  rendering settings into one shareable file.

### Laboratory data management

- **Five databases**: vector database (template / recombinant vectors, two-level work groups);
  sequence database (sequencing files, gene sequences and other sequences in one view, filterable
  by gene / project / vector / primer associations); primer database; enzyme database (580+
  restriction enzymes with recognition sequences, cut maps, types, ends and temperatures, plus
  custom enzymes); project manager (attach vectors / genes / primers / sequencing files per
  project).
- **Sharing**: an entire vector work group can be packed into one `.hcvec` file for colleagues,
  who preview item by item on import; two computers running HelixCraft on the same LAN can
  exchange data over an encrypted 8-digit-pairing-code channel — the receiver only fills in blank
  fields and never overwrites existing edits.
- **Backup & restore**: automatic backups on launch (5 kept), manual full backup (a single ZIP)
  and one-click restore.
- **Protected deletion**: deleting vectors / genes / primers lists all affected associations
  first; you choose the scope.

### AI assistant (optional)

- Works with any OpenAI-compatible model endpoint once configured (the API key stays on your
  machine): streaming chat, voice input, spoken replies and prompt polishing.
- **Aware of and able to operate the app**: it knows which gene / vector / window you have open
  and can switch pages, locate entities, query and modify data on request — modifications go
  through exactly the same path as manual edits and can be undone.
- **Cloning protocol text parsing**: paste a methods paragraph from a paper; the AI extracts a
  structured protocol (backbone, insert, enzymes, assembly method), and the app's deterministic
  engine then generates primers and an experiment guide — **the AI only reads the text and never
  produces a single base**.
- **Without an AI key, every feature has a fully manual path — the app remains complete.**

## Species data plugins

Gene annotations and expression data arrive via "species plugins", installable / toggleable in
settings. The installer bundles rice annotation data (~100k entries); more online sources are
available through plugins:

| Plugin | Data sources | What you get |
|------|-----------|--------------|
| Rice | RAP-DB, MSU-RGAP, RiceData, RiceXPro | locus annotations, exon structure, synonyms, mutant phenotypes, spatio-temporal expression charts (values + images), sequences in all versions, cross-database ID conversion |
| Ensembl Plants | Ensembl Plants, EBI Expression Atlas | gene search across 100+ species, sequence download, GO annotations, RNA-Seq expression |
| Phytozome | JGI Phytozome | gene search, gene models, CDS / cDNA / protein sequences, domains, homologs |
| ePlant (BAR) | BAR eFP Browser | colorized tissue-expression pictographs and per-tissue levels for 13 species |

Online-fetched annotations, sequences and images are saved locally automatically; afterwards the
local cache is read by default (refresh is manual), so everything remains viewable offline. Even
without plugins, genes of any species can be imported directly from NCBI.

## Data safety & privacy

- **All data stays local**: nothing is uploaded; network access happens only when you explicitly
  request online data (NCBI, species databases, protein structure repositories, software updates).
- **AI is fully optional**: the assistant requires your own API key, stored locally only.
- **Merges never overwrite**: installing sample data, importing packages and receiving LAN
  transfers only fill in blank fields — your existing content is untouched.

## Supported file formats

| Direction | Formats |
|------|------|
| Open / import | GenBank (`.gb` `.gbk`), FASTA (`.fasta` `.fa` `.faa`), SnapGene (`.dna`), EMBL (`.embl`), chromatograms (`.ab1`), primer Excel (`.xlsx`), protein annotations (UniProtKB / GFF3 / InterProScan / GenPept), protein structures (PDB / mmCIF), HelixCraft packages (gene package / `.hcvec` vector package / `.hcp` protein package) |
| Save / export | GenBank, FASTA, SnapGene `.dna`, EMBL, map figures (SVG / PDF / PNG / JPG / BMP / TIF), annotated gel figures, primer Excel, protein annotations in 6 formats, gene data package / `.hcvec` / `.hcp`, static gene detail web page, full backup ZIP |

## Interface languages

All feature modules have been fully localized into 20 languages as of v0.3.7: 简体中文, English,
日本語, 한국어, Français, Deutsch, Español, Português, Русский, Italiano, العربية, हिन्दी, ไทย,
Tiếng Việt, Bahasa Indonesia, Türkçe, Nederlands, Polski, Svenska, Čeština. Switch any time under
"Settings → Language"; the installer's first screen also offers a language choice. Localized
project descriptions are linked in the language bar at the top.

## About this repository

This repository hosts **installers and the online update manifest only** — it does not contain the
application source code. The `latest` tag's release is the auto-update channel (assets replaced on
every version); `v<version>` tags are archived historical releases.

The repository is mirrored on [GitHub](https://github.com/liudab/HelixCraft) and
[GitCode](https://gitcode.com/BohanLab/HelixCraft) with installers published on both. The in-app
"check for updates" reads the GitHub `latest` channel (downloads go through acceleration mirrors
automatically).

## License

[HelixCraft Non-Commercial + No Claude License (MITNC-NC 1.0)](LICENSE)

## Contact

Bohan Liu @ BohanLab · liubohan@hunau.edu.cn
