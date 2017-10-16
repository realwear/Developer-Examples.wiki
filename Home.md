# RealWear Developer Wiki

Welcome the the HMT-1 Developer Wiki. This wiki provides developers with all the resources they require do create applications customized for the RealWear HMT-1.

## HMT-1: A Familiar Android device

The HMT-1 runs Android 6.0 (Marshmallow) so will have a familiar feeling for any existing Android developer. Any application that has been created for an Android phone or tablet can be deployed to the HMT-1 using ADB.

The device screen has a resolution of 854 x 480 pixels and provides a similar experience to the user as a 7 inch tablet.

## Familiar, but different…

Unlike traditional Android devices the HMT-1 does not have a touch interface but is instead powered entirely by the user's voice commands and head gestures. 

The HMT-1 comes with a build in service called WearHF which provides all of the functionality required by an application to work seamlessly on the device. There is no SDK as WearHF has been designed to work with standard Android markup language and function calls.

WearHF can also automatically make an application hands-free enabled at runtime without any development required!

## Three Approaches to Hands-Free Control

There are 3 steps to get your Android application working on the HMT-1 :

1. **Do nothing (Good)** - he WearHF service will automatically detect the most common controls, and assign voice commands to them. This will provide a hands-free experience to most applications.
1. **Create a WearML script (Better)** - To provide a smoother user experience, or to help WearHF understand complex applications we have created the WearML scripting language. This sits between the application and the WearHF service and allows a developer to make their applications hands-free without editing the source code of their application.
1. **Update application source code (Best)** - Once you have discovered the benefits the HMT-1 device, the final step is to edit your application to provide a optimized experience.

### Step 1:

The first step is to simply install your application onto the HMT-1. The WearHF service will speech commands that will allow the user to navigate through your application and use the core functionality. 

The first step is great for testing your application out on the HMT-1 and for simple applications often provides a good out of the box experience, but to improve user experience most developers will want to write a WearML script to help WearHF understand the application better.

### Step 2:

The WearHF service allows for developers to create scripts (called WearML scripts) that are installed on to the device which tell WearHF how to interpret their application. This process requires no code changes to be made to the application itself, so it provides a way to create a customized experience to the application's users without committing a lot of developer resources.

To help get started writing WearML scripts check out our [WearML Example](https://github.com/realwear/Developer-Examples/wiki/WearML-Example).

The example only scratches the surface of the power of WearML, so when you are creating your own WearML scripts be sure to refer to the [WearML API](https://github.com/realwear/Developer-Examples/wiki/WearML-API).

### Step 3:

When you are ready to make modifications to your application to provide an optimized experience for your users on a HMT-1 then all the benefits of developing for the HMT-1 become available.

A lot of the changes can be made directly to the layout files by adding extra attributes to standard Android elements. These attributes are ignored when running on other Android systems so there is no requirement to have a separate build for the HMT-1.

The HMT-1 also comes with a number of built-in applications that you can launch from within your application. These provide the user with a familiar work-flow and saves you from having to solve common problems introduced by having a touch free interface.