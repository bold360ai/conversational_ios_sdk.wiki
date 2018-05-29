# bold360ai iOS SDK

bold360ai iOS SDK contains two main services: Search & Conversation.

## Getting Started with bold360ai iOS SDK

### Requirements
+ Xcode 9 and above
+ Deployment target 9.0 or above (valid architectures - armv7, arm64)

### SDK CocoaPods Installation 

> **Recommended Way**

#### Requirements
+ [Install CocoaPods](https://guides.cocoapods.org/using/getting-started.html)

#### Setup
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

### SDK Traditional Installation

> **Not Recommended Way**

#### 1. Download below frameworks: 

* NanorepUI
* NanorepEngine
* NRAccessibility

<details><summary>Steps to download</summary><p>

> 1. Go to (Releases)[https://github.com/bold360ai/bold360ai_ios_sdk/releases] 
> 2. Choose latest/ relevant version
> 3. Under "Don't Use Cocoapods?" Download all the above frameworks

</p></details>

#### 2. Add frameworks to your project

Choose the project and the target, in the `Embedded Binaries` click on the `+` sign 

![](images/SDKTraditionalInstallation/1.png)

Click on the `add Other..`

![](images/SDKTraditionalInstallation/2.png)

Choose:

* `NanorepUI.framework`
* `NanorepEngine.framework`
* `NRAccessibility.framework`

![](images/SDKTraditionalInstallation/3.png)

Select `Copy items if needed`

![](images/SDKTraditionalInstallation/4.png)

Final result should be:

![](images/SDKTraditionalInstallation/5.png)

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