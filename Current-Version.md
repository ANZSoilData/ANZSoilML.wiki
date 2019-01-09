> __UNDER CONSTRUCTION__

> __Version:__ 2.0.1
> __Released:__ 2013
> __Documentation:__ http://anzsoil.org/anzsoilml/

The current version of ANZSoilML is a [Geography Mark-up Language (GML)](https://en.wikipedia.org/wiki/Geography_Markup_Language) [Application Schema](https://en.wikipedia.org/wiki/Geography_Markup_Language#Application_schema).
This approach involves the definition and provision of
'[Features](https://en.wikipedia.org/wiki/Geography_Markup_Language#Features)' (broadly speaking physical things) that
are of interest when dealing with soils. These include (in _italics_):
- _Soil Profiles_ as made up of _Soils_ and their _Horizons_
- Soil _Landscape Features_ (e.g. _Topography_, _Climatic Setting_ and _Vegetation_)
- Soil _Sites_
- Soil _Samples_ and _Specimens_
- _Laboratory Measurements_

ANZSoilML has focussed on defining the Features specific to soil and imported and extended other Application Schema:
- [Observations and Measurements 2.0 (O&M)](https://en.wikipedia.org/wiki/Observations_and_Measurements) - soil samples
and laboratory measurements
- [GeoScience Mark-up Language 3.0 (GeoSciML)](https://en.wikipedia.org/wiki/GeoSciML) - soil composition and parent
material

The use of GML Application Schema has these technical implications:
- GML is an XML grammar therefore XML documents are provided by default
- The physical model for the XML documents is provided as a collection of XML Schema Documents (XSDs)
([link](http://anzsoil.org/def/schema/))
- Documents are mainly provided via web services conforming to the OGC
[Web Feature Service (WFS)](https://en.wikipedia.org/wiki/Web_Feature_Service) specification
- Documents may be accessed via URLs acting as an identifier for a Feature (so called HTTP URIs) - these may proxy or
redirect to a WFS request or a static document