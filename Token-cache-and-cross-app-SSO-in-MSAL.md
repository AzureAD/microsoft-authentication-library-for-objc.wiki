Token caching is an essential functionality of MSAL SDK. When MSAL signs user in or refreshes the token, it will try to write cached tokens into iOS keychain.

Currently, if the cache write operation fails, MSAL will return an error to the developer "Failed to set item into keychain". 

## Configuring iOS keychain

MSAL will use the "com.microsoft.adalcache" access group by default. This is the shared access group used by both MSAL and ADAL SDKs and ensures the best SSO experience between multiple apps from the same publisher.

In order to use the default keychain access group, you need to add the "com.microsoft.adalcache" keychain group into your app's entitlement. You can do so under Project settings -> Capabilities -> Keychain sharing

Advanced keychain configuration options and diagnostics are described [here](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Keychain-on-iOS).

## SSO between multiple apps

MSAL supports SSO sharing through iOS keychain access groups. 

To enable SSO across applications you own you need to do the following:

1. Ensure all your applications user the same Client ID or Application ID.
2. Ensure that all of your applications share the same signing certificate from Apple so that you can share keychains
3. Request the same keychain entitlement for each of your applications.
4. Tell the MSAL SDKs about the shared keychain you want us to use.

#### Using the same Client ID / Application ID for all the applications in your suite of apps
In order for the Microsoft Identity platform to know that it's allowed to share tokens across your applications, each of your applications will need to share the same Client ID or Application ID. This is the unique identifier that was provided to you when you registered your first application in the portal.

You may be wondering how you will identify different apps to the Microsoft Identity service if it uses the same Application ID. The answer is with the **Redirect URIs**. Each application can have multiple Redirect URIs registered in the onboarding portal. Each app in your suite will have a different redirect URI. An example of how this looks is below:

App1 Redirect URI: `msauthcom.contoso.mytestapp1://auth`

App2 Redirect URI: `msauthcom.contoso.mytestapp2://auth`

App3 Redirect URI: `msauthcom.contoso.mytestapp3://auth`

....

These are nested under the same client ID / application ID and looked up based on the redirect URI you return to us in your SDK configuration.

```
+-------------------+
|                   |
|  Client ID        |
+---------+---------+
          |
          |           +-----------------------------------+
          |           |  App 1 Redirect URI               |
          +----------^+                                   |
          |           +-----------------------------------+
          |
          |           +-----------------------------------+
          +----------^+  App 2 Redirect URI               |
          |           |                                   |
          |           +-----------------------------------+
          |
          +----------^+-----------------------------------+
                      |  App 3 Redirect URI               |
                      |                                   |
                      +-----------------------------------+

```

*Note: The format of redirect uris must be compatible with MSAL support format, which is documented in our [Wiki](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/Redirect-uris-in-MSAL#msal-redirect-uri-requirements)*

#### Create keychain sharing between applications
Enabling keychain sharing is beyond the scope of this document and covered by Apple in their document [Adding Capabilities](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/AddingCapabilities/AddingCapabilities.html). What is important is that you decide what you want your keychain to be called and add that capability across all your applications.

When you do have entitlements set up correctly you should see a file in your project directory entitled `entitlements.plist` that contains something that looks like the following:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>keychain-access-groups</key>
    <array>
        <string>$(AppIdentifierPrefix)com.myapp.mytestapp</string>
        <string>$(AppIdentifierPrefix)com.myapp.mycache</string>
    </array>
</dict>
</plist>
```

Once you have the keychain entitlement enabled in each of your applications, and you are ready to use SSO, tell the MSAL about your keychain by configuring MSALPublicClientApplication with your keychain access group:

```
__auto_type app = [[MSALPublicClientApplication alloc] initWithClientId:clientId
                                                          keychainGroup:@"com.contoso.msalcredentials"
                                                                  error:&error];
```

> [!WARNING]
> When you share a keychain across your applications any application can delete users or worse delete all the tokens across your application. This is particularly disastrous if you have applications that rely on the tokens to do background work. Sharing a keychain means that you must be very careful in any and all remove operations through the Microsoft Identity SDKs.
> 
> 

That's it! The Microsoft Identity SDK will now share credentials across all your applications. The account list will also be shared across application instances. 

## Cross-app SSO between ADAL and MSAL based apps

There're some additional steps you might need to take to achieve cross-app SSO between ADAL and MSAL based apps.
Those are described in a separate [Wiki](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/ADAL-and-MSAL-cache-co-existence)