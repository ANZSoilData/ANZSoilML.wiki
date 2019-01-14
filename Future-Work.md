ANZSoilML has defined a rich and robust conceptual model for the description, sampling and analysis of soils, and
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

The end result of this work should be that an end user is only exposed to the ANZSoilML model in a form that they need. For example:
- Web developers will only need to work with definitions provided as HTML documents or JSON files.
- Maintainers of existing systems can continue to work with the GML/XML implementation.
- Research scientists can use [Semantic Web](https://www.w3.org/2001/sw/wiki/Main_Page) tools.

## Workplan
[Work on 'ANZSoilML 3.0'](https://github.com/ANZSoilData/ANZSoilML/projects/1) will begin in January 2019 as part of several projects:
- [TERN](https://www.tern.org.au/) Soil Data Infrastructure (Australia)
- Soil CRC [Visualizing Australasian Soils](https://www.soilcrc.com.au/projects-2/#project_2_3_01) (Australia and New Zealand)
- ACIAR [Pacific Soil Portal](https://www.aciar.gov.au/publication/FS2017-SMCN/2016/014-Soil-management-Pacific-Islands-investigating-nutrient-cycling-and) (Australia and New Zealand)
- New Zealand [National Soils Data Repository](https://soils.landcareresearch.co.nz/index.php/soil-data/national-soils-data-repository-and-the-national-soils-database/) (New Zealand)

> The OGC is conducting the [ELFIE](https://github.com/opengeospatial/ELFIE/) initiative - a series of Interoperability
> Experiments (IEs) designed to establish web-friendly implementations of linked environmental data. Our vision for
> ANZSoilML as a usable standard closely aligned with other environmental data standards matches the long term vision
> for ELFIE. We are active participants and expect to use the findings of ELFIE to design implement and the new version.

### Refactor GML Application Schema
#### Motivation
ANZSoilML 2.0.1 has been developed as a GML Application Schema according to a suite of [ISO/TC 211](https://www.iso.org/committee/54904.html) specifications:
- [ISO19103](https://wiki.icaci.org/index.php?title=ISO_19103:2015_Geographic_information_-_Conceptual_schema_language) - Conceptual Schema Language
- [ISO19109](https://wiki.icaci.org/index.php?title=ISO_19109:2015_Geographic_information_-_Rules_for_application_schema) - Rules for Application Schema
- [ISO19136](https://wiki.icaci.org/index.php?title=ISO_19136:2007_Geographic_information_-_Geography_Markup_Language_(GML)) - Geographic information – Geography Markup Language

We want to compliment this approach by providing versions that have value for other communities and support publication in
ways that don't require specialist knowledge of tools such as the Unified Modelling Language (UML) and XML Schema Documents (XSD). Also, useful encodings like JSON-LD require models to be defined using the Resource Description Framework (RDF) making the provision of the model as an OWL ontology necessary.

#### Tasks
1. Create an ANZSoilML [OWL](https://www.w3.org/OWL/) ontology from the ANZSoilML 2.0.1 UML model according to the approach described by BRGM in the first ELFIE Engineering Report ([OGC18-097 Annex A](https://github.com/opengeospatial/ELFIE/blob/master/er/annex-a.adoc)).
1. Publish the ontology in a browsable environment. For example, a tool such as the CSIRO implementation of the [Linked Data Registry](http://registry.it.csiro.au/def/environment/_property).
1. Provide machine-readable representations of definitions according to the encoding specifications discussed below.

### Encoding Specification
#### Motivation
In addition to the use of GML, we need to define an additional set of practices for publishing data in a manner best suited to other user types. For widespread adoption it is essential that ANZSoilML supports widely used encodings, currently JSON, however there are small, but very important, sets of users that must also be supported.

The XML implementation of ANZSoilML is very tightly bound its conceptual and logical models, and this makes it difficult to implement as the XML is therefore very complex. Little can be done about the complexity of the conceptual model (it needs to be, soils are complex) it does not follow that the XML schema used to encode data is as complex. A simpler XML encoding specification should be provided.

#### Tasks
1. Support JSON-LD encodings according to ELFIE findings. Requires the creation of JSON-LD [context files](https://json-ld.org/spec/latest/json-ld/#the-context) linked to the ANZSoilML OWL Ontology.
1. Define a simpler ANZSoilML XML encoding specification by combining classes explicitly defined at a conceptual or logical level in a single XML class if this can be done without loss of information. This is an equivalent practice to the Observations and Measurements virtual typing strategy [OGC10-025r1, section 7.2](http://portal.opengeospatial.org/files/41510).

### Encoding Profiles
> A [GML Profile](https://en.wikipedia.org/wiki/Geography_Markup_Language#Profile) is a logical restriction of an application schema. These allow communities refine an implementation by specifying only the parts of the schema they need.

#### Motivation
Soil data need not be served according to the ANZSoilML XSD. Much of the analysis of soil data only needs values for a few properties at a given sampling location - the Observations and Measurements (O&M) standard meets this need with a simple data model. As no soil-specific classes are used the data can be quickly integrated with other environmental data provided using O&M.

#### Tasks
1. Define a profile of [Observations and Measurements 2.0](https://www.opengeospatial.org/standards/om) for the provision of soil property data.