## Reading References

[ASP.Net Core 5.0 Fundamentals Overview](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-5.0&tabs=windows)

[ASP.Net Core 6.0 Fundamentals Overview](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/?view=aspnetcore-6.0&tabs=windows)

## **Example API Application**

https://github.com/M-ElSherif/CoreCodeCamp

- Postman API requests 
  - [static json requests](https://www.getpostman.com/collections/6a9fe481ce6bdddfdd51)
  - [Postman collection](https://go.postman.co/workspace/My-Workspace~b39b3456-7f92-456e-8b3f-b0b247d5a76a/collection/16265186-e15404c8-08bc-476c-a149-482bfe5a7671?action=share&creator=16265186)

## HTTP

[HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)

### Status Codes

![image](https://user-images.githubusercontent.com/48065693/160215252-ea947260-695e-4430-bb5c-06e1bb30e700.png)

### URI Design

![image](https://user-images.githubusercontent.com/48065693/160478058-c6be369d-9aed-4813-8405-ef8ae8bccad7.png)
![image](https://user-images.githubusercontent.com/48065693/160478078-27deccfe-66ed-44e7-98c7-d9e98654a6e2.png)

### Request Headers

[Request Headers explained](https://developer.mozilla.org/en-US/docs/Glossary/Request_header)

#### **Accept**

[Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept)

The Accept request HTTP header indicates which content types, expressed as [MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types), the client is able to understand

An example of Accept header being set:

```C#
HttpClientWrapper.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
```

#### **User-Agent**

[User-Agent](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent)

Setting the request header within an C# API done using the [HttpClient.DefaultRequestHeaders Property](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultrequestheaders?view=net-6.0#system-net-http-httpclient-defaultrequestheaders) property . 

An example of the User-Agent being set. Set method has multiple overloads [ProductInfoHeaderValue](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.headers.productinfoheadervalue?view=net-6.0) object:

```C#
private readonly string _productName = "ExampleApp";
private readonly string _productVersion = "5.1"

HttpClientWrapper.DefaultRequestHeaders.UserAgent.Add(new ProductInfoHeaderValue(_productName, _productVersion));
```


## Controllers

[Created, CreatedAtAction, CreatedAtRoute Methods](https://ochzhen.com/blog/created-createdataction-createdatroute-methods-explained-aspnet-core#what-and-why)
- `Created`, `CreatedAtAction`, `CreatedAtRoute` and their overloads are methods of `ControllerBase` class, they provide convenient ways to return 201 Created response from Web API that signifies a successful request completion. Response includes a Location header with an URI that can be used to retrieve newly created resource.

## **API Versioning**

- Install API Versioning package from nuget
- Add service in `Startup.cs`

```C#
    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            ...
            services.AddApiVersioning(opt =>
            {
                opt.AssumeDefaultVersionWhenUnspecified = true;
                opt.DefaultApiVersion = new ApiVersion(1, 1);
                opt.ReportApiVersions = true;
                opt.ApiVersionReader = new QueryStringApiVersionReader("ver");
            });

            services.AddControllers();
            ...
        }
```

### Action Versioning

```C#
        [HttpGet("{moniker}")]
        [MapToApiVersion("1.0")]
        public async Task<ActionResult<CampModel>> GetCampAsync(string moniker)
        {
            try
            {
                var result = await _campRepository.GetCampAsync(moniker);

                if (result == null)
                {
                    return NotFound();
                }
                CampModel model = _campModelMapper.MapSingle(result);

                return model;
            }
            catch (Exception)
            {
                return this.StatusCode(StatusCodes.Status500InternalServerError, "Database Failure");
            }
        }
```

### Controller Versioning

```C#
    [ApiController]
    [Route("api/camps")]
    [ApiVersion("2.0")]
    public class Camps2Controller : ControllerBase
    {
        ...
    }
```

### Header Versioning

```C#
        public void ConfigureServices(IServiceCollection services)
        {
            ...

            services.AddApiVersioning(opt =>
            {
                opt.AssumeDefaultVersionWhenUnspecified = true;
                opt.DefaultApiVersion = new ApiVersion(1, 1);
                opt.ReportApiVersions = true;
                opt.ApiVersionReader = new HeaderApiVersionReader("X-Version");
            });

            services.AddControllers();
            ...
        }
```

### Multiple Versioning

- Supporting both

```C#
        public void ConfigureServices(IServiceCollection services)
        {
            ...
            services.AddApiVersioning(opt =>
            {
                opt.AssumeDefaultVersionWhenUnspecified = true;
                opt.DefaultApiVersion = new ApiVersion(1, 1);
                opt.ReportApiVersions = true;
                opt.ApiVersionReader = ApiVersionReader.Combine(
                    new HeaderApiVersionReader("X-Version"),
                    new QueryStringApiVersionReader("ver", "version"));
            });

            services.AddControllers();
            ...
        }
```

### Versioning Conditions

- Centralizing version information

```C#
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddDbContext<CampContext>();

            services.AddScoped<ICampRepository, CampRepository>();
            services.AddScoped<IModelMapper<CampModel, Camp>, CampModelMapper>();
            services.AddScoped<IModelMapper<TalkModel, Talk>, TalkModelMapper>();
            services.AddScoped<IModelMapper<SpeakerModel, Speaker>, SpeakerModelMapper>();
            services.AddScoped<IEntityMapper<Camp, CampModel>, CampMapper>();
            services.AddScoped<IEntityMapper<Talk, TalkModel>, TalkMapper>();
            services.AddScoped<IEntityMapper<Speaker, SpeakerModel>, SpeakerMapper>();

            services.AddApiVersioning(opt =>
            {
                opt.AssumeDefaultVersionWhenUnspecified = true;
                opt.DefaultApiVersion = new ApiVersion(1, 1);
                opt.ReportApiVersions = true;

                opt.Conventions.Controller<TalksController>()
                    .HasApiVersions(new ApiVersion[]
                    {
                        new ApiVersion(1,0),
                        new ApiVersion(1,1)
                    })
                    .Action(c => c.Delete(default(string), default(int)))
                            .MapToApiVersion(1, 1);
            });

            services.AddControllers();
        }
```
