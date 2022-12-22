### home

* [Create Model Class](#Create-Model-Class) 
* [DbContext](#DbContext) 
* [ContextFactory](#ContextFactory) 
* [Add and Remove Data](#Add-Remove-Data) 
* [Update Data](#Update-Data) 
* [Where Data](#Where-Data) 
* [Turn on console login](#Console-Login) 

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
    public List<DishIngredient> Ingredients { get; set; } = new(); // one dish with many ingredient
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

    public int DishId { get; set; } // this will refer to the Dish Model Id
}
```
[home](#home)

### DbContext
```c#
class CookbookContext : DbContext
{
    public DbSet<Dish> Dishes{ get; set; }
    public DbSet<DishIngredient> Ingredients { get; set; }
    public CookbookContext(DbContextOptions<CookbookContext> options)
        : base(options)
    { }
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




