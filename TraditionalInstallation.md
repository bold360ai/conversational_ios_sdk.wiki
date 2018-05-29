### SDK Traditional Installation

> **Not Recommended Way**

#### 1. Download below frameworks: 

* NanorepUI
* NanorepEngine
* NRAccessibility

<details><summary>Steps to download</summary><p>

> 1. Go to (Releases)[https://github.com/bold360ai/bold360ai_ios_sdk/releases] 
> 2. Choose latest/ relevant version
> 3. Under "Don't Use Cocoapods?" Download all the above frameworks

</p></details>

#### 2. Add frameworks to your project

Choose the project and the target, in the `Embedded Binaries` click on the `+` sign 

![](images/SDKTraditionalInstallation/1.png)

Click on the `add Other..`

![](images/SDKTraditionalInstallation/2.png)

Choose:

* `NanorepUI.framework`
* `NanorepEngine.framework`
* `NRAccessibility.framework`

![](images/SDKTraditionalInstallation/3.png)

Select `Copy items if needed`

![](images/SDKTraditionalInstallation/4.png)

Final result should be:

![](images/SDKTraditionalInstallation/5.png)

#### Sample

For SDK Traditional Installation Sample [click here](https://github.com/bold360ai/Bold360ai-iOS-SDK-Samples/tree/master/TraditionalInstallationSample)
