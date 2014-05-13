Security within Motown can be seen at three levels:

- Authentication on JSON REST API's
- Authorization on Motown core
- Authorization of add-ons (currently not implemented)

## Authentication on JSON REST API's

Motown does not come with a default mechanism to enable authentication on JSON REST API's. The configuration samples do come with a sample on how it could be implemented. As these samples are for demonstration purposes only it should be mentioned not to use the authentication code in live environments and should just be used to demonstrate a concept.

## Authorization on Motown core

The Motown core has a mechanism that checks if a certain user is allowed to execute a certain command on a charging station. 

The [Operator API](Operator API) provides a mechanism to grant and revoke permissions.

## Authorization of add-ons

At the moment there is no authorization on Add-On level. Due to the fact that the Add-Ons primarily will be running in a controlled environment, this will not be necessary by default. 
For future use, each Add-On provides an IdentityContext containing an Add-On identifier.