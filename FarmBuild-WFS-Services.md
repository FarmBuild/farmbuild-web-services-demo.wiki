<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
  - [WFS end point](#wfs-end-point)
  - [Soils function type](#soils-function-type)
  - [Rural parcels function type](#rural-parcels-function-type)
- [Using the WFS Service](#using-the-wfs-service)
- [Output](#output)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction
FarmBuild WFS Services are published from Geoserver to be used either in mapping components or for general client purpose. There are two services provided, soils and rural parcels.
The key layer in this service is soils (ie 1:10,000 mapping in irrigation areas and Gippsland). 
Property will be published as a convenience but probably a rural filtered set and also updated only annually. 

The services are built in REST principles that ensures the URLs conform to HTTP rules, so a wide range of clients can be used to interact with the service. The FarmBuild WFS Services are HTTP Get services.

The consumption of this WFS services requires an understanding of the WFS standards.  To learn more about WFS standard, you can download the specification at http://www.opengeospatial.org/standards/wfs.

###WFS end point
https://farmbuild-wfs.agriculture.vic.gov.au/geoserver/farmbuild/wfs

###Soils function type
typeName=farmbuild:soils

###Rural parcels function type
typeName=farmbuild:ruralparcels

##Using the WFS Service
Submit a JSONP request to the WFS end point specified above along with the supported function type.  This service accepts standard WFS parameters.

Optionally, you can include the "Filter" as a URL parameter to specify the bounding box of the area of concern.

`<ogc:Filter><ogc:BBOX><ogc:PropertyName>Shape</ogc:PropertyName><gml:Box srsName="urn:x-ogc:def:crs:EPSG:4283"><gml:coordinates>145.57368096419663,-36.22801228957186 145.58260951039628,-36.224879531701255</gml:coordinates></gml:Box></ogc:BBOX></ogc:Filter>`

##Output
![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/soils_output.png)
