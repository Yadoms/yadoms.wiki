This [new web client](https://github.com/Yadoms/yadoms-ui) (still in development, not yet released), is based on the famous Angular framework.

Setup development environment
======

First get the new client sources by cloning [this repo](https://github.com/Yadoms/yadoms-ui).

You can use several development environments to edit this client, here are the setup of some of these dev-env.

Webstorm
----
Here is how to set-up your dev-env based on Webstorm under Windows.

# download the packages
* [node.js](https://nodejs.org/en/download/current)
* [Webstorm](https://www.jetbrains.com/webstorm/download/#section=windows)

# Installation
* install node.js, let default options (particularly the option setting node.js in the system path)
* Install Webstorm

# Start the client
1. Open the project (targeting the yadoms-ui repo) from Webstorm.
2.In Webstorm, open yadoms-ui/package.json
3. Webstorm should now prompt you to install all the dependencies. Click on 'install'
4. Web installed, just run the client by clicking the 'play' button next to the line `"start": "npm run widgets && ng serve"`
5. Click on the suggested link (probably [http://localhost:4200](http://localhost:4200)) to open the browser on the main web client page

# Troubleshooting
* In cas of Webstorm says that node.js is not found, just restart it.
