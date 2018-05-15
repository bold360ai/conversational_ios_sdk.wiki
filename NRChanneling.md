## NRChanneling

Is a base class for channels:

```ObjectiveC
@property (nonatomic, copy, readonly) NSString *buttonText;
@property (nonatomic, copy, readonly) NSString *channelDescription;
@property (nonatomic, readonly) NRChannelingType type;
```



1. `NRChannelingPhoneNumber` extends `NRChanneling`:
```ObjectiveC
@property (nonatomic, copy, readonly) NSString *phoneNumber;
@property (nonatomic, copy, readonly) NSString *customContent;
```

2. `NRChannelingOpenCustomURL` extends `NRChanneling`:
```ObjectiveC
@property (nonatomic, copy, readonly) NSString *linkUrl;
@property (nonatomic, copy, readonly) NSString *linkTarget;
@property (nonatomic, copy, readonly) NSString *popupSize;
```

3. `NRChannelingCustomScript` extends `NRChanneling`:
```ObjectiveC
@property (nonatomic, copy, readonly) NSString *scriptContent;
```

4. `NRChannelingContactForm` extends `NRChanneling`:
```ObjectiveC
@property (nonatomic, copy, readonly) NSString *contactForms;
@property (nonatomic, copy, readonly) NSString *ticketingInterface;
@property (nonatomic, copy, readonly) NSString *showInArticle;
@property (nonatomic, copy, readonly) NSString *thankYouMessage;
```

5. `NRChannelingChatForm` extends `NRChanneling`:
```ObjectiveC
@property (nonatomic, copy, readonly) NSString *chatProvider;
@property (nonatomic, copy, readonly) NSString *accountNum;
@property (nonatomic, copy, readonly) NSString *initialiseStatus;
@property (nonatomic, copy, readonly) NSString *agentSkill;
@property (nonatomic, copy, readonly) NSString *waitTime;
@property (nonatomic, copy, readonly) NSString *preChat;
@property (nonatomic, copy, readonly) NSString *postChat;
@property (nonatomic, readonly) BOOL hideSendToEmail;
@property (nonatomic, readonly) BOOL isPopup;
@property (nonatomic, copy, readonly) NSString *popupSize;
@property (nonatomic, copy, readonly) NSString *otherChatProviderValues;
@property (nonatomic, copy, readonly) NSString *accontNum;
```


