# Table of Contents

# Summary

This is trying as hard as it possibly can to not be a nightmare document.

The purpose of this wiki is to provide a map of the code so that anybody working on this can make *some* sense of how this thing works before coming to the primary developer for help.

Citizen Kanine is a React application with a Node backend and PostgreSQL database.

## oauth2.0
CK App connects to Intuit Quickbooks API using OAuth-2.0 protocols. ([QB documentation here](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0)). 

![image](https://github.com/user-attachments/assets/eea770a4-7a41-4b25-b01b-cbd1e1e176e3)

What all happens:

[./server/modules/tools.js](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/server/modules/tools.js)

* This is a utility adapted from a provided QBO oauth2.0 SDK for node. Contains methods for refreshing QBO authentication endpoints, checking and refreshing access tokens, token session storage, etc. Called in server endpoints with `quickbooks.<route>.router.js` filenames.

[./server/routes/quickbooks.auth2.router.js](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/server/modules/tools.js)

1) User selects 'connect to quickbooks', 'quickbooks sync' or 'create QBO invoices'. Client app redirects to this [/connect_handler](https://github.com/citizenkanineapp/citizenkanineapp/blob/5f905ad7eeb3ba8fbf75f71cdf256c65cff26778/server/routes/quickbooks.oauth2.router.js#L13) route. SEE [.env-cmdrc](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/.env-cmdrc#L2); [quickbooks.saga.js](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/.env-cmdrc#L2)

