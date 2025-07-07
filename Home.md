## 📦Instantiation / Dependency Injection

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

### ⚙️ Usage

#### 🔁 Saving from an IEnumerable<T>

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

#### 📊 Saving from a DataTable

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

## ⏱️ Optional Settings

```c# 
  _bulkProcessor.Timeout = 60;      // default: 30 seconds
  _bulkProcessor.BatchSize = 10000; // default: 5000 rows
```

There are two optional properties that can be set on the BulkProcessor class:

* **Timeout (Default 30)** - Number Of Seconds for the operation to complete before timing out;
* **BatchSize (Default 5000)** - Number of rows in each batch sent to the server.

Example usage:

```C#
  _bulkProcessor.Timeout = 50;
  _bulkProcessor.BatchSize = 10000;
```

## 🧭 Mapping Support (Version 3+)

Use mapping when model or DataTable property names differ from the database schema.

#### ✅ Model Mapping

```c#
  public class PostDto
  {
      public string PostTitle { get; set; }
      public string PostContent { get; set; }
      public string SomeBlogId { get; set; }
  }

  public class PostDtoMapping : ModelMapping<PostDto>
  {
      public PostDtoMapping()
      {
          Map(p => p.PostTitle).ToDestinationColumn("Title");
          Map(p => p.PostContent).ToDestinationColumn("Content");
          Map(p => p.SomeBlogId).ToDestinationColumn("BlogId");
      }
  }
```

#### 🧾 Datatable Mapping 

```c#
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

## 🧾 Data Mapping for DataTable, IDataReader, and JSON Stream (v5.5+)

As of version 5.5, DataTableMapping has been renamed to DataMapping to reflect its extended support for IDataReader and streamed JSON sources.

Here's an example of a mapping class that can be used across all three data formats

```c#
  public class PostDataTableMapping : DataMapping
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

### 🧩 Registering Mappings

```c#
  services.AddLokiBulkDataProcessor(connectionString, Assembly.GetAssembly(typeof(PostDtoMapping)));
```


## 🔄 Transaction Support (v3.5.1+)

Gain full control over commit/rollback operations:

```c#
  using var connection = new SqlConnection(connectionString);
  connection.Open();

  using var transaction = connection.BeginTransaction();
  _bulkProcessor.Transaction = transaction;

  await _bulkProcessor.SaveAsync(models, "Posts");

  transaction.Commit();

```

## 🚀 New Features in Version 5.5+

### 📤 Saving from IDataReader

```c#
  using var reader = command.ExecuteReader();
  await _bulkProcessor.SaveAsync(reader, "TargetTable");
```

### 🧬 Saving from JSON Stream

```c#
   using var jsonStream = File.OpenRead("users.json");
   await _bulkProcessor.SaveAsync(jsonStream);
```

### 🧱 JSON Format

```json
{
  "tableName": "Users",
  "columns": [
    { "name": "UserId", "type": "int" },
    { "name": "FirstName", "type": "string" },
    { "name": "LastName", "type": "string" },
    { "name": "Email", "type": "string" },
    { "name": "DateOfBirth", "type": "datetime" },
    { "name": "IsActive", "type": "bool" },
    { "name": "LastLogin", "type": "datetime" }
  ],
  "data": [
    {
      "UserId": 1,
      "FirstName": "Alice",
      "LastName": "Johnson",
      "Email": "alice@example.com",
      "DateOfBirth": "1990-05-12T00:00:00",
      "IsActive": true,
      "LastLogin": "2025-07-01T14:30:00"
    }
  ]
}

```

Ensure data keys match columns and database schema exactly.

### 📚 Supported Column Types

| Category         | Types                                                  |
|------------------|--------------------------------------------------------|
| Integer          | `int`, `int32`, `long`, `int64`, `short`, `int16`, `byte` |
| Floating Point   | `decimal`, `double`, `float`, `single`                |
| Other            | `bool`, `boolean`, `datetime`, `date`, `guid`, `char`, `string` |

## 📓 Structured Logging Support (v5.5+)

Enable internal diagnostics using:

### 🧱 Custom ILoggerFactory

``` c#
  var loggerFactory = LoggerFactory.Create(builder =>
  { 
      builder.AddConsole();
      builder.SetMinimumLevel(LogLevel.Information);
  });

  services.AddLokiBulkDataProcessor(connectionString, null, loggerFactory: loggerFactory);

```

### 🪛 Configuration Delegate

``` c#
  services.AddLokiBulkDataProcessor(connectionString, null, configureLogging: options =>
  {
      options.EnableConsoleLogging = true;
      options.MinimumLogLevel = LogLevel.Information;
  });

```

## 💖 Support the Project

If this library has helped you, please consider supporting it:

👉 <a href="https://www.paypal.com/paypalme2/StephenRebner?locale.x=en_GB">Donate via PayPal</a>