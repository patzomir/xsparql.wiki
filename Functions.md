## Functions Implemented in Java
These have [saxon-specific](https://github.com/semantalytics/xsparql/tree/master/xsparql-evaluator/src/main/java/org/sourceforge/xsparql/xquery/saxon) bindings, so retargeting XSPARQL to another XQuery engine wouldn't be trivial.

### Working with Scoped Datasets
Motivating example from [S.Bichof's MS thesis](http://stefanbischof.at/masterthesis/), p50 (72 of 207); also see [presentation](http://www.slideshare.net/stefanbischof/implementation-and-optimization-of-queries-in-xsparql):
- Fixes unintended behavior of nested queries.
- Extends the scope of a dataset over subqueries and allows blank node joins
See corrected  p54 (76 of 207)

Functions:
- `xsparql:createScopedDataset($query,$id)`: evaluate a SPARQL query, storing the bindings to be reused later.
- `xsparql:sparqlScopedDataset($query,$id,$joinVars,$pos)`: evaluate a SPARQL query, using previously stored dataset `$id`.
`$joinVars`: comma-separated joining variables that will be put in the initial binding of `$query`
`$pos` is the current iteration
- `_xsparql:deleteScopedDataset($id)`: delete a scoped dataset
- `xsparql:scopedDatasetPopResults($id)`: delete the last results from the stack