An `AccountParams` object defines behavior and info to use when creating new SDK instance.

### `AccountParams` Creation

```swift

let params = AccountParams()

```

### The properties exposed under `AccountParams`

```objc

@property (nonatomic, copy) NSString *account;
@property (nonatomic, copy) NSString *knowledgeBase;
@property (nonatomic, copy) NSDictionary<NSString *, NSString *> *nanorepContext;
@property (nonatomic, copy) NSString *referrer;
@property (nonatomic, readonly, copy) NSString *accountId;
@property (nonatomic, copy) NSString *labelId;
@property (nonatomic, copy, readonly) NSString *dynamicContextDescription;
@property (nonatomic) BOOL allContextsMandatory;

```

### The functions exposed under `AccountParams`

```objc

- (void)appendDynamicContext:(DynamicContext *)context;
- (NSDictionary<NSString *,NSString *> *)resetDynamicContext;

```