### Add your device in the IoT service
1. Go to AWS IoT
2. Create a Thing
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-6.png)
3. Fill the values with whatever you want (not a big deal here, but idealy keep your real DeviceId...)
4. Generate the certificates and save them
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-7.png)
5. Your device is now handled by the service !

### Link your Sigfox account with AWS IoT (AWS Lambda)
1. Create a new Lambda with the following NodeJs source. Don't forget to map your handler on AWS handler name.
````
exports.sigfoxHandler = function(event, context) {
 // Log message received from Sigfox
 console.log("Start process : message received : " + JSON.stringify(event, void 0, 2));
}
```
2. In the Endpoint menu, expose a HTTP endpoint WITHOUT AUTHENTICATION !
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-plateforme-AWS-1.png)
3. Test it with your object by fillin the callbak field in the Sigfox backend
![](http://blog.xebia.fr/wp-content/uploads/2016/04/Xebia-Atelier-Plateforme-AWS-2.png)
4. Git clone https://github.com/xebia-france/sigfox-aws.git
5. Edit simpleUplink.js to fill your object credentials
6. Run simpleUplink.js using
```
    npm install
    node runLocal.js 
    # runLocal.js needs to be edited
```
7. Zip the whole directory and deploy and AWS Lambda
```
    cd dockerSkeleton
    ./buildAndPush.sh <docker hub login>/bluemix-sigfox-bridge
```
8. Test with your object

### Dashboard your metrics
1. AWS does not provide Dashboarding. You can choose your own, or use [Dashku](https://dashku.com/)
![](http://blog.xebia.fr/wp-content/uploads/2016/04/IoT-sigfox.png)
2. Using Dashku, you have to push your metrics through a REST call.
```
var request = require("request");

var data = {
  "bigNumber": 500,
  "_id": "56f028b053146d7909011xxx",
  "apiKey": "7c3585c7-3ac8-45fb-840a-3e33d7e6fxxx"
};

request.post({url: "https://dashku.com/api/transmission", body: data, json: true});
```
3. With AWS IoT, you can setup a rule, which call a Lambda. Code a Lambda receiving the event from IoT, and push them to Dashku. Rules are coded using a SQL like syntax.

![](http://blog.xebia.fr/wp-content/uploads/2016/04/AWS-IoT.png)
4. Test it with your device.

### Create a business rule
1. In AWS IoT, create a new rule on your object
2. Add a condition in your SQL-like condition, based on temperature value.
3. Use SNS to send an alert email.
![](http://blog.xebia.fr/wp-content/uploads/2016/04/AWS-IoT-3.png)
4. Test it with your device.

### Persist data
1. Create a table in DynamoDB
![](http://blog.xebia.fr/wp-content/uploads/2016/04/DynamoDB.png)
2. Still in AWS IoT, create a new rule.
3. Persist data into DynamoDb.
![](http://blog.xebia.fr/wp-content/uploads/2016/04/AWS-IoT-2.png)
4. Test it with your device.
![](http://blog.xebia.fr/wp-content/uploads/2016/04/AWS-DynamoDB.png)

