## Instantiation / Dependency Injection

The Bulk Data Processor must be setup using the Asp.Net Core Dependancy Injection framework by adding the <b>Loki.BulkDataProcessor.DependancyInjection</b> namespace into the StartUp.cs file, and adding the following code in the ConfigureServices() method:

`services.AddLokiBulkDataProcessor(connectionString);`

The Bulk Processor can then be injected into the Constructor of your class as follows:

`private IBulkProcessor _bulkProcessor;`

`public ClassA(IBulkProcessor bulkProcessor)`
<br />
`{`
    <br />
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`_bulkProcessor = bulkProcessor;`
    <br />
`}`

## Usage

The Bulk Data Processor has 2 methods available for saving data:

* `_bulkProcessor.SaveAsync(IEnumerable<YourModel>() models, string destinationTableName);`
* `_bulkProcessor.SaveAsync(DataTable dataTable, string destinationTableName);`

### Saving an IEnumerable Collection

Column mappings are not yet available, so if you are passing an IEnumerable collection to the SaveAsync() method, the Property names on your model object must match the column names on your Database Table. The **destinationTableName** parameter must also match the table name you are saving to.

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
			<td>ColumnA</td>
			<td>nVarchar</td>
		</tr>
	</tbody>
</table>

A data model object would have to be created like the one below:

`public class ModelObject`<br />
`{`<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public int ColumnA { get; set; }`<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public string ColumnB { get; set; }`<br/>
`}` 

The model objects can then be initialised as normal, added to an IEnumerable collection, and passed to the SaveAsync() method as per the following example:

`public async Task SaveModelsAsync()`<br />
`{`<br />
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await _bulkProcessor.SaveAsync(models, "TableA");`<br />
`}`<br />

### Saving a DataTable Object

The Bulk Data Processor can also process Asp.Net Core data tables, available in the **System.Data.DataTable** namespace.

As per saving IEnumerable collections, the column names of the data table must also match the column names of the Database table. Given the previous example of the Database table above (**TableA**), the column headers can be added using the code below:

`var dataTable = new DataTable();`<br />
`dataTable.Columns.Add(new DataColumn("ColumnA"));`<br />
`dataTable.Columns.Add(new DataColumn("ColumnB"));`

DataRows can then be added to the Data Table:

`var dataRow = dataTable.NewRow();`<br />
`dataRow["ColummA"] = 1;`<br />
`dataRow["ColumnB"] = "A string value";`<br />
`dataTable.Rows.Add(dataRow);`

The Data Table can then be saved as per the example below:

`public async Task SaveModelsAsync()`<br />
`{`<br />
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`await _bulkProcessor.SaveAsync(dataTable, "TableA");`<br />
`}`<br />

## Optional Settings

There are two optional properties that can be set on the BulkProcessor class:

* **TimeOut (Default 30)** - Number Of Seconds for the operation to complete before timing out;
* **BatchSize (Default 5000)** - Number of rows in each batch sent to the server.

## Mapping Support (Version 3+)

The Bulk Data Processor now supports mapping for both model objects and data tables, enabling the use of model objects / data tables, in which the properties / columns do not match the column names of the destination database table.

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

`public class PostDto`<br />
`{`<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public string PostContent { get; set; }`<br/>
	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public string PostTitle { get; set; }`<br/>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`public string SomeBlogId { get; set; }`<br/>
`}` 

The DTO can be mapped by creating a new mapping class that inherits from the **ModelMapping** class under the **Loki.BulkDataProcessor.Mappings** namespace:


`public PostDtoMapping()`<br />
`{` <br />
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Map(x => x.PostTitle).ToDestinationColumn("Title");` <br />
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Map(x => x.PostContent).ToDestinationColumn("Content");`<br />
            &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Map(x => x.SomeBlogId).ToDestinationColumn("BlogId");`<br />
        `}`

Alternatively, if processing this data structure in the form of a Data Table, the following mapping class should be created which inherits from DataTableMapping, which is also located under the **Loki.BulkDataProcessor.Mappings** namespace:

`public class PostDataTableMapping : DataTableMapping` <br />
    `{` <br />
        `public override string SourceTableName => "PostDataTable";`

        `public PostDataTableMapping()` <br />
        `{`<br />
            `Map("PostTitle").ToDestinationColumn("Title");`<br />
            `Map("PostContent").ToDestinationColumn("Content");`<br />
            `Map("SomeBlogId").ToDestinationColumn("BlogId");`<br />
        `}`<br />
    `}`

In order for the mappings to be picked up, the Startup file needs to be updated to include the Assembly that the mapping classes are located. Here is an example of doing this, using the **GetAssembly()** method and passing in the type of the PostDtoMapping, which will load the assembly to which the mapping belongs:

`services.AddLokiBulkDataProcessor(` <br />
 &nbsp;&nbsp;&nbsp;&nbsp;`connectionString,` <br />
&nbsp;&nbsp;&nbsp;&nbsp;`Assembly.GetAssembly(typeof(PostDtoMapping)));`

See https://docs.microsoft.com/en-us/dotnet/api/system.reflection.assembly?view=netcore-3.1 for further Assembly class methods.

