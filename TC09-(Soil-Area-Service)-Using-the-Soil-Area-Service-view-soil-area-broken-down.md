**Summary:**
Execute the Soil Area Service and verify the JSON output is correct

**Type:** 
Automated via protractor

**Environment:** 
Dev environment

**Description:** 
Using Susan's farm data, execute the Soil Area Service to verify successful execution of the service and 

**Pre-Condition:**
Authentication has already occurred

**Steps to Complete:**
Step 1. User enters input values into 'URL', 'Username', and 'Password' fields of the test page and clicks 'Connect' button

**Expected Result:**
* User can view results from the WFS Service in JSON format.
* Confirm that a FeatureCollection attribute exist in the response.
* Confirm that a coordinate exist such as 143.90418400600004, -36.02222587199998.