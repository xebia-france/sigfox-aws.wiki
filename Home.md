# Building a connected device with Sigfox

## Your first callback : mockbin

1. Go to [mockbin.org](http://mockbin.org/) and create a new bin
![](https://cdn.pbrd.co/images/1tYXqMXM.png)
![](https://cdn.pbrd.co/images/1tYVdedj.png)
2. Go to your Sigfox backend and paste your mockbin url
![](https://cdn.pbrd.co/images/1tYO2sc9.png)
3. Decode your payload, and forward it as json
````
zeros::int:64 zero::uint:8 temp::uint:8 voltage::uint:16
{"device": "{device}",
"time":{time},
"temp":{customData#temp},
"voltage":{customData#voltage}
}
```
4. Test mockbin with your device

## Choose your cloud backend
AWS or Bluemix (or Azure or Google if you are adventurous)

## AWS
[Follow the link](AWS)

## IBM Bluemix
[Follow the link](IBM Bluemix)
