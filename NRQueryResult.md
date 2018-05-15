## NRQueryResult

Contains all the data which related to an article:

1. `resultId`: Article's Id.
2. `title`: Article's title.
3. `body`: Article's body.
4. `likes`: Article's likes.
5. `channeling`: Array of [NRChanneling](NRChanneling) (escelation options).
6. `LikeState`: Article's like state.
7. `dislikeText`: Should be used when the user clicks on dislike.

```ObjectiveC
@property (nonatomic, copy) NSString *resultId;
@property (nonatomic, copy) NSString *title;
@property (nonatomic) NRQueryResultBody *body;
@property (nonatomic, readonly, copy) NSString *likes;
@property (nonatomic, copy) NSArray<NRChanneling *> *channeling;
@property (nonatomic) LikeState likeState;
@property (nonatomic) NSString *dislikeText;
```