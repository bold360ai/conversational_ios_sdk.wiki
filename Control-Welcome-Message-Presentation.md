
You can control the welcome message presentation by `shouldPresentWelcomeMessage` delegate method implementation via `NRChatControllerDelegate`. 

# How To Use 

Implement `NRChatControllerDelegate` 

```swift
class ViewController: NRChatControllerDelegate
```

The method you should implement

```swift
 func shouldPresentWelcomeMessage() -> Bool {
        return self.handleWelcomeMsgPresentation()
}
    
private func handleWelcomeMsgPresentation() -> Bool {
        // You can have here timer or switch to control welcome message.
        return true;
}
```

# Basic Sample

[Click here for sample](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples/tree/master/Conversation-Samples/HistorySample)


