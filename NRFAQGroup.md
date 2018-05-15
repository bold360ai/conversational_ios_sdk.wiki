## NRFAQGroup

Contains set of FAQs by name:

1. `title`: The name of the FAQ's group.
2. `data`: An array of [NRQueryResult](NRQueryResult)


```ObjectiveC
@property (nonatomic, copy, readonly) NSString *title;
@property (nonatomic, copy) NSArray<NRQueryResult *> *data;
```