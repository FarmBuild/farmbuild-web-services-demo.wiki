<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [Authentication](#authentication)
- [Using the Farm Build Soil Area Service](#using-the-farm-build-soil-area-service)
  - [End point](#end-point)
  - [Input](#input)
  - [Output](#output)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction
The FarmBuild Soil Area Service allows you to take the property and paddocks geometry features as an input and provides a breakdown by soil class and type into area (Ha) and percentage of property and paddocks.

The service is built in REST principles that ensures the URLs conform to HTTP rules, so that a wide range of clients can be used to interact with the service. The FarmBuild Soil Area Service requires an input of the Farm Data based on an GeoServer output in Json format as shown below and a HTTP POST service. The output will have the soil information broken down for each paddock and well as the whole farm.

### Authentication
All requests to the FarmBuild Soil Area Service require an access token from FarmBuild Identity Server and input into the request header as follows. Refer [FarmBuild Authentication](https://github.com/FarmBuild/farmbuild-web-services-demo/wiki/FarmBuild-Authentication) to see how to obtain access token FarmBuild Security. It requires the scope to be SOIL_AREA_SERVICES.

An example of the access token is provided below

`access_token : eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSIsImtpZCI6InpmUDJxREpRSEdyZXU1RVRMeE4zUVpQd0xuUSJ9.eyJjbGllbnRfaWQiOiJURVNUQ0xJRU5UIiwic2NvcGUiOiJXRlNfU0VSVklDRVMiLCJpc3MiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUiLCJhdWQiOiJodHRwczovL2Zhcm1idWlsZC1zdHMuZGV2LmFnLmVjb2Rldi52aWMuZ292LmF1L2NvcmUvcmVzb3VyY2VzIiwiZXhwIjox`

## Using the Farm Build Soil Area Service
Submit a HTTP POST request to the end point along with the token and farm data block.

### End point
https://farmbuild-soil.agriculture.vic.gov.au/areas

### Input
* The POST request header must include the Authorization attribute with the token value prefix by the string "Bearer"

```
 "Authorization" : "Bearer <<token value>>"
```
 
* The POST body must include the Farm Build data block containing the geometry data as below.
[![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/farm_data.png)](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/farm_data.png)

### Output
The soil area service will append the result to the FarmData block as the soils -> soilAreas attribute

```
  "soils": {
    "soilAreas": {
      "dateLastUpdated": "2015-06-18T01:40:32",
      "types": [
        {
          "area": 27.3458,
          "description": "Katamatite loam - yellow phase",
          "soilGroup": "2",
          "soilClass": "Light"
        },
        {
          "area": 0.7433,
          "description": "Type M",
          "soilGroup": "0",
          "soilClass": "Light"
        }
      ]
    }
```