# Using the Design Surface 
<img align="right" src="images/Solution2.jpg">
Let's add a design surface to our new project.

- Right-click the project root and select _Add/New Item..._ from the dropdown menu.
- Find the _Data_ folder under _Visual C# Items_ in the tree to the left and select _EFDesigner_ from the list.
- Name the file to your liking. The name of the file will become the default name of the generated DbContext, though you can change that later. For our example we'll call it _MyModel_.
- Click _Add_.

<img src="images/AddNewItem.jpg">

Three files will be added to your project: MyModel.efmodel, MyModel.efmodel.diagram and MyModel.tt

- The .efmodel file holds the details of your design
- The .efmodel.diagram file holds the details of the visual representation of your design, defining what you see on the screen
- The .tt file is a T4 template, the entry point into code generation. Other T4 templates were installed, but those are in a common location where your Visual Studio extensions reside

Should you decide to rename these files later, **it's important that the file names stay in sync**. In fact, if you do rename them, you'll need to make a manual edit to the .tt to let it know the name of the .efmodel file, since it needs to find that when you want to generate code. That's in line 17 of the .tt file, but we'll talk more about that later.

<img align="right" src="images/Toolbox.jpg">

Open the .efmodel file and -- so exciting! -- you're presented with a blank screen. No worries -- this is where you'll model your classes. In your toolbox, you'll see various items that can be added to model.

| Tool                       | Description                                          |
| :------------------------- | :--------------------------------------------------- |
| Entity                     | A persistent class |
| Unidirectional Association | A navigation property that only goes one way. The starting class will have a property of the type of the ending class (or a collection of them, depending on cardinality), but not the other way around. |
| Bidirectional Association  | A navigation property that will create properties in classes on both ends. |
| Inheritance                | Standard .NET inheritance (and its associated constraints). Start the line at the derived class and point to bhe base class |
| Comment                    | Add a comment box anywhere on the model |
| Comment Link               | Link an existing comment to an Entity or Enum. Not required since comments can be free-floating, but nice to have if the comment refers to something specific on the diagram. |
| Enum                       | An enumeration |

## Design Surface Properties

A peek at the Property page when you have the design surface selected (the background, rather than anything on it), shows the properties pertinent to the model itself and the DbContext class you'll generate. These are as follows:

