## NRAutoCompleteResponse

Contains all the data for auto complete:

1. `suggestions`: An array of `NSAttributedString` which already contains the bolded strings in the suggestions.
2. `font`: The font of the `NSAttributedString` it can be set by this property.
3. `query`: The query of this response, should be set by the app.


```ObjectiveC
@property (nonatomic, readonly, copy) NSArray<NSAttributedString *> *suggestions;
@property (nonatomic, copy) UIFont *font;
@property (nonatomic, copy) NSString *query;
```