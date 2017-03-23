# XSPARQL evaluates only the first sparql/xQuery query

Example:
```
let $check := xs:gYearMonth("2016-12")
let $en := "en"
for $x in doc($xml)/LOUFile/ContentDate
construct {foaf:dfd foaf:fdsf {$check}@{$en}.
           foaf:s1 foaf:p1 "o1"@{"en"}.}
return $check
```
outputs:
```
foaf:dfd  foaf:fdsf  "2016-12"@en^^xs:gYearMonth .
foaf:s1  foaf:p1  "o1"@en .
```
while
```
let $check := xs:gYearMonth("2016-12")
let $en := "en"
for $x in doc($xml)/LOUFile/ContentDate
return $check
construct {foaf:dfd foaf:fdsf {$check}@{$en}.
           foaf:s1 foaf:p1 "o1"@{"en"}.}
```
outputs: `2016-12`
# Construct in function
When writing function to construct triples, the first command should be let/for e.g.:

this trows error:
```
declare function local:rdf_analysis ($url as xs:string) {
    construct {
      foaf:sdsa foaf:analysis <{$url}>.
    }
};
```
this works fine:
```
declare function local:rdf_analysis ($url as xs:string) {
  let $url := $url
    construct {
      foaf:sdsa foaf:analysis <{$url}>.
    }
};
```