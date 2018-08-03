# Description

This step allows you to do high performance updates in one node, two nodes or two nodes and a relationship.
The step generates the required Cypher statements with accompanying parameters.

# Usage
You can update one node or two nodes and a relationship.
Nodes and relationships can have properties and the appropriate MERGE statements will be generated based on the information you provided.
Make use of the "Get fields" buttons on the right hand side of the dialog to prevent you from having to type too much.

# Notable options: 

- Batch size : for better performance the step will group records together in a single transaction
- Use CREATE in stead of MERGE : this bypasses any lookup and is faster.  It will also generate an UNWIND statement to group records together for even better performance.  No transactions are used in this case, just an implicit one (auto-commit).  Batch size is used for the number of records in one UNWIND statement.
- Create indexes: creates unique field constraints for all Primary properties in the nodes to make sure performance stays good when dealing with merges and lookup of nodes for relationships.  Feel free to drop indexes when doing big loads using CREATE.  You can then re-create the index or constraint after merge.  
 
# Screen shot

The following image describes a transformation reading and loading data in parallel (configurable through parameter COPIES) using the Neo4j Output step:

![Neo4j Output step loading data in parallel](https://s3.us-east-2.amazonaws.com/kettle-images/graph-output-parellel-load-usage.png)
