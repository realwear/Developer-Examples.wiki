WearML 

## UI Nodes 
A UI tree is represented by a hierarchical tree of UI Nodes, familiar to most Android developers. The tree captured by RWExplorer very closely mirrors a layout.xml file used to generate the Android application in the first place. 
Typically, there is a top-level View item, which encapsulates a number of child UI view components, which themselves can contain their own children. 
  
Example – A UI tree is represented as a hierarchical list of UI elements 
 
For the purposes of this documentation, each UI element of note shall be referred to as a Node. A node from a standard application might be a Button, or a Checkbox or any other important UI control. 
The concept behind WearML is that these UI Nodes can be manipulated to make them easier to use in a hands-free environment.  
For example, a Node can be altered to give it an easy to speak activation command to a button. 
When WearML modifies the nodes, it does not actually modify the original application, but instead draws overlays onto of the application to effect its visual appearance. 
 
## Anchored Nodes 
An anchored node is one that directly corresponds to an on-screen user interface components. An example of an anchored node is a Button or Text View component. 
 
## Floating Nodes 
A floating node is one that does not correspond to an item in the UI tree. A floating node represents a mouseclick at a particular point on the screen. 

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
The unique identifier is a string match for a piece of data on the UI tree of the screen to be modified. The unique identifier can be searched for in the contentDescription, id or text fields of the UI tree. 

    ### Example
 ```xml
<WearML> 
    <Package>package.name.of.application.to.be.modified</Package> 
    <Language>en_US</Language> 
    <UniqueIdentifier id="button1"/> 
           
     <View id="button1" type="android.widget.button" /> 
</WearML> 
 ```

## Attributes

### WearML Directives – Header Items 
 
|  Attribute | Description |
| --- | --- |
| WearML | --- |
| Document Element | Required |
| Package | --- |
| com.example.app | Required: Automatically generated when the screen is captured. It is the name of the package this WearML belongs to. |
| Language | --- |
| ex_EX | Optional:  Indicates the language this file is targeted at. If this is not specified, it will be the default for this screen. |
| UniqueIdentifier | --- |
| id="y" | Required: At least one of these attributes must be specified to identify a component (View) that is unique for that screen across the whole package.  |
| text="y" | --- |
| content_description="y" | --- |
| type="y" | --- |