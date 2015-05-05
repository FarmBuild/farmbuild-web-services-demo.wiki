## Introduction
The FarmBuild Soil Area Service allows you to take the property and paddocks features as an input and provides a breakdown by soil class and type into area (Ha) and percentage of property and paddocks.

The service is built in REST principles that ensures the URLs conforms to HTTP rules, so a wide range of clients can be used to interact with the service. The FarmBuild Soil Area Service requires an input of the Farm Data based on an GeoServer output in Json format as below and a Http POST service.

### Authentication
All requests to the FarmBuild Soil Area Service require to obtain an access tokens from FarmBuild Identity Server and input into the header as follows. Refer FarmBuild Security in how to obtain access token FarmBuild Security. It requires the scope to be SOIL_AREA_SERVICES.

`Authorization - Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0x
uUSIsImtpZCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSJ9.eyJjbGllbnRfaWQiOiJURVNUQ0xJRU5UIiwic2NvcGUiOiJX
RlNfU0VSVklDRVMiLCJpc3MiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUiLCJhdW
QiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUvcmVzb3VyY2VzIiwiZXhwIjox`

### End point
https://farmbuild-soil.dev.ag.ecodev.vic.gov.au/areas 