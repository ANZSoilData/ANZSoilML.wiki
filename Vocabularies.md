## Publication
Formally managed ANZSoilML vocabularies are published here:

> **[CSIRO Linked Data Registry - Soil and terrain](http://registry.it.csiro.au/def/_soil)**

## Development principles
ANZSoilML depends on a shared set of vocabularies to provide values for categorical soil properties (for example soil drainage). Rather than managing vocabularies as formal code lists in the XML schema documents, these are managed in a separate registry. The reasons for this are:
1. The ANZSoilML schema may be used for reasons other than a traditional soil survey and may therefore users may require other vocabularies. Enforcing a specific set of vocabularies in the core of the model is unnecessarily restrictive.
1. Soil vocabularies will change at a different rate to the information model. Managing the two separately is much easier and ensures a new or modified vocabulary will not force a schema version change.
1. The soil vocabularies may have uses outside the scope of ANZSoilML. This approach allows them to be shared with, for example:
    1. another information model or application schema (for example Observations and Measurements);
    1. another technology stack, such as an HTML website where formal terms could be embedded using links to authoritative vocabularies.

> According to widespread practice, including in partner earth science communities, ANZSoilML vocabularies are managed using Semantic Web technologies ([SKOS](https://en.wikipedia.org/wiki/Simple_Knowledge_Organization_System) terms in a [Linked Data](https://en.wikipedia.org/wiki/Linked_data) [Registry](http://ukgovld.github.io/ukgovldwg/guides/registry.html)). 
