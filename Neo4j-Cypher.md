# Description

This step allows you to execute any Cypher through the Neo4j Bolt protocol using the Java driver.
Both reading, writing or both are supported. 
You can also call procedures and get the output.

# Notable options

* Get Cypher from input field: instead of hard coding statements you can actually have them created in for example a bit of JavaScript.  Then each row can contain a different statement to be executed by this step.
* Cypher: the cyper to execute.  You can use variables substitution (for example ${MY_VARIABLE}) or parameter substitution (for example {MY_PARAMETER}). Note the missing $.  Parameters can be specified in the next section of the options.
* Parameters: You can pick any Neo4j approved parameter name (without spaces and so on), the field to use and the Neo4j data type to convert to.
* Returns: this step can return one or more rows of data. You can specify the return values here.  For every input row you can then have 0, 1 or more output rows.

# Screenshot

In this screenshot we see the Cypher step deleting rows in batches to allow Neo4j to use smaller transactions.

![The Neo4j Cypher step removing nodes in batches](https://s3.us-east-2.amazonaws.com/kettle-images/neo4j-cypher-delete-in-batches.png)


