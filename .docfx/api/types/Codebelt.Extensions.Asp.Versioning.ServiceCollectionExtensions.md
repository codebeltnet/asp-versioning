---
uid: Codebelt.Extensions.Asp.Versioning.ServiceCollectionExtensions
example:
- *content
---
Call `AddRestfulApiVersioning` on `IServiceCollection` to wire up `Asp.Versioning` for a RESTful API in a single registration. The extension combines `AddApiVersioning`, `AddMvc`, and `AddApiExplorer`, installs `RestfulApiVersionReader` to parse the version from a filtered set of `Accept` media types, and registers problem-details integration that translates version-resolution errors into `HttpStatusCodeException` values compatible with the rest of the pipeline. When the application also needs short version tokens such as `1` or `1.2` to map to canonical `SemanticApiVersion` values, follow up with `AddApiVersionParser` and an `ApiVersionAliasParser` built from the same set of versions. Configure the default version, parameter name, accepted media types, version selector strategy, and problem-details style through the optional `setup` delegate.

The example exposes two semantic versions and requests them without a version, with the alias `2`, and with the full version `2.0.0`.

```csharp
using System;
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
        var stable = new SemanticApiVersion(1, 0, 0);
        var next = new SemanticApiVersion(2, 0, 0);

        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddRestfulApiVersioning(options =>
        {
            options.DefaultApiVersion = stable;
            options.ParameterName = "version";
            options.ReportApiVersions = true;
            options.UseApiVersionSelector<LowestImplementedApiVersionSelector>();
        });
        builder.Services.AddApiVersionParser(ApiVersionAliasParser.CreateSemanticVersionAlias([stable, next]));

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet().HasApiVersion(stable).HasApiVersion(next).Build();
        app.MapGet("/orders", (HttpContext context) => context.Response.WriteAsync($"orders {context.RequestedApiVersion}"))
            .WithApiVersionSet(versions);

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        foreach (var accept in new[] { "application/json", "application/json;version=2", "application/json;version=2.0.0" })
        {
            using var request = new HttpRequestMessage(HttpMethod.Get, "/orders");
            request.Headers.Add("Accept", accept);
            using var response = await client.SendAsync(request);
            response.EnsureSuccessStatusCode();
            Console.WriteLine($"{accept} -> {await response.Content.ReadAsStringAsync()}");
        }
        await app.StopAsync();

        // application/json -> orders 1.0.0
        // application/json;version=2 -> orders 2.0.0
        // application/json;version=2.0.0 -> orders 2.0.0
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="a9262543caca284f898d833a"><a href="~/run-actions/a9262543caca284f898d833a/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/a9262543caca284f898d833a/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
