### home

* [Create Model Class](#Create-Model-Class) 
* [DbContext](#DbContext) 
* [ContextFactory](#ContextFactory) 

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
