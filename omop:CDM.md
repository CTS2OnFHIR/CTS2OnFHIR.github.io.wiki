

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