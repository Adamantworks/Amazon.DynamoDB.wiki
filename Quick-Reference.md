# API Quick Reference

This is a quick reference to the Adamantworks.Amazon.DynamoDB API.  If you are already familiar with how DynamoDB works, this should give you a pretty good idea of how to use the API.  For each action, the async overloads are listed first because they are the preferred way of using DynamoDB.  The async and synchronous APIs are identical except for optional additional parameters that control the async behavior.

## Region 
An instance of `IDynamoDBRegion` represents a single region in an account.  Use `DynamoDBRegion.Connect(...)` to get a region instance.

### Manipulate tables

region.ListTablesAsync(*readAhead*) // returns IAsyncEnumerable<string>

    region.ListTables() // returns IAsyncEnumerable<string>  
    region.ListTablesWithPrefix(tableNamePrefix) // returns IEnumerable<string>
    