[Examples for SQL-for-clause](https://github.com/semantalytics/xsparql/tree/master/xsparql-rewriter/src/test/resources/examples/rdb)


Example: [dm.xsparql](https://github.com/semantalytics/xsparql/blob/master/xsparql-evaluator/src/main/resources/rdb2rdf/dm.xsparql#L199)).
[SQLQuery(driver,dbServer,dbPort,database,instance,username,password)](https://github.com/semantalytics/xsparql/blob/master/xsparql-rewriter/src/main/java/org/sourceforge/xsparql/sql/SQLQuery.java#L96) currently supports `mysql`, `psql` (Postgres), `sqlserver` (MS SQL Server)
- `xsparql:getRDBTables()`: return all tables from the active RDBMS.
relations/relation
- `xsparql:getRDBTableAttributes($tableName)`
foreignKeys/foreignKey
*[@primaryKey]
column[@name]

foreignKeyElem[name= foreignKeyTable= foreignKeyAttribute=]

- getting RDBMS data
```sql
for row $row from $tableName return $row
```
for distinct row $row from $tableName return $row
https://github.com/semantalytics/xsparql/blob/master/xsparql-evaluator/src/main/resources/rdb2rdf/r2rml.xsparql#L299
for distinct row $row from sqlQuery($sql) return  $row

[getResultsAsXMLString](https://github.com/semantalytics/xsparql/blob/master/xsparql-rewriter/src/main/java/org/sourceforge/xsparql/sql/SQLQuery.java#L211)
in this format:
```xml
<sql>
  <results>
    <result>
      <SQLbinding type="type1" name="col1">value1</SQLbinding>
      ...
      <SQLbinding type="typeN" name="colN">valueN</SQLbinding>
    </result>
  </results>
</sql>
```
- `xsparql:value($result,$column)`: get the value of a column from a SQL Result (single result, not a whole resultset)
