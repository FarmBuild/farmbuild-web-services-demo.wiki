**Summary:**
Using Javascript client, go through authentication and connect to the WFS service 

**Type:** 
Automated via protractor

**Environment:** 
Dev environment

**Description:** 
The user is able to perform authentication and connect to the WFS service   

**Pre-Condition:**

**Steps to Complete:**
Step 1. User enters input values into 'URL', 'Username', and 'Password' fields of the test page and clicks 'Connect' button

**Expected Result:**
1. User can view results from the WFS Service in JSON format.
2. Confirm that a FeatureCollection attribute exist in the response.
3. Confirm that a coordinate exist such as 143.90418400600004, -36.02222587199998.