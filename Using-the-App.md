Once you have compiled the application and deployed it to a device, you will need to configure the application to run a demonstration.

## Image Placement

First, print out the image placement image that is included as part of this accelerator content.  This image is what the app looks for in order to place the virtual pump on a space.

The application looks at the size of the image that you printed and bases the scale of the pump in the AR experience on the size of the image.  In short, the larger the printed image is on paper, then the larger the device will appear in the AR experience.

ARKit supports images placed at any angle.  However, in the accelerator, the placement image is expected to be put on a horizontal plane, like a tabletop, with the Oracle text facing the camera.  The accelerator is configured so that the digital twin will appear at the top border of the square.  Once placed, you may walk around the image to view the digital twin from different perspectives.

![Placement Image](https://download.oracle.com/otndocs/ARAccelerator/images/c_image_placement_1.png)

A printout of the placement image will demonstrate the AR experience best.

![AR with Printout](https://download.oracle.com/otndocs/ARAccelerator/images/c_image_placement_2.png)

## Object Placement

ARKit 2.0 supports object placement, and this application has been coded to allow for switching between image detection and object detection from within the application settings.  The default object has been scanned for object recognition and included as part of the project.  However, the physical object is required in order for object scanning to work.  Image recognition allows you to give the demo with or without the physical device, and image recognition usually provides a better experience.

## App Configuration

When you first launch the app, it will ask you for permission to use the camera.  Since this is an AR experience, the app will only work if you grant access to use the camera.

Next, the app will determine if you have set the OCI F(n) settings for the app.  This notice will appear in two cases: 1) you have not configured OCI F(n) yet, or 2) your OCI F(n) settings are incorrect and the app cannot communicate with your instance.

Click on the open settings button, which will take you to the iOS settings app where these values are controlled.

*Note:* It is possible to update these settings before you open the app for the first time.  The app takes you to the settings as a convenience.

The credentials required are defined based on the OCI REST API requirements.  The required fields are used to generate the proper authorization signature for each API call.

It is recommended that you create a user account that belongs to a group that can invoke functions from within the OCI tenancy and compartment where you configured your OCI functions.  This user will then be restricted to making API calls to OCI functions only, and will not have access to any other services, or to make changes, in your OCI tenancy.

You can obtain your tenancy OCID, user OCID, and key fingerprint from the OCI management screens online.  The private key field will require the private key that you generated for this user account, as it is required to generate the OCI signature.  Lastly, you will need the OCI F(n) application endpoint, which you can get from the F(n) command line or through the OCI web interface.

```bash
fn i a ar-accelerator
```

This function will return the OCID of your F(n) application.  You will then use the OCID to construct the application’s details endpoint which is formatted as follows replacing <variable> with the proper values.

```
functions.<oci region>.oraclecloud.com/v2/fns?app_id=<Application OCID>
```

Once the settings are configured, navigate back to the application, and you should see the watermark to find the image placement image.  For image placement, point the camera at your printout of this image for the AR UI to appear.  For object placement, point the camera at the object that you have scanned for object recognition.

## App UI

The application UI is broken into a few sections to keep organization logical.

1. The buttons on the right of the app are global.  They perform the same task regardless of what the user has interacted with in the AR experience.
2. The “Context Pane” on the left will appear when a node is selected.  The information provided in the pane is contextual based on user interaction, meaning that the data and the buttons that appear are based on how the application has been configured to interact with the selected node.  Much of this content comes from the ARNodeContext model.  This section can be resized by using the handle on the right.
3. The “Procedures” pane will appear on the bottom of the screen when a procedure is initiated.  Procedures are also contextual in that the data from the ARProcedure model.  That model defines all of the content, such as text, images, and animation steps, that are applied to a model during a given procedure.

![AR Experience with highlighted areas](https://download.oracle.com/otndocs/ARAccelerator/images/c_app_ui.png)

You may now interact with the experience.  There are two ways to interact with the experience: 1) the heads-up-display (HUD), which is contextual and will hide and show buttons depending on the selected object, and 2) gestures to interact with the 3D model.

## Actions

Per the screenshot above, the HUD has two areas for interaction; the left panel is used for contextual actions and information based on the item that is selected in the 3D space, and the right buttons are “global” in that they apply to the experience regardless of what is selected.

The contextual menu has different sections that represent interactions based on the demo story.  The “actions” buttons are self-explanatory.  Tapping a button will trigger the action.  In the case of creating or viewing service requests, the requests are filtered by the 3D part that is selected.  So, the pump selection will return a different SR history than the fly wheel or other parts that you can interact with.

## Knowledge Content 

### Bulletins

Bulletins will open knowledge answers in a pop-up web page.  These are articles that are filtered based on the product part selected.

### Manuals

Manuals will open knowledge articles as well, but the intension is for these to be PDF documents for the manual(s) of the part selected.

## Procedures

Procedures are configured interactions for the 3D model.  In this demo, there are procedures that are configured through the `ar-nodecontexts` OCI Function.  Procedures are defined by node, meaning that you can assign the procedure to appear when a certain node is tapped.  However, the procedures can animate any node in the 3D model.  See the `ar-nodecontexts` function and review the JSON files to familiarized yourself with procedures implementation.

## Gestures

You may interact with the model using these gestures:

* Single-Finger Tap (Short) - Tap on a specific UI element with one finger to select a part of the 3D model. Use to select a node of the 3D model, which will change the information on the screen relative to what was selected.
* Single-Finger Tap (Long / Press and Hold) - Tap on a specific UI element with one finger to select and drag a part of the 3D model away from its current position. This is helpful to explore model parts that are close together. Use the two-finger tap gesture (below) to reset moved parts to their original position.
* Two-Finger Tap - Tap anywhere on the screen with two fingers to select the full model. Use this to re-select the model to scale, rotate, and reposition it.
* Three-Finger Tap - Tap anywhere on the screen with three fingers to run an action for the model. This can vary based on the model, but typically involves animating the inner         components of the model. The first tap will start the action and the next will return the items to their original state.
* Two-Finger Pinch - Changes the size of the model. Pinch out to make it larger and pinch in to make it smaller.
* Two-Finger Rotate - Rotates the part of the 3D model that is currently selected. Use the two-finger tap gesture first, then rotate, if you want to move the whole model.
* Two-Finger Pan - Drag two fingers across the screen to move the full model along the x and y axis.
* Three-Finger Pan - Drag three fingers up or down on the screen to change the opacity of the digital twin.