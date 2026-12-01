# Noongar Boodja Atlas

<img src="noongar-boodja-atlas.jpg" alt="Noongar Boodja Atlas artwork" width="160" align="right"/>

**An interactive map of Noongar language areas, places, history and connections to Country.**

**Version:** 1.3.0, 1 December 2026  
**Status:** Tested review copy. This package has not been published to GitHub Pages.

The Atlas brings together maps, place names and public stories about Noongar Boodja in south-west Western Australia. You can explore language areas, the six South West Native Title Settlement agreement areas, and places with cultural or historical connections. You can also search a national index of Aboriginal and Torres Strait Islander languages.

The Atlas is a guide for learning and exploring. It does not determine Traditional Ownership, cultural authority, native title, heritage status or who can speak for Country. Its language-area maps are indicative. Its cultural place markers are public reference points, not exact cultural-site locations.

## What you can explore

### Cultural places and stories

The **Cultural places** view brings together **246 stories** about places, histories, landscapes and living culture. Wagyl stories sit alongside the other stories. There is no separate Wagyl layer.

- **197 stories** open at a location on the map. They use **189 distinct reference points**, as some stories share a place.
- **49 wider stories** do not have their own marker. Each one links to relevant mapped places through **Explore connected places and stories**.
- The directory lets you browse and search all 246 stories. Stories show a short explanation and links to public sources.

A marker helps you find a place or understand the setting of a story. It might show a town, public path, visitor area or a broad landscape. It is **not** a surveyed heritage site, a cultural boundary or a precise location for a burial or ceremony.

### Language areas

The Atlas shows **12 indicative Noongar language-group areas** from the supplied mapping data. It also includes **98 language-name records**, covering spelling variants and historical names.

You can select a point on the map to see which mapped area it falls within. The Atlas also shows nearby mapped boundaries. These results are only estimates based on the source map. They cannot tell you who holds cultural authority for a place.

### South West Native Title Settlement areas

The **ILUAs** view shows the six Indigenous Land Use Agreement areas under the South West Native Title Settlement. These are different from the indicative language-group areas. The six agreement boundaries come from Landgate's published dataset. The Atlas retains all **1,695 boundary vertices** in the source file.

### AustLang language records

The Atlas includes **1,183 records** from the supplied Australian Institute of Aboriginal and Torres Strait Islander Studies (AIATSIS) AustLang index.

- **841 records** have coordinates and appear as map points.
- **342 records** have no usable coordinates. You can still find them by name or code.
- Individual map points show their AustLang code, such as **W7**. When you zoom out, nearby points are grouped into numbered circles.

An AustLang point is a language reference location. It is not a language boundary or a statement about Traditional Ownership.

### Other map tools

The Atlas also includes **426 place records** in total. This number covers towns, natural features, landmarks and cultural reference places. It is not the number of cultural stories or cultural sites.

You can search for places, language names, AustLang codes and coordinates. Other tools let you:

- choose a map background and adjust visible layers;
- use your device location, if you give the browser permission;
- look up an address or postcode using Geoapify when online;
- share a map view or selected place; and
- export selected geographic results as CSV files.

The Atlas works on desktop and mobile. It also has a simpler built-in map for use when online mapping services are unavailable. This fallback does not provide every feature of the full online map.

## What changed in v1.3.0

This update brings the approved cultural research onto the map.

The second location-review batch added **92 reviewed entries**. Of these, **86 received new public reference markers**. Four use markers already in the Atlas. Two share new markers with another story. The place catalogue grew from **340 to 426 records**.

All **49 wider stories** now link to relevant mapped stories. Those links also work in the other direction. Selecting a cultural story from search reveals its map location, even if the current map view had hidden the Cultural places layer.

The approved text and public source links for all **246 stories** were kept as supplied. The original 12 language polygons, six settlement boundaries and 1,183 AustLang records were also kept unchanged.

For the full change history, see [RELEASE_NOTES.md](RELEASE_NOTES.md). For release-specific checks, see [QA_REPORT.md](QA_REPORT.md).

## How to use the Atlas

Open `index.html` in a browser. Start with **Language groups**, **ILUAs** or **Cultural places** at the top of the map. You can also use the search box or open the list of places and stories.

Select a place to read its description and open its source links. Extra coordinates and map calculations are kept under **Map and location details**. For a wider story without its own marker, follow **Explore connected places and stories** to find related locations.

The full map needs an internet connection for Leaflet and the online map backgrounds. The built-in fallback map can still show embedded places and language areas without those external services. The Atlas is **not fully offline**.

Address and postcode lookup uses Geoapify. Your search text is sent to that service only when you choose the online lookup. Device location uses the browser's permission prompt. The Atlas does not save GPS locations as part of its display preferences. A shared link can contain coordinates if you choose to share a selected point.

The Geoapify browser key is restricted to the existing GitHub Pages address, `https://gnlaera.github.io/Noongar-Boodja-Atlas/`. Address search may not work from a local copy or a review website on another address. The other built-in search tools do not depend on Geoapify.

## Reviewing or hosting the Atlas

