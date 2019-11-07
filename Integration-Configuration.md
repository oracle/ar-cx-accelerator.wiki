# Oracle Cloud Infrastructure – OCI Functions F(n)

OCI Functions are used as the integration back-end for the demo app.  As mentioned previously, the application does not implement authentication or authorization on a per-user level as is typical for a production app.  A single integration user will authenticate to OCI F(n) API calls, and OCI F(n) will perform integrations as needed.  **In a production instance, you would need a layer of authentication and authorization in between OCI F(n) and the AR application to ensure that each user is authenticated and has access according to your implementation policies.**

As of this writing, OCI API Gateway has not been released, which requires direct integration with OCI functions.  When API Gateway is released, the application should be configured to connect to the API gateway in order to call functions, as opposed to the direct connection currently used.

There are 9 total functions used as part of the AR demo.  These functions will be included in a single OCI F(n) application.  See the OCI Functions documentation online to prepare your OCI tenancy and local machine for use with OCI functions.  These instructions assume that your OCI tenancy and local machine are configured for OCI F(n) application deployment.

The included functions are as follows:

* ar-configs: Serves application-level config items such as the service app used and the contact id used when creating service requests.
* ar-deviceactionmapping: Maps events in the AR application to events that will be sent back to IoTCS.
* ar-nodecontexts: Provides the contextual details for each AR model node in the experience, such as sensors shown, node specifications, procedures, etc.
* ar-recognitioncontexts: Provides the contextual detail for images or objects that can trigger an AR experience.
* ar-recognitionmapping: Maps IoTCS device UUIDs to the minor/major recognition pairs that are determined in the AR application.
* ec-proxy: The service that proxies request to Engagement Cloud APIs. 
* iot-proxy: The service that proxies request to IoT CS APIs.
* ka-proxy: The service that proxies request to Knowledge Advanced APIs.
* osvc-proxy: The service that proxies request to Service Cloud APIs.

There are no OCI F(n) application-level configurations.  All configurations are performed at the function level.

The remainder of the docs assume that your local F(n) instance is using you have created an OCI F(n) application called `ar-acclerator` using (replacing the listed subnetid with the proper id for your OCI tenancy).

```bash
fn create app --annotation oracle.com/oci/subnetIds='["ocid1.subnet.oc1.iad.aaaaaaaa5mmpimactrq2tcar6giy74ylgkskgawufsdgsdfsdefsefcvs"]' ar-accelerator
```

The functions that we will deploy in the following sections do not require code changes.  However, each will require setting configuration parameters that are unique to your deployment.

## Actions for Each Function

There are a few repetitive steps for each of the functions listed below.  You will need to perform the following for each function as you deploy the functions to OCI.  This process can be completed for all functions, except ar-nodecontexts, before moving to the configuration steps below.

Using terminal, cd into the directory for each function.  Below, we will use the ar-configs directory as the example for the repetitive steps.

```bash
cd ar-configs
```

Run `npm install`

```bash
npm install
```

Deploy the function to OCI F(n).

```bash
fn deploy --app ar-accelerator –no-bump
```

Once all functions are deployed, confirm the applications are deployed:

```bash
NAME                    IMAGE                                                   ID
ar-configs              image path                                              function ocid
ar-deviceactionmapping  image path                                              function ocid
ar-recognitioncontexts  image path                                              function ocid
ar-recognitionmapping   image path                                              function ocid
ec-proxy                image path                                              function ocid 
iot-proxy               image path                                              function ocid 
ka-proxy                image path                                              function ocid
osvc-proxy              image path                                              function ocid

```

## AR Data Function Configuration

The following section identifies unique configuration requirements per-function.

### ar-configs

You will set 5 configuration parameters for the ar-configs function.  They are the following.

1. application: The service application code; either ec or osvc.
2. applicationHostName: The hostname of the service application.
3. contactId: The contact ID to use when creating service requests.
4. knowledgeContentHostName: The Content API hostname when using Knowledge Advanced for knowledge
5. knowledgeSearchHostName: The Search API hostname when using Knowledge Advanced.

