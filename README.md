# Computer Vision Workshops: Authors Atlases

**Open the list: https://atlas-science.github.io/CV-Workshops_atlas/**

Maps of the people of 199 workshops on computer vision that were held together with several conferences: CVPR, ICCV,
ECCV and others. Each workshop has its own organizers and programme committee, so each has a map of its own.

- Every circle is a person who wrote a paper at the workshop, gave a talk or organized it.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

The list of the workshops is in [WORKSHOPS.md](WORKSHOPS.md). Workshops that were held with one conference only are in
the atlas of that conference: [CVPR_atlas](https://github.com/ATLAS-science/CVPR_atlas),
[ECCV_atlas](https://github.com/ATLAS-science/ECCV_atlas), [ICCV_atlas](https://github.com/ATLAS-science/ICCV_atlas).

## What is inside

The papers of the workshops held with CVPR from 2003 to 2026, with ICCV from 2001 to 2025, and with ECCV from 2004 to 2024.
The organizers of the workshops held with ECCV, and of those held with ICCV in 2017, 2019 and 2025; the invited talks of
ICCV 2017. HVU, MAR, AI+HADR and the Pre-registration Workshop were also held with NeurIPS (2019-2025): these editions are
here with their papers, talks and organizers. So are the editions held with IJCAI: WAPCV (2007), CEA (2017, 2018) and RePSS (2024, 2025).

## Where the data come from

- [dblp](https://dblp.org/db/conf/cvpr/), the computer science bibliography (licence CC0). It gives every author an id of
  their own, so two people with the same name stay two circles.
- The [open archive of the Computer Vision Foundation](https://openaccess.thecvf.com/): which paper belongs to which
  workshop (2013-2026), and the workshop papers of 2026. The books of CVPR 2003-2012 and ICCV 2007-2011 do not name the workshop of a paper:
  there the papers are told apart by their order, pages and topics.
- The books of the ECCV workshops at [Springer](https://link.springer.com/conference/eccv): the contents tell which paper
  belongs to which workshop, and the first pages name the organizers. The books of 2024 do not name the workshop of a
  paper: there the papers are told apart by their order and topics. The book of WDV holds the papers of 2005 and 2006
  together.
- [eccv.ecva.net](https://eccv.ecva.net/virtual/2026/events/workshop): the workshops of ECCV 2026. The page often names only one organizer.
- The printed guides of ICCV [2017](https://iccv2017.thecvf.com/files/ICCV_2017_Workshops_Tutorials.pdf) and
  [2019](https://iccv2019.thecvf.com/files/guides/ICCV_2019_Workshops_Tutorials.pdf) and the
  [workshops of ICCV 2025](https://iccv.thecvf.com/virtual/2025/events/workshop): organizers and invited talks.
- The pages of the workshops on [neurips.cc](https://neurips.cc/) (HVU, MAR, AI+HADR, Pre-registration).

## What is missing

- The workshops held with other conferences (ACCV, WACV, BMVC ...); the papers of the ECCV workshops of 2026 (the books are not out yet).
- The programmes: sessions, session chairs and most invited talks.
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
