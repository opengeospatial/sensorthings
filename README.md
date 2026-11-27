# 26-057: OGC SensorThings API extension: Multi Resolution Spatio-temporal Aggregations 1.0

This branch tracks the document 26-057 OGC SensorThings API extension: Multi Resolution Spatio-temporal Aggregations 1.0 (SWG draft). Nightly build is available [here](https://docs.ogc.org/DRAFTS/26-057.html)

Further details about the SensorThings API can be obtained in the [OGC SensorThings API Part 1: Sensing Version 1.1](https://docs.ogc.org/is/18-088/18-088.html).

## Summary

This Standard extends OGC SensorThings API Part 1: Sensing Version 1.1 with the Cell entity type and with the corresponding associations from Datastream and MultiDatastream. It also defines how an implementation advertises the deployed hierarchical grid system and what its specification defines, how Create, Update, and Delete of a Cell are restricted so that cells remain uniform, and how an implementation calculates aggregate values from raw observations whose Datastreams are linked to a cell at multiple resolutions of the grid.

This Standard does not replace OGC SensorThings API Part 1: Sensing Version 1.1. All SensorThings Sensing requirements of OGC SensorThings API Part 1: Sensing Version 1.1 remain in force unless this Standard explicitly extends them. This Standard does not require a particular hierarchical grid system (H3, Geohash, S2, ISEA3H, or any other), and it does not depend on a particular specification of hierarchical grid systems. The deployed hierarchical grid system meets the requirements of Requirement 2: http://www.opengis.net/spec/sensorthings-mrsta/1.0/req/cell/zones. The deployed hierarchical grid system and the cells materialization boundary are advertised as specified in the System Requirements Class. The cells materialization boundary is the area within which the implementation materializes cells.

This Standard can also be used with OGC SensorThings API Extension: STAplus 1.0.1 corrigendum (STAplus 1.0.1). OGC SensorThings API Extension: STAplus 1.0.1 corrigendum is a normative reference for an implementation that claims the STAplus Conformance Class. Only the optional STAplus Conformance Class depends on the Core Conformance Class of OGC SensorThings API Extension: STAplus 1.0.1 corrigendum at http://www.opengis.net/spec/sensorthings-staplus/1.0.1/conf/core. An implementation that does not claim that Conformance Class does not depend on OGC SensorThings API Extension: STAplus 1.0.1 corrigendum. An implementation that combines this extension with STAplus remains subject to the STAplus requirements that it claims.

This Standard does not specify a particular storage architecture, database product, or internal scheduling mechanism for aggregation.

## Build

Run the command from this directory. [Metanorma](https://www.metanorma.org/) with the OGC flavor writes HTML and PDF.

```sh
metanorma compile -t ogc -x html,pdf 26-057.adoc
```

Outputs are `26-057.html` and `26-057.pdf`.
