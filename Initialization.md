# Nanorep engine SDK


__*Initialization*__

```swift

// Create an account 
let accountParams = AccountParams()
accountParams.account = "nanorep"
accountParams.knowledgeBase = "English"

// Prepare Nanorep engine
NanoRep.shared().prepare(with: accountParams)

// Fetch the configuration
NanoRep.shared().fetchConfiguration = {config, error in
            if config != nil {
                
            }
        }

```

The `fetchConfiguration` block will fetch [NRConfiguration](NRConfiguration) object





__*Auto Complete*__ |
---------------------

**`Fetch auto complete suggestions for a query`**

```swift
NanoRep.shared().suggestions(forText: "query") { (autoCompleteResponse, error) in
       
}
```
`autoCompleteResponse`: instance of class: [NRAutoCompleteResponse](NRAutoCompleteResponse)

`error` instance of class `NSError`


__*Search*__ |
--------------
**`Search for a query or for auto complete selection`**

```swift
NanoRep.shared().searchText("text") { (searchResponse, error) in
            
}
```
`searchResponse`: instance of class: [NRSearchResponse](NRSearchResponse)

`error` instance of class `NSError`


__*Feedback*__|
---------------

**`Send feedback for article`** 

```swift
// Like types: 1(positive) , 4(negative), 8(negative)
// result: String result id
NanoRep.shared().like(1, for: result) { (resultId, likeType, success) in
          
}
```

__*Article*__|
--------------

**Fetch a specific article by article id**

```swift
NanoRep.shared().fetchFAQAnswer("articleId", hash: nil) { (result, error) in
         
}
```

`result`: [NRQueryResult](NRQueryResult)
