### Add your device in the IoT service
1. Go to AWS IoT
2. Create a Thing
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-6.png)
3. Fill the values with whatever you want (not a big deal here, but idealy keep your real DeviceId...)
4. Generate the certificates and save them
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-7.png)
5. Your device is now handled by the service !

### Link your Sigfox account with AWS IoT (AWS Lambda)
1. Create a new Lambda with the following NodeJs source 
````
exports.sigfoxHandler = function(event, context) {
 // Log message received from Sigfox
 console.log("Start process : message received : " + JSON.stringify(event, void 0, 2));
}
```
2. In the Endpoint menu, expose a HTTP endpoint 
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-plateforme-AWS-1.png)
3. Test it with your object by fillin the callbak field in the Sigfox backend
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-2.png)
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

