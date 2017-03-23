## How to run from command line
* Syntax:
```
java -Dfile.encoding=UTF-8 -jar xsparql-cli-jar-with-dependencies.jar [XSPARQL file] [variable="value"] [-f redirect output to file]
```
* Don't forget to set the data-file encoding. XSPARQL will use your system locale encoding if left unspecified.
## Needed when producing turtle
By default, the XSPARQL implementation unnecessarily encodes XML special characters, namely URL delimiters < and >. 

In order to avoid this for the turtle output insert the following line in the beginning of the XSPARQL file.

`declare option saxon:output "method=text";` 



The next line must be a XQuery command (eg "let" or "for .. in"), it cannot be a SPARQL command (eg "for .. from"). If necessary, use a fake "let".
