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
2. Git clone the bridge source and look into dockerSkeleton/DOCKERFILE && dockerSkeleton/buildAndPush.sh 
```
    git clone https://github.com/xebia-france/sigfox-bluemix
```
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
    cd dockerSkeleton
    ./buildAndPush.sh <docker hub login>/bluemix-sigfox-bridge
```
6. Update or create your OpenWhisk Action
```
    wsk action create <or update> --docker bluemixSigfoxBridge <docker hub login>/bluemix-sigfox-bridge
```
7. Dry run your action with postman & debug using the activity ID received
![](http://blog.xebia.fr/wp-content/uploads/2016/05/conteneur-callbacks-1024x582.png)
```
wsk activation logs <activationID>
```
8. Check if IoT received your input
![](http://blog.xebia.fr/wp-content/uploads/2016/05/code-NodeJs-avec-Docker-1024x664.png)
9. Add the callback in Sigfox backend
TODO
10. Try with the real device

### Dashboard your metrics
1. In IoT Foundation, add a new API key and keep it (menu "Access -> ApiKey -> Generate new Api Key")
![](https://cdn.pbrd.co/images/1ypF2Q1d.png)
2. Create a new service "[IoT RealTime Insight](https://console.ng.bluemix.net/catalog/services/iot-real-time-insights/)"
3. Add a dataSource with the previously generated ApiKey
![](http://blog.xebia.fr/wp-content/uploads/2016/06/13.png)
![](https://cdn.pbrd.co/images/1ypDBjYu.png)
4. Add a new message Schema, corresponding to the JSON you generate
![](https://cdn.pbrd.co/images/1ypTBzIF.png)
![](https://cdn.pbrd.co/images/1ypV8T1r.png)
5. Go to Dashboards -> Browse Dashboards -> Add new dashboard
6. Validate your new dashboard and edit it (using the gear wheel)
7. Build your dashboard
8. Test it with your device

### Create a business rule
1. In IoT RealTime Insight, go to Analytics / Add new rule
2. Define a new rule against your schema. For example, send a mail if temperature is over 23°C
![](https://cdn.pbrd.co/images/1yqF60qO.png)
3. Save your rule and activate it
4. Test it with your device (blow on the temperature sensor if needed !)

### Persist data
1. Go to Bluemix console
2. Create a new IoT Nodejs Boiler plate, through Catalog
![](https://cdn.pbrd.co/images/1yrFl17F.png)
3. In the dashboard, go to your app
4. Link an API or a service
5. Link your IoT Foundation service. Rebuild your app
6. Go to your app url. You should see NodeRed starting page
![](https://cdn.pbrd.co/images/1ys3JjBl.png)
7. Build your app (using cloudantDb node for example) and deploy
![](https://cdn.pbrd.co/images/1yscd8Og.png)
8. Test it with your device

