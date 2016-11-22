
## An OHDSI ConceptMap Example
```xml
<ConceptMap xmlns="http://hl7.org/fhir">
   <id value="22274-mapped-from"/>
   <sourceUri value="http://ohsdi.org/cdm/ValueSet/22274-standard-concept"/>
   <targetUri value="http://ohsdi.org/cdm/ValueSet/22274-mapped-from"/>
   <url value="http://ohsdi.org/cdm/ConceptMap/22274-mapped-from"/>
   <version value="ohdsi-cdm-v5"/>
   <name value="22274-mapped-from"/>
   <status value="active"/>
   <experimental value="true"/>
   <publisher value="Mayo Clinic Standards and Interoperability Program"/>
   <contact>
      <name value="MCSI team"/>
   </contact>
   <date value="2016-11-22T15:02:10-06:00"/>
   <description value="This is an OHDSI concept map that includes the mappings between a standard concept 22274 and all concept codes that it is mapped from."/>
   <group>
      <source value="http://ohsdi.org/cdm/ValueSet/22274-standard-concept"/>
      <sourceVersion value="ohdsi-cdm-v5"/>
      <target value="http://ohsdi.org/cdm/ValueSet/22274-mapped-from"/>
      <targetVersion value="ohdsi-cdm-v5"/>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="44829869"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="ICD9CM"/>
            </extension>
            <code value="235.6"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="45476653"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="Read"/>
            </extension>
            <code value="B906z00"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="45463194"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="Read"/>
            </extension>
            <code value="B906.00"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="45547596"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="ICD10"/>
            </extension>
            <code value="D38.0"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="22274"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <code value="94899001"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="45917689"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="CIEL"/>
            </extension>
            <code value="157929"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="45940273"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="CIEL"/>
            </extension>
            <code value="133268"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="40389883"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <code value="189409001"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="4099045"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <code value="189420001"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
      <element>
         <extension url="http://ohsdi.org/cdm/concept/conceptId">
            <valueString value="22274"/>
         </extension>
         <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
            <valueString value="SNOMED"/>
         </extension>
         <code value="94899001"/>
         <target>
            <extension url="http://ohsdi.org/cdm/concept/conceptId">
               <valueString value="35206629"/>
            </extension>
            <extension url="http://ohsdi.org/cdm/concept/vocabularyId">
               <valueString value="ICD10CM"/>
            </extension>
            <code value="D38.0"/>
            <equivalence value="equivalent"/>
         </target>
      </element>
   </group>
</ConceptMap>


```

