##📦 Instantiation / Dependency Injection

The Bulk Data Processor must be configured via the **ASP.NET Core Dependency Injection** framework. 

```C#
  public void ConfigureServices(IServiceCollection services)
  {
      services.AddLokiBulkDataProcessor(connectionString);
  }
```

Inject the processor into your class constructor:

```C#
  private IBulkProcessor _bulkProcessor;

  public ClassA(IBulkProcessor bulkProcessor)
  {
      _bulkProcessor = bulkProcessor;
  }
```

⚙️ ###Usage

🔁 Saving from an IEnumerable<T>

```C# 
  await _bulkProcessor.SaveAsync(IEnumerable<YourModel> modelCollection, string destinationTableName);
```

Ensure your model properties match the database columns exactly.

And:

```C#
  public class ModelObject
  {
    public int ColumnA { get; set; }
    public string ColumnB { get; set; }
  }
```

```c#
    var model = new ModelObject { ColumnA = 1, ColumnB = "Value" };
    await _bulkProcessor.SaveAsync(new[] { model }, "TableA");
```

📊 ###Saving from a DataTable

```c#
    var table = new DataTable();
    table.Columns.Add("ColumnA");
    table.Columns.Add("ColumnB");

    var row = table.NewRow();
    row["ColumnA"] = 1;
    row["ColumnB"] = "Value";
    table.Rows.Add(row);

    await _bulkProcessor.SaveAsync(table, "TableA");
```

## Optional Settings

There are two optional properties that can be set on the BulkProcessor class:

* **Timeout (Default 30)** - Number Of Seconds for the operation to complete before timing out;
* **BatchSize (Default 5000)** - Number of rows in each batch sent to the server.

Example usage:

```C#
  _bulkProcessor.Timeout = 50;
  _bulkProcessor.BatchSize = 10000;
```

## Mapping Support (Version 3+)

The Bulk Data Processor now supports mapping for both model objects and data tables, in which the properties / columns do not match the column names of the destination database table.

As an example, lets say we had the following table in the database:

<table>
	<thead>
		<tr>
			<td colspan="2">Posts</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Id</td>
			<td>int</td>
		</tr>
		<tr>
			<td>Title</td>
			<td>nVarchar</td>
		</tr>
                 <tr>
			<td>Content</td>
			<td>nVarchar</td>
		</tr>
                 <tr>
			<td>BlogId</td>
			<td>int</td>
		</tr>
	</tbody>
</table>

And the following pre-existing DTO object in the solution:

```C#
  public class PostDto
  {
      public string PostTitle { get; set; }
      public string PostContent { get; set; }
      public string SomeBlogId { get; set; }
  }
```

The DTO can be mapped by creating a new mapping class that inherits from the **ModelMapping** base class, which is located under the **Loki.BulkDataProcessor.Mappings** namespace:

```C#
  public class PostDtoMapping : ModelMapping<PostDto>
  {
      public PostDtoMapping()
      {
          Map(post => post.PostTitle).ToDestinationColumn("Title");
          Map(post => post.PostContent).ToDestinationColumn("Content");
          Map(post => post.SomeBlogId).ToDestinationColumn("BlogId");
      }
  }
```

Alternatively, if processing this data structure in the form of a Data Table, the following mapping class should be created which inherits from the base DataTableMapping class, which is also located under the **Loki.BulkDataProcessor.Mappings** namespace:

```C#
  public class PostDataTableMapping : DataTableMapping
  {
     public override string SourceTableName => "PostDataTable";

     public PostDataTableMapping()
     {
        Map("PostTitle").ToDestinationColumn("Title");
        Map("PostContent").ToDestinationColumn("Content");
        Map("SomeBlogId").ToDestinationColumn("BlogId");
     }
  }
```

Note that we are overridding the *SourceTableName* property - this property will be used to map any data table held in memory which has a table name of "PostDataTable". Here is a code example of how this data table could be created:

```C#
  var dataTable = new DataTable 
  { 
     TableName = "PostDataTable" 
  };

  dataTable.Columns.Add(new DataColumn("PostTitle"));
  dataTable.Columns.Add(new DataColumn("PostContent"));
  dataTable.Columns.Add(new DataColumn("SomeBlogId"));

  var dataRow = dataTable.NewRow();

  dataRow["PostTitle"] = "A title";
  dataRow["PostContent"] = "Some content";
  dataRow["SomeBlogId"] = 1;

  dataTable.Rows.Add(dataRow);
```

In order for the mappings to be picked up, the Startup.cs file needs to be updated to include the Assembly that the mapping classes are located in. Here is an example of doing this, using the **GetAssembly()** method and passing in the type of the PostDtoMapping, which will load the assembly to which the mapping belongs:

```C#
  public void ConfigureServices(IServiceCollection services)
  {
      services.AddLokiBulkDataProcessor(connectionString, Assembly.GetAssembly(typeof(PostDtoMapping)));
  }
```

The assembly method is an optional parameter - if not using any mappings there is no need to update the **AddLokiBulkDataProcessor()** method in the Startup class.

See https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly?view=netcore-3.1 for further information on how to use the Assembly class.

**Note:** _Using a mapping is an all or nothing approach - you cannot mix and match this approach with the other approach of letting the Bulk Data Processor map the properties for you. For example, if you were to only map **PostTitle** data, then the Bulk Data Processor would only attempt to insert the PostTitle data into the database, with all other properties / columns copied as null values._

## Working With Transactions (Version 3.5.1+)

By default, the Bulk Data Processor uses an internal transaction to manage commits to the database. From version 3.5.1+, an external transaction can be passed in via the Transaction property, allowing for greater control in regards to committing or rolling back transactions to the database.

**Please note that this approach requires you to dispose of both the transaction you pass in and the SqlConnection that created it.**

Here is an example of how to pass an external transaction to the Bulk Data Processor:

```C#
  public async task SaveAsync()
  {
     // Create a new SQL Connection. Note the use of the using statement to dispose of the connection once we are done
     using var sqlConnection = new SqlConnection("Your connection string");

     // Open the connection - is required before a transaction can be started. 
     sqlConnection.Open();

     // Begin the transaction. Again, we make use of the using statement.
     using var transaction = sqlConnection.BeginTransaction();
 
     // pass the transaction to the Bulk Data Processor.
     _bulkProcessor.Transaction = transaction;
     
     // Save the data
     await _bulkProcessor.SaveAsync(yourModels, "Posts");

     // Commit the transaction. The database will not be updated without this commit.
     transaction.Commit();  
  }
```

## New Features in Version 5.5+

<b>Saving from an IDataReader</b>

```C# 
    using var sqlConnection = new SqlConnection("Your connection string");
    sqlConnection.Open();

    using var cmd = new SqlCommand("SELECT * FROM TableA", sqlConnection);
    using var reader = cmd.ExecuteReader();

    await _bulkProcessor.SaveAsync(reader, "TableA");
````


If you have found this project helpful, please consider making a donation at the link below:

https://www.paypal.com/paypalme2/StephenRebner?locale.x=en_GB