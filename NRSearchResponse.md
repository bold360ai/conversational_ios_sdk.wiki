## NRSearchResponse

Contains search response components:

1. `requestId`: Search request Id.
2. `answerList`: Array of [SearchAnswer](SearchAnswer) (represents a single search result)
3. `context`: Search context for dynamic context [SearchContext](SearchContext). 
4. `channels`: Array of [NRChanneling](NRChanneling).


```ObjectiveC
@property (nonatomic, readonly) NSString *requestId;
@property (nonatomic, readonly) NSArray<SearchAnswer *> *answerList;
@property (nonatomic, readonly) SearchContext *context;
@property (nonatomic, readonly) NSArray<NRChanneling *> *channels;
```