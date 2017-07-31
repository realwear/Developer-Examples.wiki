# Contents 
  - ### Introduction
  - ### WearHF
    - #### Introduction 
    - #### API 
  - ### WearML
    - #### Introduction 
    - #### API 
  - ### Examples
       - #### WearML
            - ##### Speech Enable
       - #### Java - Android Studio
            - ##### Speech Enable your native application using WearHF
            - ##### Open Document
            - ##### Open Movie
            - ##### Broadcast Speech Commands
            - ##### Using Camera Application
            - ##### Using Barcode Application
            - ##### TTS (Text to Speech) (Coming Soon)
            - ##### Dictation (Coming Soon)
            - ##### Mute Microphone (Coming Soon)
       - #### Javascript/HTML (Coming Soon)
            - ##### Speech Enable your web page
       - #### Unity (Coming Soon)
            - ##### Speech Enable your unity application
# Introduction

# WearHF
WearHF is an insightful new approach to running Android applications. It is essentially a system service, buried into the heart of the Android operating system that sits in-between the Android OS and its applications.

WearHF is designed to automatically examine all applications at runtime, extract information about user controls as they appear on the screen, and translate these into hands-free actions such as speech or head-gesture controls. All of this happens seamlessly, at lightning speed, and without the application developer having to know anything about speech recognition or gesture engines. All buttons, menus, checkboxes and other clickable user interface components that appear on a screen are automatically interrogated and their names extracted at runtime. These names are fed into the always-on speech recognizer.

# WearML
WearML is a high level mark up language use by WearHF in order to override speech commands and it customise the WearHF overlays. WearML gives the developer greater control over the user interface– additional captions or hints can be overlaid onto any application, with a great deal of artistic control, to indicate to the user which controls are speech enabled

Using WearML on a specific application can turn it from a clumsy-to-use application to one that is designed to work efficiently and intuitively in hands-free mode. 
WearML does not require any application source code to be modified and does not change the original application in anyway. It is simply a set of hints and directives allowing the WearHF system to operate effectively. 


## [WearML for a native application](https://github.com/realwear/Developer-Examples/wiki/WearML-Example)
This example will guide you on how to create a WearML file in order to modify WearHF's overlay system. This guide will use RealWear's RWExplorer in order to create a WearML file.

## [Speech Enable your native application](https://github.com/realwear/Developer-Examples/wiki/WearHF:-Embedded-Speech-Commands)
This example will guide you on how to embed WearHF tag's in your android layouts file in order to control the speech recogniser. This example will use Android Studio in order to build a native application.

## Open Document 
This example will guide you on how to open a document in RealWear's native document viewer. This example will use Android Studio in order to build a native application.

## Open Movie
This example will guide you on how to open a movie in RealWear's native movie viewer. This example will use Android Studio in order to build a native application.

## Broadcast your speech commands.
This example will guide you on how to broadcast all your speech commands. This example will use Android Studio in order to build a native application.

## Receiving Images back from Camera Application
This example will guide you on how you can receive images back from RealWear's native camera application.This example will use Android Studio in order to build a native application.

## Barcode Reader
This example will guide you on how you can receive barcode/qr codes back as a string from RealWear's native barcode reader. This example will use Android Studio in order to build a native application.

## TTS (Text to Speech)
This example will guide you on how you can send strings to the speech engine in order to have it spoken out by the device. This example will use Android Studio in order to build a native application.

## Dictation
This example will guide you on how you can have the user talk to the device and receive this back as a string. This example will use Android Studio in order to build a native application.

## Mute Microphone
This example will guide you on how you can mute the devices speech recogniser. This example will use Android Studio in order to build a native application.


## [WearML API](https://github.com/realwear/Developer-Examples/wiki/WearML-API)

## [WearHF API]()

