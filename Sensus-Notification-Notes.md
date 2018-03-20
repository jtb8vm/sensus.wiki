Documenting setup steps for our Sensus notification system.

Running EC2 instance, free micro tier:

![](https://user-images.githubusercontent.com/9642167/37619813-edbcb3ce-2b90-11e8-84dd-6c82327308d8.png)

MYSQL DB, with following schema:

![](https://user-images.githubusercontent.com/9642167/37619808-ea150a32-2b90-11e8-9690-e9de56e826fe.png)

Amazon S3 bucket for on-deck notifications:
![](https://user-images.githubusercontent.com/9642167/37620153-cd28f770-2b91-11e8-882b-4bd948bbf61c.png)

`push-notifications.json` file to house incoming notifications before departure.
![](https://user-images.githubusercontent.com/9642167/37625456-63d64e9c-2ba2-11e8-94e2-31e49f36a5f1.png)

In `push-notifications.json` :
```
{
"push-notifications":[
	{
		"participant":"fTfFQUlR9To:APA91bED3-6gnSYdNnPmRq0ROy0cUk3gjjEmsDB4ZrTPKXp5WdKlIOhm8IsJ1ZR-c6DJMplFsF8RR3Fwj_Z7yKDpMZUD0W4Xx7nhRWkrhn6xsv29wJ1whwm248xVneXLLhzm90d7I_3A",
		"message":"Test notification from Amazon S3"	
	},

]}
```

Overall architecture:
![](https://user-images.githubusercontent.com/9642167/37672150-b6441104-2c43-11e8-8619-707a6b28ea74.png)

Currently trying to format S3 REST request to get push-notification data.