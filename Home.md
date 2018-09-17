## What is NovusConsulting.Data.SqlServer?

**NovusConsulting.Data.SqlServer** is a C# .NET Core class library. It is an implementation of the
**NovusConsulting.Data** library for the Microsoft SQL Server Provider. It contains the following types:

* ColumnConfiguration
* EtlExtractionConfiguration
* EtlFileConfiguration
* EtlMappingRuleConfiguration
* EtlProcessConfiguration
* EtlProcessTransactionConfiguration
* EtlProcessWorkflowConfiguration
* EtlTransformationConfiguration
* OperationConfiguration
* PrivilegeConfiguration
* ReportConfiguration
* RoleConfiguration
* SchemaConfiguration
* TableConfiguration
* UserConfiguration
* UserLogConfiguration
* UserRoleConfiguration
* UserSessionConfiguration
* ApplicationDbContext
* DataLayer
* Repository

## Where can I get NovusConsulting.Data.SqlServer?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Data.SqlServer/

## How do I use NovusConsulting.Data.SqlServer?
### Extending the application database context with your own implementation
```cs
    public class ApplicationDbContext : NovusConsulting.Data.SqlServer.V1.ApplicationDbContext
    {
        public ApplicationDbContext(string connectionString) : base(connectionString)
        {
            _connectionString = connectionString;
        }
        public DbSet<Contact> Contact { get; set; }
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(_connectionString);
        }
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.ApplyConfiguration(new ContactConfiguration());
            base.OnModelCreating(modelBuilder);
        }
    }
```
### Extending the data layer with your own implementation
```cs
    public class DataLayer : NovusConsulting.Data.SqlServer.V1.DataLayer
    {
        public DataLayer(DbContext dbContext, ConfigurationModel configuration) : base(dbContext, configuration) { }
    }
```
### Injecting the data layer in your implementation
```cs
            var configuration = new ConfigurationModel()
            {
                JwtKey = "",
                JwtIssuer = "",
                MasterConnectionString = "",
                EntityFrameworkConnectionString = "",
                SqlConnectionString = "",
                FilePath = "",
                Olap = "",
                Processor = "",
                Localization = "",
                UseProxy = false,
                ProxyUrl = "",
                GeneratePostLogs = false,
                GeneratePutLogs = false,
                GenerateDeleteLogs = false,
                GenerateGetLogs = false,
                AdministrationSchema = ""
            };
            services.AddScoped<IDataLayer>(implementation => new Contacts.Api.V1.Data.DataLayer(new Contacts.Api.V1.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration));
```