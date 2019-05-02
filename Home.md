The Objective-C Microsoft Authentication Library (MSAL) is an Auth SDK that can be used to seamlessly integrate authentication into your app and give access to the entire Microsoft ecosystem. 

This platform allows you to easily target several identities including Azure AD (Work and School accounts), Microsoft account (Outlook.com, hotmail.com, and several others), or Azure AD B2C (Social and Local accounts). 
Your app will then have access to the entire set of Microsoft cloud APIs including the Microsoft Graph, Office 365, Azure, and any API you want to protect.  

The wiki is intended to document common patterns, error handling & debugging best practices, extra library functionality (e.g. logging, telemetry), and any active bugs or common issues with known mitigations. If you're looking for more help getting started with Azure AD, Microsoft Accounts, or Azure AD B2C, check out the full [Microsoft identity platform docs](https://aka.ms/aaddev). If you're looking for more info about the Microsoft Graph API, check out the [Microsoft Graph docs](https://graph.microsoft.io).

This wiki will be evolving over time. If you have a question about MSAL SDK, found an error in the documentation or need a recommendation on, please create a [Github issue](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues) with the details!

## Getting started

[Supported web content technologies in MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Supported-web-content-technologies-in-MSAL)

[Audience configuration (B2C, sovereign, guest users)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Authority-configuration-(B2C,-sovereign,-guest-users))

[Token cache and cross app SSO in MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Token-cache-and-cross-app-SSO-in-MSAL)

[Redirect URIs in MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Redirect-URIs-in-MSAL)

[Logging](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Logging)

## Common Problems

[SSL issues (-1200 and other NSURLErrorDomain errors)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSL-issues)

[Failed to set item into keychain (-34018 error)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS)

[Cache not persisted. User needs to sign in every time.](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS)

[MSAL keeps returning SSL errors in iOS 9 and later](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/MSAL-keeps-returning-SSL-errors-in-iOS-9-and-later)