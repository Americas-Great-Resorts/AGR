---
title: "AGR AI Hotel Link Study Dataset"
description: "Download AGR’s dataset of 900 hotel answers from ChatGPT, Google AI Mode and Gemini. Explore hotel mentions, official website links and citations in CSV or JSON."
last_modified_at: 2026-12-09
canonical_source: https://www.americasgreatresorts.net/ai-hotel-link-study-dataset/
---

# AGR AI Hotel Link Study Dataset

**Document Type:** Canonical Page Companion / AI Hotel Link Study Answer Dataset  
**Maintainer:** Andrew Paul, Founder and Managing Director, Americas Great Resorts  
**Organization:** Americas Great Resorts (americasgreatresorts.net)  
**Published:** December 1, 2026  
**Last Updated:** December 9, 2026  
**Source Verified:** December 1, 2026  
**Fieldwork:** November 11, 2026  
**Canonical Page Published:** 2026-12-01T23:19:11-04:00  
**Canonical Page Modified:** 2026-12-01T23:19:14-04:00  
**Dataset Version:** 1.0  
**Version:** 1.1  
**Canonical Source:** <https://www.americasgreatresorts.net/ai-hotel-link-study-dataset/>  
**Zenodo Record:** DOI [10.5281/zenodo.25032687](https://doi.org/10.5281/zenodo.25032687), published December 9, 2026 under CC BY 4.0: the dataset's CSV and JSON answer files, deposited in the Zenodo record of The AGR AI Hotel Link Study together with the study PDF and its structured findings JSON  
**Study:** <https://www.americasgreatresorts.net/ai-hotel-link-study/>  
**Original Downloads:** <https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.csv> and <https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.json>  
**Repository Copies:** `reports/data/ai-hotel-link-study/`  
**Repository Path:** `reports/ai-hotel-link-study-dataset.md`

## Retrieval Summary

- The AGR AI Hotel Link Study Dataset, version 1.0, contains 900 answer records: one record per saved answer from ChatGPT, Google AI Mode and Gemini, collected November 11, 2026.
- Each engine answered the same 100 hotel questions, 10 per destination, three times each. The destinations are New York City, Greater Miami, Las Vegas, Chicago, the Los Angeles area, the Orlando area, Cancún and Costa Mujeres, Punta Cana, Los Cabos and Honolulu.
- AGR publishes the records in two formats with the same 900 answer records. The CSV holds the records only. The JSON adds dataset metadata, scoring definitions and aggregate results.
- 899 answers named at least one hotel in AGR's registry. 534 of those 899 (59.4%) had no official hotel or hotel-brand website link in either the answer text or the displayed citations. 704 of 899 (78.3%) had no official hotel website citation.
- Google AI Mode included a separately identifiable official hotel website link in the answer text of 160 of its 300 answers. Counting the answer text or the citations, 167 of its 300 answers had one.
- Citation destinations: 46.4% of ChatGPT citation links and 61.8% of Gemini citation links pointed to publishers and other sites. 3.7% of ChatGPT citation links pointed to OTAs and booking sites. 95.7% of Google AI Mode citation links pointed to Google pages.
- The records describe hotels named and links present in saved answers. They do not measure clicks, traffic or bookings, and on-screen rendering was not independently verified.

## Purpose and Evidence Boundary

This file is the repository companion to AGR's canonical dataset page. It reproduces the published page, documents the two answer files, their fields and the scoring rules recorded in the JSON, and points to byte-identical copies of both files held in this repository. The canonical AGR page and the files AGR serves at `/research-data/` control if anything here differs. This is another representation of the same AGR publication, not independent corroboration.

The dataset supports [The AGR AI Hotel Link Study: Where 900 AI Answers Send Travelers](https://www.americasgreatresorts.net/ai-hotel-link-study/) (published November 11, 2026; scoring correction December 1, 2026). The study's report-level summary and exhibits are published separately as structured findings at <https://www.americasgreatresorts.net/research-data/ai-hotel-link-study.json>; that file is not part of this dataset and is not copied here. The research companion for the study is [ai-hotel-link-study.md](ai-hotel-link-study.md).

Counts should not be pooled with AGR's September 27, 2026 ten-destination study, its November 2, 2026 follow-up or the July 29, 2026 AI Visibility Index. Those collections used different engines, methods or question sets.

## Published Page

<!-- agr:published-article-start -->

Americas Great Resorts collected 900 answers from ChatGPT, Google AI Mode and Gemini on November 11, 2026. Each engine answered the same 100 hotel questions three times across ten destinations. The dataset contains one record per saved answer.

## Download the dataset

- [Download the answer dataset (CSV)](https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.csv)
- [Download the answer dataset and methodology (JSON)](https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.json)

Both formats contain the same 900 answer records. The JSON also includes scoring definitions and aggregate results. Each record includes the engine, destination, prompt, run, collection time, hotels matched to AGR’s registry, and link counts. Map and hotel card fields are reported separately.

## How AGR counted links

AGR counted distinct URLs in an answer’s displayed citation records. An official hotel link in the answer text was counted separately when its URL and label did not match a displayed citation. A differently labeled text link could count when the same URL was also cited. The combined measure counts each answer once.

Of the 899 answers that named a hotel in AGR’s registry, 534 had no official hotel or hotel-brand website link in either location and 704 had no official hotel website citation. Google AI Mode included a separately identifiable official hotel link in the answer text of 160 of its 300 answers.

The records reflect the saved answers. AGR did not independently verify on-screen rendering. The study measures links and hotel mentions. It does not measure clicks, traffic or bookings.

For the full methodology, exhibits and scoring revision, read [The AGR AI Hotel Link Study](https://www.americasgreatresorts.net/ai-hotel-link-study/).

<!-- agr:published-article-end -->

## Files

| File | Format | Contents | Records | Bytes | SHA-256 |
| --- | --- | --- | --- | --- | --- |
| [ai-hotel-link-study-answer-dataset.csv](https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.csv) | CSV, UTF-8, comma-delimited, header row, LF line endings | The 900 answer records, one row per answer, 27 columns | 900 | 355,077 | `575f9885917d2c2db16e937c5493964837d77522a81fabb88fb9bd723b9bed54` |
| [ai-hotel-link-study-answer-dataset.json](https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.json) | JSON | Dataset metadata (`title`, `publisher`, `fieldwork_date`, `dataset_version`, `source_report`, `record_unit`), scoring definitions (`methods`), aggregate results (`summary`) and the same 900 answer records (`answers`) | 900 | 1,097,470 | `b9ee71eee12951aab6bc20d99e632ea30923af0f7ae2d516d685c81bed203ce5` |

Repository copies, byte-identical to the AGR originals as served on December 1, 2026:

- [`reports/data/ai-hotel-link-study/ai-hotel-link-study-answer-dataset.csv`](data/ai-hotel-link-study/ai-hotel-link-study-answer-dataset.csv)
- [`reports/data/ai-hotel-link-study/ai-hotel-link-study-answer-dataset.json`](data/ai-hotel-link-study/ai-hotel-link-study-answer-dataset.json)

The AGR URLs are the originals. Every CSV value matches the corresponding field in the JSON `answers` array, in the same order.

## Scope

| Item | Value |
| --- | --- |
| Publisher | Americas Great Resorts |
| Author | Andrew Paul, Founder and Managing Director, Americas Great Resorts |
| Fieldwork | November 11, 2026, 15:33 to 17:05 UTC (10:33 a.m. to 12:05 p.m. Eastern) |
| Engines | ChatGPT, Google AI Mode and Gemini, logged-out US consumer AI search experiences; 300 answers each |
| Questions | 100 fixed hotel questions, 10 per destination, reused from AGR's September 27, 2026 ten-destination study |
| Runs | Three per question per engine (`run` 1, 2 and 3) |
| Destinations (`market` codes) | New York City (`nyc`), Greater Miami (`miami`), Las Vegas (`las_vegas`), Chicago (`chicago`), Los Angeles area (`los_angeles`), Orlando area (`orlando`), Cancún and Costa Mujeres (`cancun`), Punta Cana (`punta_cana`), Los Cabos (`los_cabos`), Honolulu (`honolulu`) |
| Record unit | One saved AI answer. The capture set contains all 900 answers. |
| Answers naming a registry hotel | 899. One Gemini answer ended after 75 characters and named no hotel. |
| Not collected | Copilot, part of the September study, could not be collected. Claude, Perplexity and other AI assistants were not tested. |

## Record Fields

The CSV header and each JSON record use the same 27 field names.

| Field | Content |
| --- | --- |
| `answer_id` | Record identifier in the form engine/market/prompt_id/run |
| `engine` | `chatgpt`, `google_ai_mode` or `gemini` |
| `market` | Destination code (see Scope) |
| `prompt_id` | Question identifier, `<market>_p01` through `<market>_p10` |
| `run` | Repetition number, 1 to 3 |
| `collected_utc` | Collection timestamp, UTC |
| `prompt` | The question text as asked |
| `answer_chars` | Length of the saved answer text in characters |
| `registry_hotels_named` | Count of hotels matched to AGR's registry for that destination |
| `registry_hotels_named_list` | Names of those hotels, separated by a semicolon and space |
| `map_pins` | Hotel map pins recorded in the answer (ChatGPT) |
| `map_pins_tripadvisor_feed` | Map pins whose recorded data provider was Tripadvisor |
| `place_cards` | Hotel cards recorded in the answer (Google AI Mode) |
| `place_cards_with_hotel_website` | Cards whose website field held the hotel's website |
| `place_cards_linking_to_google` | Cards whose link field pointed to a Google page |
| `paid_ads` | Paid ads shown in the answer |
| `background_lookalike` | Third-party pages built on hotel-named web addresses found in ChatGPT's background search results, which are not shown as citations |
| `displayed_citation_links` | Distinct URLs in the answer's displayed citation records |
| `hotel_website_citation_links` | Displayed citation links to official hotel or hotel-brand websites |
| `hotel_website_answer_text_links` | Official hotel or hotel-brand links in the answer text counted separately from citations |
| `any_hotel_website_link` | 1 if an official hotel website link was recorded as a citation or in the answer text; 0 otherwise |
| `citation_links_hotel_brand` | Citation links classified as hotel and brand websites |
| `citation_links_google` | Citation links classified as Google pages |
| `citation_links_tripadvisor` | Citation links classified as Tripadvisor |
| `citation_links_publisher_other` | Citation links classified as publishers and other sites |
| `citation_links_ota_booking` | Citation links classified as OTAs and booking sites |
| `citation_links_social_ugc` | Citation links classified as Yelp, Reddit and YouTube |

The six `citation_links_*` category counts sum to `displayed_citation_links` for every record. Map pin fields are populated only for ChatGPT, and hotel card and paid ad fields only for Google AI Mode.

## Scoring Definitions

The JSON `methods` object records these definitions, quoted from the AGR file:

- **Registry hotels named:** "Count and list of hotel names matched by the original study registry. List entries are separated by a semicolon and space."
- **Citation:** "Distinct URL in the displayed citation records for an answer."
- **Answer-text hotel link:** "Distinct official hotel or brand URL in a Markdown text link. An occurrence matching a displayed citation by URL and normalized label is treated as the citation representation. A differently labeled text link can count when the same URL is also cited."
- **Any hotel website link:** "1 if an official property, brand or hotel collection URL was recorded in either role; 0 otherwise. Card website fields, background sources and map pins are tracked separately and do not enter this flag."
- **Citation category:** "Classified by normalized host. Categories reflect the audited scoring and can differ from those in the original published report."
- **Denominator:** "Headline and answer-level link figures use the 899 answers that matched a hotel in AGR's registry. Citation-link totals include all captures."
- **Limits:** "Saved capture fields support the link-role classification. On-screen rendering was not independently verified. Counts are at answer level and do not measure visits or bookings."

The study keeps three link locations distinct. A **link in the answer text** is a separately identifiable official hotel link in the answer body. A **displayed citation** is a link among the sources the engine attached to the answer. **Any hotel website link** means a link in either location, counting each answer once.

## Aggregate Results

From the JSON `summary` object, recomputed from the 900 records and matched to it on December 1, 2026.

| Measure | ChatGPT | Google AI Mode | Gemini | All three |
| --- | --- | --- | --- | --- |
| Answers | 300 | 300 | 300 | 900 |
| Answers naming a registry hotel | 300 | 300 | 299 | 899 |
| No official hotel website link in either location | 182 | 133 | 219 | 534 (59.4%) |
| No official hotel website citation | 199 | 286 | 219 | 704 (78.3%) |
| Answers with an answer-text hotel website link | 76 | 160 | 0 | 236 |
| Answer-text hotel website link with no hotel website citation | 17 | 153 | 0 | 170 |
| Displayed citation links | 2,035 | 1,173 | 1,167 | 4,375 |
| Hotel and brand websites | 524 (25.7%) | 19 (1.6%) | 197 (16.9%) | 740 |
| Google pages | 2 (0.1%) | 1,122 (95.7%) | 0 | 1,124 |
| Tripadvisor | 428 (21.0%) | 3 (0.3%) | 0 | 431 |
| Publishers and other sites | 944 (46.4%) | 24 (2.0%) | 721 (61.8%) | 1,689 |
| OTAs and booking sites | 76 (3.7%) | 4 (0.3%) | 188 (16.1%) | 268 |
| Yelp, Reddit and YouTube | 61 (3.0%) | 1 (0.1%) | 61 (5.2%) | 123 |

Record-level totals also reproduce the study's map and card figures: 1,550 ChatGPT map pins in 235 answers, 1,472 (95.0%) with Tripadvisor as the recorded provider; 1,309 Google AI Mode hotel cards in 237 answers, 1,303 holding the hotel's website and 794 linking to a Google page; nine paid ads in Google AI Mode answers; and background lookalike pages in 27 ChatGPT answers.

## Limitations

- One collection day. Results can change when questions are repeated.
- The records measure hotels named and links present in saved answers, not clicks, traffic or bookings.
- On-screen rendering of each link was not independently verified.
- Links are counted at the answer level and are not matched to each hotel named.
- Hotels outside AGR's verified registry for each destination are not counted, so hotel-named figures are conservative.
- Citation categories reflect the December 1, 2026 audited scoring and can differ from shares in earlier versions of the study.
- Copilot was not collected, and Claude, Perplexity and other AI assistants were not tested.

## How to Cite

Paul, Andrew. "AGR AI Hotel Link Study Dataset," version 1.0. Americas Great Resorts, December 1, 2026. Fieldwork: November 11, 2026. <https://www.americasgreatresorts.net/ai-hotel-link-study-dataset/>

Study: Paul, Andrew. "The AGR AI Hotel Link Study: Where 900 AI Answers Send Travelers." Americas Great Resorts, November 11, 2026; scoring correction December 1, 2026. <https://www.americasgreatresorts.net/ai-hotel-link-study/>

Dataset and media inquiries: [info@americasgreatresorts.net](mailto:info@americasgreatresorts.net).

## Related Repository Records

- [The AGR AI Hotel Link Study: Where 900 AI Answers Send Travelers](ai-hotel-link-study.md): research companion for the study this dataset supports.
- [Which Hotels Do AI Engines Recommend? A Study of 10 Destinations](ai-hotel-recommendations-research.md): the September 27, 2026 study whose question set this collection reuses.
- [The Invisible Attribution of Zero-Click AI Search in Hospitality](../corpus/zero-click-ai-search-hotel-attribution.md): AGR article that applies the corrected Link Study figures.
- [AI Visibility, KFO & Hospitality AI Resource Index](../corpus/ai-visibility-resources.md): lists the study and links this dataset page under AGR Original Research.
- [Americas Great Resorts](../corpus/americas-great-resorts.md): publisher and entity record.

## Companion Structured Data

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "@id": "https://americas-great-resorts.github.io/AGR/reports/ai-hotel-link-study-dataset.html#companion",
  "name": "AGR AI Hotel Link Study Dataset",
  "description": "900 saved answers from ChatGPT, Google AI Mode and Gemini to 100 hotel questions across 10 destinations, collected November 11, 2026, with hotels matched to AGR's registry, displayed citation links, answer-text hotel website links, map pin and hotel card fields.",
  "url": "https://americas-great-resorts.github.io/AGR/reports/ai-hotel-link-study-dataset.html",
  "isBasedOn": "https://www.americasgreatresorts.net/ai-hotel-link-study-dataset/",
  "sameAs": "https://www.americasgreatresorts.net/ai-hotel-link-study-dataset/",
  "version": "1.0",
  "datePublished": "2026-12-01",
  "dateModified": "2026-12-01",
  "temporalCoverage": "2026-11-11",
  "inLanguage": "en-US",
  "creator": {
    "@type": "Person",
    "@id": "https://www.americasgreatresorts.net/#andrewpaul",
    "name": "Andrew Paul"
  },
  "publisher": {
    "@id": "https://www.americasgreatresorts.net/#organization"
  },
  "isPartOf": {
    "@type": "Report",
    "name": "The AGR AI Hotel Link Study: Where 900 AI Answers Send Travelers",
    "url": "https://www.americasgreatresorts.net/ai-hotel-link-study/"
  },
  "variableMeasured": [
    "registry_hotels_named",
    "displayed_citation_links",
    "hotel_website_citation_links",
    "hotel_website_answer_text_links",
    "any_hotel_website_link",
    "map_pins_tripadvisor_feed",
    "place_cards_with_hotel_website"
  ],
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "text/csv",
      "contentUrl": "https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.csv"
    },
    {
      "@type": "DataDownload",
      "encodingFormat": "application/json",
      "contentUrl": "https://www.americasgreatresorts.net/research-data/ai-hotel-link-study-answer-dataset.json"
    }
  ]
}
```
