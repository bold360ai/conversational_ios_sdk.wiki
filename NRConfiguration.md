## NRConfiguration

Contains few importent configurable values such as:

1. `isContextDependent`: true if the `FAQs` are context dependent.
2. `faqs`: array of [NRFAQGroup](NRFAQGroup) depends on the `useLabels` value (see `6.`).
3. `languageCode`: language code of the knowledge base.
4. `customNoAnswersText`: configurable text for no answer state.
5. `feedbackCustomiseText`: configurable text for dislike popup.
6. `useLabels`: choose between labels or FAQs.

``` ObjectiveC
@property (nonatomic, readonly) BOOL isContextDependent;
@property (nonatomic, copy) NSArray<NRFAQGroup *> *faqs;
@property (nonatomic, copy, readonly) NSString *languageCode;
@property (nonatomic, copy, readonly) NSString *customNoAnswersText;
@property (nonatomic, copy, readonly) NSString *feedbackCustomiseText;
@property (nonatomic) BOOL useLabels;
```  