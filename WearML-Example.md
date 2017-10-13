# Introduction

This tutorial will walk you through the steps required to customize your Android application using WearML to optimize it for the HMT-1.

The tutorial uses a simple "Devils Canyon Application" which consists of a single screen containing 3 logos showing some delicious beers.

![Application screen without any modifications](https://github.com/realwear/Developer-Examples/raw/master/images/no_mod.PNG) 

Selecting each logo will show a short description about each beer.

# Prerequisites

For this tutorial you will need to have RealWear Explorer installed on your computer. RealWear Explorer can be downloaded from our [Developer Website](https://realwear.com/developer-portal/)

The example application is available to download as a [pre-compiled APK](https://github.com/realwear/Developer-Examples/blob/master/WearML-Example/Wearml%20Example.apk?raw=true) and the source code is also available in our [Developer GitHub](https://github.com/realwear/Developer-Examples/tree/master/WearML-Example/WearML-Example-Application).

# Install Application

When getting your application ready for the HMT-1, the first step is to install it to understand which functions WearHF will support automatically.

RealWear Explorer can be used to easily install the application by simply dragging the compiled APK onto the drag and drop area:

![Drag and drop area](https://github.com/realwear/Developer-Examples/raw/master/images/image007.png)

Once installed the application can be found in the application draw.

WearHF will automatically interrogate the UI tree of the application and detect the 3 logos as buttons. WearHF will then assign voice commands to these buttons.

Since the buttons don't have any strings associated with them WearHF is unable to assign a relatable command, so instead defaults to a "Select item X" format. This allows the user to select each item using the voice commands "Select Item 1", "Select Item 2" and "Select Item 3". Using the global "Show Help" command will display an overlay over each item so the user can know which command belongs to which beer.

While this shows the application working on the HMT-1 it would be great if we can tell WearHF how to understand the application a little better. This is what WearML was designed for.

# Generate a WearML File

RealWear Explorer can generate a default WearML script which represents the default screen which we can use as a starting point. To generate this file open the WearML editor by selecting the WearML button in RealWear Explorer:

![WearML editor](https://github.com/realwear/Developer-Examples/raw/master/images/wearml_editor.PNG)

1. Ensure the Devils Canyon Application is showing the correct view and select "Capture".
1. Enter a meaningful name into the save dialog which represents the screen the WearML script is going to optimize. Enter "Devils_Canyon_Home_Screen"
1. Click the Save button to generate the WearML Script

RealWear Explorer should automatically open the WearML script in the configured text editor. If this doesn't happen double click "Devils_Canyon_Home_Screen.xml" in the WearML editor.

# Edit WearML Script

RealWear Explorer should have generated the following The WearML script which represents the Devils Canyon Application:

```xml
  <WearML>
      <Package>com.samples.realwear.wearml</Package>
      <Language>en_US</Language>
      <UniqueIdentifier id_or_type_or_text_or_content_description="xyz"/>
      <View type="android.widget.FrameLayout">
          <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton"/>
          <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton"/>
          <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton"/>
          <View id="com.samples.realwear.wearml:id/title" text="Deadicated Amber Ale" type="android.widget.TextView"/>
          <View id="com.samples.realwear.wearml:id/description" text="Rich and medium bodied with a subtle blend of caramel malts that give way to a well-balanced bouquet of cascade hops." type="android.widget.TextView"/>
      </View>
  </WearML>
```

To modify the screen to provide a better user experience we can make the following changes:

### Create a UniqueIdentifier

In order for the WearHF service to understand which screen this WearML script belongs to we need to bind this file to the screen. This is done by finding a ID, content description, type or text attribute which is unique to this screen. WearHF will look for the attribute when the screen is displayed and if it appears, WearHF will apply the WearML script.

For this example we are going to bind the view id 'com.samples.realwear.wearml:id/boar' as our unique identifier. This now means whenever the view 'com.samples.realwear.wearml:id/boar' is on screen WearHF will pull in this custom WearML file.

Update the `UniqueIdentifier` tag to identify that WearHF should look for the `id` attribute `com.samples.realwear.wearml:id/boar`:

```xml
  <UniqueIdentifier id="com.samples.realwear.wearml:id/boar"/>
```

### Set commands to always be visible

To help the user know what to say, we will start by making the overlays always visible. In order to do this we use the attribute overlay_persists on each button.

```xml
  <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" />
  <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton" overlay_persists="yes" />
  <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton" overlay_persists="yes" />
```

### Set speech command

Instead of using the default "select item X" for each button we can give the button a more useful voice command. To do this use the attribute speech_command.

We also provide a overlay_show_text attribute to tell WearML to show the text on the help overlay.

```xml
  <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes" />
  <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Sunshine" overlay_show_text="yes" />
  <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Amber" overlay_show_text="yes" />
```

### Turn numbers off

Finally we can switch off the numbers as we have now assigned more natural voice commands. To do this we use the attribute overlay_show_number.
```xml
   <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes" overlay_show_number="no" />
   <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Sunshine" overlay_show_text="yes" overlay_show_number="no" />
   <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Amber" overlay_show_text="yes" overlay_show_number="no" />

```

## Task 4 - Save WearML Script

Save the edited WearML script and RealWear Explorer will automatically detect the changes and upload them to the HMT-1. The application should then show your changes immediately.

# What's Next?

There are many more options available in WearML. To discover all the available options please visit the [WearML API](https://github.com/realwear/Developer-Examples/wiki/WearML-API)

When you have finished editing your WearML script it can be pushed onto other devices by copying the XML file. WearML files can be found in the location "/sdcard/.wearml/PACKAGE_NAME/.
