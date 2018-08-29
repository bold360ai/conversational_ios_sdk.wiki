### SDK CocoaPods Installation 

> **Recommended Way**

#### Requirements
+ [Install CocoaPods](https://guides.cocoapods.org/using/getting-started.html)

#### Setup
>Note: Using CocoaPods on an existing Xcode project will modify the project file, so you may want to make a backup before doing this.
1. Create a file named `Podfile` in the root directory of your project
2. Add Official CocoaPods PodSpecs repository to your Podfile:

```ruby
source 'https://github.com/CocoaPods/Specs.git'
```

3. Add bold360ai PodSpecs repository to your Podfile:

```ruby
source 'https://github.com/nanorepsdk/NRSDK-specs.git'
```

4. Add bold360ai iOS SDK to your Podfile:
    
```ruby
pod 'NanorepUI'
```

5. Using *terminal*, with your project root directory as the *working path*, run:

```ruby
pod install
```

>This will download all the necessary files which are required to integrate the Nanorep into your project.

#### Sample

All our samples are cocoapods oriented, for samples [click here](https://github.com/Bold360ai/Bold360ai-iOS-SDK-samples)