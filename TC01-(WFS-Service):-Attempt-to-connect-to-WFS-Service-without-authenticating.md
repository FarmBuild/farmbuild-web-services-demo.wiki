**Summary:**
Using a web browser, attempt to connect to the WFS service without authenticating

**Type:** 
Automated via end to end test

**Environment:** 
Dev environment

**Description:** 
The WFS service requires user to register beforehand.  Unregistered user must not be allowed to connect to this service.  

**Pre-Condition:**

**Steps to Complete:**
Step 1. User types the WFS url into a web browser and hit 'Enter'

**Expected Result:**
User is presented with Error 403: Forbidden Access message.