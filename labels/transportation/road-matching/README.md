# Road matching labels

Labels for the transportation matcher in [OvertureMaps/matchers](https://github.com/OvertureMaps/matchers),
which links road lines from other datasets to Overture transportation segments.

Every pair here is a line from another dataset and an Overture segment of
subtype `road`. Some of the datasets cover sidewalks, footpaths, trails, bike
networks or hiking routes, which Overture also maps as `road` segments. There
are no labels for rail or water segments, ferries included.

These files hold IDs and verdicts. They carry no line geometry, no source
attributes and no measurements computed from the geometry. Training also
needs the feature tables and paired lines, which are published separately
because they keep their sources' licenses.

## Contents

| Folder                     |  Rows | Contents                                                                            |
| -------------------------- | ----: | ----------------------------------------------------------------------------------- |
| `pairs/dataset=*/data.csv` | 4,808 | Pair verdicts across 32 datasets: 2,552 `match`, 2,217 `no_match`, 39 `unsure`.     |
| `links/dataset=*/data.csv` |   383 | Reviews of final links for groups in 20 datasets. Not used to train the pair model. |
| `sources.json`             |       | Name, license, attribution and source URL of each dataset.                          |

## Pair verdicts (`pairs/`)

Each row pairs an Overture segment (`gers_id`) with a line from the dataset
(`target_id`). The verdict in `label` says whether the two lines represent
the same physical way and network role along their overlap. A matching pair
can still lose to another link when the matcher picks links.

One person supplied every verdict. For ambiguous junctions and divided
roads, see the [labeling rules](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/MATCHING_MERGING_RULES.md#labeling-contract)
and the [changes in the rubric by date](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/LABELLING.md#which-rules-a-pair-label-was-made-under).

313 verdicts were revised in audits in December 2026. Their `session_id`
is a descriptive name such as `label-audit-2026-12-10-pass1`, where other
rows have an eight-character code.
An LLM audit or a written rule chose which pairs to review again, mostly
where a model disagreed with the label. The same person then decided each
pair or approved a batch under the rule. These rows are not a random sample.

### Rows the matcher doesn't train on

The matcher's training uses 4,420 of the 4,769 `match` and `no_match` rows.
The other 349 are left out for two reasons, both applied while the matcher's
feature tables were built:

- 313 rows were parked when the labelled lines were checked against the
  2026-11-18.0 data snapshot. Either the Overture segment or the dataset
  line had disappeared or changed too much, so the pair has no features.
  About 280 of them are a missing or changed Overture segment.
- 36 `no_match` rows were dropped because the two lines are more than
  1,000 m apart, which the training validator treats as an invalid pair.

The 39 `unsure` rows, including all 4 rows of `us_montana_missoula`, are
never trained on.

| Column                                     | Meaning                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------- |
| `gers_id`                                  | Overture segment ID.                                                                    |
| `target_id`                                | Line ID in the dataset, as assigned when the dataset was prepared.                      |
| `label`                                    | `match`, `no_match` or `unsure`. Training leaves `unsure` out.                          |
| `labeler`, `labeled_at`, `session_id`      | Who gave the verdict, when (ISO 8601, UTC), and in which labelling session.             |
| `original_decision`, `original_confidence` | The matcher's decision and score at labelling time. Blank in some datasets (see below). |
| `is_subsegment`                            | The labelling tool's flag for an overlap that covers only part of a line.               |
| `ref_data_version`, `target_data_version`  | Data versions at labelling time, where recorded.                                        |

<!-- cspell:ignore thrissur pmgsy -->

`original_decision` and `original_confidence` are blank for every row of
`in_thrissur_pmgsy_roads` and `jp_sapporo_roads`, so those rows have no recorded
matcher suggestion.

## Link reviews (`links/`)

Each row reviews the links chosen for one group of lines. The
`label_semantics` column says how to read it.

| Value  | Groups | What the reviewer confirmed                                                                |
| ------ | -----: | ------------------------------------------------------------------------------------------ |
| `pair` |    314 | The exact links in `selected_edges`. An empty list rejects every candidate.                |
| `set`  |     69 | Only the membership in `ref_ids` and `target_ids`. Leave these groups out of edge metrics. |

Of the 314 `pair` reviews, 278 come from an LLM panel and 36 from a person.
All 69 `set` reviews come from a person. A panel review has a `labeler` like
`panel_unanimous_v7`: every voter on that panel agreed, and the suffix names
the panel's version (`v1`, `v3`, `v5` or `v7`), whose voters are described in
the crosswalk [labelling docs](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/LABELLING.md).
`none_v3` means the voters agreed that no candidate was right, and
`decomposed_v7` marks a group the panel split up and recomposed.

| Column                                | Meaning                                                                                                                                       |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `group_id`                            | ID of the reviewed group. It is the first eight characters of a hash of the group's segment and line IDs, so it can't be reversed to the IDs. |
| `dataset_id`                          | The dataset, the same as the folder name.                                                                                                     |
| `selected_edges`                      | JSON list of the confirmed links, each with a `ref_id` (Overture segment) and a `target_id` (line in the dataset). Empty for `set` rows.      |
| `match_type`                          | The shape of the candidate group shown to the reviewer: `1:1`, `1:N`, `N:1` or `M:N`. It can differ from the links selected.                  |
| `num_refs`, `num_targets`             | Segments and lines counted from `selected_edges` for `pair` rows, and from `ref_ids` and `target_ids` for `set` rows.                         |
| `labeler`, `labeled_at`, `session_id` | Who gave the review, when, and in which session.                                                                                              |
| `label_semantics`                     | `pair` or `set`, as above.                                                                                                                    |
| `ref_ids`, `target_ids`               | JSON lists of the group's segments and lines. Filled for `set` rows and blank for `pair` rows.                                                |
| `notes`                               | Free text from the reviewer.                                                                                                                  |

`pair` rows don't list the candidates the reviewer saw. A link missing from
`selected_edges` was rejected, but you can only tell which candidates there
were from the matcher's archived group tables.

## License and credits

This repository's [CC BY 4.0 license](../../../LICENSE) covers what the
labellers created: the verdicts, the link selections, the notes and when
each was made.

The IDs are references to data from the [Overture Maps Foundation](https://overturemaps.org/)
and from the datasets listed in [sources.json](sources.json). Those data
remain under their own terms, which `sources.json` records.

In `sources.json`, `license` is an [SPDX](https://spdx.org/licenses/)
identifier where one exists, `LicenseRef-<name>` for a named set of terms
without one, `US-PD` for works of the U.S. federal government, and `unknown`
where the source doesn't state a license. `license_note` spells out the terms,
and every `unknown` is pending review. `license_url` points at the terms, or
at the page whose disclaimer is the only statement the source makes.

`sources.json` gives the URL each dataset was downloaded from. Some of
those URLs no longer resolve. The copies used for training are archived
with the matcher's feature tables.
