# Table of Contents

# Summary

This is trying as hard as it possibly can to not be a nightmare document.

The purpose of this wiki is to provide a map of the code so that anybody working on this can make *some* sense of how this thing works before coming to the primary developer for help.

Citizen Kanine is a React application with a Node backend and PostgreSQL database.

## oauth2.0
CK App connects to Intuit Quickbooks API using OAuth-2.0 protocols. ([QB documentation here](https://developer.intuit.com/app/developer/qbo/docs/develop/authentication-and-authorization/oauth-2.0)). 

![image](https://github.com/user-attachments/assets/eea770a4-7a41-4b25-b01b-cbd1e1e176e3)

What all happens:

* ./server/modules/tools.js

* * This 

