# Road matching labels

Labels for the transportation matcher in [OvertureMaps/matchers](https://github.com/OvertureMaps/matchers),
which links road lines from other datasets to Overture transportation segments.

Every pair here is a road and an Overture `road` segment. There are no labels
for rail or water segments, ferries included.

These files hold IDs, verdicts and overlap fractions. They carry no line
geometry and no source attributes. Training also needs the feature tables
and paired lines, which are published separately because they keep their
sources' licenses.

## Contents

| Folder                     |  Rows | Contents                                                                            |
| -------------------------- | ----: | ----------------------------------------------------------------------------------- |
| `pairs/dataset=*/data.csv` | 4,902 | Pair verdicts across 33 datasets: 2,580 `match`, 2,283 `no_match`, 39 `unsure`.     |
| `links/dataset=*/data.csv` |   389 | Reviews of final links for groups in 21 datasets. Not used to train the pair model. |
| `sources.json`             |       | Name, license, attribution and source URL of each dataset.                          |

## Pair verdicts (`pairs/`)

Each row pairs an Overture segment (`gers_id`) with a line from the dataset
(`target_id`). The verdict in `label` says whether the two lines represent
the same physical way and network role along their overlap. A matching pair
can still lose to another link when the matcher picks links.

One person supplied every verdict. For ambiguous junctions and divided
roads, see the [labeling rules](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/MATCHING_MERGING_RULES.md#labeling-contract)
and the [changes in the rubric by date](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/LABELLING.md#which-rules-a-pair-label-was-made-under).

346 verdicts were revised in audits in December 2026. Their `session_id`
is a descriptive name such as `label-audit-2026-12-10-pass1`, where other
rows have an eight-character code.
An LLM audit or a written rule chose which pairs to review again, mostly
where a model disagreed with the label. The same person then decided each
pair or approved a batch under the rule. These rows are not a random sample.

The matcher's training uses 4,513 of these rows, the ones listed in its
feature tables. `unsure` rows and the `us_montana_missoula` dataset stay out.

| Column                                                               | Meaning                                                                                                            |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `gers_id`                                                            | Overture segment ID.                                                                                               |
| `target_id`                                                          | Line ID in the dataset, as assigned when the dataset was prepared.                                                 |
| `label`                                                              | `match`, `no_match` or `unsure`. Training leaves `unsure` out.                                                     |
| `labeler`, `labeled_at`, `session_id`                                | Who gave the verdict, when (ISO 8601, UTC), and in which labelling session.                                        |
| `original_decision`, `original_confidence`                           | The matcher's decision and score at labelling time.                                                                |
| `ref_start_pct`, `ref_end_pct`, `target_start_pct`, `target_end_pct` | The overlap shown to the labeller, as fractions along each line.                                                   |
| `is_subsegment`                                                      | The labelling tool's flag for an overlap that covers only part of a line. It is not recomputed from the fractions. |
| `ref_data_version`, `target_data_version`                            | Data versions at labelling time, where recorded.                                                                   |

## Link reviews (`links/`)

Each row reviews the links chosen for one group of lines. The
`label_semantics` column says how to read it.

| Value  | Groups | What the reviewer confirmed                                                                |
| ------ | -----: | ------------------------------------------------------------------------------------------ |
| `pair` |    319 | The exact links in `selected_edges`. An empty list rejects every candidate.                |
| `set`  |     70 | Only the membership in `ref_ids` and `target_ids`. Leave these groups out of edge metrics. |

Of the 319 `pair` reviews, 282 come from an LLM panel (`labeler` starts
with `panel_`) and 37 from a person. All 70 `set` reviews come from a person.

| Column                                | Meaning                                                                                                                      |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `group_id`                            | ID of the reviewed group.                                                                                                    |
| `dataset_id`                          | The dataset, the same as the folder name.                                                                                    |
| `selected_edges`                      | JSON list of the confirmed links, each with a `ref_id` (Overture segment) and a `target_id` (line in the dataset).           |
| `match_type`                          | The shape of the candidate group shown to the reviewer: `1:1`, `1:N`, `N:1` or `M:N`. It can differ from the links selected. |
| `num_refs`, `num_targets`             | Segments and lines counted from `selected_edges` for `pair` rows, and from `ref_ids` and `target_ids` for `set` rows.        |
| `labeler`, `labeled_at`, `session_id` | Who gave the review, when, and in which session.                                                                             |
| `label_semantics`                     | `pair` or `set`, as above.                                                                                                   |
| `ref_ids`, `target_ids`               | JSON lists of the group's segments and lines, for `set` rows.                                                                |
| `notes`                               | Free text from the reviewer.                                                                                                 |

## License and credits

This repository's [CC BY 4.0 license](../../../LICENSE) covers what the
labellers created: the verdicts, the link selections, the notes and when
each was made.

The IDs are references to data from the [Overture Maps Foundation](https://overturemaps.org/)
and from the datasets listed in [sources.json](sources.json). Those data
remain under their own terms, which `sources.json` records. The overlap
fractions are measurements of those data, included so a verdict can be
read against the stretch it was made on.

`sources.json` gives the URL each dataset was downloaded from. Some of
those URLs no longer resolve. The copies used for training are archived
with the matcher's feature tables.
