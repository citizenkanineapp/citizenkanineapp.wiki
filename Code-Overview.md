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

* `Tools` is a utility module adapted from a provided QBO oauth2.0 SDK for node. Contains methods for refreshing QBO authentication endpoints, checking and refreshing access tokens, token session storage, etc. Called in server endpoints with `quickbooks.<route>.router.js` filenames.

[./server/routes/quickbooks.auth2.router.js](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/server/modules/tools.js)

1) User selects either the 'connect to quickbooks', 'quickbooks sync' or 'create QBO invoices' buttons
2) Client app redirects to the [/connect_handler](https://github.com/citizenkanineapp/citizenkanineapp/blob/5f905ad7eeb3ba8fbf75f71cdf256c65cff26778/server/routes/quickbooks.oauth2.router.js#L13) endpoint.
3) The `/connect_handler` endpoint uses `tools` to construct and external, intuit oauth2 authorization URI, and then Redirects the request to that uri.

![image](https://github.com/user-attachments/assets/47cce5ef-54e0-4076-be13-5ef283c444fc)

4) This brings you to the external the QBO login-screen that you will encounter. The redirected request contains a callback URI, which routes the request *back* to this server destination at `\callback`. This redirect API must be identified in the QBO daemon app. [see here](https://github.com/citizenkanineapp/citizenkanineapp/wiki/Production-Deployment#to-view-uri-callbacks-navigate-to-ck-app----settings----redirect-uri)

![image](https://github.com/user-attachments/assets/b980e837-fa70-4a59-bf5f-981a8d9fa664)

5) `\callback` automatically re-routes teh user to the 'clients' view on the desktop, even they initiated the QBO connection via the invoice view.

SOME MORE DETAILS I DON"T WANNA DEAL WITH RN

acquire access token, and [config.json](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/config.json) to acquire Intuit API endpoint.

![image](https://github.com/user-attachments/assets/f3ad30b5-98b5-431e-9e88-9bbbce86b3dc)

IF Access token is out-of-date, `/connect_handler` 

SEE [.env-cmdrc](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/.env-cmdrc#L2); [quickbooks.saga.js](https://github.com/citizenkanineapp/citizenkanineapp/blob/main/.env-cmdrc#L2)

