Draft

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

`- (nullable MSALAccount *)accountForUsername:(nonnull NSString *)username error:(NSError * _Nullable __autoreleasing * _Nullable)error;`

This API will read both MSAL's and ADAL's cache and find the account by ADAL userId (UPN). 
If account is found, developer should use the account to perform silent token acquisition. First silent token acquisition will effectively "upgrade" the account and developer will get MSAL compatible account identifier in MSAL result (`homeAccountId`). After that, only `homeAccountId` should be used for following account lookups through following API:

`- (nullable MSALAccount *)accountForHomeAccountId:(nonnull NSString *)homeAccountId error:(NSError * _Nullable __autoreleasing * _Nullable)error;`

Although it's possible to continue using ADAL's userId for all operations in MSAL, since userId is based on UPN, it's subject to multiple limitations that result in bad user experience (e.g. user has to sign in again if UPN changes). Therefore, it's highly advisable for all apps to be using non displayable `homeAccountId` for all operations.

You can read more about [cache state migration here](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSO-between-ADAL-and-MSAL-based-apps)

#### SSO with other SDKs

MSAL Objective-C can have SSO through unified cache format with following SDKs:
1. ADAL Objective-C 2.7.x+
2. MSAL.NET for Xamarin 2.4.x+
3. ADAL.NET for Xamarin 4.4.x+

#### AcquireToken interactively vs AcquireToken silent and AD_PROMPT_AUTO

MSAL introduced a few calling pattern changes over ADAL.

- Similarly to ADAL, acquireTokenSilent call always results in a silent request that either succeeds or fails
- Differently from ADAL, acquireToken call always results in an interactive request. Interactive request means that user will be presented with some kind of a UI either through web view or transition to broker. Depending on SSO state inside webview/broker, user might or might be not prompted to enter credentials. 
- In ADAL acquireToken with AD_PROMPT_AUTO would first attempt to perform silent token acquisition, and only show UI if silent request failed. In MSAL, this logic can be achieved by first calling acquireTokenSilent and only calling acquireToken if silent acquisition fails. This allows developers to customize user experience before starting interactive token acquisition.  

#### Error handling

MSAL is attempting to provide better clarity over errors that can be handled in runtime and errors that should result in a generic error message for the end user. There's a very limited number of errors that developer is expected to handle:

* MSALErrorInteractionRequired: The user must perform an interactive request. This can be caused by a multitude of reasons including expired auth session or additional auth requirements.
* MSALErrorServerDeclinedScopes: The request was not fully completed and some scopes were not granted access to. This can be caused by a user declining consent on certain scopes.

More info about MSAL error handling can be found [here](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Error-Handling)

#### Broker support

MSAL provides support for AAD authentication brokers starting with version 0.3.0. 
AAD authentication brokers enable support for conditional access scenarios.

Please follow next steps to enable broker for your application:
1. Register a broker compatible Redirect URI format for the application. Broker compatible Redirect URI format is `msauth.<app.bundle.id>://auth`. Please replace `<app.bundle.id>` with your application's bundle ID. If you're migrating from ADAL and your application was already broker capable, there's nothing extra you need to do. Your previous Redirect URI is fully compatible with MSAL.
2. Add your application's redirect URI scheme to your info.plist file. For the default MSAL Redirect URI, it will be in the format of `msauth.<app.bundle.id>`. 

```
<key>CFBundleURLSchemes</key>
<array>
    <string>msauth.<app.bundle.id></string>
</array>
```

3. Add following schemes to your app's Info.plist under LSApplicationQueriesSchemes:

```
<key>LSApplicationQueriesSchemes</key>
<array>
     <string>msauth</string>
     <string>msauthv2</string>
</array>
```

4. You will need to add the following to your AppDelegate.m file:

