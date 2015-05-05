## Authentication
###### All requests to the FarmBuild Services require an access token. You can acquire an access token the following ways:
OAuth: ClientId + Client Secret (API Key) + Scope post via Callbacks—recommended for Web Apps. Refer the image on the input for the payload.
![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/authentication_token.png)

###### OAuth2 Endpoints:
https://farmbuild-sts.dev.ag.ecodev.vic.gov.au/core/connect/token

The response returned is an authorized access token depending on the scopes. Current FarmBuild Services has 3 scopes as below. The (third-party) application obtain the token from the Farm Build Identity Server and access the Web Services based on the scopes.

![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)

###### FarmBuild Scopes:

WFS Services: WFS_SERVICES

Soil Area Services: SOIL_AREA_SERVICES

Climate Data Services: CLIMATE_DATA_SERVICES
