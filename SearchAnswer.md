## SearchAnswer

Extends [NRQueryResult](NRQueryResult)

```ObjectiveC
@protocol ContextValueHandler <NSObject>

- (SearchContextValue *)contextForId:(NSNumber *)contextId;
@property (nonatomic, readonly) NSString *multipleContext;

@end

@interface SearchAnswer : NRQueryResult
@property (nonatomic, readonly, copy) NSArray<NSNumber *> *contextSelection;
@property (nonatomic, readonly, copy) SearchContextValue *searchContext;
@property (nonatomic, readonly, copy) NSString *contextValue;
@property (nonatomic, strong) id<ContextValueHandler> contextValueHandler;
@end
```