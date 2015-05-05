## Authentication
All requests to the FarmBuild Services require an access token. An access token can be obtained the following ways:

#### OAuth
ClientId + Client Secret (API Key) + Scope post via Callbacks—recommended for Web Apps. Refer to the image for the input payload.
![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/authentication_token.png)

#### OAuth2 Endpoints
https://farmbuild-sts.dev.ag.ecodev.vic.gov.au/core/connect/token

The response returned contains an authorization access token depending on the scopes. Current the FarmBuild Services has 3 scopes as described below. The (third-party) application obtains the token from the FarmBuild Identity Server to access the Web Services based on the scopes.

![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)

##### FarmBuild Scopes:

WFS Services: WFS_SERVICES

Soil Area Services: SOIL_AREA_SERVICES

Climate Data Services: CLIMATE_DATA_SERVICES
