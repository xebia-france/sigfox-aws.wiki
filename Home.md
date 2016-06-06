# Building a connected device with Sigfox

## Your first callback : mockbin

1. Go to [mockbin.org](http://mockbin.org/) and create a new bin
![](https://cdn.pbrd.co/images/1tYXqMXM.png)
![](https://cdn.pbrd.co/images/1tYVdedj.png)
2. Go to your Sigfox backend and paste your mockbin url
![](https://cdn.pbrd.co/images/1tYO2sc9.png)
3. Test mockbin with your device

## Choose your cloud backend
AWS or Bluemix (or Azure or Google if you are adventurous)

## AWS

## IBM Bluemix
### Add your device in the IoT service
1. Create a new service "[IoT Platform](https://console.eu-gb.bluemix.net/catalog/services/internet-of-things-platform/)"
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/01/service-name-and-create.png)
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/01/launch-dashboard1.png)
2. Create a device
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/02/create-device-type.png)
3. Fill the values with whatever you want (not a big deal here...)
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/01/add-device-type-4.png)
4. Add your device
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/02/create-device.png)
5. Use your Sigfox ID
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/01/add-device-type-6.png)
6. Copy your credentials !
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/01/add-device-type-101.png)
7. Your device is now handled by the service !
![](https://developer.ibm.com/recipes/wp-content/uploads/sites/41/2016/02/device.png)

### Link your Sigfox account with IoT Platform (OpenWhisk)
1. [Install OpenWhisk CLI](https://new-console.ng.bluemix.net/openwhisk/cli) (must be logged into your Bluemix Account)
2. Git clone the bridge source
3. Adapt it using your credentials
```
    vi src/service.js
    var config = {
      "org" : "<org>",
      "id" : "<device id>",
      "type" : "<device type>",
      "auth-method" : "token",
      "auth-token" : "<device token>"
    };
```
4. Login to your dockerHub account
```
    docker login -u <docker hub login> -p <docker hub password>
```
5. Build your container
```
    ./buildAndPush.sh <docker hub login>/bluemix-sigfox-bridge
```
6. Update or create your OpenWhisk Action
```
    wsk action create <or update> --docker bluemixSigfoxBridge <docker hub login>/bluemix-sigfox-bridge
```
7. Dry run your action with postman
![](http://blog.xebia.fr/wp-content/uploads/2016/05/code-NodeJs-avec-Docker-1024x664.png)
8. Debug using the activity ID received
![](http://blog.xebia.fr/wp-content/uploads/2016/05/conteneur-callbacks-1024x582.png)
```
wsk activation logs <activationID>
```
9. Check if IoT received your input
![](http://blog.xebia.fr/wp-content/uploads/2016/05/code-NodeJs-avec-Docker-1024x664.png)
10. Add the callback in Sigfox backend
TODO
11. Try with the real device