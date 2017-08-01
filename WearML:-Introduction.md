# WearML
WearML is a high level mark up language use by WearHF in order to override speech commands and to customise the WearHF overlays. WearML gives the developer greater control over the user interface– additional captions or hints can be overlaid onto any application, with a great deal of artistic control, to indicate to the user which controls are speech enabled

Using WearML on a specific application can turn it from a clumsy-to-use application to one that is designed to work efficiently and intuitively in hands-free mode. 
WearML does not require any application source code to be modified and does not change the original application in anyway. It is simply a set of hints and directives allowing the WearHF system to operate effectively. 

WearML is made up of 4 core components: PackageName, UniqueIdentifier, Anchored nodes and Floating Nodes.

## Initial WearML File
When the first WearML file is complied it is made from all the UI elements on the screen and is represented as a hierarchical tree of UI Nodes, familiar to most Android developers. The tree captured by RWExplorer very closely mirrors a layout.xml file used to generate the Android application in the first place. 
Typically, there is a top-level View item, which encapsulates a number of child UI view components, which themselves can contain their own children. 
  
Example – A UI tree is represented as a hierarchical list of UI elements 
 
For the purposes of this documentation, each UI element of note shall be referred to as a Node. A node from a standard application might be a Button, or a Checkbox or any other important UI control. 
The concept behind WearML is that these UI Nodes can be manipulated to make them easier to use in a hands-free environment.  
For example, a Node can be altered to give it an easy to speak activation command to a button. 
When WearML modifies the nodes, it does not actually modify the original application, but instead draws overlays onto of the application to effect its visual appearance. 
 
## Anchored Nodes 
An anchored node is one that directly corresponds to an on-screen user interface components. An example of an anchored node is a Button or Text View component. 
 
## Floating Nodes 
A floating node is one that does not correspond to an item in the UI tree. A floating node represents a mouse click at a particular point on the screen. 

## Binding WearML to Application
Each WearML file must contain the following items in the first few lines: 
 ```xml
<WearML> 
    <Package>package.name.of.application.to.be.modified</Package> 
    <Language>en_US</Language> 
    <UniqueIdentifier content_description=“key_words"/> 
           
     …insert UI changes here as a list of UI nodes to change…        
   
</WearML> 
 ```

### Package Name 
The package name refers to the full package name of the application being modified.  

### Language 
The language code for the modifications included in the file.  
This parameter allows different modification files to be applied per language, allowing WearML to be localized. If alternative languages are used but no other WearML language files are found, the first WearML will be used. 
 
### UniqueIdentifier 
Many applications in a simple package name can have multiple screens. The uniqueIdentifier is used to link a particular screen with this particular WearML file. 
The unique identifier is a string match for a piece of data on the UI tree of the screen to be modified. The unique identifier can be searched for in the conten_description, id or text fields of the UI tree. 

    ### Example
 ```xml
<WearML> 
    <Package>package.name.of.application.to.be.modified</Package> 
    <Language>en_US</Language> 
    <UniqueIdentifier id="button1"/> 
           
     <View id="button1" type="android.widget.button" /> 
</WearML> 
 ```
