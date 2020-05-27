# Description

The Graph Output step aims to allow input fields to be mapped automatically to a graph model.
The model is for now defined locally but the goal is to have this done elsewhere in the near future.
The algorithm used takes null values for fields mapped to primary properties of nodes into account and will not merge on these nodes and will not create or update relationships to it.

# Limitations
* Updates across unknown nodes ()--() are not yet supported

# Notable options

* Model: the model to map fields to
* Mapping: Here you define the mappings

# Screenshot

In this screenshot we see how you can map input fields to a Graph Model

![The Neo4j Graph Output step mapping fields to node properties](https://s3.us-east-2.amazonaws.com/kettle-images/neo4j-graph-output-mapping-fields-to-mode.png)