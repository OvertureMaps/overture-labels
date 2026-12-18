# Road matching labels

Labels for the transportation matcher in [OvertureMaps/matchers](https://github.com/OvertureMaps/matchers),
which links road lines from other datasets to Overture transportation segments.

These files hold IDs and verdicts only. They carry no geometry and no source
attributes. Training also needs the feature tables and paired lines, which
are published separately because they keep their sources' licenses.

## Contents

| Folder | Rows | Contents |
| --- | ---: | --- |
| `pairs/dataset=*/data.csv` | 4,902 | Pair verdicts across 33 datasets: 2,580 `match`, 2,283 `no_match`, 39 `unsure`. |
| `links/dataset=*/data.csv` | 389 | Reviews of final links for groups in 21 datasets. Not used to train the pair model. |
| `sources.json` | | Name, license, attribution and source URL of each dataset. |

## Pair verdicts (`pairs/`)

Each row pairs an Overture segment (`gers_id`) with a line from the dataset
(`target_id`). The verdict in `label` says whether the two lines represent
the same physical way and network role along their overlap. A matching pair
can still lose to another link when the matcher picks links.

One person supplied every verdict. For ambiguous junctions and divided
roads, see the [labeling rules](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/MATCHING_MERGING_RULES.md#labeling-contract)
and the [changes in the rubric by date](https://github.com/brad-richardson/crosswalk/blob/3c33f0747521dd337dff75a28a2555e87891733b/docs/LABELLING.md#which-rules-a-pair-label-was-made-under).

| Column | Meaning |
| --- | --- |
| `gers_id` | Overture segment ID. |
| `target_id` | Line ID in the dataset, as assigned when the dataset was prepared. |
| `label` | `match`, `no_match` or `unsure`. Training leaves `unsure` out. |
| `labeler`, `labeled_at`, `session_id` | Who gave the verdict, when, and in which labelling session. |
| `original_decision`, `original_confidence` | The matcher's decision and score at labelling time. |
| `ref_start_pct`, `ref_end_pct`, `target_start_pct`, `target_end_pct` | The overlap shown to the labeller, as fractions along each line. |
| `is_subsegment` | Whether the overlap covers only part of a line. |
| `ref_data_version`, `target_data_version`, `feature_version` | Data and feature versions at labelling time, where recorded. |

## Link reviews (`links/`)

Each row reviews the links chosen for one group of lines. The
`label_semantics` column says how to read it.

| Value | Groups | What the reviewer confirmed |
| --- | ---: | --- |
| `pair` | 319 | The exact links in `selected_edges`. An empty list rejects every candidate. |
| `set` | 70 | Only the membership in `ref_ids` and `target_ids`. Leave these groups out of edge metrics. |

Of the 319 `pair` reviews, 282 come from an LLM panel (`labeler` starts
with `panel_`) and 37 from a person. All 70 `set` reviews come from a person.

## Credits

The verdicts are licensed under this repository's [CC BY 4.0 license](../../../LICENSE).
The IDs refer to data from the [Overture Maps Foundation](https://overturemaps.org/)
and from the datasets listed in [sources.json](sources.json), which remain
under their own terms.
