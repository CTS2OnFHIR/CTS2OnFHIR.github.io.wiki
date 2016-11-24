
## An OHDSI ConceptMap Example
```xml
<ConceptMap xmlns="http://hl7.org/fhir">
   <id value="313217-mapped-from"/>
   <sourceUri value="http://ohsdi.org/cdm/ValueSet/313217-standard-concept"/>
   <targetUri value="http://ohsdi.org/cdm/ValueSet/313217-mapped-from"/>
   <url value="http://ohdsi.org/cdm/ConceptMap/313217-mapped-from"/>
   <version value="ohdsi-cdm-v5"/>
   <name value="313217-mapped-from"/>
   <status value="active"/>
   <experimental value="true"/>
   <publisher value="Mayo Clinic Standards and Interoperability Program"/>
   <contact>
      <name value="MCSI team"/>
   </contact>
   <date value="2016-11-24T10:36:31-06:00"/>
   <description value="This is an OHDSI concept map that includes the mappings between a standard concept 313217 and all concept codes that it is mapped from."/>
   <group>
      <source value="http://ohsdi.org/cdm/ValueSet/313217-standard-concept"/>
      <sourceVersion value="ohdsi-cdm-v5"/>
      <target value="http://ohsdi.org/cdm/ValueSet/313217-mapped-from"/>
      <targetVersion value="ohdsi-cdm-v5"/>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="44821957"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="ICD9CM"/>
            </extension>
            <code value="427.31"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="2617597"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="HCPCS"/>
            </extension>
            <code value="G8183"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45500085"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="Read"/>
            </extension>
            <code value="G573000"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45576876"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="ICD10CM"/>
            </extension>
            <code value="I48.91"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45611600"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="MeSH"/>
            </extension>
            <code value="D001281"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="313217"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <code value="49436004"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohdsi.org/cdm/concept/conceptId">
            <valueString value="313217"/>
         </extension>
         <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="49436004"/>
         <target>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45951191"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="CIEL"/>
            </extension>
            <code value="148203"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
   </group>
</ConceptMap>



```

