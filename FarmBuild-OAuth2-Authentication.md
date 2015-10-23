<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Authentication](#authentication)
    - [OAuth2 Endpoint](#oauth2-endpoint)
    - [OAuth2 Header](#oauth2-header)
    - [OAuth2 Parameters](#oauth2-parameters)
        - [Example](#example)
    - [OAuth2 Response](#oauth2-response)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Authentication
FarmBuild Soil Areas service implements OAuth2 authentication mechanism and requires a token for connection.  This token can be obtained from the FarmBuild identity server by passing in a valid ClientId and ClientSecret, which are provided as part of the registration process.  An additional parameter called Scope is also required.  To learn more about OAuth2, you can download the specification at http://oauth.net/2/

Currently, the only supported scope in FarmBuild is SOIL_AREA_SERVICES.  Please note that scope name is case sensitive.

#### OAuth2 Endpoint
The following endpoint is used to access the FarmBuild Identity Server

https://oauth-fb.agriculture.vic.gov.au/core/connect/token

#### OAuth2 Header
The OAuth2 standard uses the following content type

Content-Type: application/x-www-form-urlencoded

#### OAuth2 Parameters
The following OAuth2 parameters are needed for the body of the token POST request:
* grant_type
* client_id
* client_secret
* scope

###### Example

![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/authentication_token.png)

#### OAuth2 Response
The response returned contains an authorization access token. 


![](https://raw.githubusercontent.com/FarmBuild/farmbuild/gh-pages/images/farmbuild-web-services-demo/access_token.png)

