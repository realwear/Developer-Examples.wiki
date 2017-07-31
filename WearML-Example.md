# Synopsis
This example will show you how to speech enable an application with WearML. 

## Task 1
### Install Test Application
In order to install this example you will need the RWExplorer application running on your computer. 
   <br>      1. Download [WearML.apk](https://github.com/realwear/WML-HTML-Example/raw/master/WearML%20Example/Wearml%20Example.apk)
   <br>      2. Install application dragging apk into RWExplorer 
![alt text](https://github.com/realwear/WML-HTML-Example/raw/master/images/image007.png)
   <br>      3. From here you will be presented with a success message. Next click Ok and navigate to the example application. "My Programes" --> "WearML" 
<br>
![alt text](https://github.com/realwear/WML-HTML-Example/raw/master/images/no_mod.PNG) 

## Task 2
### Create WearML File
             1.Click the WearML icon inside RWExplorer ![alt text](https://github.com/realwear/WML-HTML-Example/raw/master/images/wearml_icon.PNG)
   <br>      2. Click Capture ![alt text](https://github.com/realwear/WML-HTML-Example/raw/master/images/wearml_editor.PNG) 
   <br>      3. Save the file as "example" ![alt text](https://github.com/realwear/WML-HTML-Example/raw/master/images/save_sample.PNG) 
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

```xml
    <UniqueIdentifier id="com.samples.realwear.wearml:id/boar"/>
```

### Set to always visable
```xml
    <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes"/>
```

### Set speech command 
```xml
    <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton" overlay_persists="yes" speech_command="Select Boar" overlay_show_text="yes"/>
```

### Switch Number off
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
In order to enable and change more features of WearHF by using WearML be see the [WearML API Guide](https://github.com/realwear/Developer-Examples/wiki/WearML-API)
