---
uid: Codebelt.Extensions.Asp.Versioning.ApplicationBuilderExtensions
example:
- *content
---
Add `UseRestfulApiVersioning` to the request pipeline when you want status codes written directly to the response — such as the `406 Not Acceptable` or `415 Unsupported Media Type` produced by `Asp.Versioning` when a client requests an unsupported version — translated into typed `HttpStatusCodeException` values that your exception-handling middleware can render. By default the middleware throws a mapped `HttpStatusCodeException` for status codes that `Cuemon.AspNetCore.Http` understands, falling back to `InternalServerErrorException` for everything else. Supply a custom factory when you need to surface a domain-specific exception or attach extra context to the failure.

Register the middleware after the exception handler, so that the handler can render the exception. The example uses the built-in ASP.NET Core exception handler and two endpoints that only set a status code. The factory adds guidance to the `406` response, and the unmapped `418` becomes a `500` response.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Threading.Tasks;
using Codebelt.Extensions.Asp.Versioning;
using Cuemon.AspNetCore.Http;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Logging;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();

        await using var app = builder.Build();
        app.UseExceptionHandler(handler => handler.Run(context =>
        {
            var exception = context.Features.Get<IExceptionHandlerFeature>()?.Error as HttpStatusCodeException;
            context.Response.StatusCode = exception?.StatusCode ?? StatusCodes.Status500InternalServerError;
            return context.Response.WriteAsync(exception?.Message ?? "Unexpected failure.");
        }));
        app.UseRestfulApiVersioning(context =>
        {
            if (context.Response.StatusCode == StatusCodes.Status406NotAcceptable)
            {
                return new NotAcceptableException("Request a supported version, for example application/json;v=1.0.");
            }
            return HttpStatusCodeException.TryParse(context.Response.StatusCode, out var mappedException)
                ? mappedException
                : new InternalServerErrorException($"Unmapped status code {context.Response.StatusCode}.");
        });
        app.MapGet("/unsupported-version", context => SetStatusCode(context, StatusCodes.Status406NotAcceptable));
        app.MapGet("/teapot", context => SetStatusCode(context, StatusCodes.Status418ImATeapot));

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        foreach (var path in new[] { "/unsupported-version", "/teapot" })
        {
            using var response = await client.GetAsync(path);
            Console.WriteLine($"{path}: {(int)response.StatusCode} {await response.Content.ReadAsStringAsync()}");
        }
        await app.StopAsync();

        // /unsupported-version: 406 Request a supported version, for example application/json;v=1.0.
        // /teapot: 500 Unmapped status code 418.
    }

    private static Task SetStatusCode(HttpContext context, int statusCode)
    {
        context.Response.StatusCode = statusCode;
        return Task.CompletedTask;
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="f1ad7c17cfbfc5aef19588ea"><a href="~/run-actions/f1ad7c17cfbfc5aef19588ea/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/f1ad7c17cfbfc5aef19588ea/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
