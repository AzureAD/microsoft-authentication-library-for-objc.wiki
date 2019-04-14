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