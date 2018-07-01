## Using Labels
---

```swift
// Create an account 
let accountParams = AccountParams()
accountParams.account = "nanorep"
accountParams.knowledgeBase = "English"

// Just set the labelId which you want to present:
accountParams.labelId = "Some Label ID"

// You will get the FAQ's with the specified label id
```



## Channeling
---

According to the channeling which the user selected from [NRQueryResult](NRQueryResult)  you can present the corresponding UI page, You can use this snippet of code as a reference:

```ObjectiveC
switch (channel.type) {
        case NRChannelingTypeChatForm:
        case NRChannelingTypeOpenCustomURL:
        case NRChannelingTypeContactForm:
            presentor = [NRWebContentChannelPresentor new];
            break;
        case NRChannelingTypePhoneNumber:
            presentor = [NRPhoneChannelPresentor new];
            break;
        case NRChannelingTypeCustomScript:
            presentor = [NREmailChannelingPresentorViewController new];
            break;
        default:
            break;
    }
```

#### You should generate the url for a web page which will present the channel for you and will handle all the analytics out of the box.

```ObjectiveC
- (NSURL *)channelURL {
    NSURLComponents *urlComp = [NSURLComponents new];
    urlComp.scheme = @"https";
    urlComp.host = Host;
    switch ([_channel type]) {
        case NRChannelingTypeContactForm: {
            urlComp.path = @"/sdk/mobile/contactform.html";
            NSURLQueryItem *accountName = [NSURLQueryItem queryItemWithName:@"account" value:[_result accountName]];
            NSURLQueryItem *articleId = [NSURLQueryItem queryItemWithName:@"articleId" value:[_result.queryResult resultId]];
            // @todo update the context
            //NSURLQueryItem *context = [NSURLQueryItem queryItemWithName:@"contex" value:@"null"];
            NSURLQueryItem *host = [NSURLQueryItem queryItemWithName:@"host" value:@"my.nanorep.com"];
            NSURLQueryItem *kb = [NSURLQueryItem queryItemWithName:@"kb" value:[_result kb]];
            NSURLQueryItem *text = [NSURLQueryItem queryItemWithName:@"text" value:[_result.queryResult title]];
            NSURLQueryItem *formId = [NSURLQueryItem queryItemWithName:@"contactFormId" value:[(NRChannelingContactForm *)_channel contactForms]];
            urlComp.queryItems = @[accountName,
                                   articleId,
                                   host,
                                   kb,
                                   text,
                                   formId];
            NSString *predefinedValues = nil;
            if (_extraData && (predefinedValues = _extraData.inJSON)) {
                urlComp.queryItems = [urlComp.queryItems arrayByAddingObject:[NSURLQueryItem queryItemWithName:@"predefinedValues" value:predefinedValues]];
            }
        }
            break;
        case NRChannelingTypeChatForm: {
            NRChannelingChatForm *chatChannel = (NRChannelingChatForm *)_channel;
            urlComp.path = @"/sdk/mobile/chat.html";
            NSURLQueryItem *chatProvider = [NSURLQueryItem queryItemWithName:@"channel.chatProvider"
                                                                       value:[chatChannel chatProvider]];
            NSURLQueryItem *accountNum = [NSURLQueryItem queryItemWithName:@"channel.chatOptions.accountNum"
                                                                     value:[chatChannel accontNum]];
            
            NSURLQueryItem *apiKey = [NSURLQueryItem queryItemWithName:@"channel.chatOptions.apiKey"
                                                                 value:@"c774b56ff8a64cbba27743a8d4418b26"];
            urlComp.queryItems = @[chatProvider,
                                   accountNum,
                                   apiKey];
        }
            break;
        case NRChannelingTypeOpenCustomURL:
            return [NSURL URLWithString:((NRChannelingOpenCustomURL *)_channel).linkUrl];
        default:
            break;
    }
    
    
    
    
    return urlComp.URL;
}


- (UIViewController *)channelController {
    _channelingViewController = [NRChannelingViewController new];
    _channelingViewController.channelURL = self.channelURL;
    _channelingViewController.channelTitle = _result.queryResult.title;
    _channelingViewController.delegate = self;
    return _channelingViewController;
}

- (void)didSend:(NSString *)channelLink {
    [_presentorDelegate presentor:self dismissedWithType:NRPresentorDismissTypeSent error:nil];
}

- (void)didCancel:(NSString *)channelLink {
    [_presentorDelegate presentor:self dismissedWithType:NRPresentorDismissTypeCancelled error:nil];
}

- (void)didFailWithError:(NSError *)error {
    [_presentorDelegate presentor:self dismissedWithType:NRPresentorDismissTypeSendGeneralError error:error];
}

- (void)didFetchFormData:(NSDictionary *)formData {
    _extraData = formData;
    [_presentorDelegate presentor:self dismissedWithType:NRPresentorDismissTypeExtraData error:nil];
}
```

## Report Channel

Must be called on escalation click, this call will update the Nanorep's server with the right channel selection, for analytics

```objective c
- (void)reportChanneling:(NRChanneling *)channel article:(NRQueryResult *)result;
```

## Linked Articles
---

The engine parses the article's body (html) and prepare a link for linked article which looks like: `nanorep://id/23415323424`, so if you will load the html body into `UIWebView` and set the `delegate` you will be able to inspect this request when the user will click on it, for reference:

```ObjectiveC
- (BOOL)webView:(UIWebView *)webView shouldStartLoadWithRequest:(NSURLRequest *)request navigationType:(UIWebViewNavigationType)navigationType {
    if ([request.URL.scheme isEqualToString:@"nanorep"]) {
        NSString *linkedArticleId = request.URL.lastPathComponent;
        return NO;
    } 
}
```

Use the `linkedArticleId` value (23415323424) for presenting an article:

```swift
NanoRep.shared().fetchFAQAnswer("articleId", hash: nil) { (result, error) in
         
}
```

`result`: [NRQueryResult](NRQueryResult)