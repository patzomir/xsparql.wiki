#### JSON-XML with XSPARQL Example
This simple script [./test-json.xsparql]:
```xsparql
xsparql:json-doc("https://api.opencorporates.com/companies/nl/17087985")
```
creates the following output [./test-json.xml]:
```xml
<jsonObject>
   <api_version>0.4.6</api_version>
   <results>
      <company>
         <agent_address null="true"/>
         <agent_name null="true"/>
         <alternative_names/>
         <branch_status null="true"/>
         <company_number>17087985</company_number>
         <company_type>Besloten Vennootschap</company_type>
         <controlling_entity null="true"/>
         <corporate_groupings/>
         <created_at>2011-01-12T21:50:57+00:00</created_at>
         <current_status null="true"/>
         <data>
            <most_recent>
               <arrayElement>
                  <datum>
                     <data_type>OfficialRegisterEntry</data_type>
                     <description>register id: 1434782</description>
                     <id>2457732</id>
                     <opencorporates_url>https://opencorporates.com/data/2457732</opencorporates_url>
                     <title>SEC Edgar entry</title>
                  </datum>
               </arrayElement>
               <arrayElement>
                  <datum>
                     <data_type>CompanyAddress</data_type>
                     <description>BOKSHEIDE 20, EERSEL P7 5521 PM</description>
                     <id>2457731</id>
                     <opencorporates_url>https://opencorporates.com/data/2457731</opencorporates_url>
                     <title>Company Address</title>
                  </datum>
               </arrayElement>
            </most_recent>
            <total_count>2</total_count>
            <url>https://opencorporates.com/companies/nl/17087985/data</url>
         </data>
        ...
```