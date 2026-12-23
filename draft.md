# What Does a Date Search Really Tell Us?

*Understanding historical time and discoverability in Arches®*

**Johnny Kao**

A silver centerpiece made in 1754 might seem out of place in a search for objects associated with 1850–1860. Yet [Getty’s published research](https://www.getty.edu/publications/french-silver/catalogue/8/) on François-Thomas Germain’s La Machine d’Argent documents that it was held by Friedrich Franz II between 1842 and 1883.

![Silver sculpture of game birds, a rabbit and vegetables on an elaborate silver base.](figures/Figure_1_La_Machine_d_Argent.jpg)

*Fig. 1. La Machine d’Argent, François-Thomas Germain, 1754. The J. Paul Getty Museum, 2005.43. Digital image courtesy of Getty’s Open Content Program.*

Whether this object should appear in a search depends on the historical question. A search for objects created during that decade would exclude it; a search for objects held during the same decade would include it.

![Creation date 1754 falls outside 1850–1860, while ownership 1842–1883 overlaps the search period.](figures/Figure_2_Historical_Time.png)

*Fig. 2. An illustrative search of the published creation and ownership dates.*

## What Dates Actually Represent

A date range may describe the duration of a historical event or the uncertainty surrounding when an event occurred. Getty’s [cataloguing guidelines](https://www.getty.edu/publications/categories-description-works-art/general-guidelines/) recognise the distinction between recording uncertainty for display and preparing dates for retrieval. Finding a match can identify a relevant candidate without establishing exactly when the event happened.

For a heritage information system, the challenge is to make both kinds of information discoverable while preserving their different meanings.

## What Changes When We Narrow a Search?

The [Arches for Science demonstration](https://www.archesproject.org/afs-demo/) illustrates how an overlapping date range can make a resource discoverable within a selected period.

Searching by date involves two distinct decisions: which historical event to consider and how its time range is matched. Where overlap is the intended matching rule, selecting a particular date field should change which events are considered, while preserving the rule used to compare their dates.

This gives us a useful way to evaluate search behaviour. Narrowing the scope ought to remove records that match only through other fields. It should not remove records that still satisfy the same temporal condition in the selected field.

## When Search Behaviour Matters

While investigating temporal search in Arches, I encountered a case in which this distinction broke down. An all-date search found a resource recorded with an interval of 1800–1900 when searching for 1850–1860. Selecting its Extended Date/Time Format (EDTF) field caused that record to disappear.

The controlled test included an exact date in the same field, another matching date in a different field, and an interval outside the search period. These comparisons help distinguish legitimate exclusions from an unexpected omission.

![Four synthetic records: A 1800–1900 and B 1855 should be included; C with 1855 in a different field and D 1700–1750 should be excluded. Record A was omitted before the proposed fix.](figures/Figure_3_Temporal_Search.png)

*Fig. 3. Synthetic regression records and expected results for a selected date field. Record A was omitted before the proposed correction. [Regression case](https://github.com/archesproject/arches/pull/13287).*

Both a correct exclusion and an unexpected omission look identical to someone viewing the results: the record is absent. If omissions selectively affected interval-based dates in a larger collection, they could distort the material available for research. The controlled example demonstrates the possibility, not the existence of such a bias in a particular museum’s collection.

## Searching with Greater Confidence

A small set of familiar records can help cultural heritage teams check whether temporal searches behave as intended.

**Define the question first.** Identify whether the search concerns creation, ownership, acquisition or another historical event, and what constitutes a match.

**Choose representative records.** Include an exact date, an overlapping interval, a date outside the requested period and a matching date in a different field.

**Compare individual records, not only totals.** Run an all-date search and a field-specific search, then check why each expected record appears or disappears. The broader results are not automatically more relevant.

**Keep the historical interpretation separate.** A match indicates that recorded temporal information satisfies the search criteria. An absence warrants further checking before it is treated as evidence that no relevant record exists.

These checks can be useful when creating a new resource model, migrating a collection, or evaluating a software update. They help distinguish how historical information has been recorded from how effectively it can be discovered.

Preserving uncertainty is essential to cultural heritage data. Making that uncertainty searchable without silently losing relevant records is an equally important part of its value.
