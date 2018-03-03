### Ionic Setup

To install the Ionic-Cli execute: npm install -g ionic cordova

That installs the ionic command for the command line and its cordova dependencies.

### Project Setup

To install the npm dependencies execute: ionic -> Type Y for the question if the deps should be installed.

To run the project locally execute: ionic serve

That will run the app as web application on port 8100.

### Testing on the Smartphone (Android)

To test the app on a smartphone a Jdk has to be installed and Android Studio is required.

The smartphone has to be put in development mode and debugging needs to be enabled. The process how to do that is different for each smartphone. You will have to find out for your device.

To prepare the app to run on the smartphone the urls of the services in bitstamp.ts, bitfinex.ts have to be commented in. To make the app communicate directly with the server and not via the proxy. 

To install the app on a Android smartphone execute: ionic cordova run android --device
