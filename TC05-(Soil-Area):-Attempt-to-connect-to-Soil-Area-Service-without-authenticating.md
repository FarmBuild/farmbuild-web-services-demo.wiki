**Summary:**
Using a web browser, attempt to connect to the Soil Area service without authenticating

**Type:** 
Automated via protractor

**Environment:** 
Dev environment

**Description:** 
The Soil Area service requires user to register beforehand.  Unregistered user must not be allowed to connect to this service.  

**Pre-Condition:**

**Steps to Complete:**
Step 1. User types the Soil Area Service URL into a web browser and hit 'Enter'

**Expected Result:**
User is presented with Error 403: Forbidden Access message.