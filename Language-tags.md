# Adding a language tag
In order to add language tag to a literal, the tag should be inputted in brackets {}. Making it a xQuery expression:
`construct {foaf:s1 foaf:p1 "o1"@{"en"}.}`
# Language tags present in XML will be carried to RDF.
You need to select the node itself and not its string/text($node/text()).
* Example (The example isn't really meaningful, but it sends the point across)
  * XML: `<ContentDate xml:lang="en">2016-11-21T02:54:53.885Z</ContentDate>`
  * XSPARQL: `foaf:s1 foaf:p1 {$parent/ContentDate}.}` - Note that we select the whole node
  * Output: `foaf:s1  foaf:p1  "2016-11-21T02:54:53.885Z"@en .`
* You can override the xml:lang using the above syntax:
  * XSPARQL: `foaf:s1 foaf:p1 {$parent/ContentDate}@{"bg"}.}`
# Base URI is carried to RDF: 
The current syntax for inserting a base URI is as follows:

`declare base-uri "http://example.org#";`
