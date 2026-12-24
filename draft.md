# What Does a Date Search Really Tell Us?

*Historical time and discoverability in Arches®*

**Johnny Kao**

Narrowing a date search to a specific field should make the results more relevant. If the date-matching rule remains the same, records that still meet the criteria should remain discoverable. A small investigation in Arches highlights why this matters for cultural heritage research.

## What Should a Date Search Return?

François-Thomas Germain’s La Machine d’Argent was made in 1754. [Getty’s published research](https://www.getty.edu/publications/french-silver/catalogue/8/) documents that the object was held by Friedrich Franz II between 1842 and 1883.

![Silver sculpture of game birds, a rabbit and vegetables on an elaborate silver base.](figures/Figure_1_La_Machine_d_Argent.jpg)

*Fig. 1. La Machine d’Argent, François-Thomas Germain, 1754. The J. Paul Getty Museum, 2005.43. Digital image courtesy of Getty’s Open Content Program.*

A researcher searching for objects created between 1850 and 1860 would expect to exclude it. Someone studying objects held during that same period would expect to include it.

![Creation date 1754 falls outside 1850–1860, while ownership 1842–1883 overlaps the search period.](figures/Figure_2_Historical_Time.png)

*Fig. 2. The same object can match one historical question but not another.*

Date ranges can also represent uncertainty rather than duration. In either case, the meaning of the selected date field and the intended matching rule determine what a search result can tell us.

## When Relevant Records Disappear

While investigating temporal searches in Arches, I found that an all-date search for 1850–1860 returned a resource with an interval of 1800–1900. Selecting its Extended Date/Time Format (EDTF) field caused that resource to disappear, although its interval still overlapped the requested period.

The controlled test included four records, allowing legitimate exclusions to be distinguished from unexpected omissions.

![Four synthetic records: A 1800–1900 and B 1855 should be included; C with 1855 in a different field and D 1700–1750 should be excluded. Record A was omitted before the proposed fix.](figures/Figure_3_Temporal_Search.png)

*Fig. 3. Expected results from a synthetic test of a selected date field. Record A was omitted before the proposed correction. [Regression case](https://github.com/archesproject/arches/pull/13287).*

To a researcher viewing the results, a correct exclusion and an unexpected omission can look identical. If omissions disproportionately affect certain date representations, they could influence the material available for historical comparison. The test illustrates this possibility; it does not establish that any particular museum collection was affected.

## Searching with Greater Confidence

A small set of familiar records can help cultural heritage teams check whether temporal searches behave as intended.

- **Define the question.** Specify the historical event and the intended temporal matching rule.
- **Choose representative records.** Include exact dates, overlapping intervals, non-overlapping intervals and matching dates in other fields.
- **Compare individual records.** Check which records appear or disappear when moving from an all-date search to a selected field, rather than relying on result counts.
- **Interpret absence cautiously.** Check the date representation, field and search behaviour before concluding that relevant material does not exist.

These checks are particularly useful after a data migration, a change to a resource model, or a software update. They help ensure that the complexity of historical evidence is retained not only in the catalogue, but also in what researchers can discover.
