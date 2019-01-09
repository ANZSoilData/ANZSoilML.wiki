> __UNDER CONSTRUCTION__

ANZSoilML 2.0.1 has defined a rich and robust conceptual model for the description, sampling and analysis of soils, and
the modelling of their distribution, productivity or health. The next steps for the ANZSoilML community are to:
- repackage the data model in a way that separates concepts (the 'data dictionary') from technology (encodings, and
web services and their APIs)
- define a modular framework that allows deployment of a range of tools that use technology and data that are
appropriate to different communities of users

These communities will be varied. They may be made up of any combination (often in the same individual) of:
- _Data providers_ who must publish and exchange rich, well documented data in a way that preserves the quality of the
data without the loss of _any_ content.
- _Data engineers_ who work with data providers to publish data in ways the meet the needs of users or with users to
extract and transform data according to their needs.
- _Data and research scientists_ who may need fast access to raw data for models and simulations with optional access to rich metadata to help explain anomalies in results; or Semantic Web inferencing tools to discover new patterns in data.  Traditional data and policy analysts most likely have similar needs.
- _Web developers_ who need simple, terse and fast interfaces that use widely used and supported technology (ReST, JSON
etc).

## Workplan
Work on 'ANZSoilML 3.0' will begin in January 2019 as part of several projects:
- [TERN](https://www.tern.org.au/) Soil Data Infrastructure (Australia)
- Soil CRC [Visualizing Australasian Soils](https://www.soilcrc.com.au/projects-2/#project_2_3_01) (Australia and New Zealand)
- ACIAR [Pacific Soil Portal](https://www.aciar.gov.au/publication/FS2017-SMCN/2016/014-Soil-management-Pacific-Islands-investigating-nutrient-cycling-and) (Australia and New Zealand)
- New Zealand [National Soils Data Repository](https://soils.landcareresearch.co.nz/index.php/soil-data/national-soils-data-repository-and-the-national-soils-database/) (New Zealand)

> The OGC is conducting the [ELFIE](https://github.com/opengeospatial/ELFIE/) initiative - a series of Interoperability
> Experiments (IEs) designed to promote web-friendly implementations of linked environmental data. Our vision for
> ANZSoilML as a usable standard closely aligned with other environmental data standards matches the long term vision
> for ELFIE. We are active participants and expect to use the findings of ELFIE to design implement and the new version.

### Refactor GML Application Schema
Converting the current GML Application Schema to a technology independent model that can be formally captured using
Semantic Web data modelling tools and also be published using lightweight web tools

### Encoding Specification
Define an addition set of practices for publishing data in a manner best suited to web developers (particularly the use of JSON and GeoJSON, and ReSTful interfaces).

### Encoding Profiles
1. The definition of a more advanced, but still relatively simple, delivery mechanism using the O&M data types
1. An investigation of the most effective way to deliver complex objects (for example a full soil profile description)

