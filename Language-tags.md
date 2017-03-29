# Adding a language tag
There are 2 ways to add language tag to a literal:
* Using it a xQuery expression
`construct {foaf:s1 foaf:p1 "o1"@{"en"}.}`
* Using hard-coded tag
`construct {foaf:s1 foaf:p1 "o1"@en.}` 
# Language tags present in XML will be carried to RDF
## In case this is desired select the node itself and not its text
* Example
  * XML: `<Name xml:lang="en">patzo</Name>`
  * XSPARQL: `foaf:s1 foaf:p1 {$parent/Name}.}` - Note that we select the whole node
  * Output: `foaf:s1  foaf:p1  "patzo"@en .`
* You can override the xml:lang using the above syntax:
  * XSPARQL: `foaf:s1 foaf:p1 {$parent/Name}@{"bg-latn"}.}`
## In case this is not desired select the text and not the node itself
* Example (You probably don't want your dates to have language)
  * XML: `<ContentDate xml:lang="en">2016-11-21T02:54:53.885Z</ContentDate>`
  * XSPARQL: `foaf:s1 foaf:p1 {$parent/ContentDate/text()}.}`
  * Output: `foaf:s1  foaf:p1  "2016-11-21T02:54:53.885Z" .`
# Base URI is carried to RDF
The current syntax for inserting a base URI is as follows:

`declare base-uri "http://example.org#";`
