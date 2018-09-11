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