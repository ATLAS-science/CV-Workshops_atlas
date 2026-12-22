# Computer Vision Workshops: Authors Atlases

**Open the list: https://atlas-science.github.io/CV-Workshops_atlas/**

Maps of the people of 114 workshops on computer vision that were held together with several conferences: CVPR, and
also ICCV, ECCV or others. Each workshop has its own organizers and programme committee, so each has a map of its own.

- Every circle is a person who wrote a paper at the workshop.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

The list of the workshops is in [WORKSHOPS.md](WORKSHOPS.md). Workshops that were held only together with CVPR are in
[CVPR_atlas](https://github.com/ATLAS-science/CVPR_atlas).

## What is inside

The papers of the workshops held with CVPR from 2003 to 2026. HVU and MAR were also held with NeurIPS (2024, 2025): these
editions are here with their papers, talks and organizers. The workshops held with other conferences are not here yet.

## Where the data come from

- [dblp](https://dblp.org/db/conf/cvpr/), the computer science bibliography (licence CC0). It gives every author an id of
  their own, so two people with the same name stay two circles.
- The [open archive of the Computer Vision Foundation](https://openaccess.thecvf.com/): which paper belongs to which
  workshop (2013-2026), and the workshop papers of 2026. The books of 2003-2012 do not name the workshop of a paper:
  there the papers are told apart by their order, pages and topics.
- The pages of the workshops on [neurips.cc](https://neurips.cc/) (HVU 2025, MAR 2024 and 2025).

## What is missing

- The workshops held with other conferences than CVPR and NeurIPS.
- The programmes: sessions, session chairs and invited talks.
- Some author names of 2024-2026 fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page of the workshop, or open an
[issue](https://github.com/ATLAS-science/CV-Workshops_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/<workshop>/` | the page of one workshop |
| `<workshop>/data/` | its data: papers, dates, places |
| `data/sources/` | the tables: the workshops, their papers and pages |
| `tools/import_workshops.py` | writes the data of the workshops from the tables |
| `tools/build_workshops.sh` | checks and builds all workshops |

To rebuild: `pip install -r requirements.txt`, then `sh tools/build_workshops.sh`.
