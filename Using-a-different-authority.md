MSALPublicClientApplication is configured with a default authority URL of `https://login.microsoftonline.com/common`. 
`https://login.microsoftonline.com/common` is suitable for most AAD scenarios and unless you're implementing advanced scenarios or working with B2C, you shouldn't need to change it. 

## Scenarios where you might need to change the default authority

### B2C

To work with B2C, MSAL requires a different authority configuration.
B2C supports different variants of authority URL and MSAL Objective-C currently supports only one of them. 

The supported format is `https://<host>/tfp/<tenant>/<policy>`, for example `https://login.microsoftonline.com/tfp/contoso.onmicrosoft.com/B2C_1_SignInPolicy`

When your app requests a new policy, the authority URL needs to be changed, because the authority URL is different for each policy. To configure B2C application, create an instance of `MSALB2CAuthority` and pass it to the MSALPublicClientApplication. 

```
NSError *b2cError = nil;
NSURL *authorityURL = [NSURL URLWithString:@"https://login.microsoftonline.com/tfp/contoso.onmicrosoft.com/B2C_1_SignInPolicy"];

// MSALAuthority can create a correct authority instance based on the URL
// Alternatively, use specific authority class, e.g. MSALB2CAuthority
MSALAuthority *b2cAuthority = [MSALAuthority authorityWithURL:authorityURL error:&b2cError];

if (!b2cAuthority)
{
    // Handle error
    return;
}

MSALPublicClientApplication *b2cApplication =
[[MSALPublicClientApplication alloc] initWithClientId:clientId
                                            authority:b2cAuthority
                                                error:&error];

if (!b2cApplication)
{
    // Handle error
    return;
}
```

## MSALAuthority

`MSALAuthority` is a base abstract class for all authorities. 

You should not try to create instance of it, instead either create one of it's subclasses directly (AAD, ADFS, B2C) or use factory method `authorityWithURL:error:` to create subclasses from url.

Use `url` property to get NSURL representation of the authority. This property always represents "normalized authority url",
it means that we are ignoring extra parameters, path components or fragments that are not part of authority. 

## MSALAADAuthority

`MSALAADAuthority` is a subclass of `MSALAuthority`, represents AAD authority. Authority url should be in the following format, where `<port>` is optional:

`https://<host>:<port>/<tenant>`

## MSALADFSAuthority

`MSALADFSAuthority` is a subclass of `MSALAuthority`, represents ADFS authority. Authority url should be in the following format, where `<port>` is optional:

`https://<host>:<port>/adfs`

## MSALB2CAuthority

`MSALB2CAuthority` is subclass of `MSALAuthority`, represents B2C authority. Authority url should be in the following format, where `<port>` is optional:

`https://<host>:<port>/tfp/<tenant>/<policy>`