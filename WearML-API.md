# WearML Directives

When writing a WearML script to modify a compiled application there are many options avialable. All the available configurable options can be edited to provide a completely customized experiance to an application's users.

# Elements

## Package Element

### Value: 

(Required) Used to identify the package that the WearML script belongs to.

## Language Element

### Value:

(Optional) Indicates the language this file is targeted at. If this is not specified, it will be the default for this screen.

## UniqueIdentifier Element

### Attributes:

At least one of these attributes must be specified to identify a component (View) that is unique for that screen across the whole package.

| Attribute | Data Type | Description |
| --- | --- | -- |
| id | String | A unique ID attribute for an on screen compontent that is not used on any other screen. |
| text | String | A unique text attribute for an on screen compontent that is not used on any other screen. |
| content_description | String | A unique content_description attribute for an on screen compontent that is not used on any other screen. |
| type | String | A unique type attribute for an on screen compontent that is not used on any other screen. |

# View Elements Attributes

The following options can be used on any component that exists inside an activity. Changes will take effect on anchored and floating nodes.

## Attributes:

At least one of these attributes must be specified to identify the component (View).

| Attribute | Data Type | Description |
| --- | --- | -- |
| id | String | A unique ID attribute to identify the compontent that is not used on any other component. |
| text | String | A text attribute to identify the compontent that is not used on any other component |
| content_description | String | A unique content_description attribute to identify the compontent that is not used on any other component |

| Attribute | Data Type | Description |
| --- | --- | -- |
| root | boolean | (Optional) Can only be applied to the top most View element. The root’s attributes are applied to all of its View decedents unless they have their own attributes defined. | 
| speech_command | String | (Optional) Defines the source to use for the speech command for the component. See [available options](#speech_command-options). |
| overlay_show_number | String (yes/no) | (Optional) Turns the numeric indexing overlays on or off. (default: yes) |
| overlay_show_text | String (yes/no) | (Optional) Turns the text overlay on or off. (default: no) |
| overlay_persists | String (yes/no) | (Optional) Sets if the numeric index and/or text overlay will always be shown. (default = no) |
| overlay_orientation | String | (Optional) Specifies the orientation of the text overlay relative to the numeric index overlay. See [available options](#overlay_orientation-options). |
| overlay_background_color | String | (Optional) Specifies background color (Hex with #) of the overlay. |
| overlay_text_color | String | (Optional) Specifies text color (Hex with #) for the overlay. |
| overlay_border_color |String | (Optional) Specifies border color (Hex with #) for the overlay. |
| overlay_anchor | Point (x,y) | (Optional) Sets the anchor point horizontally and vertically. Each value is specified as a percentage. 0 anchors to top/left edge of the element and 100 anchors to bottom/right edge of the element. |
| overlay_offset | Point (x,y) | (Optional) |
| overlay_show_dot | String (yes/no) | (Optional) Specifies that an overlay dot should be displayed to indicate a voice command. (default: no) |
| overlay_show_icon | String (yes/no) | (Optional) Specifies that an microphone overlay icon should be displayed next to the text overlay to indicate a voice command.. (default: no) |
| hf_scroll | String | (Optional) Specifies that head-tracked scrolling should be turned on the the view, and the scrolling activity should be directed at the UI element. See [available options](#hf_scroll-options). |
| text_field | String | (Optional) Characterises a text-field to tell WearHF what form of data entry should be used. See [available options](#text_field-options).
| barcode | String | (Optional) Will define which type of barcode is being scanned. Ignored if the text_field isn’t set to barcode. (default: any) See [available options](#barcode-options). |
| global_commands | boolean | (Optional) Sets whether global commands should be enabled ('show help, navigate back, navigate home', etc…). |
| broadcast_results | boolean | (Optional) Tells WearHF to broadcast ASR results via a SPEECH_EVENT. See [Speech Recognizer Example](https://github.com/realwear/Developer-Examples/wiki/Speech-Recognizer#reacting-to-voice-command-triggers) for more details. |

#### speech_command Options

If speech_command is left blank the voice command will be disabled for the component.

| Option | Description |
| --- | --- |
| text | Use the string in the `text` attribute for the speech command. |
| content_description | Use the string in the `content_description` attribute for the speech command. |

Any other value will set the voice command to the entered value.

#### overlay_orientation Options

| Option | Description |
| --- | --- |
| top | Display text overlay on top of the numeric index overlay. |
| right | Display text overlay to the right of the numeric index overlay. |
| bottom | Display text overlay underneath the numeric index overlay. |
| left | Display text overlay to the left of the numeric index overlay. |

#### hf_scroll Options

| Option | Description |
| --- | --- |
| none | Disables headtracking. |
| horizontal | Headtracker only works horizontally. |
| vertical | Headtracker only work vertically. |

#### text_field Options

"Dictation keyboard will open in dictation mode "keyboard" = default keyboard "barcode" barcode reader will open | Optional: On text field elements this will indicate what keyboard should be opened.|

| Option | Description |
| --- | --- |
| keyboard | Opens a virtual keyboard allowing the user to enter some text by selecting characters. |
| dictation | Opens a dictation keyboard allowing the user to enter some text by freely speaking text in sentences. |
| barcode | Opens a barcode scanner allowing the user to enter some text by scanning a barcode. |

#### barcode Options

| Option | Description |
| --- | --- |
| any | Allow the barcode scanner to scan any supported barcode types. |
| qr | Limit the barcode scanner to only scan QR type barcodes. |
| code128 | Limit the barcode scanner to only scan Code 128 symbology barcodes. |
| upc | Limit the barcode scanner to only scan Universal Product Code symbology barcodes. |
| ean | Limit the barcode scanner to only scan EAN symbology barcodes. |

## Floating Node Elements

The following settings will only effect floating nodes.

A floating node is one that does not correspond to an item in the UI tree. A floating node represents a mouse click at a particular point on the screen.

| Attribute | Data Type | Description |
| --- | --- | --- |
| xy | Point | (Required) The screen cordinates that the overlay will be displayed. |