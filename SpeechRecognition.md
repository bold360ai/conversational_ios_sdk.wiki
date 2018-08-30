## Speech Recognition:

In this section, you'll learn how to transcribe live audio in your Conversations iOS app.

## Limitations

Supported on iOS10 and above.


## Delegate Implementation

>Note: If delegate is not implemented `Speech Recognition` button **won't be shown**.

Implement `SpeechReconitionDelegate`

>swift

```swift
// Declare delegate
ViewController: SpeechReconitionDelegate
// Set Delegate
self.chatController.speechReconitionDelegate = self
```

>objc

```objc
TBD
```

## Delegate Implementation

>swift

```swift
extension ViewController: SpeechReconitionDelegate {
    func speechRecognitionStatus(_ status: NRSpeechRecognizerAuthorizationStatus) {
        let alert = UIAlertController(title: "Speech Recognition Error", message: "Please enable speech recognition in Settings", preferredStyle: .alert)
        let settingsAction = UIAlertAction(title: "Settings", style: .default) { (_) -> Void in
            guard let settingsUrl = URL(string: UIApplicationOpenSettingsURLString) else {
                return
            }
            
            if UIApplication.shared.canOpenURL(settingsUrl) {
                UIApplication.shared.open(settingsUrl, completionHandler: { (success) in
                    print("Settings opened: \(success)") // Prints true
                })
            }
        }
        alert.addAction(settingsAction)
        alert.addAction(UIAlertAction(title: "Cancel", style: .cancel, handler: nil))
        switch status {
        case .recordingDenied:
            alert.title = "Audio Recording Error"
            alert.message = "Please enable audio recording"
            self.present(alert, animated: true, completion: nil)
        case .denied:
            self.present(alert, animated: true, completion: nil)
        default:
            break
        }
    }
}
```

>objc

```objc
TBD
```

### Code Sample

[bold360ai samples](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples)