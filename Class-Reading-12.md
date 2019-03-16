# OAuth2

* The Third-Party Application: "Client" - The client is the application that is attempting to get access to the user's account.The client needs a permission from the user in order to access the account.

* The API: "Resource Server"
The resource server is the API server used to access the user's information.

* The Authorization Server
This is the server that presents the interface where the user approves or denies the request.

* The User: "Resource Owner"
The resource owner is the person who is giving access to some portion of their account.

## Creating an App
* Before using Oauth you must register your app.When registering a new app, you usually register basic information such as application name, website, a logo, etc.

* Redirect URIs
The service will only redirect users to a registered URI, which helps prevent some attacks.

## Web Server Apps
Web server apps are the most common type of application you encounter when dealing with OAuth servers.

## Single-Page Apps
* Single-page apps (or browser-based apps) run entirely in the browser after loading the source code from a web page. 

* Since the entire source code is available to the browser, they cannot maintain the confidentiality of their client secret, so the secret is not used in this case.

## Mobile Apps
* Like browser-based apps, mobile apps also cannot maintain the confidentiality of a client secret.