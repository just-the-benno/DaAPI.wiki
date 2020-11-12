# Authentication with OpenID

DaAPI uses OpenId to authenticate users, both the web application as the API endpoints.

DaAPI is shiped with a built-in OpenID compactible server, thanks to [IdentityServer4](https://github.com/IdentityServer/IdentityServer4). This server can be replaced by another one.

> Currenlty, there is no way to archive this via a central configuration file or command line parameters. You need to changes files manuelly. However, providing an easy way is on our [roadmap](roadmap).

## Scope
DaAPI assumes that that a valid token has the scope "daapi". Make sure, that the OpenID server issues a token with the scope "daapi". 

## Configuring the API

The "appsettings.json" in the project directory "DaAPI.Host" has a configuration section for ["OpenIdConnectOptions"](https://github.com/just-the-benno/DaAPI/blob/289a22588e3c59f134f2f24670f078e37ab7587a/src/DaAPI.Host/appsettings.json#L7 
). Here you can change it to another external server. Set the value ["IsSelfHost"](https://github.com/just-the-benno/DaAPI/blob/289a22588e3c59f134f2f24670f078e37ab7587a/src/DaAPI.Host/appsettings.json#L9 
) to false, to skip the user initiale phase during setup.

> The appsetting.json will be part of the application. Hence, you can change this file either before compilation or later, before starting the application. 

## Configuration the web application

The web application uses a seperate confiuration file. The file is not "embedded" into the application istelf. It is requested from the server, hosting the application. The file is found in the ["DaAPI/src/DaAPI.App/wwwroot/_configuration/OidcClientConfig.json"](https://github.com/just-the-benno/DaAPI/blob/master/src/DaAPI.App/wwwroot/_configuration/OidcClientConfig.json). You can change the ulrs based on your needs.

> The API part and and the web application part, could be hosted on two different instances. However, the default build process, use one instance to serve both needs.
> If you want to change the urls before build, this will be reflected in your output. If you build first, go into the publsh directory  wwwroot/_configuration/OidcClientConfig.json to make your changes.
>
> ![an easy way to edit the files is after publish stage in the publish folder](images/Authentication-With-OpenID-change-of-files-after-publishing.png)  



