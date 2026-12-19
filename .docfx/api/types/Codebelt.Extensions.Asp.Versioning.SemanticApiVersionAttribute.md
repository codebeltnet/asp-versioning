---
uid: Codebelt.Extensions.Asp.Versioning.SemanticApiVersionAttribute
example:
- *content
---
Use `SemanticApiVersionAttribute` when an endpoint contract uses Semantic Versioning instead of the usual major/minor API-version shape. The attribute parses the supplied text through `SemanticApiVersionParser`, so the declared metadata keeps its patch, pre-release, and build metadata. The controller below serves version `2.1.3-rc.1` and reads the matched semantic version back from the request.

The metadata switch enables MVC model metadata in the file-based execution environment used by the run actions.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.Asp.Versioning;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Examples;

[ApiController]
[Route("orders")]
[SemanticApiVersionAttribute("2.1.3-rc.1")]
public sealed class OrdersController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return HttpContext.RequestedApiVersion is SemanticApiVersion version
            ? Content($"patch {version.PatchVersion}, pre-release {version.Prerelease}")
            : BadRequest();
    }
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
        builder.Services.AddRestfulApiVersioning(options => options.DefaultApiVersion = new SemanticApiVersion(1, 0, 0));
        builder.Services.AddApiVersionParser(SemanticApiVersionParser.Default);

        await using var app = builder.Build();
        app.MapControllers();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        using var request = new HttpRequestMessage(HttpMethod.Get, "/orders");
        request.Headers.Add("Accept", "application/json;v=2.1.3-rc.1");
        using var response = await client.SendAsync(request);
        response.EnsureSuccessStatusCode();
        Console.WriteLine(await response.Content.ReadAsStringAsync()); // patch 3, pre-release rc.1
        await app.StopAsync();
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="391b58d6346a3f9479741761"><a href="~/run-actions/391b58d6346a3f9479741761/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/391b58d6346a3f9479741761/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
