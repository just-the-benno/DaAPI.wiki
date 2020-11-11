# Benefits of DaAPI

DaAPI is simple to use and easy to integrete DHCPv6 server, developed with the needs of small ISPs in mind. The unique [scope hiearchay](scope-hierarchy.md) concept which is esay to learn, yet powerful, make it very comfortable to assign each customer (or devices) an IPv6 address and prefix. 

## Easy to configure
WIth DaAPI there is no need to learn and understand a configuration syntax or file. You can't even create a configuration file. DaAPI (at it's core only an API) comes with an web interface. The web interface is a modern and comfortable way to configure DaAPI. Besides, it is a convient way to get information about leases, incoming and the operational performannce of DaAPI. 

## No need for restarting the process
Other DHCP server, usally the ones with configuration files, need to be restarted as soon as a configuration changes is needed. With DaAPI configuration changes are immidialty reflected. If you change for instance the [preferred lifetime of a scope](scope-properties.md) of a scope, the incoming request will be answered with the new parameter value. The same stays true, if a scope is deleted

## Easy to run
> Currently, you need to build DaAPI by your own. Allthought, this task is not very complicated, it is still not as easy as it could be. Providing compiled versions is on the [roadmap](roadmap.md). For more inforamtion about the build process have a look at the [project readme file](https://github.com/just-the-benno/DaAPI#install-and-get-started).

DaAPI, as a [.NET Core](https://dotnet.microsoft.com/) application, is cross platform capable and can run on Windows, Mac and Linux. (A list of support platform is available [here](https://github.com/dotnet/core/blob/master/release-notes/3.1/3.1-supported-os.md)). 

It can be compiled as a self containing app, where the runtime is included in the app itself or can run on a preinstalled runtime. When the runtime is included, just a "double click" is needed to start DaAPI. Either way, DaAPI have no other dependencies and can run without connecting to SQL Server or comparable infrastructure. So, you can run it and test it, if it suits your purpose. After that you can fine tune it, to your enviroment, like using different URLs, an external authentication serivce, or a SQL database for storing the data or run it as a background process.

On the [roadmap](roadmap.md), is a tasks to create DaAPI as a docker image. So after testing, it is easy to integrate DaAPI in a cluster enviroment. An easy to use helm chart will be provided as well. 

## A modern API to interact with other systems
DaAPI is designed in a API first manner. The integrated web appliaction only consumes the API. This approach allows DaAPI to be integrated by other systems seamlessly. Have a look at the  [API](api.md) documentation.  

DaAPI uses an OpenId based authentication flow. While providing a  simple authentication service to work out of the box, you can hook DaAPI into an existing OpenId authentication system. This is described in more detailed in the article [Authentication with OpenId](authentication-with-openid.md). 

## An integrated notification system
>At the current stage, the built-in notification system can only archive one very particular job. However, the next major release, will include more generic actors, more triggers and conditions. To find out more about upcoming features, have a look at the [Roadmap](roadmap.md). 

DaAPI has intergrate a powerful and cusomtizible notifications systems. Based on certain events, like renew of assigned addresses and conditions, actions like firing a Webhooks or starting of a script, can be triggered. 