```
- (BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options`
{
    return [MSALPublicClientApplication handleMSALResponse:url sourceApplication:options[UIApplicationOpenURLOptionsSourceApplicationKey]];
}
```

More information about AAD authentication brokers and MSAL can be found [here](TODO, add link)

#### B2B (Business to business)

In ADAL Objective-C developer was required to create a separate instance of ADAuthenticationContext for each tenant that the app was requesting tokens for. This is no longer a requirement in MSAL, where developer can create a single instance of MSALPublicClientApplication and use it for any AAD cloud and organization by specifying a different authority for acquireToken and acquireTokenSilent calls. 

#### Intune MAM SDK

If you're using [Intune MAM SDK](https://docs.microsoft.com/en-us/intune/app-sdk-get-started) in your app, you'll need to update to the [TODO - add version](https://docs.microsoft.com/en-us/intune/app-sdk-get-started) version of Intune MAM SDK in order to support MSAL.

#### Co-existence with ADAL Objective-C in the same app 

ADAL Objective-C starting with version 2.7.0 cannot coexist with MSAL in the same application.
The reason for it is that both ADAL and MSAL use same common functionality and share a lot of code. 
However, Objective-C doesn't have support for namespaces, so if you try to have both ADAL and MSAL frameworks in your application, if there're two instances of the same class, there's no guarantee which one will get picked. 

If both SDKs are using same version of the conflicting class, your app will likely just get a warning, but still work. However, if it's a different version, your app might experience unexpected crashes that are difficult to catch. 

Due to those reasons, we don't support running ADAL and MSAL in the same production application.
However, if you're just testing and migrating your users from ADAL Objective-C to MSAL Objective-C, you can continue using [ADAL Objective-C 2.6.10 - TODO create release](https://github.com/AzureAD/azure-activedirectory-library-for-objc/releases/tag/2.6.10). Please note that it's the only version that works with MSAL in the same application. There'll be no new feature updates for this ADAL version, so it should be only used for migration and testing purposes. Your app shouldn't rely on this ADAL version co-existing with ADAL long term, as that's not something we officially support.

#### Practical migration steps

##### App registration and migration to MSAL

No changes are required to your existing AAD application to switch to MSAL. 
However, if your ADAL based application didn't support brokered authentication, you'll need to register a new Redirect URI for the application to switch to MSAL.

The Redirect URI should be in the following format: `msauth.<app.bundle.id>://auth`. Please replace `<app.bundle.id>` with your application's bundle ID. The Redirect URI needs to be specified in the [Azure Portal - TODO: add link to the new experience](https://portal.azure.com/#home)

Additionally, to support cert-based authentication a second Redirect URI needs to be registered in your application and the Azure portal in the following format `msauth://code/<broker-redirect-uri-in-url-encoded-form>`
ex: msauth://code/msauth.com.microsoft.mybundleId%3A%2F%2Fauth

If you wish to add support for incremental consent, you can check a list of the APIs and permissions that your app is configured to request access to in your app registration under "API permissions" tab.

##### Add MSAL to your app either using Carthage, CocoaPods or Git submodule

You can add MSAL SDK to your app using your preferred package management tool. See [detailed instructions here](https://github.com/AzureAD/microsoft-authentication-library-for-objc#installation). 

##### Update your app's Info.plist file

Add your application's redirect URI scheme to your info.plist file if it's not already there (for ADAL broker compatible apps it should be already done, so skip this step). For the default MSAL Redirect URI, it will be in the format of `msauth.<app.bundle.id>`. 

```
<key>CFBundleURLSchemes</key>
<array>
    <string>msauth.<app.bundle.id></string>
</array>
```

Add following schemes to your app's Info.plist under LSApplicationQueriesSchemes:

```
<key>LSApplicationQueriesSchemes</key>
<array>
     <string>msauth</string>
     <string>msauthv2</string>
</array>
```

(If you already have msauth declared, only add msauthv2).

##### Update your AppDelegate code

You will need to add the following to your AppDelegate.m file:

```
- (BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options`
{
    return [MSALPublicClientApplication handleMSALResponse:url sourceApplication:options[UIApplicationOpenURLOptionsSourceApplicationKey]];
}
```
This will allow MSAL handle responses from broker and web component.
Note that this wasn't necessary in ADAL since it "swizzled" app delegate methods automatically. However, we wanted to avoid doing that error prone operation in MSAL and give application more control.

##### Create MSALPublicClientApplication and switch to its acquireToken and acquireTokeSilent calls

You can create MSALPublicClientApplication using following code:

```
    NSError *error = nil;
    MSALPublicClientApplication *application =
    [[MSALPublicClientApplication alloc] initWithClientId:@"<your-client-id-here>"
                                                    error:&error];
```

After that, call account management API to see if there're any accounts in cache:

```
NSError *error = nil;
MSALAccount *account = [application accountForHomeAccountId:accountIdentifier error:&error];
```

or read all of the accounts:
```
NSError *error = nil;
NSArray<MSALAccount *> *accounts = [application allAccounts:&error];
```

If account is found, call MSAL acquireTokenSilent API:

```
[application acquireTokenSilentForScopes:@[@"resource/.default"]
                                     account:account
                             completionBlock:^(MSALResult *result, NSError *error)
    {
        if (!error)
        {
            NSString *accessToken = result.accessToken;
            // Use your token
        }
        else
        {
            // Check the error
            if ([error.domain isEqual:MSALErrorDomain] && error.code == MSALErrorInteractionRequired)
            {
                // Interactive auth will be required
            }
            
            // Other errors may require trying again later, or reporting authentication problems to the user
        }
    }];
```