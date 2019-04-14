## High level changes

Microsoft Azure Active Directory Authentication Library ([ADAL Objective-C](https://github.com/AzureAD/azure-activedirectory-library-for-objc)) was created to work with the Azure Active Directory v1.0 endpoint. 

The Microsoft Authentication Library (MSAL) is meant to work with the Microsoft Identity platform (also known as Azure Active Directory v2.0 endpoint).

Microsoft Identity platform has a few key differences with Azure Active Directory v1.0 endpoint. 

#### Who can sign in?

* The v1.0 endpoint supports only work and school accounts
* The Microsoft identity platform endpoint supports work and school accounts from Azure AD and personal Microsoft accounts (MSA), such as hotmail.com, outlook.com, and msn.com, to sign in.

#### Standards compliance

* The Microsoft Identity Platform endpoint is built in compliance with OAuth 2.0 and OIDC standards.

#### Incremental and dynamic consent

* Azure Active Directory v1.0 endpoint requires all permissions to be declared in advance on the application registration. This means those permissions are **static**. 
* The Microsoft Identity Platform endpoint supports requesting permissions dynamically. This means app can ask for a bare minimum of permissions upfront and requesting more over time when you add additional app functionalities. 

#### You can read more about Azure Active Directory v1.0 and the Microsoft Identity Platform differences [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/azure-ad-endpoint-comparison)

## ADAL and MSAL programming model changes

The public API of MSAL SDKs reflects a few key differences between Azure Active Directory endpoints. 

#### ADAuthenticationContext vs MSALPublicClientApplication

ADAuthenticationContext was the first object to create in all ADAL scenarios. Developer had to create a new instance of ADAuthenticationContext for each combination of an AAD cloud and a tenant (authority). Same ADAuthenticationContext could be used to get tokens for multiple public client applications.

In MSAL, the main object to interact with is MSALPublicClientApplication which is modeled after [OAuth 2.0 Public Client](https://tools.ietf.org/html/rfc6749#section-2.1). It means that one instance of MSALPublicClientApplication can be used to interact with multiple AAD clouds and tenants without a need to create new instance every time. For most apps, only one instance of MSALPublicClientApplication should be sufficient.

#### Scopes vs resource

When requesting tokens from Azure Active Directory v1.0 endpoint, developer had to provide a *resource* identifier. A resource can define a number of scopes or oAuth2Permissions that it understands, allowing client apps to request tokens from that resource for a certain set of scopes. 

In MSAL, the way how client requests a certain set of scopes has changed. Instead of providing a single resource identifier, developer needs to provide a set of scopes. 

A scope is generally represented by a resource identifier followed by a permission name (resource/permission, e.g. https://graph.windows.net/directory.write)

There're two ways to provide scopes in MSAL:

1. Provide an exact list of permissions that your apps needs:
e.g. `@[@"https://graph.windows.net/directory.read", @"https://graph.windows.net/directory.write"]` 

In this case, app needs directory.read and directory.write permissions for a certain functionality. End user will be asked for a consent for those two permissions if user hasn't consented to them yet. Application might receive additional permissions that end user has already consented for the application. End user will only be prompted to consent for new permissions. 

2. Use `/.default` scope

This is a built-in scope for every application that refers to the static list of permissions configured on the application registration. Requesting this scope provides the same functionality as the v1.0 endpoint through resource parameter, and is therefore useful for migrating apps from ADAL to MSAL. 

In order to use `/.default` scope, append `/.default` string to your resource identifier (e.g. `https://graph.microsoft.com/.default`. Please note that if your resource ends with a slash (`/`), you should still append `/.default` string with a starting slash. This means that the resulting scope will have a double slash in it.

You can read more information about using this scope [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent#the-default-scope)

#### Supporting different web view types/browsers

ADAL Objective-C only supported UIWebView for iOS and WebView for macOS. MSAL for iOS supports multiple technologies in displaying web content when requesting an authorization code. By default, MSAL will use [ASWebAuthenticationSession](https://developer.apple.com/documentation/authenticationservices/aswebauthenticationsession?language=objc) on iOS 12+ devices, which is Apple recommended web component for authentication, and provides SSO benefits through cookie sharing. 

However, depending on the desired end user experience and app requirements, developer may choose a different web component. See detailed documentation on supported web view types [here](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Supported-web-content-technologies-in-MSAL).

When migrating from ADAL Objective-C to MSAL, WKWebView will provide the most similar end user experience with ADAL's UIWebView on iOS.

#### Account management APIs

As a result of ADAL acquireToken and acquireTokenSilent calls, developer would get ADUserInformation object which holds a list of claims from the `id_token` that's representing account being authenticated. Additionally, ADUserInformation also returned `userId` property that was generally based on `upn` claim. After initial interactive token acquisition, ADAL expected developer to provide `userId` in all silent calls. 

ADAL didn't provide an API to retrieve `known user identities` at a later point and relied on developer saving and managing those accounts. 

Similarly to ADAL, MSAL returns account information which holds a list of claim from the `id_token` in its result object (MSALResult). However, MSAL also provides a set of APIs that allows listing all accounts known to MSAL SDK at a later point without having to perform token acquisition. MSAL also provides a set of APIs to remove accounts, which effectively marks that account as not accessible to the app. After account removal, next token acquisition will fail and request user to perform interactive token acquisition. Account removal only applies to the client application that initiated it, and will not remove account from other apps running on the device, nor from system browser. 

Additionally, MSAL also returns account identifier that can be used to request a token silently at a later point. However, the account identifier is not displayable and is opaque to the app (`homeAccountId`). 

#### Cache migration

When migrating from ADAL Objective-C SDK, application would normally have ADAL's `userId` stored and it doesn't have `homeAccountId` required by MSAL. As a one time migration step, developer can query MSAL account by ADAL's userId through following API:

`- (nullable MSALAccount *)accountForUsername:(nonnull NSString *)username`
                                       `error:(NSError * _Nullable __autoreleasing * _Nullable)error;`

This API will read both MSAL's and ADAL's cache and find the account by ADAL userId (UPN). 
If account is found, developer should use the account to perform silent token acquisition. First silent token acquisition will effectively "upgrade" the account and developer will get MSAL compatible account identifier in MSAL result (`homeAccountId`). After that, only `homeAccountId` should be used for following account lookups through following API:

`- (nullable MSALAccount *)accountForHomeAccountId:(nonnull NSString *)homeAccountId_`
                                            `_error:(NSError * _Nullable __autoreleasing * _Nullable)error;`

Although it's possible to continue using ADAL's userId for all operations in MSAL, since userId is based on UPN, it's subject to multiple limitations that result in bad user experience (e.g. user has to sign in again if UPN changes). Therefore, it's highly advisable for all apps to be using non displayable `homeAccountId` for all operations.

You can read more about [cache state migration here](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSO-between-ADAL-and-MSAL-based-apps)

#### SSO with other SDKs

MSAL Objective-C can have SSO through unified cache format with following SDKs:
1. ADAL Objective-C 2.7.x+
2. MSAL.NET for Xamarin 2.4.x+
3. ADAL.NET for Xamarin 4.4.x+

#### AcquireToken interactively vs AcquireToken silent and AD_PROMPT_AUTO

#### Error handling

#### Intune MAM SDK

#### Co-existence with ADAL in the same app 

#### Migration steps

#### Cache migration

#### AcquireToken interactively vs AcquireToken silent and AD_PROMPT_AUTO

#### Error handling

#### Intune MAM SDK

#### Co-existence with ADAL in the same app 

#### Migration steps