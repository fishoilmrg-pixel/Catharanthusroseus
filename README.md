# # Catharanthus roseus Sequence Repository

This repository holds a Whole-Genome Shotgun (WGS) sequence record and documentation for *Catharanthus roseus* (Madagascar periwinkle) for coursework and reference.

## Objectives
- Preserve and document the `KAI5681329` EMBL-format record from *Catharanthus roseus* genomic DNA.
- Keep accession metadata, source context, and basic handling rules easy to find.
- Support reproducible review and future updates without losing provenance.

## Record Summary (`data/KAI5681329.embl`)
- **Accession / Version:** `KAI5681329` (SV 1), linear genomic DNA (WGS), 1,575 bp.
- **Product / Locus:** Hypothetical protein (`protein_id="KAI5681329.1"`, `locus_tag="M9H77_02556"`), 5-exon `join` CDS on linkage group `LG01` (refers to `JAMLDZ010000001.1`).
- **Sample & Project:** Young leaf tissue (`sample1`), BioSample `SAMN28593743`, BioProject `PRJNA841429` (INSDC submission by Sun S., Li Y., and Sun C., 2022).

## Guidelines
- **File format:** Store sequence records as `.embl` inside `data/` using their accession ID (for example, `KAI5681329.embl`).
- **Commit messages:** Use short, descriptive messages when adding or editing files.
- **Data integrity:** Do not alter sequence or feature lines silently; note any changes in the commit message and keep accession IDs intact in citations.

## Repository Contents
| File / Folder | Description |
| :--- | :--- |
| `data/KAI5681329.embl` | EMBL-format WGS record and CDS translation for `KAI5681329`. |
| `README.md` | Overview, record metadata, objectives, and guidelines. |

## How to Use
1. Open `data/KAI5681329.embl` to inspect feature qualifiers (`FT`) and the nucleotide block (`SQ`).
2. Use **Raw** or the download icon in the file viewer to save a local copy.
3.
