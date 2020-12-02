BARTOC contains 

~~~
$ wget https://bartoc.org/data/dumps/latest.ndjson
$ jq '.license|.[]?.uri' latest.ndjson | sort | uniq -c | sort -n
      1 "http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/"
      2 "http://creativecommons.org/licenses/by/4.0/"
      2 "http://opendatacommons.org/licenses/pddl/1.0/"
      2 "http://rightsstatements.org/vocab/InC/1.0/"
      2 "http://www.apache.org/licenses/LICENSE-2.0"
      3 "http://www.wtfpl.net/"
      6 "http://opendatacommons.org/licenses/odbl/1.0/"
     10 "http://www.opendatacommons.org/licenses/by/1.0/"
     11 "http://creativecommons.org/licenses/by-nc/3.0/"
     15 "http://creativecommons.org/licenses/by-nc-nd/3.0/"
     16 "https://www.w3.org/Consortium/Legal/2015/doc-license"
     43 "http://creativecommons.org/licenses/by-nc-sa/3.0/"
     55 "http://creativecommons.org/licenses/by-sa/3.0/"
     84 "http://creativecommons.org/licenses/by-nd/3.0/"
    165 "http://creativecommons.org/publicdomain/zero/1.0/"
    186 "http://creativecommons.org/licenses/by/3.0/"
~~~