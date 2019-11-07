# Compiling, Distributing, and Using the App

The source code for the application is developed with demo use cases in mind; it is not intended to be a stand-alone application that can be published to the App Store.  Rather, you should compile this app with the intension of exploring capabilities and providing single-user demos.  Once you are familiar with the capabilities of the application and the AR technology, then plan to design your own app with user authentication and integrations specific to your use case.

## Working with Source Code

The following section assumes that you have experiencing writing and compiling iOS or MacOS applications.  If you intend to make changes to the accelerator to add features or functionality, you will need to leverage content outside of this accelerator (Apple’s SDK documentation, etc.) for assistance making those changes.

## Installing Dependencies

The accelerator uses a few open-source projects as dependencies to deliver certain capabilities.  These libraries have been included as Swift packages in Xcode 11 and should be automatically downloaded and managed by Xcode as part of the project.

## Open the Workspace

Be sure that you open the project using the workspace and not the project file for proper content management.

## Make Changes to the Project

The project is organized in the following manner.

* Augmented CX – Primary Group Folder
    * 2D Views – Group containing classes, storyboards, and other files that are presented by UIKit.
    * AR View – Group containing classes, storyboards, and other files that are presented by ARKit.
    * Extensions – Group containing class/object extension files.
    * Launch Screen – Contains the launch screen storyboard
    * Models – Contains the model files that define objects and integration logic

The `AppDelegate` uses the `ARViewController` to supply the initial (root) view to the “window”.  The AppDelegate and the ARViewController are the best files to start your investigation of how the application sets up the connection to Oracle applications and prepares the AR experience. 

The files that you add or edit to make your changes are dependent on the functional changes that you plan to make to the application.  You are responsible for adding any code or assets to enhance the demo as your requirements necessitate.  Compile and run the application as you would with any other Xcode-developed iOS application.

# Conventions

There are some conventions that have been applied to the example code to enable relationship between 3D models and Oracle application data.  These conventions can be inferred from the code when needed.  A few that are of note:

* Authentication / Authorization
    * This is a demo app to illustrate the art-of-the-possible.  It requires credentials to integrate with OIC to work, but those credentials are single-user based.  Do not use this convention for anything more than demos.  You will need to implement a proper sign-in process if you intend to implement components of this app in a real-world solution.
    * The project uses an #error tag in files that implement the username/password management for demonstration.  You may remove this tag to get the app to compile.  But you should implement a proper authentication and authorization scheme in a real-world application.
* 3D Model – Use the included 3D model as a reference to these comments.
    * The app expects a relatively simple node hierarchy in the SceneKit file.  The root node is usually a “shell” of the model.  That shell can be dragged to set the placement of all of the sub-nodes underneath it.  The root node also acts as an encapsulation when sensors or generated content apply to a particular object.
        * A hierarchical node placement also ensures that you don’t “tap through” the outside of the 3D model into unseen nodes that may exist on the inside of the model.
    * The node name matters!  The node name is used to identify the part of the model that the user has selected.  In turn, that name is then used when searching for metadata, such as specifications or other knowledge contented from external data sources.  Names do not need to be unique, but there could be repercussions from giving more than one node the same name.  This also applies to the procedure animations definitions; node names are how the procedures know what nodes to act upon.
    * Nodes act in a hierarchy.  If you apply a change to a parent node, it will usually affect all of the child nodes in the structure.
    * The parent node’s origin affects the placement of the digital twin.  The AR application is configured to expect that the 3D object is “sitting on” the horizontal plane.  Therefore, the zero point for the Y origin should be the bottom of the model.  The X and Z axis should align to the middle of the model on their respective planes.
    * Nodes are expected to have two materials: 1) a default material that supplies the normal look and feel for a node, and 2) a highlight material that the node will change to when it is long-pressed.  The naming convention is always `DefaultMaterial` and `HighlightMaterial`.
* Data
    * The objective of this app is to demonstrate context in an AR experience. Context application means that the application changes based on what the user is interacting with, be it the full device or a part within the device.  This means that a lot of data about the device and its parts need to be available to the app.  Information is queried from appropriate Oracle applications when possible such as part specifications, knowledge articles, historical service requests, etc.  The application uses the context of what the user has selected to filter data for queries.  This includes information about the selected node, IoT data about the device, and even the procedures that are demonstrated to service the device.  Therefore, there are data conventions that have been created as models which can be decoded from JSON data and dictate the actions of the application.  For instance, an ARContextNode object can be decoded from JSON to provide the specifications and procedures for any node selected.
        * The ARContextNode object supplies the following for each node that is tapped.  None of the items are required; it is possible for each node in a model to implement some or all of what the ARContextNode supplies.
            * Name – the node name used to map data and the name of the node in the 3D mode.
            * Description – A string that can be used for describing what the node is.
            * Specifications – A set of objects that define the rows that will appear in the specifications section of the context table of the UI.
            * Action Animations – The animation or set of animations that will play when a node is tapped with three fingers.
            * Sensors – An array of sensor objects that supply the key that matches an IoT data payload, placement of the sensor, and an image to supply as the background of the sensor.
            * Procedures – An array of procedures that will walk the user through interacting with the model in a step-by-step manner that includes text and animation.

Much of the code is commented for reference and you can use Xcode's code hinting features to step between linked methods.