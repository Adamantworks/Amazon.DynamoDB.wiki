This is a quick reference to the Adamantworks.Amazon.DynamoDB API.  If you are already familiar with how DynamoDB works, this should give you a pretty good idea of how to use the API.  *Optional parameters are indicated by a trailing question mark.*

<sub>Note: The async API is identical to the synchronous API except many methods end in "Asyc" following Micrsoft naming guidelines and methods return `Task`s and taking extra optional arguments to control the async behavior.</sub>

## Region 
An instance of `IDynamoDBRegion` represents a single region in an account.

**Construction**

	DynamoDBRegion.Connect(...); // returns IDynamoDBRegion

**Properties**

	// determines how frequently to poll for status changes when waiting on status change of tables loaded from this region
	TimeSpan WaitStatusPollingInterval { get; set; } 

**Manipulate Tables**

	region.ListTables(); // returns table names
	region.ListTablesWithPrefix(tableNamePrefix); // returns table names
	region.LoadTable(tableName); // throws ResourceNotFoundException if no table
	region.TryLoadTable(tableName); // returns null if no table
	region.CreateTable(tableName, schema, provisionedThroughput?, indexProvisionedThroughputs?); // returns a table in creating status
	region.DeleteTable(tableName);

**Batches**

Batches are objects used to enroll operations in a batch and need to be completed.  For more information read [[Batch Operations]]

	region.BeginBatchGet();
	region.BeginBatchWrite();

## Table
An instance of `ITable` represents a table in a given region.  Table objects contain information about the table schema.  Consquently, to create a table requires a describe table operation.  It is recommened you avoid calling `LoadTable()` more than necassary and cache instances of `ITable`.  Many table methods require that a key be specified.  In each of these cases, there are a number of ways to pass the hash and range key values.  For more information read [[Item Keys]].

**Construction**

	region.LoadTable(tableName); // throws ResourceNotFoundException if no table
	region.TryLoadTable(tableName); // returns null if no table
	region.CreateTable(tableName, schema, provisionedThroughput?, indexProvisionedThroughputs?); // returns a table in creating status

**Properties**

	string Name { get; }
	TableSchema Schema { get; }
	IReadOnlyDictionary<string, IIndex> Indexes { get; }
	DateTime CreationDateTime { get; }
	long ItemCount { get; }
	long SizeInBytes { get; }
	CollectionStatus Status { get; }
	IProvisionedThroughputInfo ProvisionedThroughput { get; }

**Get**

	table.Get(<key>);
	table.BatchGet(keys);
	table.BatchGetJoin(items, keySelector, resultSelector);  // joins up already loaded items by doing a batch get

*Additional Get Options:*

Any of the above get operations can be combined with the following options.  A projection expression can be specified by prefixing the call with `.With(projection)`.  A consistent get can be done by prefixing with `.Consistent` or `.ConsistentIf(consistentRead)` allowing the consistency to be dynamic on a boolean expression.  Note that in a consistent batch get join, only the read is of the joined items is consistent.  The original items were read in an independent operation.  To illustrate here are several of the many possibilities:

	table.Consistent.BatchGet(keys);
	table.With(projection).ConsistentIf(consistentRead).Get(<key>);

**Put**

In DynamoDB, a put operation will add the item to the collection, replacing any existing item with the same key.

	table.Put(item, returnOldItem?);
	table.Put(batch, item);
	table.If(condition, values?).Put(item, returnOldItem?); // throws ConditionalCheckFailedException if the condition is false
	table.If(condition, values?).TryPut(item); // returns false if the condition is false

**Insert**

An insert is a put with a condition that there is not an existing item with the same key.

	table.Insert(item); // throws InsertFailedException if an item with the key already exists
	table.TryInsert(item); // returns false if an item with the key already exists

**Update**

	table.ForKey(<key>).Update(update, values?, returnValue?);
	table.ForKey(<key>).If(condition, values?).Update(update, values?, returnValue?);

**Delete**

	table.ForKey(<key>).Delete(returnOldItem?);
	table.ForKey(<key>).If(condition, values?).Delete(returnOldItem?); // throws ConditionalCheckFailedException if the condition is false
	table.ForKey(<key>).If(condition, values?).TryDelete(); // returns false if the condition is false
	table.Delete(batch, <key>);

**Query**

	table.Query(<key>).Reverse().LimitTo(limit?).ExclusiveStartKey(lastKey).AllKeys();
	table.Consistent.Query(<key>)...;
	// TODO rest of Query items

**Scan**

	// TODO Scan options

**Misc Operations**

	table.UpdateTable(provisionedThroughput?, indexProvisionedThroughputs?); // modify provisioned throughput
	table.Reload(); // reloads table schema and status
	table.WaitUntilNot(status, timeout?); // blocking wait for a table to leave a trainsient status
	table.GetKey(item); // given an item of the table, get the item key