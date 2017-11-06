## Short Name
Upload and analyze an image into IBM Cloud and receive status alerts

## Short Description
Build an IoT project with IBM Cloud Functions (serverless), Visual Recognition, Node-RED, Node.js and along with IoT Platform

## Offering Type
* Emerging Technologies

## Introduction
Build a bundle of apps that will insert images into Cloudant database, analyze it and based on the analysis it will trigger an alert showing if there's a danger or not. 

## Authors
* [Hovig Ohannessian](https://github.com/hovig)

## Code

* [https://github.com/IBM/image-analysis-iot-alert](https://github.com/IBM/image-analysis-iot-alert)
- Please let us know what you think about this project. Comment on it, [open issues](https://github.com/IBM/image-analysis-iot-alert/issues) and/or give us suggestions or reach us out.

## Demo
* Live demo - [https://viz-image.mybluemix.net/](https://viz-image.mybluemix.net/)

## Video
* Watch video - [https://youtu.be/WKnrbA-N13A](https://youtu.be/WKnrbA-N13A)

## Overview
Industrial or high tech maintenance companies usually start with a concept on how to analyze images and inform the responsible person that an action should be taken. [Our application setup in this tutorial will do that](https://github.com/IBM/image-analysis-iot-alert). 

This tutorial avoided the need of a real camera but it is using an application that will upload and insert an image to Cloudant database in forms of binary events. The app will act like a real device. 

> You can run this app or similar apps on devices such as Raspberry Pi, etc. to upload the captured images.

A real-world architecture designs is implied in this tutorial. The IBM Functions service makes a REST call to the Watson Visual Recognition service and converts these binaries into JSON events. In turn, these events are sent to the IoT Platform in form of processed data of the image and under a registered gateway.

This processed data is already evaluated by the visual recognition service. So Noder-RED flow will capture the exceptions and trigger alerts based on that data.


## Flow
![architecture-diagram](https://github.com/hovig/image-analysis-iot-alert/blob/master/images-docs/architecture-diagram.png) 

## Architecture
**_IMPORTANT_: For more detailed step-by-step instructions, please make sure you visit the README.md page on the [Github repo](https://github.com/IBM/image-analysis-iot-alert/blob/master/README.md).**

As the diagram above in the picture presents six steps. It will be best to start as the following:

1) **viz-send-image-app** folder can be executed locally or be pushed to the cloud if you want

2) Create a Node-RED package that includes Cloudant, IoT Platform and Visual Recognition services

3) Create IBM Functions from the Catalog

4) Copy/Paste your credentials from Cloudant, IoT Platform, Visual Recognition into credentials.cfg (in **viz-openwhisk-functions**) and credentials.json (in **viz-send-image-app**)

5) Copy/Paste the json flow in your Node-RED editor

6) Make sure that ibmiot in Node-RED have the correct information of IoT Platform

> Make sure you can see the Internet of Things Platform, Visual Recognition and Cloudant services available in your Bluemix: Dashboard -> Connections.

> It's worth mentioning that the IBM Cloud Functions requires a setup on its own.

**Included components**

* [IBM Bluemix](https://bluemix.net)
* [Internet of Things Platform](https://internetofthings.ibmcloud.com/#/)
* [Cloudant DB](https://www.ibm.com/analytics/us/en/technology/cloud-data-services/cloudant/)
* [Visual Recognition](https://www.ibm.com/watson/services/visual-recognition/)
* [IBM Cloud Functions](https://console.bluemix.net/docs/openwhisk/index.html#getting-started-with-cloud-functions)
* [Node-RED](https://console.bluemix.net/docs/openwhisk/index.html#getting-started-with-cloud-functions)

**Featured technologies**

* IBM IoT Platform 
* Node-Red
* Javascript
* IBM Cloud Functions (serverless)
* Watson Visual Recognition

## Blog post

Imagine you want to alert about a picture you took of a scene whether from a drone or a from digital camera or from a phone camera and you want to report that as quick as possible. Using IBM Cloud Functions to analyze an image through the Watson IoT Platform is one way that gives a solution for that.

In this project, the app which is a standalone UI that can be easily replaced or transformed to work from within a smart devices or just run it as is on a browser within your laptop or phone. This app sends an image to be processed, in this case, we are detecting the fire (you can use it for maintenance alerts or detect anything you want). If there's a fire determined by the Watson Visual Recognition, our Node-RED app will notify us.

Several ways to trigger notifications, I chose to show a starter basic display. You can take this project with minor tweaks to a real-world use by just running it on IBM Cloud and making sure you send the alerts to designated sources and with designated ways such as emails, SMS, etc.

To have an overview understanding of what this project includes or does, check the following instructions:

* Application takes images from devices or uploads it from local image folders to Cloudant NoSQL database

* Cloudant database, in its turn, receives the binary data and triggers an action on IBM Cloud Functions

* IBM Cloud Functions Composer performs the Visual Recognition analysis and receives a response in JSON format 

* The response will be sent to the IoT Platform and it will register itself as a device receiving the analyzed image.

* Node-RED flow will keep reading these events from this device on IoT Platform and it will trigger alerts based on image's features. For example:

`iot-2/type/Device/id/motor1/evt/eventData/fmt/json`

> *   `image: fire`
> *   `score: 0.679`
> *   `alert: EMERGENCY ALERT!`
> *   `time: Tue Oct 24 2017 01:20:49 GMT+0000 (UTC)`


**It's probably the simplest serverless project example for IoT and Visual Recognition. For more detailed instructions, visit my project at: [README.md](https://github.com/IBM/image-analysis-iot-alert/blob/master/README.md)**

I look forward to hear what you've come up with, using this project. 

## Related links

* [IBM Bluemix](https://bluemix.net/)  
* [IBM Bluemix Documentation](https://www.ng.bluemix.net/docs/)  
* [IBM Bluemix Developers Community](http://developer.ibm.com/bluemix)  
* [IBM Watson Internet of Things](http://www.ibm.com/internet-of-things/)  
* [IBM Watson IoT Platform](http://www.ibm.com/internet-of-things/iot-solutions/watson-iot-platform/)   
* [IBM Watson IoT Platform Developers Community](https://developer.ibm.com/iotplatform/)
* [Simulate IoT Device](https://github.com/IBM/manage-control-device-node-red)


