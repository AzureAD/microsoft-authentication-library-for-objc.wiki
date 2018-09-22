Token caching is an essential functionality of MSAL SDK. When MSAL signs user in or refreshes the token, it will try to write cached tokens into iOS keychain. App needs to configure its entitlements correctly, so that MSAL can write cached tokens to iOS keychain. 

You can learn more about keychain access groups in [Apple documentation](https://developer.apple.com/documentation/security/keychain_services/keychain_items/sharing_access_to_keychain_items_among_a_collection_of_apps?language=objc)

## Default keychain access group

MSAL will use the "com.microsoft.adalcache" access group by default. This is the shared access group used by both MSAL and ADAL SDKs and ensures the best SSO experience between multiple apps from the same publisher. 

In order to use the default keychain access group, you need to add the "com.microsoft.adalcache" keychain group into your app's entitlement. You can do so under **Project settings** -> **Capabilities** -> **Keychain sharing**

## Custom keychain access group

If you'd like to use a different keychain access group, you can pass your custom group when creating MSALPublicClientApplication:

```
- (id)initWithClientId:(NSString *)clientId
         keychainGroup:(NSString *)keychainGroup
                 error:(NSError * __autoreleasing *)error;
```

e.g.
```
__auto_type app = [[MSALPublicClientApplication alloc] initWithClientId:clientId
                                                          keychainGroup:@"com.contoso.msalcredentials"
                                                                  error:&error];
```

## Disable keychain sharing

If you don't want to use any keychain access group and share SSO state between multiple apps, you can disable keychain sharing by passing "nil" as your keychainGroup. 

```
__auto_type app = [[MSALPublicClientApplication alloc] initWithClientId:clientId
                                                          keychainGroup:nil
                                                                  error:&error];
```

## -34018 Failed to set item into keychain errors

This normally indicates that keychain hasn't been configured correctly. Please make sure that the keychain access group that has been configured in MSAL matches the ones configured in entitlements.