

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
```