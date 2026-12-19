---
uid: Codebelt.Extensions.Asp.Versioning.RestfulApiVersionReader
example:
- *content
---
Use `RestfulApiVersionReader` when you need fine-grained control over which Accept media types are eligible for version parsing — for example when configuring `AddApiVersioning` directly rather than using the `AddRestfulApiVersioning` convenience method. The reader filters the incoming `Accept` header collection to only the entries whose media types start with one of the configured `validAcceptHeaders` values before delegating to `MediaTypeApiVersionReader`, which prevents browser-injected entries such as `application/signed-exchange;v=b3` from being misread as version indicators. The example sends such a browser header and still resolves version 1.0.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Asp.Versioning;
using Codebelt.Extensions.Asp.Versioning;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var acceptHeaders = new List<string>
        {
            "application/json",
            "application/xml",
            "text/json",
            "text/xml",
            "text/plain",
            "*/*"
        };

        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddApiVersioning(o =>
        {
            o.DefaultApiVersion = new ApiVersion(2, 0);
            o.AssumeDefaultVersionWhenUnspecified = true;
            o.ApiVersionReader = new RestfulApiVersionReader(acceptHeaders, "v");
        });

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet()
            .HasApiVersion(new ApiVersion(1, 0))
            .HasApiVersion(new ApiVersion(2, 0))
            .Build();
        app.MapGet("/orders", (HttpContext context) => context.Response.WriteAsync($"orders v{context.RequestedApiVersion}"))
            .WithApiVersionSet(versions);

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        using var request = new HttpRequestMessage(HttpMethod.Get, "/orders");
        request.Headers.Add("Accept", "text/html, image/webp, application/signed-exchange;v=b3;q=0.9, application/json;v=1.0");
        using var response = await client.SendAsync(request);
        response.EnsureSuccessStatusCode();
        Console.WriteLine(await response.Content.ReadAsStringAsync()); // orders v1.0
        await app.StopAsync();
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="6456b743439150e82bfd3619"><a href="~/run-actions/6456b743439150e82bfd3619/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/6456b743439150e82bfd3619/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
