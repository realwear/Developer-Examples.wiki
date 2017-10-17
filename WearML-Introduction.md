# WearML
WearML is a markup language that can be used to assist the WearHF service in correctly understanding an Android application for a hands-free experience. It consists of a list directives that can be associated within the user interface tree.

When building a standard Android application, the developer must build up a user interface screen by assembling UI components onto a canvas. This can be done using a drag-and-drop visual editor such as Android Studio, or programmatically in code. 

Either way, the results are a hierarchical list of ViewGroups (containers) and Views (UI elements inside containers). 
WearHF works by traversing these hierarchical lists at runtime and extracting relevant features. 

For example, if WearHF detects a Button embedded into the UI tree it will make a copy of the button text and send that to the speech recogniser to listen for. 

But sometimes there are clickable buttons on the screen that have no text associated with them – typically image buttons. In cases such as these WearHF will automatically offer a speech command in the form "select item 1", and overlay a numeric index next to the control. Now the user must say "select item 1" to activate the button. 

For simple UI trees the system works very well – button texts, checkboxes and other "clickable" items are analyzed and passed to the speech recognizer. For the most part the user can speak the name of the onscreen control, but in a few cases might have to resort to a "select item 1" notation. 

However, the real clumsiness starts to appear for complex UI trees. Some UI trees may contain 30 or more clickable buttons, many just as graphic icons with no text associated with them. And for such screens the user is now presented with a mass of numberical indexes to speak. 

Using WearML on these applications can turn it from a clumsy-to-use application to one that is designed to work efficiently and intuitively in hands-free mode. 

WearML does not require any application source code to be modified and does not change the original application in anyway. It is simply a set of hints and directives that live on the system level allowing the WearHF system to operate effectively.

# Using  WearML

## Initial WearML File

A developer can easily generate a WearML file for a screen by using RealWear Explorer which is available on our [developer website](https://realwear.com/developer-portal/).

When a WearML file is generated it is made from all the UI elements on the screen and is represented as a hierarchical tree of UI Nodes, familiar to all Android developers. The tree captured by RWExplorer very closely mirrors a layout.xml file used to generate the Android application. 

Typically, there is a top-level View item which encapsulates a number of child UI view components, which themselves may contain their own children:
  
```xml
  <WearML>
      <Package>com.realwear.wearmlexample</Package>
      <Language>en_US</Language>
      <UniqueIdentifier id_or_type_or_text_or_content_description="xyz"/>
      <View type="android.widget.FrameLayout">
          <View id="com.samples.realwear.wearml:id/boar" type="android.widget.ImageButton"/>
          <View id="com.samples.realwear.wearml:id/sunshine" type="android.widget.ImageButton"/>
          <View id="com.samples.realwear.wearml:id/amber" type="android.widget.ImageButton"/>
      </View>
  </WearML>
```
 
For the purposes of this documentation, each UI element shall be referred to as a Node. A node from a standard application might be a Button, or a Checkbox or any other important UI control. 

The concept behind WearML is that these UI Nodes can be manipulated to make them easier to use in a hands-free environment.

For example, a Node can be altered to give it an easy to speak activation command to a button. 

When WearML modifies the nodes, it does not actually modify the original application, but instead draws overlays onto of the application to effect its visual appearance. 
 
## Anchored Nodes 

An anchored node is one that directly corresponds to an on-screen user interface components. An example of an anchored node is a Button or Text View component. 
 
## Floating Nodes 

A floating node is one that does not correspond to an item in the UI tree. A floating node represents a mouse click at a particular point on the screen. 

 ```xml
  <View xy="400,180" speech_command="Start the Camera" overlay_show_text="yes" overlay_persists="yes" /> 
 ```

## Binding WearML to Application

Each WearML file must contain the following items in the first few lines: 
 ```xml
  <WearML> 
      <Package>package.name.of.application.to.be.modified</Package> 
      <Language>en_US</Language> 
      <UniqueIdentifier content_description="key_words" /> 
  </WearML> 
 ```

### Package Name 

The package name refers to the full package name of the application being modified.  

### Language 

The language code for the modifications included in the file.  
This parameter allows different modification files to be applied per language, allowing WearML to be localized. If alternative languages are used but no other WearML language files are found, the first WearML will be used. 
 
### UniqueIdentifier 

Applications usually contain multiple screens. The uniqueIdentifier is used to link a particular screen with a particular WearML file. 

The unique identifier is a string match for a unique piece of data on the UI tree of the screen to be modified. The unique identifier be anything in an id, type, text or content_description attribute contained in the UI tree - it just must be unique.

 ```xml
  <WearML>
      <Package>package.name.of.application.to.be.modified</Package> 
      <Language>en_US</Language> 
      <!-- homePageLogin is unique to the home page -->
      <UniqueIdentifier id="homePageLogin" /> 
           
      <View id="homePageLogin" type="android.widget.button" /> 
  </WearML> 
 ```
