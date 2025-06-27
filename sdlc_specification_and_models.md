## Specification and Models \[refactor into other docs might be necessary\]

This file contains pseudocode representing functionality. The implementation need not follow this specification exactly but should try to follow it as closely as possible. e.g. if two discrete function prototypes are enumerated here that can be implemented with a call to one function, perhaps two times with differing arguments, that one function can be used in the implementation, though this document should be updated or wrapper functions implemented to adhere to this specification.

## Questions

How are factions implemented?

How would a \`namesake\` entity fit into an example schema in practice. How would it be referred to in generation, formatting, etc? How could it be used or known to be used by the LLM (MCP?).

How would demographics/races/classes fit into a schema in practice?

How are types defined in graphiti/neo4j?

How is ancestral graph ontology defined in graphiti/neo4j? \[question informs specification updates\]

How are functions / conditions / rules defined in graphiti/neo4j? \[question informs specification updates\]

## MCP Server Functions for schema operations

relationship

add_entity_schema

add_entity_schema_outline

get_uncreated_schema_names

update_entity_schema_outline

get_schema

get_schema_outline

## Changing probability distributions

Modes:

**temporal_mutation**: modifies in-narrative instances for probabilistic change. e.g. could be used to, kill, change, or create NPCs of a particular type. Non-temporal changes just affect new creations. Should it be called something more precise?

**non-temporal mutation**

## Generators

**Generator Fields**

**llm_generator**

**probabilistic_attribute_formatter**

**scope&lt;ALL enum or list of entity names&gt;**

**enabled&lt;bool&gt;**

llm directive in generator

llm generator can reference other formatters optionally and be string interpolated.

embedding match string: is used to create a new schema elements meeting some embedding similarity criteria.

- generators are specified at field level or schema level. e.g. flower.name or flower
- Example: continent can have flora. Flora can have generator; can be probabilistic per continent or operate on the root level, in which case a continent level flora generator (assuming ancestral graph ontology) will override the root level flora generator.

**Generator mutators:** a generator mutator affects the node any nodes down the ancestral chain.

**Generator mutator fields:**

conditions&lt;eval’d string&gt;

mutations&lt;any e.g. list, dict, TBD&gt;

Optional embedding_match_string means must match instance and if no match create or cause the creation of a new instance.

creationProbabilities and creationGenerators (could be already deprecated by Generator Fields): inherited, inherited + offset, new/absolute (what’s a good term for this?)

**attribute probability**

## Traversal

**traversal**

**traversal_condition**

## View

For rendering graph data. As distinct from web system or site data.

**add_view**

**render_view**

**add_view_outline**

## Project Config

**LLM enabled for schema generation**

**LLM enabled for instances**

**LLM enabled for embeddings**

## Format Strings

**format_string_primitives:**

**id**

**description**

**primitives&lt;list<str&gt;>**

**format_string_primitives_group**

**primitives_id**

**field_name_path: specifies the path to a field, using wildcard or express linking, or local string match that could be applied at any level**

## Context Formatter

This addresses the representation for a particular narrative context. e.g. “party enters tavern off street and sees NPCs x,y,z, with full description and scene”.

**context_formatter:**

**string random**

## Graph Functions

**create NPC with building**

## Site Views

**Schema Editor**

**Schema Graph**

**World Graph**

**Instance Editor**

**Real-time logs: schema log, schema_fulfillment_log, world_activity_log, instance_log**

## Notes

- Design doc should specify implementation details. e.g. “react cards are returned from render_view”.
  - Design doc:
    - Docker for neo4j and graphiti
    - Schema changes for neo4j and graphiti
- Ontology can be defined in novel edges or through graph ancestry.
- Example ancestral ontology: town -> road -> building

Doc outline:

- - PSA
    - Requirements
    - Design Doc
    - Specification

Doc filenames:

- - Specification and Models.md
    - Design Doc and Implementation.md
    - Problem Space Analysis.md
    - Requirements.md