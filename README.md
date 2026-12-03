# HVeeAvatar Manual and Public Files

This repository contains the manual and public files for the HVeeAvatar project.

## Introduction

HVeeAvatar is an app for Huawei devices running kirin processor. Similar to apps for the iphone like IFacialMocap or its successor FaceMotion3D, it uses the device's camera (and 3D TOF sensor if included) to track the user's facial expressions and movements. It then converts the data into ARKit format for sending to apps such as VBridger (Recommended) or to VTubeStudio directly as a fallback. Developers can also use the included protobuf files in the `protobuf` folder to interface with the app.

## Compatible Devices

- Basic Support:
  - Phones (Global Versions Only):
    - Huawei Pura Series phones
  - Tablets (Global Versions Only):
    - Huawei MatePad 11.5
    - Huawei MatePad 11.5S
    - Huawei MatePad Pro 13.2 (2026)
    - Huawei MatePad Pro 10.8
    - Huawei MatePad Mini
    - Huawei MatePad Air
- Extended Support (Has better accuracy due to 3D TOF sensor):
  - Phones (Global Versions Only):
    - Huawei Mate Series Phones
  - Tablets (Global Versions Only):
    - Huawei MatePad 13.2 Pro(2023/2024)

Note that this list is non-exhaustive, and may change over time.
# Getting Started

## Integrating with VBridger (Recommended)

This app was built with VBridger in mind, to use it with VBridger:
1. In HVeeAvatar, in the settings tab:
  1. Set the `Output Format` to `VBridger_FaceMotion3D`
  2. Set the `Server Port` to the port you want the device to listen to, or leave it default at 49993
2. Return to the main page and press Start to start the app server.
3. Set the communication format of VBridger to `FaceMotion3D`
4. Put the huawei device's ip address in the `IP Address` field.
5. In the settings for VBridger, ensure the port for `FaceMotion3D` matches the port that you set in HVeeAvatar.
6. Click `Connect to IPhone` and check whether the model begins to move.

## Integrating with VTubeStudio

1. Ensure that the VTubeStudio plugin server is running
2. In HVeeAvatar, in the settings tab:
  1. Set the `Output Format` to `VTubeStudio`
  2. Set the `Server Port` to the port that VTubeStudio is listening to, or leave it default at 8001
  3. Set the `Server IP` to the ip of the computer that VTubeStudio is running on
3. Press Start in the main page of HVeeAvatar to connect to the VTubeStudio app on PC.
4. Accept the request on VTubeStudio to allow HVeeAvatar to connect
5. Check whether the model begins to move.

# Developer Notes

## Generating Protobuf files for your language

Refer to the [official protobuf documentation](https://protobuf.dev/getting-started/) to generate the files for your language.

If your language is not listed, it may still have a community package that supports it.

## Integrating with HVeeAvatar

Send a UDP packet with the content `HveeAvatar_OtherStreaming` to the port that HVeeAvatar is listening to. It will then send protobuf messages to port 49993 of the IP address that sent the message

To stop streaming, send a UDP packet with the content `StopStreaming_HveeAvatar` to the port that HVeeAvatar is listening to.

## Installation

Install the app on Huawei Appgallery
//TODO: add link to the app

## Authors and acknowledgment
Elijah Goh Yong En