The configuration below assumes use of Service Cloud and Knowledge Advanced.  However, the KA configs can be omitted when using Engagement Cloud.

```bash
fn config -f ar-accelerator ar-configs application "osvc" \
fn config -f ar-accelerator ar-configs applicationHostName "osvc.custhelp.com" \
fn config -f ar-accelerator ar-configs contactId 4 \
fn config -f ar-accelerator ar-configs knowledgeContentHostName "osvc-irs.custhelp.com" \
fn config -f ar-accelerator ar-configs knowledgeSearchHostName "osvc-qp.custhelp.com"
```

Test the configuration is correct by running invoke:

```bash
fn invoke ar-accelerator ar-configs
```

The results should return a JSON object with the variables set above nested in a “service” object.

```json
{"service":{"application":"osvc","applicationHostName":"osvc.custhelp.com","knowledgeContentHostName":"osvc-irs. custhelp.com","knowledgeSearchHostName":"osvc-qp.custhelp.com","contactId":4}}
```

### ar-deviceactionmapping

This function is used when you want to trigger an event in IoT CS based on the actions that are called in the AR app.  The current example in the code uses a call when a procedure is stopped.

Configure your device mappings in JSON first.  You create this mapping by connecting the IoT CS device ID to the IoT action that it supports and the AR app trigger.

Device ID and Application ID will be the values from IoT CS.  The IoT trigger name will be the trigger that is configured for the device model.

```json
{
  "items": [
    {
      "deviceId": "B47C0F65-F1D7-4642-9694-E00B9500C63D",
      "applicationId": "0-AB",
      "arAppEvent": "procedureEnd",
      "iotTriggerName": "resetFilter"
    }
  ]
}
```

You may configure as many triggers as required.  Add each new trigger as an element in the items array.

Once your array is finished, minify and escape the JSON payload into a string.

```
"{\"items\":[{\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\",\"arAppEvent\":\"procedureEnd\",\"iotTriggerName\":\"resetFilter\"}]}"
```

Run the following F(n) command to set the configuration.

```bash
fn config f ar-accelerator ar-deviceactionmapping mapping "{\"items\":[{\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\",\"arAppEvent\":\"procedureEnd\",\"iotTriggerName\":\"resetFilter\"}]}"
```

Test the configuration is correct by running invoke:

```bash
echo -n '{"deviceId":"B47C0F65-F1D7-4642-9694-E00B9500C63D","applicationId":"0-AB"}' | fn invoke ar-accelerator ar-deviceactionmapping
```

The results should return a JSON object with the variables set above nested in a “service” object.

```json
{"items":[{"deviceId":"B47C0F65-F1D7-4642-9694-E00B9500C63D","applicationId":"0-AB","arAppEvent":"procedureEnd","iotTriggerName":"resetFilter"}]}
```

### ar-nodecontexts

This function is controlled by content in a JSON file included in the function as opposed to a configuration parameter due to the amount of content that it contains.  In the function’s src directory, there is a file called node_contexts.json which you will need to edit based on the configuration of your AR model.  Example node details are supplied in the file by default.  The file determines specifications and other table sections, procedures, IoT sensor placement, etc.

Once the file is edited, you can deploy the function like the other functions were deployed.

```bash
fn deploy --app ar-accelerator 
```

This time we removed the –no-bump flag since we made a code change to the function.  OCI F(n) will deploy the latest version with your updates in this case.

Next, test to make sure that your deployment was successful by querying for one of the nodes that you defined in the JSON file.

```bash
echo -n '{"name":"FrontLeftFoot"}' | fn invoke ar-accelerator ar-nodecontexts
```

The results should return a JSON object with the node details for the node name that you passed into the function. If no results are returned, then a problem mapping the name of the node that you passed into the function to your JSON file exists.

