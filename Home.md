# Neo4j Output

This step allows you to do high performance updates in one node, two nodes or two nodes and a relationship.
The step generates the required Cypher statements with accompanying parameters.

Notable options: 
- Batch size : for better performance the step will group records together in a single transaction
- Use CREATE in stead of MERGE : this bypasses any lookup and is faster.  It will also generate an UNWIND statement to group records together for even better performance.  No transactions are used in this case, just an implicit one (auto-commit).  Batch size is used for the number of records in one UNWIND statement.
- Create indexes: creates unique field constraints for all Primary properties in the nodes to make sure performance stays good when dealing with merges and lookup of nodes for relationships.  Feel free to drop indexes when doing big loads using CREATE.  You can then re-create the index or constraint after merge.  
 
