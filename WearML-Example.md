# Synopsis
This example will show you how to speech enable an application with WearML. 

## Task 1
### Install Test Application
In order to install this example you will need the RWExplorer application running on your computer. 
   <br>      1. Download [WearML.apk](https://github.com/realwear/WML-HTML-Example/raw/master/Developer-Examples/WearML%20Example/Wearml%20Example.apk)
   <br>      2. Install application dragging apk into RWExplorer 
![alt text](https://github.com/realwear/Developer-Examples/raw/master/images/image007.png)
   <br>      3. From here you will be presented with a success message. Next click Ok and navigate to the example application. "My Programes" --> "WearML" 
<br>
![alt text](https://github.com/realwear/Developer-Examples/raw/master/images/no_mod.PNG) 

## Task 2
### Create WearML File
   <br>          1. Click the WearML icon inside RWExplorer  ![alt text](https://github.com/realwear/Developer-Examples/raw/master/images/wearml_icon.PNG)
   <br>      2. Click Capture <br>  ![alt text](https://github.com/realwear/Developer-Examples/raw/master/images/wearml_editor.PNG) 
   <br>      3. Save the file as "example" <br>  ![alt text](https://github.com/realwear/Developer-Examples/raw/master/images/save_sample.PNG) 
   <br>      3. Double click the "example.xml" inside RWExplorer. This will then open the file in a text editor.

## Task 3
### Edit WearML
```xml

<WearML>
    <Package>com.samples.realwear.wearml</Package>
    <Language>en_US</Language>
    <UniqueIdentifier id_or_type_or_text_or_content_description="xyz"/>
    <View type="android.widget.FrameLayout">
        <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton"/>
        <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton"/>
        <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton"/>
        <View id="com.samples.realwear.wearml:id/title" text="Full Boar Scotch Ale" type="android.widget.TextView"/>
        <View id="com.samples.realwear.wearml:id/description" text="Deeply malted and caramel apparent with overtones of chocolate and a mild, smoky flavor. A complex beer that is light on the palette and easy drinking." type="android.widget.TextView"/>
    </View>
</WearML>

```

### Create UniqueIdentifier
In order for the WearHF services to read this file we need to bind this file to a screen this can be done a number of ways. We can link to file to a screen via id, content description, type or text. One of these attributes must match a view inside the layout. For this example we are going to bind the View id 'com.samples.realwear.wearml:id/boar' as our unquie identifier. This now means when ever the view 'com.samples.realwear.wearml:id/boar' is on screen WearHF will pull in this custom WearML file.

```xml
    <UniqueIdentifier id="com.samples.realwear.wearml:id/boar"/>
```

### Set to always visible
First we want to start by making the overlay always visible. In order todo this we can use the attribute overlay_persists. All attributes can be found on the [WearML API Page](https://github.com/realwear/Developer-Examples/wiki/WearML-API)

```xml
    <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes"/>
```

### Set speech command 
Next we want to stop using "select item #" and give the button a real voice command. You can do this by using the attribute speech_command. In this instance we have made the speech command equal "Select Boar" this means that the user can no use this voice command to click the button. We have also used the attribute overlay_show_text in order to make sure we show the voice command.
```xml
    <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes"/>
```

### Switch Number off
Next we want to switch off the number as we have now assigned a good voice command. To do this we are going to use the attribute overlay_show_number in order to switch numbering off.
```xml
    <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes" overlay_show_number="no"/>
```

## Task 4
### Final Package
```xml
<WearML>
    <Package>com.samples.realwear.wearml</Package>
    <Language>en_US</Language>
    <UniqueIdentifier id="com.samples.realwear.wearml:id/boar"/>
    <View type="android.widget.FrameLayout">
        <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes" overlay_show_number="no"/>        
        <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Sunshine" overlay_show_text="yes" overlay_show_number="no"/>
        <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Amber" overlay_show_text="yes" overlay_show_number="no"/>
        <View id="com.samples.realwear.wearml:id/title" text="Full Boar Scotch Ale" type="android.widget.TextView"/>
        <View id="com.samples.realwear.wearml:id/description" text="Deeply malted and caramel apparent with overtones of chocolate and a mild, smoky flavor. A complex beer that is light on the palette and easy drinking." type="android.widget.TextView"/>
    </View>
</WearML>
```
In order to enable and change more features of WearHF by using WearML be see the [WearML API](https://github.com/realwear/Developer-Examples/wiki/WearML-API)

At any point this file can be pushed onto another device by copying the xml file to a location on the device. WearML files can be found in the location "/sdcard/.wearml/PACKAGE_NAME/. In this case our file would need copying to "/sdcard/.wearml/com.samples.realwear.wearml/
