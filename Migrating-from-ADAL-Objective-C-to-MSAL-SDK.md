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