```json
{"items":[{"name":"FrontLeftFoot","tableSections":[{"name":"Specifications","rows":[{"title":"Foot","subtitle":"Case Component"}]}]}]}
```

### ar-recognitioncontexts

This function provides contextual information about the image or object that was recognized by the AR app.  It can be used to define certain actions or properties of the app based on the recognition event.

The function expects major/minor integer pairs to identify the recognition.  These pairs are defined in the AR application’s AR assets.

Construct a JSON payload that maps the major/minor pairs as they are defined in the AR assets of the iOS app. 

```json
{
    "items": [
        {
            "name": "blue-pump_recognition",
            "major": 1,
            "minor": [
                1
            ],
            "actionAnimations": [
                {
                    "name": "fadeIn",
                    "duration": 0.25,
                    "nodes": [
                        "pump",
                        "assembly",
                        "Long_Rod",
                        "Rod_Nut",
                        "Washer",
                        "Fly_Wheel",
                        "Rod_Enclosure",
                        "Small_Rod"
                    ]
                },
                {
                    "name": "moveZ",
                    "value": 0.2,
                    "duration": 0.25,
                    "nodes": [
                        "assembly"
                    ]
                }
            ]
        },
        {
            "name": "red-pump_recognition",
            "major": 2,
            "minor": [
                1
            ],
            "actionAnimations": [
                {
                    "name": "fadeIn",
                    "duration": 0.25,
                    "nodes": [
                        "red-pump"
                    ]
                },
                {
                    "name": "moveZ",
                    "value": 0.1,
                    "duration": 0.5,
                    "nodes": [
                        "Front"
                    ]
                },
                {
                    "name": "moveX",
                    "value": -0.25,
                    "duration": 0.5,
                    "nodes": [
                        "Front"
                    ]
                },
                {
                    "name": "fadeOut",
                    "duration": 0.25,
                    "nodes": [
                        "Front"
                    ]
                },
                {
                    "name": "moveZ",
                    "value": 0.2,
                    "duration": 0.5,
                    "nodes": [
                        "Cogs",
                        "Washers"
                    ]
                }
            ]
        }
    ]
}
```

Once your array is finished, minify and escape the JSON payload into a string.

```
"{\"items\":[{\"name\":\"blue-pump_recognition\",\"major\":1,\"minor\":[1],\"actionAnimations\":[{\"name\":\"fadeIn\",\"duration\":0.25,\"nodes\":[\"pump\",\"assembly\",\"Long_Rod\",\"Rod_Nut\",\"Washer\",\"Fly_Wheel\",\"Rod_Enclosure\",\"Small_Rod\"]},{\"name\":\"moveZ\",\"value\":0.2,\"duration\":0.25,\"nodes\":[\"assembly\"]}]},{\"name\":\"red-pump_recognition\",\"major\":2,\"minor\":[1],\"actionAnimations\":[{\"name\":\"fadeIn\",\"duration\":0.25,\"nodes\":[\"red-pump\"]},{\"name\":\"moveZ\",\"value\":0.1,\"duration\":0.5,\"nodes\":[\"Front\"]},{\"name\":\"moveX\",\"value\":-0.25,\"duration\":0.5,\"nodes\":[\"Front\"]},{\"name\":\"fadeOut\",\"duration\":0.25,\"nodes\":[\"Front\"]},{\"name\":\"moveZ\",\"value\":0.2,\"duration\":0.5,\"nodes\":[\"Cogs\",\"Washers\"]}]}]}"
```

Run the following F(n) command to set the configuration.

