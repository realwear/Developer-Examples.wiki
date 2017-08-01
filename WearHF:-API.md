### WearHF Directives

All WearHF directives are places in a view's content_description.

Note: Multiple embedded WearHF directives can be used in a single android:contentDescription line by separating the commands with a "|" character. For example
```xml
android:contentDescription="hf_no_overlay|hf_no_ptt_home"  
```

#### Content Description
|  Command | Source Format | Description  |
| --- | --- | --- |
| Speech Command | xxxx | Any text found in content description that is not a WearHF directive |
| Turn Numbers Off | hf_no_number | Turn off numeric indexing and overlays for this element and all UI child elements (i.e. no select item 1…)  |
| Turn Numbers On | hf_yes_number | Turn on numeric indexing and overlays for this element and all UI child elements. (used to reverse effect of the no_number command) 
 
This is default setting for all UI trees. |
| Use Text Field for Speech command  | hf_use_text | Explicitly specify that this and any subsequent UI child elements should use the android:text field contents for its speech recognizer command. 
 
This is used to override the default behavior of auto selecting between the android:text and android:contentDescription fields.  Normally android:contentDescription takes precedence over android:text. |
| Use Description Field for Speech command  | hf_use_description | Explicitly specify that this and any subsequent UI child elements should use the android:description field contents for its speech recognizer command. 
 
This is used to override the default behavior of auto selecting between the android:text and android:contentDescription fields.  Normally android:contentDescription takes precedence over android:text.  |
| Turn off head-tracked scrolling | hf_scroll_none | Explicitly turn off head-tracked scrolling for the entire page.  
 
WearHF will try to determine if scrolling is needed by looking for ‘scrollable’ UI elements. The hf_scroll_none directive overrides this automatic behavior. |
| Turn on horizontal head-tracked scrolling for element  | hf_scroll_horizontal | Explicitly specify that horizontal head-tracked scrolling should be turned on the this page, and the scrolling activity should be directed at the current UI element. |
| Turn on vertical head-tracked scrolling for element  | hf_scroll_vertical  | Explicitly specify that vertical head-tracked scrolling should be turned on the this page, and the scrolling activity should be directed at the current UI element. 
 
This is the default scroll setting if a scrollable element is discovered in the UI tree. |
| Turn off PTT-Home behaviour | hf_no_ptt_home | Turn off the PTT Home behavior for the current screen. 
 
Under normal use pressing the PTT button will automatically switch to the Home Screen. However this directive disables this behavior for the current screen, allowing an application to make full use of the PTT button itself.  
 
PTT button is used as a standard key press /release of key code = 500 |
| Characterise a text-field input type | hf_text_normal <br> hf_text_dictation <br> hf_text_barcode | Characterise a text-field to help WearHF present the correct data entry tools to the user. 
 
When a text field is activated a virtual keyboard appears allowing the user to enter some text. The default behaviour is to show a full virtual keyboard that allows letters and numbers to be spoken out aloud. 
 
Specifying a dictation field will cause WearHF to show the text dictation dialog directly, allowing the user to freely speak text. 
 
Specifying a barcode field will cause WearHF to show the barcode reader and act as a keyboard wedge for the text field. 
 
The default text field setting is hF_text_nornal 
 
TODO: These features available after January 31st release. Also extend options to specify barcode type 
 
Currently barcodes and dictation are available as sub-options once the standard virtual keyboard has appeared.  |