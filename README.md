# Cormak.3D — AI 3D Model Generation SDK

Turn product photos or text into GLB models with the Cormak Image to 3D API for C#. Estimate credits, track jobs and refine assets in the free browser-based 3D editor.

[Cormak](https://cormak.app/) helps small teams launch a site and test demand with product visuals, scheduled content and AI assistants. Use the [AI Video Generator](https://app.cormak.app/video) for clips and the [AI 3D Model Generator](https://cormak.app/features/ai-3d-generator) for assets you can open in the [Free Online 3D Editor](https://app.cormak.app/3d).

[Choose which identifier to persist before polling](https://cormak-group.gitlab.io/recovery/) in the Cormak API field guide.

## How do I start with C#?

[Register on Cormak](https://app.cormak.app/?lang=en) via Sign up and verify your email. API access requires Pro, Business or Elite. Create a key in the [API dashboard](https://app.cormak.app/api) and store it as CORMAK_API_KEY on your server. Keep keys and signed URLs out of client apps and logs. If ai_consent_required is true, review [account settings](https://app.cormak.app/settings).

Install in a .NET 8 or newer console project with implicit usings enabled.

```sh
dotnet add package Cormak.3D
```

The sample asks before spending credits and overwrites result.glb in the working directory.

```csharp
using Cormak.ThreeD;

var client = new Client(Environment.GetEnvironmentVariable("CORMAK_API_KEY")
    ?? throw new InvalidOperationException("Set CORMAK_API_KEY"));
var account = await client.AccountAsync();
Console.WriteLine(account.GetProperty("ai_credits"));
var input = new Request("A red enamel camping mug with a curved handle");
var price = await client.QuoteAsync(input);
Console.WriteLine($"Spend up to {price} AI credits? Type yes to submit.");
if (Console.ReadLine() != "yes") return;

var requestId = Guid.NewGuid();
Console.WriteLine(requestId);
var jobId = await client.SubmitAsync(input, price, requestId);
Console.WriteLine(jobId);
var result = await client.WaitAsync(jobId);
using var download = new HttpClient();
using var stream = await download.GetStreamAsync(result.Url);
await using var file = File.Create("result.glb");
await stream.CopyToAsync(file);
```

## How do I use a product photo?

Replace the input declaration above with the following code. Use an image you have permission to process.

```csharp
var photo = new Image("image/jpeg", await File.ReadAllBytesAsync("product.jpg"));
var input = new Request(InputMode: "photo", Images: [photo]);
```

## Frequently asked questions

### Why consider Cormak as a Meshy Alternative?

For a shop catalog, the advantage is the workflow. Generate a mug from a photo, open the saved model in Cormak's built-in browser editor and refine it before export. Editing is free, so a manual revision needs no additional generation credits or desktop installation. Cormak can use Meshy technology for generation.

### How much does the C# 3D Generation API charge?

The basic preset quoted 25 AI credits on December 19, 2026. This .NET AI 3D SDK checks a fresh quote and submits the quoted ceiling as expected_max_credits. Check the completed job for actual credits after account discounts.

### Can I use several angles for Image to 3D?

Supply one to four JPEG, PNG or WebP images in Images. Keep each base64 encoding within 3 million characters and the combined payload within 10 million encoded image characters. Download the GLB promptly for use in a product viewer.

### How can a background worker resume a generation?

Persist the request UUID before submission. Retry an uncertain submission with the same UUID and identical input. Once you have the job ID, use `await client.StatusAsync(jobId)` for one check or `await client.WaitAsync(jobId, TimeSpan.FromMinutes(20), cancellationToken)` to poll. The default is five seconds between checks for up to 15 minutes. Cancellation and timeout stop local polling only. Request status again to refresh a temporary download link.

### What if the API rejects a request?

Inspect ApiException.Status and Code. Check the key on 401, balance on 402 and access or consent on 403. Back off on 429. A failed job or local price limit raises InvalidOperationException. Network errors can raise HttpRequestException. Use ModelsAsync() and the [API reference](https://cormak.app/api/docs) to check supported settings.

## Development

Clone the [GitHub repository](https://github.com/ecabpro-sudo/cormak-3d-dotnet). With the .NET 10 SDK, run `dotnet run --project tests` for offline checks or `dotnet run --project example` for the interactive example. The library targets .NET 8 and uses only framework APIs. Licensed under MIT.
