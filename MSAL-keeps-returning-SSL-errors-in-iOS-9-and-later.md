iOS 9 added App Transport Security (ATS). ATS restricts apps from accessing the internet unless they meet several security requirements including TLS 1.2 and SHA-256. It also prevents network traces that rely on self signed certs to crack SSL from working. Disabling ATS must be done in the Application's info.plist file, see documentation on the NSAppTransport info.plist key for more information.

Also see:
[SSL issues (-1200 and other NSURLErrorDomain errors)](https://github.com/AzureAD/microsoft-authentication-library-for-objc/wiki/SSL-issues)