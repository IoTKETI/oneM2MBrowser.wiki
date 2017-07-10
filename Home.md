# oneM2MBrowser wiki
This is oneM2MBrowser wiki site for introducing the internal architecture and function.
## What is oneM2MBrowser?
oneM2MBrowser is a tool for monitoring the oneM2M resources in the Mobius Yellow Turtle(Mobius-yt). It is working base on oneM2M HTTP RESTful API and MQTT Client. It was designed for helping developer to easily work with Mobius-yt.
![oneM2MBrowser viwer](https://user-images.githubusercontent.com/29790334/27902099-7390f3f2-626f-11e7-86ac-be3405d3beb5.PNG)
## What platform does oneM2MBrowser support?
From now on. It only works on Windows OS (windows XP, Vista, 7, 8, 10) and it also require the OS must be installed the .NET Framework.
## What can oneM2MBrowser do?
1. Display the oneM2M resource as tree.
2. Retrieve the resource information.
3. Create new resource.
4. Real-time monitoring resource (delete, create).
# Software Architecture
<img src="https://user-images.githubusercontent.com/29790334/28000614-cdf4e7dc-6561-11e7-9add-8a3006d3546a.png" width="500"><br/>
OneM2MBrowser connect with Mobius IoT Server Platform and MQTT Broker. Mobius is a kind of IoT Server Platform collection all oneM2M(IoT Standard) Resources and provides a set of open API witch binding with HTTP, COAP, MQTT protocol for managing resource inside. In oneM2MBrowser case, it retrieve the resource structure by discovery API and display it as GUI and create subscription for necessary resources for receiving resource creating or deleting notification message.