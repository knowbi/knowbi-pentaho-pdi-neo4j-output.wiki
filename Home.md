This project contains a few steps but also common code for 
* A Neo4j connection dialog
* code and dialog for conceptual graphs

The steps are documented here:

* [Neo4j Output](Neo4j-Output)
* [Neo4j Cypher](Neo4j-Cypher)
* [Neo4j Graph Output](Neo4j-Graph-Output)

Download a release over here: [Releases](https://github.com/knowbi/knowbi-pentaho-pdi-neo4j-output/releases)


**NOTE**: Neo4j drivers are connection pooling for performance. If you want to clean them up at the end of a top level job or transformation, please set variable NEO4J_CLEANUP_DRIVERS to Y or true.


