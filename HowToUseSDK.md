# Quick Start

In this section, you'll learn how to build a basic conversation application using the bold360ai SDK for iOS.

## Create the Project  

### Set Up a Project in Xcode  

1. Open Xcode and click **start new Xcode Project**:
        ![](images/conversation/newProj.png)

2. Next, select **Single View Application** and click **Next**:
        ![](images/conversation/singleView.png)

3. In the dialog screen displayed, enter the relevant details:
        ![](images/conversation/projDetails.png)

### Add the SDK

The simplest way to add the SDK and its dependencies to your project is by using CocoaPods.
For more information about bold360ai SDK attachment go to:
https://github.com/bold360ai/bold360ai_ios_sdk/wiki/CocoapodsInstallation


### Import the Native SDK

Go to the desired file (e.g., `ViewController.swift`) and add the line below:

>swift

```swift
import NanorepUI
```

>objc

```objc
#import "NanorepUI.h"
```

### Code the Conversation Application 

You're now ready to code the conversation application.

#### Declare a `NRChatController` Variable

>swift

```swift
var chatController: NRChatController?
```

>objc

```objc
TBD
```

#### Declare a `AccountParams` Variable

>swift

```swift
var accountParams: AccountParams?
```

>objc

```objc
TBD
```

#### Setup Bot Configuration

>swift

```swift
let config: NRBotConfiguration = NRBotConfiguration()
```

>objc

```objc
TBD
```

`NRBotConfiguration` exposes many configurations, for more info click [here](https://github.com/bold360ai/bold360ai_ios_sdk/wiki/Bot-Configuration)

#### Setup Account Params

>swift

```swift
func setupAccountParams() -> AccountParams {
    let params = AccountParams()
    let localAccountParams = AccountParamsHelper.getLocalParams()
    params.account = localAccountParams[AccountParamsHelper.accountParamsKeys.Account]
    params.knowledgeBase = localAccountParams[AccountParamsHelper.accountParamsKeys.KnowledgeBase]
    params.apiKey = localAccountParams[AccountParamsHelper.accountParamsKeys.ApiKey]
    params.nanorepContext = ["UserRole": AccountParamsHelper.accountParamsKeys.NanorepContext]
    params.perform(Selector.init(("setServer:")), with: localAccountParams[AccountParamsHelper.accountParamsKeys.Server])
        
    return params
}
```

>objc

```objc
TBD
```

#### Set a `NRChatController` Instance

>swift

```swift
self.chatController = NRChatController(account: self.accountParams)
```

>objc

```objc
TBD
```

#### Set `NRBotConfiguration` on `NRChatController`

>swift

```swift
self.chatController.uiConfiguration
```

>objc

```objc
TBD
```

#### Set Delegates

>swift

```swift
self.chatController.delegate = self
<!-- self.chatController.handOver = self -->
<!-- self.chatController.speechReconitionDelegate = self -->
```

>objc

```objc
TBD
```

#### Set `initialize`

>swift

```swift
self.chatController.initialize = { controller, configuration, error in
    if let vc = controller {
        self.navigationController?.pushViewController(vc, animated: true)
    }
}
```

>objc

```objc
TBD
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples)