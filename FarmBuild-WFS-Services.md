## Introduction
FarmBuild WFS Services are published from Geoserver for the use in the mapping component and also for general client use. It has two services, soils and parcels.
Key layer is soils (ie 1:10,000 mapping in irrigation areas and Gippsland). 

Property will be published as a convenience but probably a rural filtered set and also updated only annually. 

The services are built in REST principles that ensures the URLs conform to HTTP rules, so a wide range of clients can be used to interact with the service. The FarmBuild WFS Services are Http Get services.

## Authentication
All requests to the FarmBuild WFSService require to obtain an access tokens from FarmBuild Identity Server and input into the header as follows. Refer [FarmBuild Authentication](https://github.com/FarmBuild/farmbuild-web-services-demo/wiki/FarmBuild-Authentication) to see how to obtain access token FarmBuild Security. It requires the scope to be WFS_SERVICES.

Authorization - Bearer 
`eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSIsImtpZCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSJ9.eyJjbGllbnRfaWQiOiJURVNUQ0xJRU5UIiwic2NvcGUiOiJXRlNfU0VSVklDRVMiLCJpc3MiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUiLCJhdWQiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUvcmVzb3VyY2VzIiwiZXhwIjo`

###End point for soils
https://farmbuild-ws.dev.ag.ecodev.vic.gov.au/soils

###End point for parcels
https://farmbuild-ws.dev.ag.ecodev.vic.gov.au/parcels

##Using the WFS Service
Submit an HTTP GET request to  https://farmbuild-ws.dev.ag.ecodev.vic.gov.au/soils.
The GET head should include an Authorization as describe above.

Optionally, can include the "Filter" as a URL parameter to specify the bounding box of the area of concern.

`<ogc:Filter><ogc:BBOX><ogc:PropertyName>Shape</ogc:PropertyName><gml:Box srsName="urn:x-ogc:def:crs:EPSG:4283"><gml:coordinates>145.57368096419663,-36.22801228957186 145.58260951039628,-36.224879531701255</gml:coordinates></gml:Box></ogc:BBOX></ogc:Filter>`

##Output
![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/soils_output.png)
