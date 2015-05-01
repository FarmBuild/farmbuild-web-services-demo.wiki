## FarmBuild WFS Client Proxy

This is a C# Self-Host project to demo the hosting WFS Service to a Token from Identity Server and return the Rest Services hosted by FarmBuild. The authentication is using Thinktecture Identity Model to generate the Access Token to connect to the FarmBuild Web Services. Thinktecture Identity Server is a .NET/Katana-based framework and hostable component that allows implementing access control for FarmBuild using protocols like OpenID Connect and OAuth2. Refer http://identityserver.github.io/Documentation/docs/ for Thinktecture documentation.

## Project Setup

* Create a Console Application
* Install-Package Microsoft.AspNet.WebApi.OwinSelfHost
* Install-Package Thinktecture.IdentityModel.Client

Create a Startup class and add Configuration methods to configure the start up the Web Api.
Add the Controller class that will return the response from FarmBuild Servers.

### Token 

The GetToken in the WebApi Class is the demo obtaining the token from Identity Server as follows:
> 

public static TokenResponse GetToken()
         {
            ServicePointManager.ServerCertificateValidationCallback = delegate { return true; };
            var tokenEndPoint = ConfigurationManager.AppSettings["TokenUri"];
            var client = new OAuth2Client(new Uri(tokenEndPoint), ClientInformation.ClientId, ClientInformation.ClientSecert);
            return client.RequestClientCredentialsAsync(ClientInformation.Scope).Result;

        }
> 



