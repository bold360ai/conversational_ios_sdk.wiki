## Configuration 

NRWidgetViewController  contains few components from top to bottom:

1. Navigation Bar
2. Search Bar
3. Results List
4. Like View
5. Channel View
6. Auto Complete View

Each component is represented by `NRComponentConfiguration ` extension, the `NRComponentConfiguration ` enables few modifications:
You can read about it - [NRConfiguration](https://github.com/nanorepsdk/NanorepUI/blob/master/NanorepUI/NRConfiguration.h)
 
 
 For example:
 
 ``` swift

    NanoRep.shared().fetchConfiguration = {
            (configuration: NRConfiguration?, error: Error?) -> Void in
            configuration?.autoComplete.withDivider = true
            configuration?.title.rowHeight = 60.0
            configuration?.title.font = [UIFont boldSystemFontOfSize:16];
            configuration?.title.textColor = UIColor.init(red: 0,
                                                          green: 150.0/255.0,
                                                          blue: 248.0/255.0,
                                                          alpha: 1)
            configuration?.content.textColor = UIColor.black
            configuration?.content.font = UIFont.boldSystemFont(ofSize: 18.0)
            configuration?.autoComplete.rowHeight = 80.0
            configuration?.autoComplete.font = UIFont.boldSystemFont(ofSize: 18.0)
            configuration?.autoComplete.withDivider = true
            DispatchQueue.main.async {
                let widget: NRWidgetViewController = NRWidgetViewController()
                widget.viewAdapter = self
                self.navigationController?.pushViewController(widget, animated: true)
            }
        }
 ```

For convinience you can see the related components in these screen shots:
![](https://cloud.githubusercontent.com/assets/2345998/20978780/d3057cc6-bcb2-11e6-951c-3c9c2b06488f.png)


![](https://cloud.githubusercontent.com/assets/2345998/20978310/141f2c54-bcb1-11e6-91bc-a53b77b41dfe.png)