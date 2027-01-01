# Machine Learning Workshops: Authors Atlases

**Open the list: https://atlas-science.github.io/ML-Workshops_atlas/**

Maps of the people of 141 workshops on machine learning and artificial intelligence that were held together with several conferences: NeurIPS, ICLR,
ICML or others. Machine learning means that a computer learns from examples instead of following rules
written by hand. Each workshop has its own organizers and programme committee, so each has a map of its own.

- Every circle is a person who wrote a paper, gave a talk or was an organizer at the workshop.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.

The list of the workshops is in [WORKSHOPS.md](WORKSHOPS.md). Workshops that were held only together with NeurIPS are in
[NeurIPS_atlas](https://github.com/ATLAS-science/NeurIPS_atlas), those held only together with ICLR in
[ICLR_atlas](https://github.com/ATLAS-science/ICLR_atlas), and those held only together with ICML in
[ICML_atlas](https://github.com/ATLAS-science/ICML_atlas), only together with AAAI in
[AAAI_atlas](https://github.com/ATLAS-science/AAAI_atlas), and only together with IJCAI in
[IJCAI_atlas](https://github.com/ATLAS-science/IJCAI_atlas), only together with ICANN in
[ICANN_atlas](https://github.com/ATLAS-science/ICANN_atlas), only together with ICDL in
[ICDL_atlas](https://github.com/ATLAS-science/ICDL_atlas).

## What is inside

The editions held with NeurIPS (2007-2026), ICML (2005-2026) and ICLR (2019-2026), four held with ACL
(2021-2026), two with EMNLP (2025, 2026), those held with AAAI (2002-2025) and IJCAI (1995-2026), one held with CVPR (2024), one held with ACII (2024), HRI (2025) and ICANN (2026), and two held with ICDL (2021-2026), ICRA (2024) and TAROS (2026): papers, invited talks, panels and organizers. The editions held with other conferences are not here yet.

## Where the data come from

- The pages of the workshops on [neurips.cc](https://neurips.cc/), [icml.cc](https://icml.cc/) and
  [iclr.cc](https://iclr.cc/), the sites of the conferences, and the accepted papers on [openreview.net](https://openreview.net/) they link to.
- [ACL Anthology](https://aclanthology.org/), the open library of ACL: the workshops held with ACL and EMNLP.
- The yearly workshop reports of the [AI Magazine](https://ojs.aaai.org/aimagazine/): the organizers of the workshops held with AAAI.
- The [web site](https://dnd-sidc.github.io/) of the workshop *Dungeons, Neurons, and Dialogues*.
- The web sites of the workshops [HARL](https://harlworkshop.github.io/) and [AI:CogDev](https://sites.google.com/view/aicogdev-workshop/).
- The web sites of IJCAI (2009-2023) and [CEUR-WS](https://ceur-ws.org/): the organizers of the workshops held with IJCAI.
- [dblp](https://dblp.org/), the computer science bibliography (licence CC0). It gives every author an id of their own,
  so two people with the same name stay two circles. Where a workshop has a book of its own in dblp, its papers come from there.

## What is missing

- The editions held with other conferences than NeurIPS, ICML, ICLR, ACL, EMNLP, AAAI and IJCAI.
- The papers of some editions held with ICLR: their pages do not name them (the page of the workshop says which years).
- NeurIPS and ICML: the people of the talks and papers before 2020: the pages of those years name only the titles and the organizers.
  The papers of 2015-2019 whose title is in dblp are here.
- Some papers of the editions held with IJCAI: some workshops had no open book, and the joint books of AMEC and TADA do not say which paper belongs to which.
- Some names fit no single person in dblp and are written as printed.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page of the workshop, or open an
[issue](https://github.com/ATLAS-science/ML-Workshops_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/<workshop>/` | the page of one workshop |
| `<workshop>/data/` | its data: papers, talks, organizers, dates, places |
| `data/sources/` | the tables: the workshops and what was given there |
| `tools/import_workshops.py` | writes the data of the workshops from the tables |
| `tools/build_workshops.sh` | checks and builds all workshops |

To rebuild: `pip install -r requirements.txt`, then `sh tools/build_workshops.sh`.
