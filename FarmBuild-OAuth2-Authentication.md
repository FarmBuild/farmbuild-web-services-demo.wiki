## Authentication
FarmBuild Soil Areas service implements OAuth2 authentication mechanism and requires a token for connection.  This token can be obtained from the FarmBuild identity server. To obtain this token, a valid ClientId and ClientSecret are provided.  These are provided as part of the registration process.  An additional parameter called Scope is also required.  

Currently, the only supported scope in farm build is SOIL_AREA_SERVICES.  Please note that scope is case sensitive.

#### OAuth2 Endpoint
The following endpoint is used to access the FarmBuild Identity Server

https://oauth-fb.agriculture.vic.gov.au/core/connect/token

#### OAuth2 Header
The OAuth2 standard uses the following content type

Content-Type: application/x-www-form-urlencoded

#### OAuth2 Parameters
The following OAuth2 parameters are needed for the body of the token POST request:
* grant_type
* client_id
* client_secret
* scope

###### Example

![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/authentication_token.png)

#### OAuth2 Response
The response returned contains an authorization access token. 


![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)


