## Authentication
FarmBuild Soil Areas service implements OAuth2 authentication mechanism and requires a token for connection.  This token can be obtained from the FarmBuild identity server.  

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
The response returned contains an authorization access token. The FarmBuild Services have 3 services, but only Soil Area Service requires a token. Any (third-party) application should obtain a token from the FarmBuild Identity Server, specifying the scope as 'SOIL_AREA_SERVICES'.


![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)


