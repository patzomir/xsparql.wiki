# XSPARQL Wiki Advices/Best practices

## How to run from command line
* Syntax:
```
java -Dfile.encoding=UTF-8 -jar xsparql-cli-jar-with-dependencies.jar [XSPARQL file] [variable="value"] [-f redirect output to file]
```
* Don't forget to set the data-file encoding. XSPARQL will use your system locale encoding if left unspecified.
## Needed when producing turtle
By default, the XSPARQL implementation unnecessarily encodes XML special characters, namely URL delimiters < and >. In order to avoid this for the turtle output place `declare option saxon:output "method=text";` in the beginning of the XSPARQL file.

The next line must be a XQuery command (eg "let" or "for .. in"), it cannot be a SPARQL command (eg "for .. from"). If necessary, use a fake "let".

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

## Language tags
* In order to add language tag to a literal, the tag should be inputted in brackets {}. Making it a xQuery expression:
`construct {foaf:s1 foaf:p1 "o1"@{"en"}.}`
* Language tags present in XML will be carried to RDF.
You need to select the node itself and not its string/text($node/text()).
  * Example (The example isn't really meaningful, but it sends the point across)
    * XML: `<ContentDate xml:lang="en">2016-11-21T02:54:53.885Z</ContentDate>`
    * XSPARQL: `foaf:s1 foaf:p1 {$parent/ContentDate}.}` - Note that we select the whole node
    * Output: `foaf:s1  foaf:p1  "2016-11-21T02:54:53.885Z"@en .`
  * You can override the xml:lang using the above syntax:
    * XSPARQL: `foaf:s1 foaf:p1 {$parent/ContentDate}@{"bg"}.}`
* Base URI is carried to RDF: 
`declare base-uri "http://example.org#";`

## Other advices

* XSPARQL evaluates only the first sparql/xQuery query e.g.:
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
* When writing function to construct triples, the first command should be let/for e.g.:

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
## Bugs
* Parser gets screwed on text content that looks remotely like URL
This very simple query
  `let $x := <id>zebi:col2</id> return $x`
gives syntax error 
```
  line 1:18 mismatched input ':' expecting ENDELM
  line 1:29 no viable alternative at input 'return'
```
This simplified variant runs without a hitch.
  `let $x := <id>zebi</id> return $x`
But it's a valid xquery (does not even include xsparql)
