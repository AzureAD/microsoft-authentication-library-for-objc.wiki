The Objective-C Microsoft Authentication Library (MSAL) is an Auth SDK that can be used to seamlessly integrate authentication into your app and give access to the entire Microsoft ecosystem. 

This platform allows you to easily target several identities including Azure AD (Work and School accounts), Microsoft account (Outlook.com, hotmail.com, and several others), or Azure AD B2C (Social and Local accounts). 
Your app will then have access to the entire set of Microsoft cloud APIs including the Microsoft Graph, Office 365, Azure, and any API you want to protect.  

The wiki is intended to document common patterns, error handling & debugging best practices, extra library functionality (e.g. logging, telemetry), and any active bugs or common issues with known mitigations. If you're looking for more help getting started with Azure AD, Microsoft Accounts, or Azure AD B2C, check out the full [Microsoft identity platform docs](https://aka.ms/aaddev). If you're looking for more info about the Microsoft Graph API, check out the [Microsoft Graph docs](https://graph.microsoft.io).

This wiki will be evolving over time. If you have a question about MSAL SDK, found an error in the documentation or need a recommendation on, please create a [Github issue](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues) with the details!

### Getting started with MSAL iOS
- [Home](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki)
- [Register your app](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-register-an-app)
- Getting Started(coming soon) 
- [MSAL Code Sample](https://docs.microsoft.com/en-us/azure/active-directory/develop/tutorial-v2-ios)
- [Single Sign-on (SSO)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Single-Sign-on-(SSO))
- [Error Handling](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Error-Handling)

### Configure, Build, Test, Deploy
- [Installation](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Installation)
- [Configuring your app](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Configuring-your-app)
- [Targeting different identity types](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Authority-configuration-(B2C,-AD-FS,-sovereign,-guest-users))
- Testing (coming soon)
- Contributing test cases (coming soon)
- Debugging & Network traces (coming soon)
- Production Checklist (coming soon)

### Advanced Topics
- Architecting your Mobile app (coming soon)
- [Customizing Browsers and WebViews](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Supported-web-content-technologies-in-MSAL)
- [Logging](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Logging)
- [Sovereign clouds](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Authority-configuration-(B2C,-sovereign,-guest-users)#sovereign-clouds)
- [B2C](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Authority-configuration-(B2C,-sovereign,-guest-users)#b2c)
- Auth Telemetry (coming soon)
- Auth brokers, Conditional Access, and Certificate-Based Auth (coming soon)
- Best Practices (coming soon)

### Getting Help, Common Issues, and FAQ
- General Auth Help (coming soon)
- MSAL questions, bugs and issues (coming soon)
- [Redirect URIs](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Redirect-Uris-in-MSAL)
- [Token Cache](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Token-cache-and-cross-app-SSO-in-MSAL)
- [Requesting individual claims](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Requesting-custom-claims)
- [Keychain cache](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS)
- [SSL issues](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSL-issues)

### Migrating
- [ADAL to MSAL](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Migrating-from-ADAL-Objective-C-to-MSAL-Objective-C)

### News
- [Releases](https://github.com/AzureAD/microsoft-authentication-library-for-objc/releases)
- Roadmap (coming soon)

### Other Resources 
- Reference Documentation (coming soon)
- Other Code Samples (coming soon)
- Microsoft identity platform developer guide (coming soon)
- Other Auth libraries (coming soon)

## Common Problems

[SSL issues (-1200 and other NSURLErrorDomain errors)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSL-issues)

[Failed to set item into keychain (-34018 error)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS)

[Cache not persisted. User needs to sign in every time.](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS)

[MSAL keeps returning SSL errors in iOS 9 and later](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/MSAL-keeps-returning-SSL-errors-in-iOS-9-and-later)