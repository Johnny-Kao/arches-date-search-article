# What Does a Date Search Really Tell Us?

*Understanding historical time and discoverability in Arches®*

**Johnny Kao**

A silver centerpiece made in 1754 might seem out of place in a search for objects associated with 1850–1860. Yet [Getty’s published research](https://www.getty.edu/publications/french-silver/catalogue/8/) on François-Thomas Germain’s La Machine d’Argent documents that it was held by Friedrich Franz II between 1842 and 1883.

![Silver sculpture of game birds, a rabbit and vegetables on an elaborate silver base.](figures/Figure_1_La_Machine_d_Argent.jpg)

*Fig. 1. La Machine d’Argent, François-Thomas Germain, 1754. The J. Paul Getty Museum, 2005.43. Digital image courtesy of Getty’s Open Content Program. [Image source](https://commons.wikimedia.org/wiki/File:La_Machine_d%27Argent_or_Centerpiece_for_a_Table_(surtout_de_table),_by_Fran%C3%A7ois-Thomas_Germain_(Getty_103QTE).jpg)*

For a researcher studying eighteenth-century silver craftsmanship, its creation date matters. For someone investigating nineteenth-century collecting practices, the ownership period may be equally relevant. The object has not changed; the historical question has.

![Creation date 1754 falls outside 1850–1860, while ownership 1842–1883 overlaps the search period.](figures/Figure_2_Historical_Time.png)

*Fig. 2. An illustrative search of the published creation and ownership dates. The two date fields would yield different answers to the same temporal filter.*

## History Is Not Always Precise

Sometimes the date itself is uncertain. Getty’s [cataloguing guidelines](https://www.getty.edu/publications/categories-description-works-art/general-guidelines/) describe a case in which two sources suggest creation around 1510 and 1525. Both interpretations can be retained, while a broader retrieval range of 1505–1530 makes the work discoverable.

A search for 1515 might therefore find the work without establishing that it was created that year. The dates support discovery while the catalogue preserves the underlying uncertainty.

## From Historical Time to Searchable Data

Temporal searches are central to heritage information systems. The [Arches for Science demonstration](https://www.archesproject.org/afs-demo/) shows how users can search for objects associated with chromium and restrict the results to a historical period, including objects whose creation dates intersect that period.

An estimated creation date and an ownership interval may both be represented using date ranges, but they describe different things. A meaningful result depends on the relationship between the research question, the date field and how its values are interpreted by the search system.

## When Search Behaviour Matters

While investigating temporal search in Arches, I encountered a case in which a resource with an interval overlapping the requested dates was omitted when a specific Extended Date/Time Format (EDTF) field was selected. A small controlled test made the distinction visible: an unrestricted date search found the overlapping interval, but narrowing the search to the EDTF field lost it. The date itself had not changed.

![Four synthetic records: A 1800–1900 and B 1855 should be included; C with 1855 in a different field and D 1700–1750 should be excluded. Record A was omitted before the proposed fix.](figures/Figure_3_Temporal_Search.png)

*Fig. 3. Synthetic regression records and expected results for a selected date field. Record A was omitted before the proposed correction; the diagram is not a result from an actual museum collection. [Regression case](https://github.com/archesproject/arches/pull/13287)*

A researcher unfamiliar with the underlying collection might have no reason to suspect that a relevant record was missing. If similar omissions occurred across a large collection, they could influence which material is available for comparison. This is a potential implication, not evidence of bias in a particular museum’s dataset.

## Searching with Greater Confidence

A few checks can help when designing or using temporal searches:

**Start with the historical question.** Distinguish creation, ownership, acquisition and other events before interpreting the search.

**Keep uncertainty distinct from duration.** A possible event date and an extended period of ownership support different conclusions.

**Check a few familiar records.** Use known exact dates, overlapping intervals and out-of-range examples. Compare all-date and field-specific searches where useful; the broader search may also return other, unrelated events.

**Treat absence as provisional.** An empty result may warrant checking the date field, representation and search behaviour before concluding that no relevant record exists.

Cultural heritage systems cannot remove the uncertainty inherent in historical evidence. They can, however, help ensure that this uncertainty is represented faithfully and remains discoverable.
