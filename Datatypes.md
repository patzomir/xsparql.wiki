## Datatypes
* Guessing for URI (strings starting with http/ftp...etc.) is removed. The only xQuery values that will be converted to URI are those specifically enclosed in <>: 
  * As string:
```
let $x := "http://test.com/"
construct {foaf:s foaf:o {$x}.}
```
  * As URI:
```
let $x := "http://test.com/"
construct {foaf:s foaf:o <{$x}>.}
```
* xQuery datatypes will be carried to RDF
```
let $check := xs:gYearMonth("2016-12")
construct {foaf:dfd foaf:fdsf {$check}.}
```
outputs: `foaf:dfd  foaf:fdsf  "2016-12"^^xs:gYearMonth .`
