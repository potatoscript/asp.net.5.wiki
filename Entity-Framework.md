### home
1. Install plugins with Nuget 
   - for using SqlServer
     - Microsoft.EntityFrameworkCore.SqlServer
     - Microsoft.EntityFrameworkCore.Design
   - for using postgreSQL
     - Microsoft.EntityFrameworkCore.Tools
     - Microsoft.VisualStudio.Web.CodeGeneration.Design
     - Npgsql.EntityFrameworkCore.PostgreSQL
     
2. Three steps to add EntityFramework into project
   - ① Create the entity model
     * [Create Model Class](#Create-Model-Class) 
   - ② Create data context
     * [DbContext](#DbContext) 
     * [ContextFactory](#ContextFactory) -> no more necessary for .net 5 and above
   - ③ Register the data context with dependency injection
     * [Dependency Injection](#Dependency-Injection) 

3. Two Stepss to create database with terminal windows
   - ① >`dotnet ef migration add Initial`
   - ② >`dotnet ef database update`
   - if you got error you got to install dotnet-ef  first `>dotnet tool install --global dotnet-ef`

4. EntityFramework Command
   - [Add and Remove Data](#Add-Remove-Data) 
   - [Update Data](#Update-Data) 
   - [Where Data](#Where-Data) 
   - [Turn on console login](#Console-Login) 

### Create-Model-Class
```c#
class Dish
{
    public int Id { get; set; }

    [MaxLength(100)]
    public string Title { get; set; } = string.Empty;

    [MaxLength(1000)]
    public string? Notes { get; set; }
    public int? Stars { get; set; }

    // n side of the relation
    // every dish has n ingredients
    public List<DishIngredient> Ingredients { get; set; } = new(); 
    
}
```
```c#
class DishIngredient
{
    public int Id { get; set; }

    [MaxLength(100)]
    public string Description { get; set; } = string.Empty;

    [MaxLength(50)]
    public string UnitOfMeasure { get; set; } = string.Empty;

    [Column(TypeName = "decimal(5, 2)")]
    public decimal Amount { get; set; }

    public Dish? Dish { get; set; } // refer to the Dish Model instances
    public int DishId { get; set; } // this will refer to the Dish Model Id -> will be the foreign key
}
```
[home](#home)

### DbContext
- extend the class to the base class of `DbContext`
```c#
class CookbookContext : DbContext
{
    public CookbookContext(DbContextOptions<CookbookContext> context)
        : base(context)
    { }
   
    public DbSet<Dish> Dishes{ get; set; }
    public DbSet<DishIngredient> Ingredients { get; set; }
    /****
     These two properties will make our tables available in entity framework and 
     they will make sure that the proper tables are created in the database.
    ****/
}
```

[home](#home)

### ContextFactory
```c#
class CookbookContextFactory : IDesignTimeDbContextFactory<CookbookContext>
{
    public CookbookContext CreateDbContext(string[] args)
    {
        // to read appsettings.json add dotnet add package Microsoft.Extensions.Configuration.Json
        // Not necessary in ASP.NET
        var configuration = new ConfigurationBuilder().AddJsonFile("appsettings.json").Build();

        var optionsBuilder = new DbContextOptionsBuilder<CookbookContext>();
        optionsBuilder.UseSqlServer(configuration["ConnectionStrings:DefaultConnection"]);

        return new CookbookContext(optionsBuilder.Options);
    } 
}
```
[home](#home)

### Dependency-Injection
- add the database context to dependence injection in `Startup.cs`
  - After .net 6 there will be no more `Startup.cs` it is combined with `Program.cs`
```c#
  // for setting in Startup.cs
  public void CongfigureServices(IServiceCollection services)
  {
      services.AddDbContext<CookbookContext>(options => options.UseSqlServer(
           Configuration["ConnectionStrings : DefaultConnection"]));
      
      services.AddControllers();
  }
```
- .Net 6 Simplifies a lot of a tasks and introduces WebApplicationBuilder <br>
  which in turn gives you access to the new Configuration builder and Service Collection
```c#
  // for setting in Program.cs
  var builder = WebApplication.CreateBuilder(args);

  string connString = builder.Configuration.GetConnectionString("DefaultConnection");

  // Add services to the container.
  builder.Services.AddDbContext<CookbookContext>(options =>
  {
       // for SqlServer
       options.UseSqlServer(connString);
       // for Posgresql
       options.UseNpgsql(ConnectionString);
  });
  
  builder.Services.AddControllers();
```
- The last step is to set the `ConnectionStrings` to our settings file `appsettings.json`
```json
{
   # for MSSql
   "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\MSSWQLLocalDB;Database=OdataOrders;Trusted_Connection=True"
   },

   # for Postgresql 
   "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;Database=potato;UserId=potato;Password=potato"
   }
}
```



[home](#home)

### Add Remove Data
```c#
var factory = new CookbookContextFactory();
using var context = factory.CreateDbContext(args);

Console.WriteLine("Add Porridge for breakfast");
var porridge = new Dish { Title = "Breakfast Porridge", Notes = "This is sooooo good", Stars = 4 };

context.Dishes.Add(porridge);
await context.SaveChangesAsync();
Console.WriteLine($"Added Porridge (id = {porridge.Id}) sucessfully");

Console.WriteLine("Removing Porridge from database");
context.Dishes.Remove(porridge);

```

### Update Data
```c#
  porridge.Stars = 5;
  await context.SaveChangesAsync();
  Console.WriteLine("Changed stars to 5");
```

[home](#home)

### Where Data
```c#
 Console.WriteLine("Chenking for the Stars of 5");
 var dishes = await context.Dishes
    .Where(d => d.Title.Contains("Porridge"))
    .ToListAsync();
 Console.WriteLine($"Porridge total {dishes.Count} ");
 if (dishes.Count != 1) Console.Error.WriteLine("Something not right");
 Console.WriteLine($"Porridge has {dishes[0].Stars} stars" );
```

[home](#home)

### Console Login
- Add `Microsoft.Extensions.Loggin.Console` to print generated SQL statements <br>
   `dotnet add package Microsoft.Extensions.Logging.Console`
- After installed the package you need to turn on the console login in your factory class
```c#
    var optionsBuilder = new DbContextOptionsBuilder<CookbookContext>();
        optionsBuilder
            .UseLoggerFactory(LoggerFactory.Create(builder => builder.AddConsole()))
            .UseSqlServer(configuration["ConnectionStrings:DefaultConnection"]);
```