```bash
fn config f ar-accelerator ar-recognitioncontexts mapping "{\"items\":[{\"name\":\"blue-pump_recognition\",\"major\":1,\"minor\":[1],\"actionAnimations\":[{\"name\":\"fadeIn\",\"duration\":0.25,\"nodes\":[\"pump\",\"assembly\",\"Long_Rod\",\"Rod_Nut\",\"Washer\",\"Fly_Wheel\",\"Rod_Enclosure\",\"Small_Rod\"]},{\"name\":\"moveZ\",\"value\":0.2,\"duration\":0.25,\"nodes\":[\"assembly\"]}]},{\"name\":\"red-pump_recognition\",\"major\":2,\"minor\":[1],\"actionAnimations\":[{\"name\":\"fadeIn\",\"duration\":0.25,\"nodes\":[\"red-pump\"]},{\"name\":\"moveZ\",\"value\":0.1,\"duration\":0.5,\"nodes\":[\"Front\"]},{\"name\":\"moveX\",\"value\":-0.25,\"duration\":0.5,\"nodes\":[\"Front\"]},{\"name\":\"fadeOut\",\"duration\":0.25,\"nodes\":[\"Front\"]},{\"name\":\"moveZ\",\"value\":0.2,\"duration\":0.5,\"nodes\":[\"Cogs\",\"Washers\"]}]}]}"
```

Test the configuration is correct by running invoke:

```bash
echo -n '{"major":1,"minor":1}' | fn invoke ar-accelerator ar-recognitioncontexts
```

The results should return a JSON object with the variables set above nested in a “service” object.

```json
{"items":[{"name":"blue-pump_recognition","major":1,"minor":[1],"actionAnimations":[{"name":"fadeIn","duration":0.25,"nodes":["pump","assembly","Long_Rod","Rod_Nut","Washer","Fly_Wheel","Rod_Enclosure","Small_Rod"]},{"name":"moveZ","value":0.2,"duration":0.25,"nodes":["assembly"]}]}]}
```

### ar-recognitionmapping 

This function is used to map the recognition format from the AR application to IoT CS device/application pairs.  This lets us map an image or object to a specific IoT record.

The function expects major/minor integer pairs to identify the recognition.  These pairs are defined in the AR application’s AR assets.

Construct a JSON payload that maps the major/minor pairs as they are defined in the AR assets of the iOS app.  The length of this file will depend on how many recognition items you have configured in the AR app.

```json
{
    "items": [
        {
            "major": 1,
            "minor": 1,
            "deviceId": "B47C0F65-F1D7-4642-9694-E00B9500C63D",
            "applicationId": "0-AB"
        },
        {
            "major": 2,
            "minor": 1,
            "deviceId": "B47C0F65-F1D7-4642-9694-E00B9500C63D",
            "applicationId": "0-AB"
        },
        {
            "major": 3,
            "minor": 1,
            "deviceId": "DA99E3EB-3743-437C-94F4-DEB77C91723F",
            "applicationId": "0-AB"
        },
        {
            "major": 3,
            "minor": 2,
            "deviceId": "DA99E3EB-3743-437C-94F4-DEB77C91723F",
            "applicationId": "0-AB"
        },
        {
            "major": 4,
            "minor": 1,
            "deviceId": "N/A",
            "applicationId": "N/A"
        },
        {
            "major": 5,
            "minor": 1,
            "deviceId": "D2C22D16-A77F-4B56-A1DF-B44771F4A0E1",
            "applicationId": "0-AB"
        },
        {
            "major": 6,
            "minor": 1,
            "deviceId": "744BC778-F2E4-4626-9FD6-086714E77BE1",
            "applicationId": "0-AB"
        }
    ]
}
```

Once your array is finished, minify and escape the JSON payload into a string.

```
"{\"items\":[{\"major\":1,\"minor\":1,\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\"},{\"major\":2,\"minor\":1,\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\"},{\"major\":3,\"minor\":1,\"deviceId\":\"DA99E3EB-3743-437C-94F4-DEB77C91723F\",\"applicationId\":\"0-AB\"},{\"major\":3,\"minor\":2,\"deviceId\":\"DA99E3EB-3743-437C-94F4-DEB77C91723F\",\"applicationId\":\"0-AB\"},{\"major\":4,\"minor\":1,\"deviceId\":\"N/A\",\"applicationId\":\"N/A\"},{\"major\":5,\"minor\":1,\"deviceId\":\"D2C22D16-A77F-4B56-A1DF-B44771F4A0E1\",\"applicationId\":\"0-AB\"},{\"major\":6,\"minor\":1,\"deviceId\":\"744BC778-F2E4-4626-9FD6-086714E77BE1\",\"applicationId\":\"0-AB\"}]}"
```

