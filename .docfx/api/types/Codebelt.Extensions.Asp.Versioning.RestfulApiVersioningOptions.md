---
uid: Codebelt.Extensions.Asp.Versioning.RestfulApiVersioningOptions
example:
- *content
---
Use `RestfulApiVersioningOptions` to adjust the defaults applied by `AddRestfulApiVersioning`. Defaults include API version 1.0, the parameter name `"v"`, a broad set of accepted media types, `CurrentImplementationApiVersionSelector`, and custom RFC 7807 problem-details handling. The example below trims the accepted media-type list to JSON only, reports the supported versions in the response, and switches the version selector to always route to the lowest implemented version. A request without a version therefore reaches version 1.0, even though version 2.0 exists.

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
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddRestfulApiVersioning(options =>
        {
            options.DefaultApiVersion = new ApiVersion(1, 0);
            options.ParameterName = "v";
            options.ReportApiVersions = true;
            options.ValidAcceptHeaders = new List<string>
            {
                "application/json",
                "text/json"
            };
            options.UseApiVersionSelector<LowestImplementedApiVersionSelector>();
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
        foreach (var accept in new[] { "application/json", "application/json;v=2.0" })
        {
            using var request = new HttpRequestMessage(HttpMethod.Get, "/orders");
            request.Headers.Add("Accept", accept);
            using var response = await client.SendAsync(request);
            response.EnsureSuccessStatusCode();
            var supported = string.Join(", ", response.Headers.GetValues("api-supported-versions"));
            Console.WriteLine($"{accept} -> {await response.Content.ReadAsStringAsync()} (supported: {supported})");
        }
        await app.StopAsync();

        // application/json -> orders v1.0 (supported: 1.0, 2.0)
        // application/json;v=2.0 -> orders v2.0 (supported: 1.0, 2.0)
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ceb3f45297cb4c69b4c1db77"><a href="~/run-actions/ceb3f45297cb4c69b4c1db77/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ceb3f45297cb4c69b4c1db77/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
