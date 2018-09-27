### SDK CocoaPods Installation 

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

4. Add BoldEngine iOS SDK to your Podfile:
    
```ruby
pod 'BoldEngine'
```

5. Using *terminal*, with your project root directory as the *working path*, run:

```ruby
pod update
```

>This will download all the necessary files which are required to integrate the 'BoldEngine' into your project.

>**Important:**
Make sure after running pod update terminal shows that **the version was installed is 1.0.1**

> `Installing BoldEngine (1.0.1)`

#### Sample

[Click Here for Basic Sample](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples/tree/boldEngineSample)

Please **Download BoldEngineBasicSample**

After you download the sample please look on

1. `Podfile` - To see how to get `BoldEngine`
2. `ViewController.swift`

>To see import:
>`import BoldEngine`

>To see usage:
>`var account: BCAccount? = nil`