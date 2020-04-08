## Instantiation / Dependency Injection

The Bulk Data Processor must be setup using the Asp.Net Core Dependancy Injection framework by adding the <b>Loki.BulkDataProcessor.DependancyInjection</b> namespace into the StartUp.cs file, and adding the following code in the ConfigureServices() method:

```C#
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddLokiBulkDataProcessor(connectionString, Assembly.GetExecutingAssembly());
    }
```

The Bulk Processor can then be injected into the Constructor of your class as follows:

```C#
    private IBulkProcessor _bulkProcessor;

    public ClassA(IBulkProcessor bulkProcessor)
    {
        _bulkProcessor = bulkProcessor;
    }
```

## Usage

The Bulk Data Processor has 2 methods available for saving data:

* _bulkProcessor.SaveAsync(IEnumerable<YourModel>() models, string destinationTableName);
* _bulkProcessor.SaveAsync(DataTable dataTable, string destinationTableName);

### Saving an IEnumerable Collection

When passing an IEnumerable collection to the SaveAsync() method, the Bulk Data Processor will attempt to match the Property names on your model object with the column names on your Database Table. 

In order for the for the Bulk Data Processor to be able to do this, the property names must match the column names on the destination database table *exactly*. The **destinationTableName** parameter must also match the table name you are saving to.

For example, given this database table below:

<table>
	<thead>
		<tr>
			<td colspan="2">TableA</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>ColumnA</td>
			<td>int</td>
		</tr>
		<tr>
			<td>ColumnB</td>
			<td>nVarchar</td>
		</tr>
	</tbody>
</table>

A data model object would have to be created like the one below:

```C#
    public class ModelObject
    {
        public int ColumnA { get; set; }
        public string ColumnB { get; set; }
    }
```

The model object(s) can then be initialised as normal, added to an IEnumerable collection, and passed to the SaveAsync() method as per the following example:

```C#
    public async Task SaveModelsAsync()
    {
        var modelObject = new ModelObject
        {
            ColumnA = 1,
            ColumnB = "A string value"
        }

        var modelList = new List<ModelObject> { modelObject };

        await _bulkProcessor.SaveAsync(modelList, "TableA");
    }
```
### Saving a DataTable Object

The Bulk Data Processor can also process Asp.Net Core data tables, available in the **System.Data.DataTable** namespace.

As per saving IEnumerable collections, the column names of the data table must also match the column names of the Database table. Given the previous example of the Database table above (**TableA**), the column headers can be added using the code below:

```C#
    var dataTable = new DataTable();

    dataTable.Columns.Add(new DataColumn("ColumnA"));
    dataTable.Columns.Add(new DataColumn("ColumnB"));
```

DataRows can then be added to the Data Table:

```C#
    var dataRow = dataTable.NewRow();

    dataRow["ColummA"] = 1;
    dataRow["ColumnB"] = "A string value";

    dataTable.Rows.Add(dataRow);
```

The Data Table can then be saved as per the example below:

```C#
    await _bulkProcessor.SaveAsync(dataTable, "TableA");
```

## Optional Settings

There are two optional properties that can be set on the BulkProcessor class:

* **TimeOut (Default 30)** - Number Of Seconds for the operation to complete before timing out;
* **BatchSize (Default 5000)** - Number of rows in each batch sent to the server.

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

And the following preexisting DTO object in the solution:

```C#
    public class PostDto
    {
        public string PostContent { get; set; }
        public string PostTitle { get; set; }
        public string SomeBlogId { get; set; }
    }
```

The DTO can be mapped by creating a new mapping class that inherits from the **ModelMapping** class under the **Loki.BulkDataProcessor.Mappings** namespace:

```C#
    public PostDtoMapping()
    {
        Map(x => x.PostTitle).ToDestinationColumn("Title");
        Map(x => x.PostContent).ToDestinationColumn("Content");
        Map(x => x.SomeBlogId).ToDestinationColumn("BlogId");
    }
```

Alternatively, if processing this data structure in the form of a Data Table, the following mapping class should be created which inherits from DataTableMapping, which is also located under the **Loki.BulkDataProcessor.Mappings** namespace:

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

The mapping above will be used for any data table created in memory which has a table name of "PostDataTable". Here is a code example of how this data table would be created:

```C#
    var dataTable = new DataTable { TableName = "PostDataTable" };
    dataTable.Columns.Add(new DataColumn("PostTitle"));
    dataTable.Columns.Add(new DataColumn("PostContent"));
    dataTable.Columns.Add(new DataColumn("SomeBlogId"));

    var dataRow = dataTable.NewRow();
    dataRow["PostTitle"] = "A title";
    dataRow["PostContent"] = "Some content";
    dataRow["SomeBlogId"] = 1;
    dataTable.Rows.Add(dataRow);
```

In order for the mappings to be picked up, the Startup class needs to be updated to include the Assembly that the mapping classes are located in. Here is an example of doing this, using the **GetAssembly()** method and passing in the type of the PostDtoMapping, which will load the assembly to which the mapping belongs:

```C#
    services.AddLokiBulkDataProcessor(connectionString, Assembly.GetAssembly(typeof(PostDtoMapping)));
```

The assembly method is an optional parameter - if not using any mappings there is no need to update the **AddLokiBulkDataProcessor()** method in the Startup class.

See https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly?view=netcore-3.1 for further Assembly class methods.

**Note:** _Using a mapping is an all or nothing approach - you cannot mix and match this approach with the other approach of letting the Bulk Data Processor map the properties for you. For example, if you were to only map the **PostTitle** property / column, then the Bulk Data Processor would only attempt to insert this properties / column data into the database, with all other property / columns copied as null values._
