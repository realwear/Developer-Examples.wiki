## Attributes

### WearML Directives – Header Items 
 
#### WearML
|  Attribute | Description |
| --- | --- |
| Document Element | Required |

#### Package
|  Attribute | Description |
| --- | --- |
| com.example.app | Required: Automatically generated when the screen is captured. It is the name of the package this WearML belongs to. |

#### Language
|  Attribute | Description |
| --- | --- |
| ex_EX | Optional:  Indicates the language this file is targeted at. If this is not specified, it will be the default for this screen. |

#### UniqueIdentifier
|  Attribute | Description |
| --- | --- |
| id="y" | Required: At least one of these attributes must be specified to identify a component (View) that is unique for that screen across the whole package.  |
| text="y" |  |
| content_description="y" |  |
| type="y" |  |

#### View: Anchored Node
|  Attribute | Description |
| --- | --- |
| root="true/false" | Optional: can only be applied to the top most View element. The root’s attributes are applied to all of its View decedents unless they have their own attributes defined. | 
| id="y" | Required: At least one of these attributes must be specified to identify the component.  |
| text="y"|  |
| content_description="y"|  |
| speech_command="text/content_description/no/xxxx" | Optional: Defines the source for the speech command. text will take the text attribute from the component. content_description will use that attribute from the component. no will turn the voice command off on the component all together. xxxx You are also able to provide a custom voice command here, e.g. xxxx   | overlay_show_number="yes/no" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_show_text="yes/no" | Optional: Turns a text label on or off. Text on the label will be taken from the speech_command that is set. (default = no)  |
| overlay_persists="yes|no" | Optional: Number and/or overlay won’t fade away. (default = no, fades away)  |
| overlay_orientation="left/right/top/bottom" | Optional: Number and/or overlay won’t fade away. (default = no, fades away)  |
| overlay_background_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_text_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_border_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_anchor="yes/no" | Optional: Sets the anchor point horizontally and vertically, specified as a percentage. 0 means anchor to left,top  edge of element. 100 means anchor to right,bottom edge of element. 50 means anchor to middle of element.  |
| overlay_show_dot="yes/no" | Optional: Shows the purple dot overlay on or off. (default = yes)  |
| overlay_show_icon ="yes/no" | Optional: Turns the microphone overlay on or off. (default = no)  |
| hf_scroll | "None" = switches off headtracker "Horizontal" = Headtracker only works horizontally "Vertical" = Headtracker only work vertically |
| text_field | "Dictation keyboard will open in dictation mode "keyboard" = default keyboard "barcode" barcode reader will open | Optional: On text field elements this will indicate what keyboard should be opened.|
| barcode | any, qr , code128, up, cean | Optional: Will define which type of barcode is being scanned. Ignored if the text_field isn’t set to barcde. (default = any)|
| global_commands  | Optional: Disables all global commands and hides show help, doesn’t matter which component it is applied to. |
| broadcast_results  | Optional: Broadcast ASR results via separate intent com.realwear.wearhf.intent.action.SPEECH_EVENT, including confidence scores. (default = no)|

#### View: Floating Node
|  Attribute | Description |
| --- | --- |
| xy="x,y" | Required: At least one of these attributes must be specified to identify the component.  |
| text="y"| Text and speech command to use for this node  |
| overlay_show_number="yes/no" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_show_text="yes/no" | Optional: Turns a text label on or off. Text on the label will be taken from the speech_command that is set. (default = no)  |
| overlay_persists="yes|no" | Optional: Number and/or overlay won’t fade away. (default = no, fades away)  |
| overlay_orientation="left/right/top/bottom" | Optional: Number and/or overlay won’t fade away. (default = no, fades away)  |
| overlay_background_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_text_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_border_color="hex color" | Optional: Turns the purple number overlays on or off. (default = yes)  |
| overlay_anchor="yes/no" | Optional: Sets the anchor point horizontally and vertically, specified as a percentage. 0 means anchor to left,top  edge of element. 100 means anchor to right,bottom edge of element. 50 means anchor to middle of element.  |
| overlay_show_dot="yes/no" | Optional: Shows the purple dot overlay on or off. (default = yes)  |
| overlay_show_icon ="yes/no" | Optional: Turns the microphone overlay on or off. (default = no)  |
| hf_scroll | "None" = switches off headtracker "Horizontal" = Headtracker only works horizontally "Vertical" = Headtracker only work vertically |
| text_field | "Dictation keyboard will open in dictation mode "keyboard" = default keyboard "barcode" barcode reader will open | Optional: On text field elements this will indicate what keyboard should be opened.|
| barcode | any, qr , code128, up, cean | Optional: Will define which type of barcode is being scanned. Ignored if the text_field isn’t set to barcde. (default = any)|
| global_commands  | Optional: Disables all global commands and hides show help, doesn’t matter which component it is applied to. |
| broadcast_results  | Optional: Broadcast ASR results via separate intent com.realwear.wearhf.intent.action.SPEECH_EVENT, including confidence scores. (default = no)|
