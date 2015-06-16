
This is a C# Self-Host project to demo the hosting Web Service to obtain a Token from Identity Server and return the Rest Services hosted by FarmBuild. The authentication is using Thinktecture Identity Model to generate the Access Token to connect to the FarmBuild Web Services. Thinktecture Identity Server is a .NET/Katana-based framework and hostable component that allows implementing access control for FarmBuild web Services using protocols like OpenID Connect and OAuth2. Refer http://identityserver.github.io/Documentation/docs/ for Thinktecture documentation. The project source, FarmBuild.WFS.ClientProxy is in the src folder.



## Project Setup

* Create a Console Application
* Install-Package Microsoft.AspNet.WebApi.OwinSelfHost
* Install-Package Thinktecture.IdentityModel.Client

Create a Startup class and add Configuration methods to configure the start up the Web Api.
Add the Controller class that will return the response from FarmBuild Servers.

### Token 

The GetToken in the WebApi Class is the demo obtaining the token from FarmBuild Identity Server, the token end point is the FarmBuild Identity Server url. The OAth2Client needs ClientId and ClientSecret which are provided to you when you register with FarmBuild. The additional parameter of Scope is also required. The scopes input is case sensitive.

The Scopes to access the FarmBuild Services are as follows:

Soil Area Services : SOIL_AREA_SERVICES

The code snippet is as follows:


    public static TokenResponse GetToken()
         {
            ServicePointManager.ServerCertificateValidationCallback = delegate { return true; };
            var tokenEndPoint = ConfigurationManager.AppSettings["TokenUri"];
            var client = new OAuth2Client(new Uri(tokenEndPoint), ClientInformation.ClientId, ClientInformation.ClientSecert);
            return client.RequestClientCredentialsAsync(ClientInformation.Scope).Result;

        }


### FarmBuild Get Services - Soil and Parcels

Accessing the FarmBuild Services Get service through a WebRequest object with a Method of "GET", ContentType "text/json".

In the code the token is been obtained from deserialising the TokenResponse.Json (JWT Token), and it contains the Bearer token type.  Using an asynchronous function the web request obtains a Http Web Response from the FarmBuild services.  The Http Web Response has GetResponseStream function that will return the Json result to the function.

    public static async Task<dynamic> GetApi(Token token, string requestUrl)
        {
            try
            {
                var request = (HttpWebRequest)WebRequest.Create(requestUrl);
                request.ContentType = "text/json";
                request.Method = "GET";
                WebHeaderCollection webHeaderCollection = request.Headers;
                webHeaderCollection.Add("Authorization", token.Token_Type + " " + token.Access_Token);

                var response = (HttpWebResponse)await Task.Factory.FromAsync<WebResponse>(request.BeginGetResponse, request.EndGetResponse,null);
                if (response.StatusCode == HttpStatusCode.OK)
                {
                    using (var streamReader = new StreamReader(response.GetResponseStream()))
                    {
                        var result = streamReader.ReadToEnd();
                        return result;
                    }
                }
                else
                {
                    return response.StatusDescription;
                }
            }
            catch (Exception ex)
            {
                return ex.Message;
            }
        }


