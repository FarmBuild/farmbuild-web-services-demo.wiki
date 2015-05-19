## Authentication
All requests to the FarmBuild Services require an access tokens. The access tokens are obtained using OAuth2.

#### OAuth2 Endpoint
The following endpoint is used to access the FarmBuild Identity Server

https://farmbuild-sts.dev.ag.ecodev.vic.gov.au/core/connect/token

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
The response returned contains an authorization access token depending on the scopes. The FarmBuild Services have 3 scopes as described below. The (third-party) application obtains the token from the FarmBuild Identity Server to access the Web Services based on the scope specified.

![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)

#### FarmBuild Scopes:
The following scopes are used to specify to the FarmBuild Identity Server which service you are requesting the authentication token access for:

WFS Services: WFS_SERVICES

Soil Area Services: SOIL_AREA_SERVICES

Climate Data Services: CLIMATE_DATA_SERVICES
