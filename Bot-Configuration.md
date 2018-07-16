A `NRBotConfiguration` object defines behavior and info to use when preparing a `NRConversationalViewController` object.

### `NRBotConfiguration` Creation

```swift

// Create NRBotConfiguration Object 
let config: NRBotConfiguration = NRBotConfiguration()

```

### Configure Chat Content URL

The Object you should use under `NRBotConfiguration` is `chatContentURL`. 

#### How To Use

To set chat element length do:

```swift

// Set chat element length
config.chatContentURL = {YOUR_CONTENT_URL} // e.g 320;

```

### Configure Chat Element Length

The Object you should use under `NRBotConfiguration` is `chatElementMaxLength`. 

#### Limitations

1. This object is optional - by default is set to 320
2. Max Length can be 640

#### How To Use

To set chat element length do:

```swift

// Set chat element length
config.chatElementMaxLength = {YOUR_LENGTH} // e.g 320;

```

### More configurable params

```objc

@property (nonatomic, copy) NSString *conversationId;
@property (nonatomic, copy) NSArray<NSString *> *entities;
@property (nonatomic) BOOL isRTL;
@property (nonatomic) NSInteger historyChatCount;
@property (nonatomic) BOOL withNavBar;
@property (nonatomic) NSString *logoName;
@property (nonatomic) NRResources *resources;

``` 