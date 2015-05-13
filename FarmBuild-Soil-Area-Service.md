## Introduction
The FarmBuild Soil Area Service allows you to take the property and paddocks features as an input and provides a breakdown by soil class and type into area (Ha) and percentage of property and paddocks.

The service is built in REST principles that ensures the URLs conform to HTTP rules, so that a wide range of clients can be used to interact with the service. The FarmBuild Soil Area Service requires an input of the Farm Data based on an GeoServer output in Json format as shown below and a Http POST service. The output will have the soil information broken down for each paddock and well as the whole farm.

### Authentication
All requests to the FarmBuild Soil Area Service require an access tokens from FarmBuild Identity Server and input into the request header as follows. Refer [FarmBuild Authentication](https://github.com/FarmBuild/farmbuild-web-services-demo/wiki/FarmBuild-Authentication) to see how to obtain access token FarmBuild Security. It requires the scope to be SOIL_AREA_SERVICES.

`Authorization - Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSIsImtpZCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSJ9.eyJjbGllbnRfaWQiOiJURVNUQ0xJRU5UIiwic2NvcGUiOiJXRlNfU0VSVklDRVMiLCJpc3MiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUiLCJhdWQiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUvcmVzb3VyY2VzIiwiZXhwIjox`

### End point
https://farmbuild-soil.dev.ag.ecodev.vic.gov.au/areas

### Using the Farm Build Soil Area Service
Submit an HTTP POST request to the https://farmbuild-soil.dev.ag.ecodev.vic.gov.au/areas.

The POST head should include an Authorization as describe above.

The POST body should include the Farm Build data as below.

[![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/farm_data.png)](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/farm_data.png)

Output append together Farm Data as below
[![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/soil_area_output.png)](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/soil_area_output.png)