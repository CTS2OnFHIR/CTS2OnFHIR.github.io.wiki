## mapping example

>concept_id";"concept_name";"domain_id";"vocabulary_id";"concept_class_id";"standard_concept";"concept_code";"valid_start_date";"valid_end_date";"invalid_reason"
>44821957;"Atrial fibrillation";"Condition";"ICD9CM";"5-dig billing code";"";"427.31";"1970-01-01";"2099-12-31";""
>2617597;"Patient with heart failure and atrial fibrillation documented to be on warfarin therapy";"Observation";"HCPCS";"HCPCS";"";"G8183";"1970-01-01";"2014-11-11";"D"
>45500085;"Atrial fibrillation";"Condition";"Read";"Read";"";"G573000";"1970-01-01";"2099-12-31";""
>45576876;"Unspecified atrial fibrillation";"Condition";"ICD10CM";"5-char billing code";"";"I48.91";"2006-12-30";"2099-12-31";""
>45611600;"Atrial Fibrillation";"Condition";"MeSH";"Main Heading";"";"D001281";"1970-01-01";"2099-12-31";""
>313217;"Atrial fibrillation";"Condition";"SNOMED";"Clinical Finding";"S";"49436004";"1970-01-01";"2099-12-31";""
>45951191;"Atrial Fibrillation";"Condition";"CIEL";"Diagnosis";"";"148203";"2007-11-03";"2099-12-31";""


## OMOP Vocabulary CDM

```xml

SELECT
relationship_id,
count(relationship_id)
FROM "public".concept_relationship
GROUP BY relationship_id;

select  distinct c1.domain_id,  cr.relationship_id, c.domain_id
from concept_relationship cr
join concept c ON cr.concept_id_2 = c.concept_id
join concept c1 ON cr.concept_id_1 = c1.concept_id
where cr.concept_id_1 != cr.concept_id_2;



select  c1.domain_id,  cr.relationship_id, c.domain_id, count(cr.relationship_id)
from concept_relationship cr
join concept c ON cr.concept_id_2 = c.concept_id
join concept c1 ON cr.concept_id_1 = c1.concept_id
where cr.concept_id_1 != cr.concept_id_2
group by c1.domain_id,  cr.relationship_id, c.domain_id;


##G14: Statistics about relationships between concepts
SELECT R.relationship_id, 
       R.relationship_name,
       C1.vocabulary_id      from_vocabulary_id,
       V1.vocabulary_name    from_vocabulary_name,
       C1.concept_class_id      from_concept_class,
       C2.vocabulary_id      to_vocabulary_id,
       V2.vocabulary_name    to_vocabulary_name, 
       C2.concept_class_id      to_concept_class,
       count(*)              num_records
FROM   concept_relationship CR,
       concept              C1,
       concept              C2,
       relationship         R,
       vocabulary           V1,
       vocabulary           V2
WHERE  CR.concept_id_1   = C1.concept_id
  AND  CR.concept_id_2   = C2.concept_id
  AND  R.relationship_id = CR.relationship_id
  AND  C1.vocabulary_id  = V1.vocabulary_id
  AND  C2.vocabulary_id  = V2.vocabulary_id
GROUP BY R.relationship_id, relationship_name, C1.vocabulary_id, V1.vocabulary_name, C1.concept_class_id, C2.vocabulary_id, V2.vocabulary_name, C2.concept_class_id
ORDER BY R.relationship_id, C1.concept_class_id;


G15: Statistic about Concepts, Vocabularies, Classes and Levels
SELECT voc.vocabulary_id, 
       r.vocabulary_name, 
       voc.concept_class_id, 
       voc.cnt 
FROM (
  SELECT vocabulary_id, concept_class_id, COUNT(concept_id) cnt 
  FROM concept
  GROUP BY vocabulary_id, concept_class_id
) voc
JOIN vocabulary r ON voc.vocabulary_id=r.vocabulary_id
ORDER BY 1,2,4,3


SELECT c2.*
FROM concept_relationship cr
JOIN Concept c1 ON c1.concept_id = cr.concept_id_1
JOIN Concept c2 ON c2.concept_id = cr.concept_id_2
WHERE concept_id_1 = '313217' AND relationship_id = 'Mapped from'
LIMIT 1000;
```