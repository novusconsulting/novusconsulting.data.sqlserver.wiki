## What is NovusConsulting.Data.SqlServer?

**NovusConsulting.Data.SqlServer** is a C# .NET Core class library. It is an implementation of the data layer
for the **NovusConsulting.Data** library utilizing Microsoft SQL Server. It contains the following types:

* **NovusConsulting.Data.SqlServer.Configurations**
  * NovusConsulting.Data.SqlServer.Configurations.ColumnConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlExtractionConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlFileConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlMappingRuleConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlProcessConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlProcessTransactionConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlProcessWorkflowConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.EtlTransformationConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.OperationConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.PrivilegeConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.ReportConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.RoleConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.SchemaConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.TableConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.UserConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.UserLogConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.UserRoleConfiguration
  * NovusConsulting.Data.SqlServer.Configurations.UserSessionConfiguration
* NovusConsulting.Data.SqlServer.ApplicationDbContext
* NovusConsulting.Data.SqlServer.DataLayer
* NovusConsulting.Data.SqlServer.Repository

## Where can I get NovusConsulting.Data.SqlServer?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Data.SqlServer/

## How do I use NovusConsulting.Data.SqlServer?
### Extending the base entity
```cs
using NovusConsulting.Data;

namespace Test.Api.Data.Entities
{
    public class Person : BaseEntity
    {
        public Person() { }
        public string Name { get; set; }
        public string Surname { get; set; }
    }
}
```
### Configuring the entities
```cs
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Test.Api.Data.Entities;

namespace Test.Api.Data.Configurations
{
    public class PersonConfiguration : IEntityTypeConfiguration<Person>
    {
        public void Configure(EntityTypeBuilder<Person> builder)
        {
            builder.HasKey(x => x.Id);
            builder.Property(x => x.Id).ValueGeneratedOnAdd();
            builder.ToTable("Person");
        }
    }
}
```
### Extending the application database context with your own implementation
```cs
using Microsoft.EntityFrameworkCore;
using Test.Api.Data.Configurations;
using Test.Api.Data.Entities;

namespace Test.Api.Data
{
    public class ApplicationDbContext : NovusConsulting.Data.SqlServer.ApplicationDbContext
    {
        public ApplicationDbContext(string connectionString) : base(connectionString) { }

        public DbSet<Person> Person { get; set; }

        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(_connectionString);
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
            modelBuilder.ApplyConfiguration(new PersonConfiguration());
        }
    }
}
```
### Extending the data layer with your own implementation
```cs
using Microsoft.EntityFrameworkCore;
using NovusConsulting.Data.Models;

namespace Test.Api.Data
{
    public class DataLayer : NovusConsulting.Data.SqlServer.DataLayer
    {
        public DataLayer(DbContext dbContext, ConfigurationModel configuration) : base(dbContext, configuration) { }
    }
}
```
### Defining the application settings in your ASP.NET Core application
```json
{
  "JwtKey": "test",
  "JwtIssuer": "http://localhost:5000/",
  "MasterConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=master;Server=localhost;MultipleActiveResultSets=true;",
  "EntityFrameworkConnectionString": "Server=localhost;Database=Test;Trusted_Connection=True;MultipleActiveResultSets=true;",
  "SqlConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=Test;Server=localhost;MultipleActiveResultSets=true;",
  "FilePath": "C:\\test\\files\\",
  "Olap": "http://localhost/olap/msmdpump.dll",
  "Processor": "http://localhost/processor/api/v1/process",
  "Localization": "/locales/__lng__.json",
  "UseProxy": "False",
  "ProxyUrl": "http://www.proxy.com",
  "GeneratePostLogs": "True",
  "GeneratePutLogs": "True",
  "GenerateDeleteLogs": "True",
  "GenerateGetLogs": "False",
  "AdministrationSchema": "Test",
  "UseMemoryCache": "True",
  "MemoryCacheDuration": "31557600",
  "FlexmonsterLicenceKey": "Test"
}
```
### Injecting the data layer in your ASP.NET Core application
```cs
using System;
using System.IO;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Test.Api
{
    public class Startup
    {
        private IConfiguration _configuration = null;
        private IHostingEnvironment _hostingEnvironment = null;

        public Startup(IConfiguration configuration, IHostingEnvironment hostingEnvironment)
        {
            _configuration = configuration;
            _hostingEnvironment = hostingEnvironment;
        }

        public IConfiguration Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            //Configuration model
            var configuration = new NovusConsulting.Data.Models.ConfigurationModel()
            {
                JwtKey = _configuration["JwtKey"],
                JwtIssuer = _configuration["JwtIssuer"],
                MasterConnectionString = _configuration["MasterConnectionString"],
                EntityFrameworkConnectionString = _configuration["EntityFrameworkConnectionString"],
                SqlConnectionString = _configuration["SqlConnectionString"],
                FilePath = Path.Combine(_hostingEnvironment.WebRootPath, "files") + @"\",
                Olap = _configuration["Olap"],
                Processor = _configuration["Processor"],
                Localization = _configuration["Localization"],
                UseProxy = Convert.ToBoolean(_configuration["UseProxy"]),
                ProxyUrl = _configuration["ProxyUrl"],
                GeneratePostLogs = Convert.ToBoolean(_configuration["GeneratePostLogs"]),
                GeneratePutLogs = Convert.ToBoolean(_configuration["GeneratePutLogs"]),
                GenerateDeleteLogs = Convert.ToBoolean(_configuration["GenerateDeleteLogs"]),
                GenerateGetLogs = Convert.ToBoolean(_configuration["GenerateGetLogs"]),
                AdministrationSchema = _configuration["AdministrationSchema"],
                UseMemoryCache = Convert.ToBoolean(_configuration["UseMemoryCache"]),
                MemoryCacheDuration = Convert.ToInt32(_configuration["MemoryCacheDuration"]),
                FlexmonsterLicenceKey = _configuration["FlexmonsterLicenceKey"]
            };
            //Data layer configuration
            services.AddScoped<NovusConsulting.Data.IDataLayer>(implementation => new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration));

            services.Configure<CookiePolicyOptions>(options =>
            {
                // This lambda determines whether user consent for non-essential cookies is needed for a given request.
                options.CheckConsentNeeded = context => true;
                options.MinimumSameSitePolicy = SameSiteMode.None;
            });


            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
            }

            app.UseStaticFiles();
            app.UseCookiePolicy();

            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```
