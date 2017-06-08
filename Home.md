This library help you to create a complete inventory of your iOS devices: both hardware and software informations are collected. You get the data about processor, memory, drives, sensors, etc. and also the list and description of installed application on any devices in a beautifull XML as protocol compatible with FusionInventory for GLPI.

You can find more information here: http://fusioninventory.org/documentation/dev/spec/protocol/inventory.html

# How to install

### CocoaPods

Install using [CocoaPods](http://cocoapods.org) by adding this line to your Podfile:

````ruby
use_frameworks! # Add this if you are targeting iOS 8+ or using Swift
pod 'FlyveMDMInventory'  
````
Then, run the following command:

```bash
$ pod install
```

### Carthage

Install using [Carthage](https://github.com/Carthage/Carthage) by adding the following lines to your Cartfile:

````
github "flyve-mdm/flyve-mdm-ios-inventory" "master"
````
Then, run the following command:

```bash
$ carthage update --platform iOS
```

- On your application targets “General” settings tab, in the “Linked Frameworks and Libraries” section, drag and drop each framework you want to use from the Carthage/Build folder on disk.

- On your application targets “Build Phases” settings tab, click the “+” icon and choose “New Run Script Phase”. Create a Run Script with the following contents:
`/usr/local/bin/carthage copy-frameworks`

- and add the paths to the frameworks you want to use under “Input Files”, e.g.:
```
$(SRCROOT)/Carthage/Build/iOS/FlyveMDMInventory.framework

```

# How to use

It's easy to implement in your code

```swift
import FlyveMDMInventory

FlyveMDMInventory.create("Agent_v1.0").responseXML { result in
    if let XML = result {
        print("XML: \(XML)")
    }
}

```

# How it works

You need iOS 9.3 or higher

# How to build

Build with Xcode 8.3.2 / Swift 3.1