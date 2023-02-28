- Add a plugin called `Microsoft.AspNetCore.OData` (remember to check "include prerelease" because it is not final yet)
- Setup Odata by adding a function called `GetEdmModel` and set the dependency Injection in the `Program.cs`
  - to tell odata which tables should be available over the internet over the asp.net core
```c#
private static IEdmModel GetEdmModel()
{
   var builder = new ODataConventionModelBuilder(); // class with which we can specify which tables we would like to public
   builder.EntitySet<Customer>("Customers"); //public the Customers Controller, add multiple of this line for the other controller
   return builder.GetEdmModel();
}        
```
- Set the dependency Injection in the `Program.cs`
  - tell that our model is odata model and our method is GetEdmModel
  - the following said I would like to use odata, I would like to enable the Customer to use filtering $filter,<br>
    expanding $expand, selecting $select, ordering $order by and I would like to enable all that on top of the model that I specified before
```c#
builder.Services.AddControllers().AddOData(opt => opt.AddRouteComponents("odata", GetEdmModel()).Filter().Select().Expand().OrderBy());
```

- Coding the OData Controller
  - build API controller and then switch it towards Odata
```c#
namespace ODataOrders.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class CustomersController : ControllerBase
    {
        private readonly OdataOrdersContext context;

        public CustomersController(OdataOrdersContext context)
        {
            this.context = context;
        }

        [HttpGet]
        public async Task<IActionResult> GetAll()
        {
            return Ok(await context.Customers.ToArrayAsync());
        }
        [HttpPost]
        public async Task<IActionResult> Add(Customer c)
        {
            context.Customers.Add(c);
            await context.SaveChangesAsync();
            return Ok(c);
        }
    }
}
  ```
- Change the above into Odata structure
  - Remove `[ApiController]` and `[Route("api/[controller]")]`
  - We need a different base class (change `ControllerBase` to `ODataController`)
  - Change the `[HttpGet]` of `GetAll()` to `[EnableQuery]` and function name to `Get()`
  - Remove the `async`, `Task`, `await`, `ToArrayAsync()`
```c#
namespace ODataOrders.Controllers
{
    public class CustomersController : ODataController
    {
        private readonly OdataOrdersContext context;

        public CustomersController(OdataOrdersContext context)
        {
            this.context = context;
        }

        [EnableQuery]
        //public IActionResult Get()
        //{
        //    return Ok(context.Customers);
        //}
        public IActionResult Get() => Ok(context.Customers);
    }
}
```



- Add some data into the database
```c#
private readonly List<string> demoCustomers = new List<string>
        {
            "Foo",
            "Bar",
            "Acme",
            "King of Tech",
            "Awesomeness"
        };

        private readonly List<string> demoProducts = new List<string>
        {
            "Bike",
            "Car",
            "Apple",
            "Spaceship"
        };

        private readonly List<string> demoCountries = new List<string>
        {
            "AT",
            "DE",
            "CH"
        };

        [HttpPost]
        [Route("fill")]
        public async Task<IActionResult> Fill()
        {
            var rand = new Random();
            for (var i = 0; i < 10; i++)
            {
                var c = new Customer
                {
                    CustomerName = demoCustomers[rand.Next(demoCustomers.Count)],
                    CountryId = demoCountries[rand.Next(demoCountries.Count)]
                };
                context.Customers.Add(c);

                for (var j = 0; j < 10; j++)
                {
                    var o = new Order
                    {
                        OrderDate = DateTime.Today,
                        Product = demoProducts[rand.Next(demoProducts.Count)],
                        Quantity = rand.Next(1, 5),
                        Revenue = rand.Next(100, 5000),
                        Customer = c
                    };
                    context.Orders.Add(o);
                }
            }

            await context.SaveChangesAsync();
            return Ok();
        }
```

- If you encounter the 500 Error while running POST https://localhost:7110/api/customers/fill <br>
  `Cannot write DateTime with kind=local to PostgreSQL type 'timestamp with time zone, only UTC is supported'`<br>
  Solve it by adding the following in `Program.cs` beneath `var app=builder.Build();`
  ```c#
    AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);
  ```
  
- Let test our Odata by typing the following http uri 
  - `https://localhost:7110/odata/customers?$filter=CountryId eq 'CH'&$select = CustomerName` this will filter the data with 'CH' countryId
  - `https://localhost:7110/odata/customers?$select = CustomerName&$expand=Orders`
  ```
   - Here we are not returning `ToArray()` we are not loading all the `Customers` in memory but 
     we really return a reference to EntityFramework.
   - This is the database set from the database context and it is so called query able
   - We are giving directly access to our EF to all data and with that whenever somebody send a 
     $filter for instance it can be translated into an EF query and translate it to a database query
   - It is very powerful because you don't need to write separate web API for that if you need to 
     display for instance all the Customers with all their Orders it's a single http request.
     It was the single line of code with the ODATA endpoint
     public IActionResult Get() => Ok(context.Customers);
   ```

- You can use `Power BI` tool to build awesome dashboards with ODATA based on the data which from the Web API

