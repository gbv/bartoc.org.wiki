Versions and editions refer to updates or changes made to the content of a terminology. Information This can be expressed in BARTOC by multiple ways.

*Whether and how to cover information about versions in BARTOC is a **practical** question! Most terminologies don't need multiple records in BARTOC to cover every single version and edition. Multiple records for one terminology can be more precise but it always adds complexity!*

## Minor changes and terminologies without versions

Some terminologies don't have editions because they never have been changed or because they are continuously changed over time (example: [GND](http://bartoc.org/en/node/430)). In this cases there is always one BARTOC record that gets updated, if needed. 

*Planned feature* (https://github.com/gbv/bartoc.org/issues/103): If the vocabulary is published in multiple formats or snapshots, these individual publications of the same terminology can be specified as *distributions* instead of creating a new BARTOC record.

## Terminologies with regular versions or editions

If we know about a terminology with multiple versions or editions *before* the terminology is registered in BARTOC, we can create one main record for the general "abstract" terminology and individual version records for each version. In this case the main record does *not* refer to any individual version or state of the terminology, so it MUST NOT have APIs, distributions, nor field `version`.

## Later introduction of versions

In many cases we have one (main) BARTOC record for a terminology and only later decide to add individual version records.

There are multiple ways how to handle this cases, each with its pros and cons.

