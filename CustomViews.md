## Custom View

For overriding our views, we provide a protocol:

``` objectivec
@protocol NanorepViewAdapter <NSObject>

@optional
@property (nonatomic, readonly) UIView<NRSearchBar> *customSearchBar;
@property (nonatomic, readonly) UIView<NRLikeView> *customLikeView;
@property (nonatomic, readonly) UIView<NRChannelingView> *customChannelingView;
@property (nonatomic, readonly) UIView<NRFeedbackView> *feedbackView;
@end
```


If you will implement this protocol, you could create your own view and we will use it instead of our default view:

```swift

/// when you create the widget you should add this:
widget.viewAdapter = self


// MARK: NRViewAdapter 
    
    var customSearchBar: UIView {
        return CustomSearchBar.init(frame: CGRect.init(origin: CGPoint.zero, size: CGSize.init(width: self.view.frame.size.width, height: 60.0)))
    }
    
    var feedbackView: UIView! {
        return CustomFeedbackView.init(frame: CGRect.init(origin: CGPoint.zero, size: CGSize.init(width: self.view.frame.size.width, height: 200.0)))
    }
```

# Search Bar




### Default Search Bar
![defaultsearcbar](https://cloud.githubusercontent.com/assets/2345998/26548485/1febc23c-447d-11e7-9431-c21512c6bf99.png)


### Custom Search Bar
![customsearchbar](https://cloud.githubusercontent.com/assets/2345998/26548486/1fed1b8c-447d-11e7-9dad-81c685e96242.png)



# Feedback View


### Default Feedbac View
![defaultfeedbackview](https://cloud.githubusercontent.com/assets/2345998/26548487/1fee2536-447d-11e7-9bf0-bb7c4d0c9279.png)


### Custom Feedback View
![customfeedbackview](https://cloud.githubusercontent.com/assets/2345998/26548484/1fb28918-447d-11e7-98dd-0c088d53c36f.png)



We Prepared a demo, because a demo is better then words
[Demo Custom Views](https://github.com/nanorepsdk/CustomViewComponents)