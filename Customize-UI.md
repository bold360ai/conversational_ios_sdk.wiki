
You can add custom styling to your `Conversation` by pointing to customized HTML/ CSS from bot configuration.

# Customization Steps

## 1. Customize HTML

Please download default chat view html,

https://cdn-customers.nanorep.com/v3/view-default.html

Customize the html by some editor and save on a public remote server.

> Note: **Elements name can't be changed, only the style & position or you can add more elements.**

> Important: **all links reference can't be changed.**

## 2. Customize CSS

Please download default chat view html,

https://cdn-customers.nanorep.com/v3/skin-default.css

Customize the css by some editor and save on a public remote server.

> Note: **Elements name can't be changed, only the style & position or you can add more elements.**

## 3. Point to your customized HTML/ CSS

* **To point your customized HTML**, you should follow: [Configure Chat Content URL](https://github.com/bold360ai/bold360ai_ios_sdk/wiki/Bot-Configuration#configure-chat-content-url)

* **To point your customize CSS**, even if you didn't change the `view-default.html` you must download the html and link to your customized CSS and then point to your `custom-default.html` that point to your CSS.

# Sample

This sample will change conversation background.
Below you can see custom HTML & CSS

* [Custom HTML](recources/CustomUISample/view-default.html)

* [Custom CSS](recources/CustomUISample/skin-default.css)

Then point above custom html under [ConversationDemo](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples/tree/master/Conversation-Samples/ConversationDemo) 

> Result: your customized html will be loaded.