Run the following F(n) command to set the configuration.

```bash
fn config f ar-accelerator ar-recognitionmapping mapping "{\"items\":[{\"major\":1,\"minor\":1,\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\"},{\"major\":2,\"minor\":1,\"deviceId\":\"B47C0F65-F1D7-4642-9694-E00B9500C63D\",\"applicationId\":\"0-AB\"},{\"major\":3,\"minor\":1,\"deviceId\":\"DA99E3EB-3743-437C-94F4-DEB77C91723F\",\"applicationId\":\"0-AB\"},{\"major\":3,\"minor\":2,\"deviceId\":\"DA99E3EB-3743-437C-94F4-DEB77C91723F\",\"applicationId\":\"0-AB\"},{\"major\":4,\"minor\":1,\"deviceId\":\"N/A\",\"applicationId\":\"N/A\"},{\"major\":5,\"minor\":1,\"deviceId\":\"D2C22D16-A77F-4B56-A1DF-B44771F4A0E1\",\"applicationId\":\"0-AB\"},{\"major\":6,\"minor\":1,\"deviceId\":\"744BC778-F2E4-4626-9FD6-086714E77BE1\",\"applicationId\":\"0-AB\"}]}"
```

Test the configuration is correct by running invoke:

```bash
echo -n '{"major":1,"minor":1}' | fn invoke ar-accelerator ar-recognitionmapping
```

The results should return a JSON object with the variables set above nested in a “service” object.

```json
{"items":[{"major":1,"minor":1,"deviceId":"B47C0F65-F1D7-4642-9694-E00B9500C63D","applicationId":"0-AB"}]}
```

## Proxy Function Configuration

These functions are responsible for proxying API calls to other applications.  This approach allows the AR application to integrate with a single service (OCI F(n)) while exposing APIs from any number of other services that can surface data in the application.

### ec-proxy

The B2B (Engagement Cloud) proxy is used to proxy data to B2B Service.  Configure the following variables to enable Engagement Cloud integration.  Basic authentication is used in this proxy example.

```bash
fn config f ar-accelerator ec-proxy hostname “hostname.oracle.com” \
fn config f ar-accelerator ec-proxy username “integration_user” \
fn config f ar-accelerator ec-proxy password “myVoiceIsMyPassportVerifyMe”
```

### iot-proxy

The IoT proxy is used to proxy data to IoT Cloud Service.  Basic authentication is used in this proxy example.

```bash
fn config f ar-accelerator iot-proxy hostname “hostname.oracle.com” \
fn config f ar-accelerator iot-proxy username “integration_user” \
fn config f ar-accelerator iot-proxy password “myVoiceIsMyPassportVerifyMe”
```

### ka-proxy

The KA proxy is used to proxy data to Knowledge Advanced when B2C Service is the service application.  Configure the following variables to enable KA integration.  

```bash
fn config f ar-accelerator ka-proxy sitename “mykasite” \
fn config f ar-accelerator ka-proxy hostname “mykasite.custhelp.com” \
fn config f ar-accelerator ka-proxy username “ka_user” \
fn config f ar-accelerator ka-proxy password “myVoiceIsMyPassportVerifyMe”
```

### osvc-proxy

The B2C (Service Cloud) proxy is used to proxy data to B2B Service.  Basic authentication is used in this proxy example.

```bash
fn config f ar-accelerator osvc-proxy hostname “site.custhelp.com” \
fn config f ar-accelerator osvc-proxy username “osvc_user” \
fn config f ar-accelerator osvc-proxy password “myVoiceIsMyPassportVerifyMe”
```