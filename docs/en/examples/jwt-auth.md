# Protect the API with JWT Bearer

[Documentation](../index.md)

Protect the management API for a CI client. Use Bash, curl and the .NET 11 SDK. The host needs `VanillaFeatures` and the ASP.NET Core JWT Bearer package. `dotnet user-jwts` supplies tokens for local Development runs.

```sh
dotnet add package VanillaFeatures
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 11.0.1
dotnet add package Microsoft.Bcl.Cryptography --version 11.0.1
```

Pin the transitive cryptography dependency to a patched version. [Microsoft security advisory](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)

Merge the registrations and routes into your existing `Program.cs`.

```csharp
using VanillaFeatures;

var builder = WebApplication.CreateBuilder(args);
const string featureBearer = "FeatureBearer";
builder.Services.AddAuthentication().AddJwtBearer(featureBearer);
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("FeatureRead", policy => policy
        .AddAuthenticationSchemes(featureBearer)
        .RequireAuthenticatedUser());
    options.AddPolicy("FeatureWrite", policy => policy
        .AddAuthenticationSchemes(featureBearer)
        .RequireRole("FeatureWriter"));
});
await builder.AddVanillaFeaturesAsync();

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapVanillaFeaturesApi(options =>
{
    options.ReadPolicy = "FeatureRead";
    options.WritePolicy = "FeatureWrite";
    options.HeaderOnlyBearerSchemes.Add(featureBearer);
});
app.Run();
```

Create a local token and run the host. The token tool configures development issuer and audience values and stores the validation key in user secrets.

```sh
dotnet user-jwts create --scheme FeatureBearer --valid-for 15m --role FeatureWriter
export ASPNETCORE_ENVIRONMENT=Development
dotnet run --no-launch-profile --urls http://127.0.0.1:5000
```

In a second terminal, paste the token into the hidden prompt. A request without a token to `/featureflags/api/document` returns 401. The following requests read the current revision and create `NewDashboard`. Use a flag ID that is new to your store.

```sh
read -rsp 'Bearer token: ' token
printf '\n'
api=http://127.0.0.1:5000/featureflags/api
etag=$(curl -fsS -D - -o /dev/null -H "Authorization: Bearer $token" "$api/document" |
  awk 'tolower($1) == "etag:" {sub(/\r$/, "", $2); print $2}')
curl -fsS -X POST "$api/features" \
  -H "Authorization: Bearer $token" -H "If-Match: $etag" \
  -H "Content-Type: application/json" \
  --data '{"id":"NewDashboard","enabled":true}'
```

The POST returns HTTP 201 and a document containing `NewDashboard`. A valid token without `FeatureWriter` can read and receives 403 on writes. For production, see the [identity provider configuration](../authentication.md#bearer-clients).