<table>
<tr><td><b>Property</b></td><td><b>Description</b></td></tr>
<tr><td colspan="2"><b>Code Generation</b></td></tr>
<tr><td>Chop Method Chains</td><td><i>Boolean</i>. If true, will chop (and align on dot) long method chains in the generated code</td></tr>
<tr><td>DbContext Output Directory</td><td><i>String</i>. The project directory for generated DbContext-related files</td></tr>
<tr><td>Default Collection Class</td><td><i>String</i>. The type of container generated for associations (if not overridden). Must implement ICollection&lt;T&gt;.</td></tr>
<tr><td>Default Identity Type</td><td><i>String</i>. Default type for ID properties in new classes. Valid values are 'Int16', 'Int32', 'Int64', 'Byte' and 'Guid'</td></tr>
<tr><td>Entity Framework Version</td><td><i>String</i>. Version of Entity Framework for generated code. Values are currently 'EF6' and 'EFCore'</td></tr>
<tr><td>Entity Output Directory</td><td><i>String</i>. The project directory for generated Entity files</td></tr>
<tr><td>Enum Output Directory</td><td><i>String</i>. The project directory for generated enumeration files</td></tr>
<tr><td>File Name Marker</td><td><i>String</i>. The text appended to the entity name for generated files. E.g., if set to "generated" (the default), files will be named "MyClass.generated.cs", "MyDbContext.generated.cs", etc.</td></tr>
<tr><td>Inheritance Strategy</td><td><i>String</i>. How tables will be created/used to handle inheritance. Values are "TablePerConcreteType", "TablePerHierarchy" and "TablePerType". See <a href="https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/implementing-inheritance-with-the-entity-framework-in-an-asp-net-mvc-application">Implementing Inheritance with the Entity Framework 6 in an ASP.NET MVC 5 Application </a> and <a href="https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/inheritance">Inheritance - EF Core with ASP.NET Core MVC tutorial</a></td></tr>
<tr><td>Lazy Loading Enabled</td><td><i>Boolean</i>. If true, entity container will allow lazy loading. See <a href="https://msdn.microsoft.com/en-us/library/system.data.entity.infrastructure.dbcontextconfiguration.lazyloadingenabled(v=vs.113).aspx">DbContextConfiguration.LazyLoadingEnabled Property</a></td></tr>
<tr><td>Namespace</td><td><i>String</i>. Default namespace for all generated classes. Can be overridden on a class-by-class basis.</td></tr>
<tr><td>Proxy Generation Enabled</td><td><i>Boolean</i>. If true, context will generate proxies for POCO entities. See <a href="https://msdn.microsoft.com/en-us/library/system.data.entity.infrastructure.dbcontextconfiguration.proxycreationenabled(v=vs.113).aspx">DbContextConfiguration.ProxyCreationEnabled Property</a>.</td></tr>
<tr><td colspan="2"><b>Database</b></td></tr>
<tr><td>Automatic Migrations Enabled</td><td><i>Boolean</i>. If true, code will allow automatic database migrations to be run when changes are detected. See <a href="https://msdn.microsoft.com/en-us/library/system.data.entity.migrations.dbmigrationsconfiguration.automaticmigrationsenabled(v=vs.113).aspx">DbMigrationsConfiguration.AutomaticMigrationsEnabled Property</a>.</td></tr>
<tr><td>Concurrency Default</td><td><i>String</i>. Default concurrency handling strategy. Values are 'Optimistic' and 'None'. See <a href="https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/handling-concurrency-with-the-entity-framework-in-an-asp-net-mvc-application">Handling Concurrency with the Entity Framework 6 in an ASP.NET MVC 5 Application</a>.</td></tr>
<tr><td>Connection String</td><td><i>String</i>. Connection string to use as the default connection string for the DbContext. Mutually exclusive with <b>Connection String Name</b></td></tr>
<tr><td>Connection String Name</td><td><i>String</i>. Name of connection string in host application config file to use as the default connection string for the DbContext. Mutually exclusive with <b>Connection String</b></td></tr>
<tr><td>Database Initializer Type</td><td><i>String</i>. Initialization strategy to synchronize the underlying database when the DbContext doesn't match the database. Values are 'CreateDatabaseIfNotExists', 'DropCreateDatabaseAlways', 'DropCreateDatabaseModelChanges', 'MigrateDatabaseToLatestVersion', and 'None'. For a primer on migration strategies, see Julie Lerman's excellent MSDN Magazine article <a href="https://msdn.microsoft.com/en-us/magazine/dn818489.aspx">Data Points : A Code First Migrations Mystery: Solved</a></td></tr>
<tr><td>Database Schema</td><td><i>String</i>. The schema name for your database tables</td></tr>
<tr><td colspan="2"><b>Entity Context</b></td></tr>
<tr><td>Entity Container Access</td><td><i>String</i>. Code visibility for entity container. Values are 'Internal' and 'Public'.</td></tr>
<tr><td>Entity Container Name</td><td><i>String</i>. Name of generated DbContext-derived class</td></tr>
<tr><td colspan="2"><b>Misc</b></td></tr>
<tr><td>Database Type</td><td><i>String</i>. Value of ProviderManifestToken attribute, for optimization of runtime database type is known and unchanging. Values are 'None', 'SqlServer' (2008) and 'SqlServer2012'. For more information see <a href="https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/ef/provider-manifest-specification">DbProviderInfo.ProviderManifestToken Property</a>.</td></tr>
<tr><td>Show Cascade Deletes</td><td><i>Boolean</i>. If true, will display associations that cascade delete as dashed red lines, otherwise all associations will display as solid black lines.</td></tr>
<tr><td>Transform On Save</td><td><i>Boolean</i>. If true, will run Visual Studio's Transform All Templates command when the model is saved</td></tr>
<tr><td>Warn On Missing Documentation</td><td><i>Boolean</i>. If true, will generate warnings when summary documentation is missing for classes, properties and association ends.</td></tr>
</table>

### Next Step ###
[Adding persistent entities](Entities)


