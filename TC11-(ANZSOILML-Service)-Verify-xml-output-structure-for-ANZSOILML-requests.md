_**Summary:**_ Execute the each of the ANZSOILML reuqests and verify the XML output structure

_**Type:**_ Automated

_**Environment:**_ Dev environment

_**Description: **_
Access the ANZSoilML requests via the HTML page and verify the XML structure

_**Pre-Condition:**_
All ANZSoilML requests are available

Access to https://data.qld.gov.au/dataset/qld-soil-data-services/resource/8d4a1425-629c-4685-9d32-e0cb1fd7dcb8

_**Steps to Complete: **_

_**Step 1.**_ 
Select Lab result from the ANZSoilML WFS URL

_**Expected Result:**_

1- Lab result xml is loaded

2- The xml file contains a structure that includes:

   - <om:featureOfInterest>
   - <om:OM_Observation gml:id=
   - <gsmlla:AnalyticalProcess gml:id=



_**Step 2.**_ 
Select Soils Sample from the ANZSoilML WFS URL

_**Expected Result:**_
1- Soils Sample xml is loaded

2- The xml file contains a structure that includes:
   - <om:featureOfInterest>
   - <om:OM_Observation gml:id=
   - <gsmlla:AnalyticalProcess gml:id=


_**Step 3.**_ 
Select Go to resource from the ANZSoilML WFS URL

_**Expected Result:**_
1-  Go to resource xml is loaded
2- The xml file contains a structure that includes:
   - <om:featureOfInterest>
   - <om:OM_Observation gml:id=
   - <gsmlla:AnalyticalProcess gml:id=

