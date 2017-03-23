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