# Neo4J Essential Information

Cypher is the name of the query language.  
Relationships can have their own attributes (e.g. `Marriage`).  
Schemas can be created using constraints, for field existence checking.

### Example node attribute constraints:

> ```cypher  
> CREATE CONSTRAINT person_birth_year_exists IF NOT EXISTS  
> FOR (p:Person)  
> REQUIRE p.birth_year IS NOT NULL;  
> ```

### Example relationship attribute constraint:

> ```cypher  
> // Ensure marriage_year is always present  
> CREATE CONSTRAINT married_to_marriage_year_exists IF NOT EXISTS  
> FOR ()-[r:MARRIED_TO]-()  
> REQUIRE r.marriage_year IS NOT NULL;  
> ```

### Schema type constraints can be enforced using APOC triggers (requires the APOC plugin)

> ```cypher  
> CALL apoc.trigger.add('enforce_birth_year_type',  
>   'UNWIND $createdNodes AS n  
>    WITH n WHERE n:Person AND apoc.meta.type(n.birth_year) <> "INTEGER"  
>    CALL apoc.util.validate(true, "birth_year must be an integer", [0])  
>    RETURN n',  
>   {phase:"before"})  
> ```

### Directionality is in syntax (or, in order). Example:

> ```cypher  
> CREATE (john)-[:MARRIED_TO {marriage_year: 1974}]->(mary)  
> CREATE (mary)-[:MARRIED_TO {marriage_year: 1974}]->(John)  
> ```

When a node or relationship is created, the symbol in the first parentheses pair becomes a variable with the created element as its value.

### Relationship cardinality can be enforced via APOC. Example:

> ```cypher  
> CALL apoc.trigger.add('enforce_monogamy',  
>   '  
>   UNWIND $createdRelationships AS rel  
>   WITH rel  
>   WHERE type(rel) = "MARRIED_TO"  
>   WITH rel, startNode(rel) AS a  
>   WHERE size((a)-[:MARRIED_TO]->()) > 1  
>   CALL apoc.util.validate(true, "A person can only be married to one person at a time", []) YIELD value  
>   RETURN value  
>   ',  
>   {phase:"before"})  
> ```
