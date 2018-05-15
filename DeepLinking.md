## Deep Linking

For using the `Article View` from deep link:

```ObjectiveC
    // Create an account
    AccountParams *account = [AccountParams new];
    account.account = @"nanorep";
    account.knowledgeBase = @"English";

    // Prepare NanoRep Engine
    [[NanoRep shared] prepareWithAccountParams:account];
    __weak ViewController *weakSelf = self;
    [NanoRep shared].fetchConfiguration = ^(NRConfiguration *config, NSError *err) {
        if (err) {
            NSLog(@"ERROR ::%@", err);
        } else {
            dispatch_async(dispatch_get_main_queue(), ^{
                NRReadMoreViewController *deepLink = [NRReadMoreViewController new];
                deepLink.articleId = @"article id";
                [weakSelf presentViewController:deepLink animated:YES completion:nil];
            });
        }
    };
```