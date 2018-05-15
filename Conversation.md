## Nanorep Conversation

For integrating our SDK please read [Readmore](https://github.com/nanorepsdk/NanorepUI)

For presenting the chat bot, you should use the `NRConversationalViewController` you can configure the chat view as described here:

>// Objective C

```objc
- (IBAction)callConversationSDK:(id)sender {
    AccountParams *accountParams = [AccountParams new];
    accountParams.account = {{YOUR_ACCOUNT}};
    accountParams.knowledgeBase = {{YOUR_KNOWLEDGE}};
    accountParams.apiKey = {{YOUR_APIKEY}}; //Optional
    NRBotConfiguration *botConfig = [NRBotConfiguration new];
    botConfig.chatContentURL = {{Chat_ContentURL}};
    botConfig.withNavBar = NO;
    [accountParams performSelector:@selector(setServer:) withObject:@"eu1-bot1"];
    NRConversationalViewController *controller = [[NRConversationalViewController alloc] initWithAccountParams:accountParams];
    controller.configuration = botConfig;
    [self.navigationController pushViewController:controller animated:YES];
}
```

>// Swift
```swift
@IBAction func loadNanorep(sender: UIButton) {
        accountParams = AccountParams.init()
        accountParams.account =  ACCOUNT_NAME
        accountParams.knowledgeBase = KNOWLEDGE_BASE
        accountParams.apiKey = API_KEY

        let config: NRBotConfiguration = NRBotConfiguration.init()

        // For right to left languages use:
        // config.isRTL = true

        let controller: NRConversationalViewController = NRConversationalViewController(accountParams: self.accountParams)
        controller.configuration = config
        self.present(controller, animated: true, completion: nil)
    }
```

[Demo](https://github.com/nanorepsdk/ConversationRTLDemo) is better then words