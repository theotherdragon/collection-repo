---
title: About
layout: about
permalink: /about.html
# include CollectionBuilder info at bottom
credits: true
# Edit the markdown on in this file to describe your collection
# Look in _includes/feature for options to easily add features to the page
---

<!-- {% include feature/jumbotron.html objectid="https://cdil.lib.uidaho.edu/images/palouse_sm.jpg" %}

{% include feature/nav-menu.html sections="About the Collection;About the About Page" %} -->

## About the Collection

The Privatization of Paratransit Digital Archive documents disability transportation in Santa Clara County, California, from 1977 to 2026. The collection comprises twenty-four items spanning forty-nine years, organized around a case study of JustGo! Wheelchair Accessible Transportation Inc., a Medi-Cal Non-Emergency Medical Transportation (NEMT) provider that operated in Santa Clara County from 2016 to approximately 2022.

The collection is built in CollectionBuilder, an open-source static-site framework based on Jekyll, and is hosted on GitHub Pages. All item metadata is stored in a single CSV file (_data/metadata.csv) and rendered through CollectionBuilder's standard templates. The full metadata is available in the collection data table.
For the analytical narrative connecting these items, see the Collection Context page.

<!-- IMPORTANT!!! DELETE this comment and the include below when you are finished editing this page for your collection. The include below introduces about page features. They will show up on your collection's about page until you delete it.  -->
<!-- {% include cb/about_the_about.md %} -->

---

## Scope and Contents

| Category | Items | Date Range | Description |
|---|---|---|---|
| Federal Policy | ptx010 - ptx012 | 1973 – 1990 | ADA statute, Section 504 regulations, FTA Title VI circular |
| State/Local Policy | ptx013 – ptx018 | 2022 – 2026 | CA DMV handbook, VTA Rider's Guide, VTA Board agenda, VTA budget, DHCS Medical Transportation Manual, DHCS audit of SCFHP |
| JustGo! Business Records | ptx002 – ptx005, ptx009, ptx019, ptx020 | 2016 – 2026 | Standard Operating Procedures, dispatch records, Yellow Checker Cab voucher, oral history, voucher request log |
| Activist/Media | ptx006 – ptx008, ptx021 – ptx024 | 1977 – 2026 | Gang of 19 documentary, Gang of 19 photograph, ADAPT Las Vegas protest photograph, 504 sit-in photograph, ADAPT "Incitement" newsletter, ADA signing ceremony video, NBC Bay Area fraud investigation |


The collection is geographically concentrated in Santa Clara County, California, with additional items from San Francisco (the 504 sit-in), Denver (the Gang of 19 and ADAPT), Washington, D.C. (the ADA signing), and Sacramento (DHCS regulatory documents). The geographic distribution is visible on the [collection map](/collection-repo/map.html)

---

## Subject Headings

The collection is indexed under the following controlled vocabulary and topical headings:

- **Disability rights — California — Santa Clara County**
- **People with disabilities — Transportation — California**
- **Medi-Cal — California**
- **Non-Emergency Medical Transportation — California**
- **Paratransit services — California — Santa Clara County**
- **Americans with Disabilities Act of 1990**
- **Section 504 of the Rehabilitation Act of 1973**
- **Privatization — California**
- **Santa Clara Valley Medical Center**
- **Santa Clara Family Health Plan**
- **Yellow Checker Cab (Firm)**
- **ADAPT (Organization)**
- **Gang of 19 (Denver, Colo.)**


---

## Rights and Access

The collection contains items under multiple rights regimes. Each item's specific rights statement is recorded in the `rights` and `rightsstatement` fields of the item metadata. The rights landscape is as follows:

| Rights Category | Items | Rights Statement |
|---|---|---|
| U.S. government work (public domain) | ptx010–ptx012 | No Known Copyright (NoC-US) |
| California government work (public display) | ptx013–ptx018 | In Copyright (InC) — educational use |
| Gazay family records (CC BY-NC 4.0) | ptx002–ptx005, ptx019, ptx020 | Creative Commons Attribution-NonCommercial 4.0 |
| Archival reproduction (institutional) | ptx007, ptx008, ptx021 | In Copyright (InC) — reproduction permission obtained |
| Movement organization publication | ptx022 | In Copyright (InC) — educational use |
| News media (linked) | ptx024 | In Copyright (InC) — linked under fair use |
| Government event coverage (embedded) | ptx023 | In Copyright (InC) — embedded via YouTube |

Researchers seeking to reproduce items beyond educational fair use should contact the rights holder identified in each item's `source` field. For the Gazay family records, contact the project curator. For archival reproductions, contact the Denver Public Library (photosales@denverlibrary.org) or the Bancroft Library, UC Berkeley (bancroft@library.berkeley.edu). For ADAPT materials, contact ADAPT through their official website.

---

## Technical Specifications

**Platform:** CollectionBuilder (Jekyll-based static site generator)
**Hosting:** GitHub Pages
**Metadata schema:** Dublin Core with CollectionBuilder extensions (`objectid`, `filename`, `youtubeid`, `vimeoid`, `location`, `latitude`, `longitude`, `sector`, `document_function`, `access_theme`)
**Metadata format:** CSV (`_data/metadata.csv`)
**Item count:** 24
**Date range:** 1977–2026
**Languages:** English
**File formats:** PDF, JPEG, MP4 (YouTube embed), HTML (external links)

The collection follows CollectionBuilder's standard data model. Each item has a unique `objectid` (ptx001–ptx024) and is described through a consistent set of fields. Items with `youtubeid` values (ptx006, ptx019, ptx023) are embedded via YouTube rather than stored as local files. Items without local files (ptx023, ptx024) are linked to their external sources.

---

## Data Governance

All JustGo! business records (ptx002–ptx005, ptx009, ptx019, ptx020) were reviewed for personally identifiable information before inclusion. The following categories of information were redacted:

- Patient names and addresses
- Patient medical information and appointment details
- Driver names and employee identifiers
- Personal phone numbers and contact information
- Non-public agency identifiers and internal account numbers

The voucher request log (ptx020) was received pre-redacted by the donor. The oral history interview (ptx019) was conducted with informed consent of the interviewee. No unredacted versions of any item are retained in the collection.

---

## Citation

To cite this collection:

> *The Privatization of Paratransit: A Digital Archive of Disability Transportation in Santa Clara County, 1977–2026.* Josephine Gazay. CollectionBuilder digital collection, 2026. https://theotherdragon.github.io/collection-repo.

To cite an individual item, use the item's `objectid` and the collection citation above. See individual item pages for item-specific source credits.

---

## Contact

For questions about this collection, reproduction requests, or research access, contact: https://github.com/theotherdragon/collection-repo/issues.

For the analytical narrative connecting these items, see the [Collection Context](/collection-repo/collection-context.html) page.
