# NanorepUI

Nanorep is an SDK that contains two main services: Search & Conversation.

## Getting Started with Nanorep SDK

### SDK CocoaPods Installation

This document will explain how to intergrate Nanorep SDK into your project using CocoaPods.
**Sample** projects can be found on [GitHub](https://github.com/Bold360ai/Bold360ai-iOS-SDK-samples)

#### Requirements
+ Xcode 9 and above
+ Deployment target 9.0 or above (valid architectures - armv7, arm64)
+ [CocoaPods](https://guides.cocoapods.org/using/getting-started.html)

#### Setup
1. Create a file named `Podfile` in the root directory of your project (note that it does not contain an extension)
2. Add Official CocoaPods PodSpecs repository to your Podfile:
    `source 'https://github.com/CocoaPods/Specs.git'`
3. Add Nanorep PodSpecs repositories to your Podfile:

```ruby
source 'https://github.com/nanorepsdk/NRSDK-specs.git'
source 'https://github.com/CocoaPods/Specs'
```

4. Add Nanorep to your Podfile:
    
```ruby
pod 'NanorepUI'
```

5. Using *terminal*, with your project root directory as the *working path*, run:
    `pod install`
>This will download all the necessary files which are required to integrate the Nanorep into your project.

### SDK Traditional Installation

First you have to download below frameworks: 
1. NanorepUI
2. NanorepEngine
3. NRAccessibility

From [here](https://dl.bintray.com/nanorep/Specs/)

Choose the project and the target, in the `Embedded Binaries` click on the `+` sign 

![alt text](https://cloud.githubusercontent.com/assets/2345998/20973501/72d586fe-bca1-11e6-8e79-156abcce69c0.png)

Click on the `add Other..`

![alt text](https://cloud.githubusercontent.com/assets/2345998/20973500/72d22284-bca1-11e6-9554-b15f90eff60b.png)

Choose the `NanorepUI.framework` file and select `Copy items if needed`

## How to use the SDK:

>// Objective C

```objc
- (IBAction)loadNanorep:(UIButton *)sender {
    AccountParams *account = [AccountParams new];
    account.account = {account_name}
    account.knowledgeBase = {knowledge_base}
    [[NanoRep shared] prepareWithAccountParams:account];
    [[NanoRep shared] setFetchConfiguration:^(NRConfiguration *configuration, NSError *error) {
        dispatch_async(dispatch_get_main_queue(), ^{
            NRWidgetViewController *controller = [NRWidgetViewController new];
            [self presentViewController:controller animated:YES completion:nil];
        });
    }];
}
```

>// Swift

If you are using swift you will need to add `Bridging-Header` you can learn about it here:
[Bridging header](https://developer.apple.com/library/content/documentation/Swift/Conceptual/BuildingCocoaApps/MixandMatch.html)


In the view controller which should present the NanoRep view controller you should add:

```swift
@IBAction func presentNanorep(_ sender: UIButton) {
        let accountParams = AccountParams()
        accountParams.account = {account_name}
        accountParams.knowledgeBase = {knowledge_base}
        NanoRep.shared().prepare(with: accountParams)
        NanoRep.shared().fetchConfiguration = {
            (configuration: NRConfiguration?, error: Error?) -> Void in
            DispatchQueue.main.async {
                let widget: NRWidgetViewController = NRWidgetViewController()
                self.present(widget, animated: true, completion: nil)
            }
        }
    }
```