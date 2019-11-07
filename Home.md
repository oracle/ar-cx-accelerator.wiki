## Accelerator Objectives

The accelerator is intended to provide introductory content and source code examples to assist the construction of augmented reality applications on iOS; a blueprint for what can be done to assist with the learning experience integrated with Oracle CX applications.  By following the examples in this document, you will prepare your development environment to configure a working AR application that can demonstrate a device in 3D space which displays real-time diagnostic data an allows the viewer to submit a service request using Oracle SaaS applications.

It is _**not**_ intended to be the sole source of information regarding the applications or topics raised in this document.  Nor will the source code immediately compile into a turn-key application.  You will need to reference product documentation, knowledgebases, or other online material to build out your own AR experiences.  Nor is it intended to demonstrate “best practices” for implementing these solutions in a production setting.  

Due to the “demonstration nature” of the content, some items have been configured for ease-of-use or ease-of-demonstration, such as the credential management between the AR application and Oracle Integration Cloud.  In a real-world delivery, topics such as authentication, security, API call rate limiting, OIC parameter management, and other considerations should be made to deliver a complete end-to-end solution. 

### Accelerator Integration Architecture

OCI F(n) contains the majority of the remote configuration for both the AR application and its integrations with other systems.  The AR application uses OCI F(n) functions directly (until OCI API gateway is available).

* Getting demo specific configurations, such as what service application (Engagement Cloud or Service Cloud) to use for service requests.
* Pulling device and message IoT data for the device from IoT Cloud Service
* Submitting service requests about the device to either Engagement Cloud or Service Cloud.
* Retrieving knowledge content from a knowledgebase.

### Accelerator iOS Architecture

The objective of this accelerator is to limit the amount of coding within the AR experience while delivering a set of data and features to build CX AR experiences on top of.  To achieve this, we leverage a set of generic integration calls from the AR experience to OCI Functions service OCI F(n). 

![Architecture Diagram](https://download.oracle.com/otndocs/ARAccelerator/images/c_accelerator_architecture_2.png)