Keep `index.html`, the artwork, CSV files and the licence documents in the same relative folders. You can open `index.html` locally to review the built-in map. Some online services will not work from a local file.

For a full preview, use a separate review site or another controlled environment. A GitHub branch alone does not create a separate GitHub Pages website. Do not replace the live site's `index.html` until the release checks are complete.

When the version is ready for publication, GitHub Pages can serve it from the repository's chosen branch and folder under **Settings → Pages**. Test the published address on a phone and a desktop browser. Check the online map, external links and Geoapify settings. The detailed steps are in [PUBLISHING_CHECKLIST.md](PUBLISHING_CHECKLIST.md).

## Main files

| File | What it contains |
| --- | --- |
| `index.html` | The interactive Atlas, including its built-in data and map controls. |
| `noongar-boodja-atlas.jpg` | Decorative header artwork. |
| `Approved_Cultural_Stories_246.csv` | The approved cultural descriptions and their source links. |
| `Atlas_Coordinates_Batches_1_and_2_Integrated.xlsx` | The reviewed location workbook and mapping decisions. |
| `Batch2_92_Map_Integration_Audit.csv` | A record of how the second batch was placed on the map. |
| `Connected_Stories_49.csv` | Links between wider stories and mapped places. |
| `austlang_reference_points.csv` | The 1,183 supplied AustLang index records. |
| `noongar_iluas_official_vertices.csv` | Coordinates for the six settlement agreement boundaries. |
| `noongar_places_candidate_register.csv` | Research and evidence notes. Some candidates are **not approved for public display**. |
| `tests/` | Data checks, browser test results and screenshots. |
| `rollback/index_v1.2.1.html` | The previous Atlas version, kept in case a rollback is needed. |

The release package also includes `README_RELEASE.md`, `RELEASE_NOTES.md`, `QA_REPORT.md`, `PUBLISHING_CHECKLIST.md`, `LICENSE.md` and `THIRD_PARTY_NOTICES.md`.

## Sources

The Atlas draws on several public sources and the supplied project data.

- **South West Native Title Settlement:** [South West Aboriginal Land and Sea Council](https://www.noongar.org.au/about-settlement-agreement). Background on the Settlement and its six agreements.
- **Settlement boundaries:** [Landgate, Native Title (ILUA) (LGATE-067)](https://catalogue.data.wa.gov.au/dataset/native-title-ilua-lgate-067). The official ILUA register is maintained by the [National Native Title Tribunal](https://www.nntt.gov.au/).
- **Language records:** [AIATSIS AustLang](https://aiatsis.gov.au/austlang). These are reference records, not mapped language boundaries.
- **Further reading:** [AIATSIS Map of Indigenous Australia](https://aiatsis.gov.au/explore/map-indigenous-australia). This map is linked for context. It was **not used to draw** the Atlas's language areas and is not reproduced here.
- **Research aid:** [Atlas research notebook](https://notebook.google.com/notebook/b07170cd-9173-46c6-889b-3ad53c32249c). This is a working notebook, not an independent source of authority.

Individual cultural stories include their own public references. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for other data and map providers.

A public reference does not automatically mean a cultural account has been approved by the relevant Traditional Owners. The **246 descriptions have been approved for this project's editorial use**, but that is not the same as cultural endorsement. Some older Wagyl candidate records remain in the internal research register because the available evidence was not strong enough for a specific public claim.

## Licence and cultural care

The project's [LICENSE.md](LICENSE.md) sets out **proposed** terms for material the Atlas project owns or is allowed to license:

- Noncommercial use of original code under **PolyForm Noncommercial 1.0.0**.
- Noncommercial sharing and adaptation of original text and protected compilations under **CC BY-NC 4.0**.
- Additional permission for eligible Indigenous-controlled organisations to use Atlas-owned material in their own work, including revenue-generating activities.

These terms still need rights and legal review before public release. In particular, the original owner and reuse rights for the supplied language-area shapefiles need to be confirmed. Third-party maps, geographic data, software and cultural material keep their own terms. The Atlas cannot grant rights it does not hold.

The header artwork was made with an AI image tool. It is decorative, not Aboriginal artwork or a map of cultural sites. Check the relevant permissions before reusing it elsewhere.

## Before publishing

**This v1.3.0 package is a review build. It has not changed the live website.** The included tests passed for the data and for desktop and mobile use of the built-in fallback map. They did not test live map tiles, online address lookup or every external source link.

Before publishing, the project needs to:

1. Confirm cultural review, source attribution and the rights to publish and reuse each dataset.
2. Check public reference markers where the exact place or label is uncertain. Do not replace them with sensitive site coordinates.
3. Check that the public links support the claims in the stories.
4. Test the full map, search, links and mobile layout on a separate review website or other suitable preview environment.
5. Complete the [publishing checklist](PUBLISHING_CHECKLIST.md) before changing the live site.

A public preview is still a form of publication. Use an appropriate review environment until cultural and rights checks are complete. Keep `rollback/index_v1.2.1.html` available in case the new version needs to be withdrawn.

The Atlas is a work in progress. It is intended to support learning, not replace the knowledge, authority or advice of Noongar Traditional Owners and communities.
