Editions and variants refer to updates or changes made to the content or publication of a terminology. Both are also referred to "versions" of a terminology.

*Whether and how to cover information about Editions and variants in BARTOC is a **practical** question! Most terminologies don't need multiple records in BARTOC to cover every single editions and variants. Multiple records for one terminology can be more precise but it always adds complexity!*

[Query version records via SPARQL](https://bartoc.org/graph/#query=%23%20Version%20records%20of%20terminologies%0APREFIX%20schema%3A%20%3Chttp%3A%2F%2Fschema.org%2F%3E%0APREFIX%20skos%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0APREFIX%20dct%3A%20%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0A%0ASELECT%20%3Fmain%20%3Fnotation%20%3FmainStart%20%3Fversion%20%3FversionStart%0AWHERE%20%7B%0A%20%20%3Fversion%20dct%3AisVersionOf%20%3Fmain%20.%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3Fmain%20skos%3Anotation%20%3Fnotation%20.%0A%20%20%7D%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3Fmain%20schema%3AstartDate%20%3FmainStart%20.%0A%20%20%7D%0A%20%20OPTIONAL%20%7B%0A%20%20%20%20%3Fversion%20schema%3AstartDate%20%3FversionStart%20.%0A%20%20%7D%0A%7D&endpoint=https%3A%2F%2Fbartoc.org%2Fapi%2Fsparql&requestMethod=POST&tabTitle=Query&headers=%7B%7D&contentTypeConstruct=text%2Fturtle%2C*%2F*%3Bq%3D0.9&contentTypeSelect=application%2Fsparql-results%2Bjson%2C*%2F*%3Bq%3D0.9&outputFormat=Table)

## Data model

```mermaid
erDiagram
    Main ||--o{ Edition : ""
    Edition ||--o{ ServiceOrDistribution : ""
    Main ||--o{ ServiceOrDistribution : ""
```

## Minor changes and terminologies without editions

Some terminologies don't have editions because they never have been changed or because they are continuously changed over time (example: [GND](http://bartoc.org/en/node/430)). In this cases there is always one BARTOC record that gets updated, if needed. 

*Planned feature* (https://github.com/gbv/bartoc.org/issues/103): If the vocabulary is published in multiple formats or snapshots, these individual publications of the same terminology can be specified as *distributions* instead of creating a new BARTOC record.

## Terminologies with regular versions or editions

If we know about a terminology with multiple versions or editions *before* the terminology is registered in BARTOC, we can create one main record for the general "abstract" terminology and individual version records for each version. In this case the main record does *not* refer to any individual version or state of the terminology, so it MUST NOT have APIs, distributions, nor field `version`.

## Later introduction of editions

In many cases we have one (main) BARTOC record for a terminology and only later decide to add individual edition records.

There are multiple ways how to handle this cases, each with its pros and cons.

