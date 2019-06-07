# How to use the `ConsentViewController` with Obj-C without Cocoapods

1. Clone [ConsentViewController](https://github.com/SourcePointUSA/ios-cmp-app/)'s repo.
2. Clone [Reachability](https://github.com/ashleymills/Reachability.swift/)'s repo
3. Copy the file `Sources/Reachability.swift` from the Reachability's folder into your project. If you don't have one yet, XCode will ask you if you want to create a bridging header. Click on `Create Bridging Header.
![Select Create Bridging Header](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/BridgingHeader.png)
4. Copy the `ConsentViewController` folder from the `ConsentViewController` repo to your project. Make sure to select `Added folders: Create Groups` like shown in the picture below.
![Select Added Folders: Create Groups](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/CopyingConsentViewControllerFolder.png)
5. Go to `ConsentViewController/Classes/ConsentViewController.swift` file and delete the `import Reachability` statement.
5. Finally, on your `ViewController.m` file, `#import "YourProjectsProductName-Swift.h"`
6. You may now use `ConsentViewController`


## Code Example

```obj-c
ConsentViewController *cvc = [[ConsentViewController alloc] initWithAccountId:22 siteName:@"mobile.demo" stagingCampaign:false andReturnError:nil];

[cvc setTargetingParamString:@"MyPrivacyManager" value:@"true"];

[cvc setOnMessageReady:^(ConsentViewController * consentSDK) {
    [self presentViewController:consentSDK animated:false completion:NULL];
}];

[cvc setOnInteractionComplete:^(ConsentViewController * consentSDK) {
    [consentSDK getCustomPurposeConsentsWithCompletionHandler:^(NSArray<PurposeConsent *>* purposeConsents) {
        NSLog(@"User has given consent to the purposes: %@", purposeConsents);
    }];

    [consentSDK dismissViewControllerAnimated:false completion:NULL];
}];

[cvc loadMessage];
```

## Troubleshooting

1. If your project is a framework itself, you'll need to `#import "YourProductsName/YourProductsName-Swift.h"` (instead of `#import "YourProductsName-Swift.h"`).
2. If you're not able to import the header mentioned above, make sure your Target's Product Name is defined. Try setting it to the name of your Project.
![Target Settings](https://raw.githubusercontent.com/SourcePointUSA/ios-cmp-app/master/wiki/assets/TargetSettings.png)
3. Some people had to set the option `Define Modules > YES` as well. 
4. If your project's name have spaces in it, substitute them for underscores when importing the header file like `#import "My_Project-Swift.h"`
