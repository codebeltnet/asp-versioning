---
uid: Codebelt.Extensions.Asp.Versioning.MapToSemanticApiVersionAttribute
example:
- *content
---
Use `MapToSemanticApiVersionAttribute` when one implementation advertises multiple semantic API versions and a specific action should handle only one of them. The controller below advertises two versions, and each action is mapped to exactly one of them. The same URL therefore reaches a different action depending on the version in the `Accept` header.

The metadata switch enables MVC model metadata in the file-based execution environment used by the run actions.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.Asp.Versioning;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Examples;

[ApiController]
[Route("orders")]
[SemanticApiVersion("1.2.3")]
[SemanticApiVersion("2.0.0-rc.1")]
public sealed class OrdersController : ControllerBase
{
    [HttpGet]
    [MapToSemanticApiVersionAttribute("1.2.3")]
    public IActionResult GetStable() => Content("stable orders");

    [HttpGet]
    [MapToSemanticApiVersionAttribute("2.0.0-rc.1")]
    public IActionResult GetPreview() => Content("preview orders");
}

public class Program
{
    public static async Task Main()
    {
        AppContext.SetSwitch("Microsoft.AspNetCore.Mvc.ApiExplorer.IsEnhancedModelMetadataSupported", true);
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddControllers();
        builder.Services.AddRestfulApiVersioning(options => options.DefaultApiVersion = new SemanticApiVersion(1, 2, 3));
        builder.Services.AddApiVersionParser(SemanticApiVersionParser.Default);

        await using var app = builder.Build();
        app.MapControllers();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        foreach (var version in new[] { "1.2.3", "2.0.0-rc.1" })
        {
            using var request = new HttpRequestMessage(HttpMethod.Get, "/orders");
            request.Headers.Add("Accept", $"application/json;v={version}");
            using var response = await client.SendAsync(request);
            response.EnsureSuccessStatusCode();
            Console.WriteLine($"{version}: {await response.Content.ReadAsStringAsync()}");
        }
        await app.StopAsync();

        // 1.2.3: stable orders
        // 2.0.0-rc.1: preview orders
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ca35c10668de9ce17a6f8c8e"><a href="~/run-actions/ca35c10668de9ce17a6f8c8e/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ca35c10668de9ce17a6f8c8e/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