### Seeding the data and applying the CRUD operations in your ASP.NET Core application
```cs
using System;
using System.Linq;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Test.Api.Data.Entities;

namespace Test.Api
{
    public class Program
    {
        public static void Main(string[] args)
        {
            //Seed => https://stackoverflow.com/questions/45885019/asp-net-core-2-get-instance-of-db-context?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
            var webHost = CreateWebHostBuilder(args).Build();
            var serviceScopeFactory = (IServiceScopeFactory)webHost.Services.GetService(typeof(IServiceScopeFactory));
            using (var scope = serviceScopeFactory.CreateScope())
            {
                try
                {
                    //Seed
                    var services = scope.ServiceProvider;
                    var dataLayer = services.GetRequiredService<NovusConsulting.Data.IDataLayer>();
                    dataLayer.Seed();
                    //CRUD
                    var person = new Person()
                    {
                        Id = 0,
                        CreatedDateTime = DateTime.Now,
                        UpdatedDateTime = DateTime.Now,
                        Name = "John",
                        Surname = "Nash"
                    };
                    dataLayer.Add(person);
                    dataLayer.SaveChanges();
                    person = dataLayer.GetRepository<Person>().GetById(person.Id);
                    person.Name = "Albert";
                    person.Surname = "Einstein";
                    dataLayer.Update(person);
                    dataLayer.SaveChanges();
                    foreach (var item in dataLayer.GetRepository<Person>().GetAll().ToList()) { dataLayer.Remove(item); }
                    dataLayer.SaveChanges();
                }
                catch (Exception exception)
                {
                    var message = string.Format("{0}: {1}", exception.Message, exception.StackTrace);
                    Console.WriteLine(message);
                }
            }
            webHost.Run();
        }

        public static IWebHostBuilder CreateWebHostBuilder(string[] args) => WebHost.CreateDefaultBuilder(args).UseStartup<Startup>();
    }
}
```