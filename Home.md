## Instantiation / Dependency Injection

The Bulk Data Processor Class is available in the Loki.BulkDataProcessor namespace and can be instantiated by passing in the connection string into the constructor:

`var bulkProcessor = new BulkProcessor(connectionString);`

Alternatively, the Bulk Data Processor can take advantage of the inbuilt Asp.Net Core Dependancy Injection framework by adding the <b>Loki.BulkDataProcessor.DependancyInjection</b> namespace into the StartUp.cs file, and adding the following code in the ConfigureServices() method:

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

The Loki Bulk Data Processor has 2 methods available for saving data:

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

The Loki Bulk Data Processor can also process Asp.Net Core Data Tables, available in the **System.Data.DataTable** namespace.

As per saving IEnumerable collections, the column names of the Data Table must also match the column names of the Database table. Given the previous example of the Database table above (**TableA**), the column headers can be added using the code below:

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

